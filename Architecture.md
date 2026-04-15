# Architecture

This page describes the Migration Assistant architecture and the end-to-end migration process.

## Architecture diagram

![Migration Assistant Architecture](diagrams/eks-architecture.svg)

## Migration process overview

Each node in the diagram correlates to the following steps in the migration process:

### Step 1: Prepare ingestion traffic

Before starting a migration, decide how to handle ongoing writes to your source cluster:

- **Downtime approach**: Temporarily disable ingestion to the source cluster during migration. This is the simplest approach and ensures data consistency.
- **Queue-based approach**: Duplicate writes to a queue (such as Amazon SQS or Kafka) while migration proceeds, allowing zero-downtime migration.

> **Note:** Live capture and replay capabilities are version-dependent. Run `console --version` and check your release notes to confirm what ingestion handling options are available in your installed version.

### Step 2: Configure and submit workflow

Configure and submit a migration workflow from the Migration Console:

```bash
workflow configure edit    # Edit configuration
workflow submit            # Submit to Argo Workflows
```

The workflow orchestrates:
1. Point-in-time snapshot of the source cluster
2. Metadata migration (indexes, templates, component templates, aliases)
3. **Approval gate** — workflow pauses for user confirmation before document migration
4. Resource provisioning for Reindex-from-Snapshot (RFS) backfill
5. Resource scale-down when backfill completes

> **Approval gates:** The workflow pauses at key checkpoints (e.g., after metadata migration) and waits for explicit approval before proceeding. Use `workflow approve` to continue. This prevents runaway migrations and gives you a chance to verify intermediate results.

See [[Workflow CLI Getting Started]] for configuration details.

### Step 3: Monitor migration progress

Monitor progress using the Workflow CLI:

```bash
workflow status            # Workflow step completion
workflow manage            # Interactive monitoring console
workflow output            # View step logs and output
```

Additional monitoring options:
- **Amazon CloudWatch**: Container Insights for pod metrics and logs (if configured)
- **Kubernetes**: `kubectl` commands for pod and resource status

### Step 4: Flush queued events

> **Note:** This step is outside Migration Assistant's scope. If you used a queue-based approach in Step 1, you are responsible for flushing queued events to the target cluster after backfill completes.

### Step 5: Redirect traffic and decommission

> **Note:** Traffic switchover is outside Migration Assistant's scope. You are responsible for updating DNS records, load balancer configuration, or application connection strings to point to the target cluster.

Recommended approach:
1. Update routing to point to target cluster
2. Keep source cluster available as fallback (24-72 hours recommended)
3. Decommission source cluster once confident in target stability

## Error recovery

### Workflow failures

If a workflow step fails:
1. Check the error with `workflow status` and `workflow output`
2. Fix the underlying issue (connectivity, permissions, configuration)
3. Use `workflow retry` to retry the failed step

### RFS backfill resumption

RFS tracks progress automatically. If backfill is interrupted:
- RFS automatically resumes from the last checkpoint when restarted
- Already-migrated shards are skipped
- No data is duplicated

### When to start over

You may need to delete and resubmit the workflow if:
- The configuration itself was wrong (not just a transient failure)
- The target cluster state is inconsistent and needs cleanup

## Component details

### Migration Console

The Migration Console is a Kubernetes pod that serves as the primary interface for Migration Assistant. Connect via `kubectl exec` to run migration commands. It provides:

- **Workflow CLI**: Configure, submit, and monitor migrations
- **Configuration management**: Edit migration configurations
- **Workflow submission**: Submit to Argo Workflows for execution

### Argo Workflows

Argo Workflows orchestrates the migration process:
- **Workflow templates**: Pre-built templates for migration scenarios
- **Parallel execution**: Run multiple migration tasks simultaneously
- **Retry logic**: Automatic retry on transient failures
- **Progress tracking**: Visual workflow status and step completion

### Reindex-from-Snapshot (RFS)

RFS is the document migration engine:
- **Snapshot-based**: Reads directly from Lucene segment files
- **High throughput**: Optimized for bulk document loading
- **Parallel processing**: Multiple workers process indexes concurrently (max 1 worker per shard)
- **Resumable**: Resumes from last checkpoint on failure

## Solr migration architecture

Solr migrations use a different architecture than Elasticsearch migrations because Solr and OpenSearch have fundamentally different HTTP APIs, query syntax, and schema formats.

### Solr architecture diagram

```
┌─────────────┐
│ Solr Backup  │──── SolrReader ────► Schema translation ──► Bulk index ──► OpenSearch
│ (Lucene      │     (reads Lucene    (schema.xml →            (documents)     (target)
│  segments)   │      segment files)   OS mappings)
└─────────────┘

┌─────────────┐                    ┌──────────────────┐              ┌───────────┐
│ Solr Client  │── Solr HTTP ────► │ Transformation   │── OS API ──►│ OpenSearch │
│ (application)│   request         │ Shim (proxy)     │   request    │ (target)  │
│              │◄── Solr HTTP ──── │                  │◄── OS API ── │           │
│              │   response        │ Port 8080        │   response   │           │
└─────────────┘                    └──────┬───────────┘              └───────────┘
                                          │
                                          │ (dual-target mode only)
                                          ▼
                                   ┌───────────┐
                                   │ Solr       │
                                   │ (source)   │
                                   └───────────┘
```

### Solr migration components

**SolrReader** — Reads Solr backup data (Lucene segment files) from SolrCloud or standalone Solr backups. Extracts documents and translates Solr `schema.xml` field types into OpenSearch mappings. This is the data migration engine for Solr, analogous to RFS for Elasticsearch.

**Transformation Shim** — A Netty-based HTTP proxy that sits between Solr clients and OpenSearch. It translates Solr HTTP requests (e.g., `/solr/{collection}/select?q=*:*`) into OpenSearch `_search` API requests, and converts OpenSearch responses back to Solr format. This helps customers validate a viable migration path from Solr to OpenSearch before making application changes.

**Dual-target validation** — In dual-target mode, the shim sends every query to both Solr and OpenSearch simultaneously, runs validators (field equality, document count, document ID comparison), and reports match/mismatch results in HTTP response headers. This enables real-time validation during the migration.

### Solr migration phases

| Phase | Component | What happens |
|-------|-----------|-------------|
| **Data migration** | SolrReader | Solr backup → extract documents → translate schema → bulk-index into OpenSearch |
| **Shadow validation** | Shim (Solr-primary) | Solr serves production; OpenSearch runs in shadow; validation headers report match/mismatch |
| **Cutover** | Shim (OpenSearch-primary) | OpenSearch serves production; Solr is the safety net; one config change to roll back |
| **Direct** | Shim (OpenSearch-only) or none | Solr decommissioned; shim is a transform-only proxy or removed entirely |

For the complete Solr migration guide, see [[Solr Migration Overview]]. For details on the Transformation Shim, see [[Running the Transform Proxy]].

## Related pages

- [[Home]] - Migration Assistant overview
- [[Deploying to EKS]] - AWS EKS deployment guide
- [[Workflow CLI Overview]] - Workflow CLI concepts
- [[Workflow CLI Getting Started]] - Step-by-step tutorial
- [[Backfill Workflow]] - Document backfill details
- [[Solr Migration Overview]] - Solr-specific migration guide
- [[Running the Transform Proxy]] - Solr query translation details
