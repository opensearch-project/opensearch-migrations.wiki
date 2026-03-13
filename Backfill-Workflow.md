<!-- Document: Guide -->
# Backfill Workflow

This page describes how to perform document backfill using the Workflow CLI on Kubernetes. The workflow-based approach provides declarative configuration, automatic retry handling, and progress monitoring through Argo Workflows.

## Overview

The backfill workflow migrates documents from your source cluster to your target cluster using snapshot-based reindexing (RFS). The workflow approach uses Argo Workflows to orchestrate the entire process automatically.

### What the workflow does

The backfill workflow performs these steps automatically:

1. **Create snapshot**: Creates a snapshot of specified indexes on the source cluster
2. **Register snapshot**: Makes the snapshot available to the target cluster
3. **Migrate metadata** (optional): Transfers index templates and settings
4. **Load documents**: Reindexes documents from the snapshot to the target cluster
5. **Cleanup**: Removes temporary state and coordination data

## Prerequisites

Before running a backfill workflow:

- Have access to the migration console on your Kubernetes cluster
- Have Argo Workflows installed and running
- Ensure source and target clusters are accessible
- Have an S3 bucket or persistent volume configured for snapshots

## Configuring a backfill workflow

### Basic configuration

A minimal backfill configuration includes:

```yaml
sourceClusters:
  my-source:
    endpoint: "https://source-cluster:9200"
    version: "ES 7.10"
    authConfig:
      basic:
        secretName: source-credentials
    snapshotRepos:
      my-repo:
        awsRegion: "us-east-1"
        s3RepoPathUri: "s3://my-bucket/snapshots"

targetClusters:
  my-target:
    endpoint: "https://target-cluster:9200"
    authConfig:
      basic:
        secretName: target-credentials

migrationConfigs:
  - fromSource: my-source
    toTarget: my-target
    snapshotExtractAndLoadConfigs:
      - snapshotConfig:
          repoName: "my-repo"
          snapshotNameConfig:
            snapshotNamePrefix: "migration"
        createSnapshotConfig: {}
        migrations:
          - metadataMigrationConfig: {}
            documentBackfillConfig: {}
```

### Configuration options

#### Index allowlist

Specify which indexes to migrate. Entries are matched as exact literal strings by default. Use the `regex:` prefix for pattern matching:

```yaml
createSnapshotConfig:
  indexAllowlist: ["logs-2024-01", "metrics-prod"]  # Exact match
migrations:
  - metadataMigrationConfig:
      indexAllowlist: ["regex:logs-.*", "regex:metrics-.*"]  # Regex patterns
    documentBackfillConfig:
      indexAllowlist: ["regex:logs-.*", "regex:metrics-.*"]
```

Index allowlist examples:
- `"my-index"` - matches only "my-index" (exact literal match)
- `"regex:logs-.*-2024"` - matches "logs-app-2024", "logs-web-2024", etc.
- `"regex:test-\\d+"` - matches "test-1", "test-123", etc.

#### Metadata only (skip documents)

```yaml
migrations:
  - metadataMigrationConfig:
      indexAllowlist: ["*"]
    # omit documentBackfillConfig to skip document migration
```

#### Documents only (skip metadata)

```yaml
migrations:
  - documentBackfillConfig:
      indexAllowlist: ["*"]
    # omit metadataMigrationConfig to skip metadata migration
```

#### Work coordination mode

By default, a dedicated single-node OpenSearch coordinator cluster is deployed to manage work coordination (shard assignments, lease tracking, completion status). This isolates coordination traffic from the target cluster and is required when migrating to Amazon OpenSearch Serverless.

```yaml
# Use dedicated coordinator (default - recommended)
documentBackfillConfig: {}

# Use target cluster for coordination
documentBackfillConfig:
  useTargetClusterForWorkCoordination: true
```

Use `useTargetClusterForWorkCoordination: true` when the coordination index overhead on the target is acceptable and you want fewer deployed resources. The dedicated coordinator (default) is recommended for production migrations and required for Amazon OpenSearch Serverless targets.

#### S3 snapshot configuration for AWS Managed Service

When using Amazon OpenSearch Service or Amazon Elasticsearch Service, include `s3RoleArn`:

```yaml
sourceClusters:
  my-source:
    endpoint: "https://my-domain.us-east-1.es.amazonaws.com"
    version: "ES 7.10"
    authConfig:
      sigv4:
        region: "us-east-1"
        service: es
    snapshotRepos:
      my-repo:
        awsRegion: "us-east-1"
        s3RepoPathUri: "s3://my-bucket/snapshots"
        s3RoleArn: "arn:aws:iam::123456789012:role/SnapshotRole"
```

## Running a backfill workflow

### Step 1: Create configuration

Access the migration console and create your configuration:

```bash
# Load sample and customize
workflow configure sample --load
workflow configure edit
```

### Step 2: Submit workflow

Submit the workflow to Argo:

```bash
workflow submit
```

Note the workflow name from the output for monitoring.

### Step 3: Monitor progress

Check workflow status:

```bash
workflow status
```

Example output:

```
[*] Workflow: migration-abc123
  Phase: Running
  Started: 2024-01-15T10:30:00Z

📋 Workflow Steps
├── ✓ Initialize (Succeeded)
├── ✓ Create Snapshot (Succeeded)
├── ✓ Register Snapshot (Succeeded)
├── ▶ Migrate Metadata (Running)
├── ○ Restore Documents (Pending)
└── ○ Cleanup (Pending)
```

### Step 4: Wait for completion

The workflow runs asynchronously. Monitor until all steps succeed:

```bash
watch -n 10 workflow status
```

## Using existing snapshots

If you have an existing snapshot, reference it instead of creating a new one:

```yaml
snapshotExtractAndLoadConfigs:
  - snapshotConfig:
      repoName: "my-repo"
      snapshotNameConfig:
        externallyManagedSnapshot: "my-existing-snapshot-name"
    migrations:
      - metadataMigrationConfig: {}
        documentBackfillConfig: {}
```

## Monitoring and troubleshooting

### Check workflow status

```bash
workflow status
```

### View workflow logs

```bash
workflow output
```

### Common issues

#### Workflow stuck in pending

**Problem:** Workflow shows all steps as Pending.

**Solutions:**
- Check if workflow templates are deployed: `kubectl get workflowtemplates -n ma`
- Verify Argo Workflows is running: `kubectl get pods -n argo`
- Check resource availability: `kubectl describe pod -n ma`

#### Snapshot creation failed

**Problem:** Snapshot creation step fails.

**Solutions:**
- Verify S3 bucket permissions
- Check source cluster has snapshot repository configured
- Ensure indexes exist and are accessible
- Review snapshot step logs for specific errors

#### Document loading slow or stalled

**Problem:** Document restore is taking too long or appears stuck.

**Solutions:**
- Check target cluster health and capacity
- Monitor shard allocation: `curl http://target:9200/_cat/shards?v`
- Verify network connectivity between clusters
- Check if target cluster has sufficient disk space

#### Metadata migration errors

**Problem:** Metadata migration fails with compatibility errors.

**Solutions:**
- Review breaking changes between source and target versions
- Check for unsupported field types
- See [[Migration Paths]] for version compatibility details

### Stopping a workflow

If you need to stop a running workflow:

```bash
workflow stop
```

This gracefully terminates the workflow and cleans up resources.

## Performance considerations

### Parallelism

The workflow engine supports parallel execution of independent tasks. Configure parallelism based on your cluster capacity:

- Default: Up to 100 concurrent pods
- Limited by Kubernetes cluster resources
- Balanced against source and target cluster capacity

### Resource limits

Workflow pods use default resource limits. For large migrations, you may need to adjust:

- CPU and memory requests/limits
- Storage for temporary data
- Network bandwidth

### Migration duration

Factors affecting migration time:

| Factor | Impact |
|--------|--------|
| Total data volume | Primary factor in duration |
| Number of indexes and shards | Affects parallelism |
| Source cluster load | May throttle snapshot speed |
| Target cluster capacity | Affects indexing speed |
| Network bandwidth | Affects data transfer |
| S3 snapshot transfer speeds | Affects snapshot operations |

## Verification

After the workflow completes:

### 1. Check workflow status

```bash
workflow status
```

### 2. Verify document counts

```bash
# Source cluster
curl http://source:9200/_cat/indices?v

# Target cluster
curl http://target:9200/_cat/indices?v
```

### 3. Compare index settings

```bash
# Check target cluster indexes
curl http://target:9200/<index>/_settings
```

### 4. Test queries

Run test queries on the target cluster to ensure data is accessible and correctly indexed.

## Next steps

After completing the backfill workflow:

1. Verify all data migrated successfully
2. Test application connectivity to the target cluster
3. Review [[Troubleshooting]] if you encounter issues

## Related pages

- [[Workflow CLI Overview]] - Learn about the workflow approach
- [[Workflow CLI Getting Started]] - Step-by-step tutorial
- [[Migration Paths]] - Supported versions and compatibility
- [[Troubleshooting]] - Common issues and solutions
