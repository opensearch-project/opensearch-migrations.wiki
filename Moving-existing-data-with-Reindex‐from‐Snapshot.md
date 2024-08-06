## What is Reindex-from-Snapshot?

Reindex-from-Snapshot (RFS) is a novel solution for migrating documents from one Elasticsearch/OpenSearch cluster to another.  The premise of RFS is that we can take a snapshot of a source cluster then have a separate process (or processes) parse the snapshot to extract the documents and reindex them on the target cluster without having to involve the source cluster again after the snapshot is finished.  The format of Elasticsearch/OpenSearch indices is such that each shard of each index can be parsed, extracted, and  independently, meaning the work can be fanned out at the shard level.  

This approach improves the migration experience by:
* Removing load from the source cluster during backfill migration after the source cluster snapshot is taken
* Enabling “hopping” across multiple major versions without having to pass through the intermediate versions
* Creating a migration path from post-fork versions of Elasticsearch to OpenSearch
* Increasing the speed of backfill migration by parallelizing work at the shard level
* Making pausing/resuming a migration trivial

You can gain more context on the problem it solves by looking at [this RFC](https://github.com/opensearch-project/OpenSearch/issues/12667) and [this design doc](https://github.com/opensearch-project/opensearch-migrations/blob/main/RFS/docs/DESIGN.md).

## Caveats and Limitations

RFS is under active development as its capabilities are expanded.  With that in mind, here are some current known limitations:
* **Source Version:** RFS can use Elasticsearch 7.10 and 7.17 as its source cluster
* **Target Version:** RFS can use OpenSearch 2.14+ as its target cluster
* **Auth:** RFS support no-auth or basic auth for the source, and no-auth, basic auth, or sigv4 for the target

## Pre-Requisites

Before using RFS to move your data and configuration, please consider the following points and ensure your setup is configured as expected.

### Install the Elasticsearch S3 Repository Plugin

In order for RFS to read and parse the snapshot data, the snapshot needs to be present in a location it has access to.  We use AWS S3 as that location, and the Migration Assistant creates an S3 Bucket for this purpose.  As a result, it is necessary to install the Elasticsearch S3 Repository Plugin on your source nodes [as described here](https://www.elastic.co/guide/en/elasticsearch/plugins/7.10/repository-s3.html).

Additionally, you need to ensure that the plugin has been configured with AWS Credentials that grant it the ability to read/write to AWS S3.  If your Elasticsearch cluster is running on EC2 or ECS instances with an execution IAM Role, that means you'll want to include the S3 Permissions in that.  Alternatively, you can store them in the Elasticsearch Key Store [as described here](https://www.elastic.co/guide/en/elasticsearch/plugins/7.10/repository-s3-client.html).

**NOTE:** Please ensure that the IAM Role your Source Cluster has access to is capable of reading/writing to all S3 Buckets in the AWS Account you've deployed the RFS into.  One of the AWS Resources created during the deployment is an S3 Bucket which RFS will use to store your snapshot; your Source Cluster must be able to access this bucket.  It is a current limitation of the deployment process that we don't have a good way of surfacing the ARN for this S3 Bucket to enable a more targeted Role Policy.

#### Verifying S3 Repository Plugin configuration

You can verify that you've configured the S3 Repository Plugin correctly by taking a test snapshot.


First, you'll want to make a new S3 Bucket for the snapshot to be written into.  This is easy with the AWS CLI:

```
aws s3api create-bucket --bucket <your-bucket-name> --region <your-aws-region>
```

You can then register a new S3 Snapshot Repository on your Source Cluster like so:

```
curl -X PUT "http://<your-source-cluster>:9200/_snapshot/test_s3_repository" -H "Content-Type: application/json" -d '{
  "type": "s3",
  "settings": {
    "bucket": "<your-bucket-name>",
    "region": "<your-aws-region>"
  }
}'
```

You should get a response lile `{"acknowledged":true}`.  If the registration command fails with an error message like `Access Denied (Service: Amazon S3; Status Code: 403; Error Code: AccessDenied)`, it means your source cluster's IAM Role does not provide the necessary permissions to access the test Bucket.

You can then take a snapshot into your S3 Bucket.  To save time and expense, you can skip all the data in your Source Cluster and just snapshot the Cluster's metadata like so:

```
curl -X PUT "http://<your-source-cluster>:9200/_snapshot/test_s3_repository/test_snapshot_1" -H "Content-Type: application/json" -d '{
  "indices": "",
  "ignore_unavailable": true,
  "include_global_state": true
}'
```

You should get a response like `{"accepted":true}`.  Go into the AWS Console and check to see if your bucket now contains the snapshot.  It will look something like:

![Screenshot 2024-08-06 at 3 25 25 PM](https://github.com/user-attachments/assets/200818a5-e259-4837-aa2a-44c0bd7b099c)

## How to use RFS

All the following operations should be performed on the Migration Console using the Console CLI.  You can learn more about the individual commands and additional options they have with the `--help` flag.  You can also look at [the documentation for the Console CLI here](https://github.com/opensearch-project/opensearch-migrations/blob/main/TrafficCapture/dockerSolution/src/main/docker/migrationConsole/lib/console_link/README.md) for additional details about the operations.

### Check the starting state of the clusters

You can see the indices that are currently on the source and target cluster by running the command:

```shell
console clusters cat-indices
```

### (Conditional) Create a Source Snapshot

You need to create a Snapshot of your Source Cluster using the Console CLI if you have not already done so.  You can quickly check to see if you have one using the command:

```
console snapshot status
```

It will report `SUCCESS` if a snapshot already exists.  If not, you can create the initial Snapshot on the Source Cluster like so:

```shell
console snapshot create
```

Depending on the size of the data on the source cluster and the bandwidth you've configured the cluster to provide for snapshots, this can take a while.  You can tweak the maximum rate at which the source cluster's nodes will create the snapshot using the `--max-snapshot-rate-mb-per-node` option.  The tradeoff here is that increasing the speed at which the snapshot is created also increases the amount of resources the nodes are devoting to that creation instead of serving normal traffic.  If you don't specify a number for this, it will use the default for whatever version of source cluster you're using.  See [the docs for ES 7.10 here](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/put-snapshot-repo-api.html#put-snapshot-repo-api-request-body) for more context.

You can get a point-in-time update on the snapshot status like so:

```shell
console snapshot status --deep-check
```

Alternatively, you can watch the status actively like so:

```shell
watch -n 1 console snapshot status --deep-check
```

When your snapshot is completed, you'll see something like:

```shell
console snapshot status --deep-check
SUCCESS
Snapshot is SUCCESS.
Percent completed: 100.00%
Data GiB done: 29.211/29.211
Total shards: 40
Successful shards: 40
Failed shards: 0
Start time: 2024-07-22 18:21:42
Duration: 0h 13m 4s
Anticipated duration remaining: 0h 0m 0s
Throughput: 38.13 MiB/sec
```

### (Conditional) Metadata Migration

Depending on your use-case, you may want to migrate the Source Cluster's templates, indices, and other settings before moving the documents themselves.  Some of advantages of doing so include ensuring documents are ingested correctly and ensuring the correct number of shards on your indices.  Please refer to the guide on Metadata Migration for more details.




Now that RFS has a snapshot of your source cluster to work with, we can move your templates and indices to the target cluster.  This entails reading the settings for these entities from the snapshot, possibly performing minor transformations to make the settings compatible with the new target version of OpenSearch, and then re-creating them on the target cluster. 

**NOTE:** If a template or index of the same name already exists on the target cluster, this tool will not overwrite the existing one on the target.  

We do this with the command:

```shell
console metadata migrate
```

This command is synchronous, meaning it will exit when the migration of your templates/indices finishes.

#### Template/Index allowlisting

By default, the tool has an empty allowlist for templates, meaning none will be migrated.  In contrast, the default allowlist for indices is open, meaning all non-system indices (those not prefixed with `.`) will be migrated.  You can tweak these allowlists with a comma-separated list of items you specifically with to migrate.  If you specify an custom allowlist for the templates or indices, the default allowlist is disregarded and **only** the items you have in your allowlist will be moved.  You can adjust each of those defaults by tweaking the `/etc/migration_services.yaml` file.

**TODO: Link the forthcoming user-guide documentation for this**

You can open up the file like so:

```shell
vim /etc/migration_services.yaml
```

Afterwards, you can tweak the default options for `metadata_migration` like so:
```
metadata_migration:
  from_snapshot:
  min_replicas: 1
  otel_endpoint: http://localhost:4317
  index_allowlist: Index1,.my_system_index,logs-2023
  component_template_allowlist: component2,component7
  index_template_allowlist: logs_template
```

In the above example, the tool will migrate the following items from the snapshot per the allowlist:
* The indices `Index1`, `.my_system_index`, and `logs-2023`
* The index template `logs_template`
* The component templates `component2` and `component7`

#### Setting the minimum replica count

As discussed in the [pre-requisite section](#pre-requisites), you may need to adjust the minimum replica count if your target cluster is an Amazon OpenSearch Service Domain in order to conform to its zonal requirements.  By default, the minimum number of replicas is set to `1`, which works fine if your Domain is in two AZs.  If your domain is in three AZs, you will need to bump this to `2` in the `/etc/migration_services.yaml`:

```
metadata_migration:
  from_snapshot:
  min_replicas: 2 # <====== set here
  otel_endpoint: http://localhost:4317
```

How this setting works is by transforming the JSON for your index settings so that the replica count for all migrated indices is no less than `1 + min_replicas`.  If your original replica count is larger than the `min_replicas` setting, the tool will not change the value when it is moving the index settings to the target cluster.

### Moving the Documents

The final step of the process is moving the documents from the source snapshot to the target cluster.  Unlike the previous commands (`console snapshot create` and `console metadata migrate`) which performed their work locally on the Migration Console, this command kicks off a fleet of Amazon ECS workers which are responsible for transferring the documents.  This fleet of workers can be scaled up and down using the Console CLI to increase the rate at which documents are transferred to the target cluster, at the expense of increased load on the target cluster.  The workers coordinate using metadata stored in a special index on the target cluster, and each worker is responsible to moving one shard from the source cluster's snapshot at a time.  The work they perform is independent, so they can hypothetically be scaled up to match the number of shards present in the snapshot - if the target cluster can handle that volume of ingest traffic.

We can start the process by running the following command, which will scale up the worker fleet from 0 -> 1:

```shell
console backfill start
```

Because this command spins up an ECS Container, it may take a couple minutes before work starts happening.  After beginning the document migration, you can check progress in a couple ways.  First, you can see the states indices on the target cluster (how many docs they have, how much data) using the command:

```shell
console clusters cat-indices
```

Additionally, you can use the status check command to see more detail about things like the number of shards completed, in progress, remaining, and the overall status of the operation:

```shell
console backfill status --deep-check
```

To speed up the transfer, you can scale the number of workers with its own command.  As before, it may take a few minutes for these additional workers to come online.  This will update the worker fleet to a size of ten:

```shell
console backfill scale 10
```

Once the `console backfill status --deep-check` command reports that all shards are completed, we then spin down all our workers with the command:

```shell
console backfill stop
```