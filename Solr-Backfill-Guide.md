# Solr Backfill Guide

This page provides a step-by-step guide for migrating documents from Apache Solr 8.x to OpenSearch using the snapshot-based backfill workflow. It covers prerequisites, S3 backup repository setup on the Solr side, workflow configuration, and what to expect from a successful migration run.

For the overall Solr migration architecture (including the Transformation Shim for query traffic), see [[Solr Migration Overview]].

## Prerequisites

### Solr cluster requirements

- **Apache Solr 8.x** running in SolrCloud mode (with ZooKeeper)
- The **`s3-repository` module** must be installed. This is a contrib module that ships with Solr 8.9+:
  ```
  # Verify the module exists on your Solr nodes
  ls /opt/solr/contrib/s3-repository/lib/
  ```
- Solr must have the `s3-repository` lib on its shared lib path. In `solr.xml`:
  ```xml
  <str name="sharedLib">/opt/solr/dist,/opt/solr/contrib/s3-repository/lib</str>
  ```
- The Solr process must have **AWS credentials** available (environment variables, instance profile, or `~/.aws/credentials`). If running on EC2, an IAM instance profile with S3 read/write access is the easiest approach.

### S3 bucket

- An S3 bucket accessible from **both** the Solr cluster (for writing backups) and the Migration Assistant pods (for reading backups)
- The bucket must already exist — neither Solr nor Migration Assistant will create it
- Example bucket: `migrations-default-282384924069-dev-us-west-2`

### Migration Assistant deployment

- Migration Assistant deployed to Kubernetes (see [[Deploying to Kubernetes]] or [[Deploying to EKS]])
- The migration console pod must have S3 read access to the backup bucket
- The RFS worker pods must have S3 read access to the backup bucket

### Network connectivity

If the Solr cluster runs outside Kubernetes (e.g. on EC2), you need network connectivity between:
- Migration console → Solr (for snapshot creation API calls)
- RFS workers → S3 bucket (for reading backup data)
- RFS workers → target OpenSearch cluster (for indexing)

For EC2-based Solr instances managed via AWS Systems Manager, ensure SSM VPC endpoints are configured:
- `com.amazonaws.<region>.ssm`
- `com.amazonaws.<region>.ssmmessages`
- `com.amazonaws.<region>.ec2messages`

## Setting up the S3 backup repository in Solr

Solr backup repositories are configured statically in `solr.xml` — there is no API to register them at runtime. After changing `solr.xml`, **all Solr nodes must be restarted**.

### 1. Edit solr.xml

Add a `<backup>` section to your `solr.xml`:

```xml
<backup>
  <repository name="default-s3" class="org.apache.solr.s3.S3BackupRepository" default="true">
    <str name="s3.bucket.name">migrations-default-282384924069-dev-us-west-2</str>
    <str name="s3.region">us-west-2</str>
  </repository>
</backup>
```

Key parameters:

| Parameter | Description |
|-----------|-------------|
| `name` | Repository name. You'll reference this in the workflow config as `repoName`. |
| `s3.bucket.name` | The S3 bucket name (without `s3://` prefix). |
| `s3.region` | AWS region of the bucket. |
| `s3.endpoint` | (Optional) Override endpoint URL for S3-compatible services. |

The repository name (e.g. `default-s3`) is what the Migration Assistant will pass as the `repository` parameter to the Solr BACKUP API.

### 2. Upload to ZooKeeper (SolrCloud)

In SolrCloud, `solr.xml` typically lives in ZooKeeper:

```bash
# Upload the updated solr.xml
/opt/solr/bin/solr zk cp /opt/solr/server/solr/solr.xml zk:/solr.xml -z localhost:2181
```

### 3. Restart all Solr nodes

```bash
# Solr must be restarted to pick up solr.xml changes
# If running as root, use -force
/opt/solr/bin/solr restart -force
```

### 4. Verify the repository

There is no API to list registered repositories. Verify by attempting a test backup:

```bash
curl "http://localhost:8983/solr/admin/collections?action=BACKUP&name=test-backup&collection=<your-collection>&repository=default-s3&location=/test&async=test-backup-verify"
```

Check the status:
```bash
curl "http://localhost:8983/solr/admin/collections?action=REQUESTSTATUS&requestid=test-backup-verify"
```

If it succeeds, your S3 repository is working. Clean up the test backup from S3 afterward.

## Workflow configuration

Here's a complete workflow configuration for a Solr backfill. Save this as your workflow config file (e.g. `solr-backfill.wf.yaml`):

```yaml
skipApprovals: true

sourceClusters:
  solr-source:
    endpoint: "http://<solr-host>:8983"
    version: "SOLR 8.11.4"
    snapshotInfo:
      repos:
        default-s3:
          awsRegion: "us-west-2"
          s3RepoPathUri: "s3://<bucket-name>/<optional-subpath>"
      snapshots:
        source-solr-snap:
          config:
            createSnapshotConfig: {}
          repoName: "default-s3"

targetClusters:
  target:
    endpoint: "https://<opensearch-endpoint>"
    allowInsecure: false
    authConfig:
      awsSigV4:
        serviceName: "es"
        region: "us-west-2"

snapshotMigrationConfigs:
  - fromSource: "solr-source"
    toTarget: "target"
    perSnapshotConfig:
      source-solr-snap:
        - metadataMigrationConfig:
            skipEvaluateApproval: true
            skipMigrateApproval: true
          documentBackfillConfig:
            maxConnections: 10
            documentsPerBulkRequest: 1000
            maxShardSizeBytes: 80000000000

traffic:
  proxies: {}
  replayers: {}
```

### Key configuration fields

| Field | Description |
|-------|-------------|
| `version` | Must be `"SOLR 8.x.x"` format (e.g. `"SOLR 8.11.4"`) |
| `s3RepoPathUri` | Full S3 URI including optional subpath: `s3://bucket/subpath`. The subpath portion maps to the `location` parameter in Solr's BACKUP API. |
| `repoName` | Must match the repository `name` configured in Solr's `solr.xml` |
| `createSnapshotConfig` | Empty `{}` uses defaults. The workflow generates a unique snapshot name automatically. |

### Understanding s3RepoPathUri

The `s3RepoPathUri` value controls where backups are written in S3:

```
s3RepoPathUri: "s3://my-bucket/solr-migration-v3"
                      │              │
                      │              └── Subpath: passed as "location" to Solr BACKUP API
                      └── Bucket: must match s3.bucket.name in solr.xml
```

- **`s3://my-bucket`** — Backups write to the bucket root. Backup data lands at `s3://my-bucket/<snapshot-name>/`.
- **`s3://my-bucket/solr-migration-v3`** — Backups write under the subpath. Data lands at `s3://my-bucket/solr-migration-v3/<snapshot-name>/`.

Both CreateSnapshot (write) and RFS (read) use the same `s3RepoPathUri`, so they agree on where the data lives.

## Running the backfill

### Submit the workflow

```bash
workflow configure apply --file solr-backfill.wf.yaml
workflow submit
```

### Monitor progress

```bash
# Interactive TUI
workflow manage

# Check status
workflow status

# View step outputs
workflow output
```

### Verify document counts

After the workflow completes:

```bash
console clusters cat-indices --refresh
```

Expected output shows source collection count matching target index count:

```
SOURCE CLUSTER
collection    docs.count
bulk_data     1530877

TARGET CLUSTER
health status index     uuid                   pri rep docs.count docs.deleted store.size pri.store.size
green  open   bulk_data t7ZiVyESQtuj73dt8aBszw 1   1   1530877    0           15.8gb     7.9gb
```

## Example: successful backfill log

Below are key log lines from a successful Solr backfill of a 2-shard, 1.5M document collection. These show the progression through each phase.

### Snapshot creation

The workflow calls Solr's BACKUP API via the CreateSnapshot command:

```
Starting CreateSnapshot for collection bulk_data with snapshotName=source_solr-snap_1776343461
Backup request submitted with async ID: source_solr-snap_1776343461-bulk_data
```

Monitor backup progress via the workflow or directly:
```bash
curl "http://<solr>:8983/solr/admin/collections?action=REQUESTSTATUS&requestid=<async-id>"
```

The backup creates these files in S3:
```
s3://bucket/<subpath>/<snapshot-name>/bulk_data/backup_0.properties
s3://bucket/<subpath>/<snapshot-name>/bulk_data/shard_backup_metadata/md_shard1_0.json
s3://bucket/<subpath>/<snapshot-name>/bulk_data/shard_backup_metadata/md_shard2_0.json
s3://bucket/<subpath>/<snapshot-name>/bulk_data/zk_backup_0/configs/...
s3://bucket/<subpath>/<snapshot-name>/bulk_data/shard1/...  (Lucene segment files)
s3://bucket/<subpath>/<snapshot-name>/bulk_data/shard2/...  (Lucene segment files)
```

### Metadata migration

The metadata migration reads the Solr schema from the backup and creates the corresponding OpenSearch index mapping:

```
Parsed Solr schema from /tmp/bulk_data/zk_backup_0/configs/bulk_data/managed-schema:
  21 fields, 69 dynamicFields, 68 fieldTypes
```

Solr field types are translated to OpenSearch mappings automatically (see [[Solr Migration Overview]] for the mapping table). CopyField destinations are resolved against dynamic field patterns — for example, a copyField dest `title_str` matching dynamic pattern `*_str` (type `strings`) maps to `keyword` rather than `text`.

### RFS document migration

RFS workers download shard data from S3 and bulk-index into OpenSearch. Each shard becomes a work item coordinated across workers:

```
Starting RfsMigrateDocuments with workerId=migration-workflow-rfs-5fc569f75c-7ftgg_ab04f79b...
Using separate coordinator cluster: https://migration-workflow-rfs-coordinator:9200 (version: OPENSEARCH 3.1.0)
Downloading Solr backup metadata from S3: s3://migrations-default-282384924069-dev-us-west-2/source_solr-snap_1776343461
Parsed Solr schema from /tmp/bulk_data/zk_backup_0/configs/bulk_data/managed-schema:
  21 fields, 69 dynamicFields, 68 fieldTypes
```

When a worker picks up a shard:
```
Shard work item acquired: bulk_data/shard1
Downloading shard data from S3...
Processing Lucene segments...
Bulk indexing documents to target...
```

When all work is done, workers exit cleanly:
```
No available work to be done at this time.
Solr backup document migration completed successfully
Clean shutdown completed.
```

### Completion

Verify the migration succeeded:

```bash
console clusters cat-indices --refresh
```

All documents from all shards should appear in the target:
```
SOURCE CLUSTER
collection    docs.count
bulk_data     1530877

TARGET CLUSTER
health status index     uuid                   pri rep docs.count docs.deleted store.size pri.store.size
green  open   bulk_data t7ZiVyESQtuj73dt8aBszw 1   1   1530877    0           15.8gb     7.9gb
```

## Troubleshooting

### Snapshot creation fails

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Repository default-s3 not found` | Repository not in `solr.xml` or Solr not restarted | Add `<backup>` section to `solr.xml`, restart all nodes |
| S3 permission denied | IAM role/credentials missing | Ensure Solr process has S3 write access |
| `location` errors | Wrong `s3RepoPathUri` format | Must be `s3://bucket` or `s3://bucket/subpath` |

### Metadata migration finds 0 items

If metadata migration reports 0 items and fails:

```
No migration items found (0 index templates, 0 component templates, 0 indexes, 0 aliases).
This usually indicates a configuration problem such as an incorrect snapshot, wrong allowlist,
or missing source data. Use --succeed-on-empty to bypass this check.
```

Common causes:
- Wrong `s3RepoPathUri` — subpath doesn't match where the backup was actually written
- Snapshot didn't complete — check the async status on Solr
- Wrong snapshot name referenced

### RFS migrates fewer documents than expected

If the target has fewer docs than the source:

1. **Check shard count**: Verify the backup contains all shards:
   ```bash
   aws s3 ls s3://<bucket>/<subpath>/<snapshot>/bulk_data/shard_backup_metadata/
   ```
   You should see `md_shard1_0.json`, `md_shard2_0.json`, etc. for each shard.

2. **Check work items**: Query the coordinator for work item status:
   ```bash
   console clusters curl target '/.migrations_working_state_<session>/_search?pretty&size=100'
   ```
   Each shard should have a completed work item.

3. **Check for the multi-shard bug**: If running a version before the fix in PR #2741, `SolrBackupIndexMetadataFactory.fromRepo()` may only discover 1 shard because `shard_backup_metadata` hasn't been downloaded from S3 yet when shards are counted. Upgrade to a version that includes the fix.

### RFS pods restart repeatedly downloading S3 files

If RFS pods keep downloading schema/config files from S3 on every restart even when all work is complete, upgrade to a version with the early-exit optimization (PR #2741). The fix checks the work coordinator for pending items **before** downloading anything from S3.

## Related pages

- [[Solr Migration Overview]] — Architecture, schema mapping, and the Transformation Shim
- [[Backfill Workflow]] — General backfill concepts (applies to both ES and Solr sources)
- [[Workflow CLI Getting Started]] — Console commands reference
- [[Deploying to EKS]] — Production deployment guide
- [[Troubleshooting]] — General troubleshooting
