<!-- Document: Topic -->
# Architecture

This page describes the Migration Assistant architecture and the end-to-end migration process on AWS EKS.

## Architecture diagram

![Migration Assistant Architecture](diagrams/eks-architecture.svg)

## Migration process overview

Each node in the diagram correlates to the following steps in the migration process:

### Step 1: Prepare ingestion traffic

Incoming writes are either duplicated and queued (as shown with the Ingestion Traffic Queue) or, if downtime is acceptable, ingestion to the source cluster is temporarily disabled.

**Options:**
- **Queue-based approach**: Duplicate writes to a queue (such as Amazon SQS or Kafka) while migration proceeds, allowing zero-downtime migration
- **Downtime approach**: Temporarily disable ingestion to the source cluster during migration

### Step 2: Configure and submit workflow

A workflow is configured and submitted from the Migration Console which orchestrates:

1. **Point-in-time snapshot** of the source cluster
2. **Metadata migration** (indexes, templates, component templates, aliases) to the target cluster
3. **User approval gate** before proceeding with document migration
4. **Resource provisioning** to run Reindex-from-Snapshot (RFS) backfill
5. **Resource scale-down** when backfill is complete

The workflow is defined declaratively in YAML and submitted using the Workflow CLI:

```bash
workflow configure edit
workflow submit
```

See [[Workflow CLI Getting Started]] for detailed instructions.

### Step 3: Monitor migration progress

The user monitors migration progress, resource utilization, and cluster metrics using Amazon CloudWatch, adjusting the workflow or capacity if needed.

**Monitoring options:**
- **Workflow CLI**: `workflow status` for workflow progress
- **Amazon CloudWatch**: Container Insights for pod metrics and logs
- **Kubernetes**: `kubectl` commands for pod and resource status

Key metrics to monitor:
- Workflow step completion status
- Document migration throughput
- Target cluster indexing rate
- Resource utilization (CPU, memory, network)

### Step 4: Flush queued events

After the backfill is finished and verified, if applicable, queued ingestion events are flushed from the Ingestion Traffic Queue to the target cluster so that it is fully caught up.

**Process:**
1. Verify backfill completion using `workflow status`
2. Confirm document counts match between source and target
3. Flush queued events to target cluster
4. Verify all queued events are processed

### Step 5: Redirect traffic and decommission

Once validation is complete, client traffic is redirected from the source to the target cluster, and the source can be kept as fallback for a period or decommissioned.

**Traffic switchover process:**
1. Update DNS records or load balancer configuration to point to target cluster
2. Monitor target cluster for any issues
3. Keep source cluster available as fallback (recommended: 24-72 hours)
4. Decommission source cluster once confident in target stability

## Component details

### Migration Console

The Migration Console is a Kubernetes pod that serves as the primary interface for interacting with Migration Assistant. You connect to this pod (via `kubectl exec`) to run migration commands. The Migration Console provides:

- **Workflow CLI**: A command-line tool for configuring, submitting, and monitoring migrations
- **Configuration management**: Store and edit migration configurations in YAML
- **Workflow submission**: Submit configurations to Argo Workflows for execution
- **Monitoring**: Check workflow status and progress

### Argo Workflows

Argo Workflows orchestrates the migration process:
- **Workflow templates**: Pre-built templates for common migration scenarios
- **Parallel execution**: Run multiple migration tasks simultaneously
- **Retry logic**: Automatic retry on transient failures
- **Progress tracking**: Visual workflow status and step completion

### Reindex-from-Snapshot (RFS)

RFS is the document migration engine:
- **Snapshot-based**: Reads directly from Lucene segment files
- **High throughput**: Optimized for bulk document loading
- **Parallel processing**: Multiple workers process indexes concurrently (max 1 worker per shard)
- **Resumable**: Can resume from last checkpoint on failure

### RFS Work Coordinator

By default, Migration Assistant deploys a dedicated single-node OpenSearch 3.x cluster (as a Kubernetes StatefulSet) to manage work coordination for document backfill. This coordinator handles shard assignments, lease tracking, and completion status. It is:

- Automatically deployed before backfill begins
- Automatically torn down after backfill completes
- Isolated from the target cluster, preventing coordination writes from competing with bulk indexing

This architecture enables migration to targets that don't support OpenSearch index operations for coordination, such as Amazon OpenSearch Serverless.

To use the target cluster for coordination instead, set `useTargetClusterForWorkCoordination: true` in `documentBackfillConfig`.

## Related pages

- [[Home]] - Migration Assistant overview
- [[Deploying to EKS]] - AWS EKS deployment guide
- [[Workflow CLI Overview]] - Workflow CLI concepts
- [[Workflow CLI Getting Started]] - Step-by-step tutorial
- [[Backfill Workflow]] - Document backfill details
