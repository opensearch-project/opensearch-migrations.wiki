<!-- Document: Guide -->
# Workflow CLI Getting Started

This guide walks you through configuring and running an OpenSearch migration using the Workflow CLI.

## Prerequisites

- Access to the migration console on your Kubernetes cluster
- Argo Workflows installed and running
- Source and target clusters accessible
- S3 bucket for snapshots

## Step 1: Access the Migration Console

```bash
# For EKS deployments
aws eks update-kubeconfig --region <REGION> --name migration-eks-cluster-<STAGE>-<REGION>

# Connect to the Migration Console pod
kubectl exec -it migration-console-0 -n ma -- /bin/bash
```

## Step 2: Edit the configuration

```bash
workflow configure edit
```

### Basic Authentication Example

```yaml
sourceClusters:
  my-source:
    endpoint: "https://source-cluster:9200"
    version: "ES 7.10"
    authConfig:
      basic:
        secretName: source-cluster-credentials
    snapshotRepos:
      my-repo:
        awsRegion: "us-east-1"
        s3RepoPathUri: "s3://my-migration-bucket/snapshots"

targetClusters:
  my-target:
    endpoint: "https://target-cluster:9200"
    authConfig:
      basic:
        secretName: target-cluster-credentials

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

### AWS Managed Service (SigV4) Example

When using Amazon OpenSearch Service or Amazon Elasticsearch Service as a source cluster, SigV4 authentication and `s3RoleArn` are required:

```yaml
sourceClusters:
  my-source:
    endpoint: "https://my-source-domain.us-east-1.es.amazonaws.com"
    version: "ES 7.10"
    authConfig:
      sigv4:
        region: "us-east-1"
        service: es
    snapshotRepos:
      my-repo:
        awsRegion: "us-east-1"
        s3RepoPathUri: "s3://my-migration-bucket/snapshots"
        s3RoleArn: "arn:aws:iam::123456789012:role/SnapshotRole"

targetClusters:
  my-target:
    endpoint: "https://my-target-domain.us-east-1.es.amazonaws.com"
    authConfig:
      sigv4:
        region: "us-east-1"
        service: es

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

### Amazon OpenSearch Serverless Target Example

Amazon OpenSearch Serverless collections must be pre-created via the AWS Console or API before migration. Index metadata (mappings, settings) can be migrated within an existing collection.

To target a Serverless collection, use `service: aoss` in the target cluster's SigV4 auth config and drop the `version` field:

```yaml
targetClusters:
  my-serverless-target:
    endpoint: "https://<collection-id>.us-east-1.aoss.amazonaws.com"
    authConfig:
      sigv4:
        region: "us-east-1"
        service: aoss
```

> **Note:** The dedicated RFS work coordinator is used automatically when targeting Serverless (default behavior). TIMESERIES and VECTOR collection types use server-generated document IDs; SEARCH collections preserve source IDs.

### Configuration Reference

| Field | Description |
|-------|-------------|
| `version` | Source cluster only. Format: `ES 7.10`, `OS 2.11` (prefix + major.minor) |
| `authConfig.basic.secretName` | K8s secret with `username` and `password` keys |
| `authConfig.sigv4.region` | AWS region for SigV4 signing |
| `authConfig.sigv4.service` | `es` for Elasticsearch/OpenSearch domains, `aoss` for Amazon OpenSearch Serverless |
| `authConfig.mtls.caCert` | CA certificate for mutual TLS authentication |
| `authConfig.mtls.clientSecretName` | K8s secret containing client certificate and key |
| `snapshotRepos.<name>.s3RoleArn` | Required for AWS managed service sources |
| `snapshotConfig.repoName` | Must match a key in `snapshotRepos` on the source cluster |

## Step 3: Submit the workflow

```bash
workflow submit
```

## Step 4: Monitor progress

```bash
workflow status
```

Status symbols:
- `✓` Succeeded
- `▶` Running
- `○` Pending
- `✗` Failed
- `⟳` Waiting for approval

## Step 5: Handle approvals (if required)

```bash
workflow approve <TASK_NAMES>
```

Each task name can be an exact name or glob pattern (e.g., `*.metadataMigrate`).

## Quick reference

```bash
workflow configure edit      # Edit configuration
workflow configure view      # Show configuration
workflow submit              # Submit workflow
workflow manage              # Interactive console to view progress and approve steps
workflow status              # Show workflow status
workflow approve <TASK_NAMES>  # Approve manual steps (supports glob patterns)
workflow stop                # Stop a running workflow
workflow output              # View workflow logs
```

## Next steps

- [[Backfill Workflow]] - Detailed backfill options
- [[Troubleshooting]] - Common issues and solutions
