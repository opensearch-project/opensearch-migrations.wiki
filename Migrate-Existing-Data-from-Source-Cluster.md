## Starting a Migration of Existing Data

### Capturing Live Traffic Before Starting Existing Data Migration (Optional)
If you are interested in capturing live traffic, you must direct traffic to the Capture Proxy, which captures traffic to Kafka. This live traffic will eventually be replayed onto the target cluster after synchronization. You are now set to start migrating existing data from your cluster.

Note, you'll need to [Access the Migration Console Container](https://github.com/opensearch-project/opensearch-migrations/wiki/Accessing-the-Migration-Console) for either options.

### Option 1: Migrate data with Reindex-from-Snapshot

Reindex-from-Snapshot (RFS) is the preferred method for migrating your existing data by taking a snapshot of the source cluster then extracting the cluster's settings and documents from that snapshot and sending them to the target cluster without having to communicate with the source cluster again.

1. Verify the clusters are operational
   * `console clusters cat-indices`
2. Create the snapshot of the source 
   * `console snapshot create`
3. Check on the snapshot progress
   * `console snapshot status --deep-check`
4. Migrate all of the cluster metadata
   * `console metadata migrate`
5. Migrate all documents
   * `console backfill start`
6. Check on the backfill process
   * `console backfill status --deep-check`

A more detailed guide is available [here](https://github.com/opensearch-project/opensearch-migrations/wiki/Moving-existing-data-with-Reindex‐from‐Snapshot).

### Option 2: Migrate data with OpenSearch Ingestion

_TODO: This needs an additional doc pass. This documentation should only be in the GitHub repo.

**Note**: Using OpenSearch Ingestion Service is currently an experimental feature that must be enabled with the `migrationConsoleEnableOSI` option. Currently only Managed OpenSearch service as a source to Managed OpenSearch service as a target migrations are supported

After enabling and deploying the CDK, and logging into the Migration Console

Make any modifications to the `osiPipelineTemplate.yaml` on the Migration Console, if needed. Note: Placeholder values exist in the file to automatically populate source/target endpoints and corresponding auth options by the python tool that uses this yaml file.

The OpenSearch Ingestion pipeline can then be created by giving an existing source cluster endpoint and running the below command
```shell
./osiMigration.py create-pipeline-from-solution --source-endpoint=<SOURCE_ENDPOINT>
```
Alternatively, instead of relying on the environment created by the CDK solution, a user can provide all required arguments
```shell
./osiMigration.py create-pipeline --source-endpoint=https://vpc-test-es-source-osi-123.us-west-2.es.amazonaws.com --target-endpoint=https://vpc-opensearch-cluster-aws-integ-123.us-west-2.es.amazonaws.com --aws-region=us-west-2 --subnet-ids=subnet-123,subnet-456 --security-group-ids=sg-123,sg-456 --source-auth-type='SIGV4' --target-auth-type='SIGV4' --source-pipeline-role-arn=arn:aws:iam::123456789012:role/OSMigrations-aws-integ-us--osisPipelineRole123 --target-pipeline-role-arn=arn:aws:iam::123456789012:role/OSMigrations-aws-integ-us--osisPipelineRole123 --tag=migration_deployment=1.0.5 
``` 

When OpenSearch Ingestion pipelines are created they begin running immediately and can be stopped with the following command
```shell
./osiMigration.py stop-pipeline
```
Or restarted with the following command
```shell
./osiMigration.py start-pipeline
```

### Verify the Results

To confirm the completion of your migration, navigate to AWS CloudWatch and check the migration status.