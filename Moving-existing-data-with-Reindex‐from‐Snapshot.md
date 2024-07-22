## What is Reindex-from-Snapshot?

Reindex-from-Snapshot (RFS) is a novel solution for migrating documents from one Elasticsearch/OpenSearch cluster to another.  The premise of RFS is that we can take a snapshot of a source cluster then have a separate process (or processes) parse the snapshot to extract the documents and metadata and reindex them on the target cluster without having to involve the source cluster again after the snapshot is finished.  The format of Elasticsearch/OpenSearch indices is such that each shard of each index can be parsed, extracted, and  independently, meaning the work can be fanned out at the shard level.  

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
* **Auth:** RFS support no-auth or basic auth for the source and target
* **Template and Index Configuration**: RFS provides basic transformations for template/index settings from the source to target versions, but if you have non-standard settings you'll want to pre-create your templates/indices on the target cluster before running RFS.

## Pre-Requisites

Before using RFS to move your data and configuration, please consider the following points and ensure your setup is configured as expected.

### Install the Elasticsearch S3 Repository Plugin

In order for RFS to read and parse the snapshot data, the snapshot needs to be present in a location it has access to.  We use AWS S3 as that location, and the Migration Assistant creates an S3 Bucket for this purpose.  As a result, it is necessary to install the Elasticsearch S3 Repository Plugin on your source nodes [as described here](https://www.elastic.co/guide/en/elasticsearch/plugins/7.10/repository-s3.html).

Additionally, you need to ensure that the plugin has been configured with AWS Credentials that grant it the ability to read/write to AWS S3.  If your Elasticsearch cluster is running on EC2 or ECS instances with an execution IAM Role, that means you'll want to include the S3 Permissions in that.  Alternatively, you can store them in the Elasticsearch Key Store [as described here](https://www.elastic.co/guide/en/elasticsearch/plugins/7.10/repository-s3-client.html).

### (Conditional) Know how many zones your Amazon OpenSearch Service is in

If you are using Amazon OpenSearch Service (AOS) as your target cluster, you will need to know how many availability zones your Domain is deployed in.  This number is the "dimensionality".  This number is important because Amazon OpenSearch Service requires that the number of copies of your data is a multiple of this dimensionality.  For example, if your AOS Domains is present in 3 AZs, the minimum number of replicas for your indices will be 2 (one original copy plus two replicas means three copies).  Similarly, if your AOS Domain is present in just two AZs, the minimum number of replicas you can have is 1.

This becomes relevant when we migrate your indices, and will be discussed further there.

## How to use RFS

All the following operations should be performed on the Migration Console using the Console CLI.  You can learn more about the individual commands and additional options they have with the `--help` flag.  You can also look at [the documentation for the Console CLI here](https://github.com/opensearch-project/opensearch-migrations/blob/main/TrafficCapture/dockerSolution/src/main/docker/migrationConsole/lib/console_link/README.md) for additional details about the operations.

### Check the starting state of the clusters

You can see the indices that are currently on the source and target cluster by running the command:

```shell
console clusters cat-indices
```

### Create a source snapshot

You can create the initial snapshot on the source cluster like so:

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

### Moving the Templates and Indices

Now that RFS has a snapshot of your source cluster to work with, we can move your templates and indices to the target cluster.  We do this with the command:

```shell
console metadata migrate
```

By default, this will migrate none of your templates, all of your non-system indices (those **not** prefixed w/ `.`), and use whatever replica and shard counts you had originally.




