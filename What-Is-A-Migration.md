# What Is a Migration?

A migration moves your data, metadata, and (optionally) live traffic from one search cluster to another. Migration Assistant supports Elasticsearch, OpenSearch, and Apache Solr as source platforms, with OpenSearch as the target. This page explains the concepts — the *what* and *why* — independent of any specific Migration Assistant version.

## The three aspects of a migration

Every migration involves up to three independent concerns. You may need all three, or just one or two, depending on your situation.

| Aspect | What it does | When you need it |
|--------|-------------|-----------------|
| **Metadata migration** | Copies index settings, mappings, templates, component templates, and aliases | Always — the target cluster needs to know how your data is structured before documents arrive |
| **Backfill (historical data)** | Moves existing documents from the source to the target | Always — unless you're starting fresh with an empty target |
| **Capture and Replay (live traffic)** | Records ongoing writes to the source and replays them on the target so it stays in sync | When you need zero-downtime migration and can't pause writes during the backfill window |

These three aspects can be combined into different migration scenarios:

### Scenario 1: Backfill only

Best for clusters where you can tolerate a brief write freeze or where writes can be paused and replayed from an external queue.

```
Snapshot source → Migrate metadata → Backfill documents → Verify → Switch traffic
```

### Scenario 2: Capture and Replay only

Best when the data is small enough that live replay alone can synchronize the target, or when you only need to validate that the target handles your traffic correctly.

```
Start capturing traffic → Migrate metadata → Replay traffic → Verify → Switch traffic
```

### Scenario 3: Backfill + Capture and Replay (zero-downtime)

The most comprehensive approach. Capture begins first so no writes are lost, then backfill brings over historical data, then replay catches the target up to real-time.

```
Start capturing traffic → Snapshot source → Migrate metadata → Backfill documents → Replay captured traffic → Verify → Switch traffic
```

> **Note:** Capture and Replay support is version-dependent. Check your installed version's capabilities with `console --version` and the [[Migration Paths]] page.

## Why not just snapshot/restore or the `_reindex` API?

There are two built-in approaches people commonly try. Both have significant limitations for cross-version migrations:

### Native snapshot/restore

- **Major version gap**: Only works within the same major version or one major version up (e.g., ES 7.x → OS 1.x). Jumping further (e.g., ES 6.x → OS 3.x) requires multiple intermediate upgrades, reindexing at each step.
- **Downtime**: Restore requires the target to be offline or empty. No built-in way to keep the target in sync with ongoing writes.
- **No transformation**: If field types or mappings need to change between versions, snapshot/restore can't help.

### The `_reindex` API

The `_reindex` API (or remote reindex) reads documents from a source cluster over HTTP and bulk-indexes them on the target:

- **Source cluster load**: Every document is read through the source cluster's HTTP and search layers, putting significant load on a production cluster during migration.
- **Fragile**: Sensitive to source node failures, network interruptions, and cluster instability. A single node going down can stall or fail the entire operation.
- **Slow**: Works through the distributed system's HTTP layer on both sides — much slower than reading raw data files directly.
- **Version limits**: Remote reindex has its own compatibility constraints and may not work across large version gaps without intermediate clusters.
- **No parallelism control**: Limited ability to fan out across shards. Scaling up means more load on the source.

### How RFS is different

**Reindex-from-Snapshot (RFS)** takes a fundamentally different approach. Instead of reading documents through the source cluster's HTTP API, it:

1. Takes a **one-time snapshot** of the source cluster (the only time the source is touched)
2. Reads the **raw Lucene segment files** directly from the snapshot in storage (S3)
3. Extracts documents from the Lucene files, applies transformations, and **bulk-indexes them on the target**

This means: **zero ongoing source load**, **no version compatibility limit** (works across any supported gap, e.g., ES 1.x → OS 3.x), **massive parallelism** (one worker per shard), and **full resumability** (failed shards are retried without restarting).

## How Reindex-from-Snapshot (RFS) works

RFS is the engine behind document backfill. Understanding it helps you reason about performance and failure recovery.

### The process

1. **Snapshot**: A point-in-time snapshot of the source cluster is created and stored (typically in S3)
2. **Shard splitting**: The snapshot is split into its component shards. Each shard is an independent unit of work.
3. **Parallel processing**: A fleet of RFS workers each pick up a shard, extract the Elasticsearch/OpenSearch documents from the raw Lucene files, apply any necessary transformations, and bulk-index them on the target cluster
4. **Coordination**: Progress is tracked automatically so that completed shards are not reprocessed on retry

### Why this matters

- **Parallelism**: Each shard is independent. More workers = faster migration. The maximum useful worker count equals your primary shard count.
- **Resumability**: If a worker dies, its shard lease expires and another worker picks it up. Work is never lost — only the in-progress shard restarts from the beginning of that shard.
- **No source impact**: After the initial snapshot, the source cluster is not touched. All reads come from the snapshot in storage.
- **Version independence**: Because RFS re-indexes documents through the target's ingestion pipeline, it works across any supported version gap (e.g., ES 1.x → OS 3.x).

### Performance characteristics

| Factor | Impact |
|--------|--------|
| Number of primary shards | Determines maximum parallelism (1 worker per shard max) |
| Shard size | Larger shards take longer per worker. Shard size helps you decide between scaling workers vertically (more CPU/memory per worker for large shards) vs horizontally (more workers for many smaller shards). |
| Target cluster capacity | Indexing throughput is usually the bottleneck |
| Network/S3 bandwidth | Affects snapshot read speed |
| Worker count | More workers = more parallel shards processed |

## How Capture and Replay works

Capture and Replay enables zero-downtime migration by recording live traffic and replaying it on the target.

### The process

1. **Capture Proxy**: An isolated fleet of capture proxy instances is deployed alongside (not in front of) the source cluster. Client traffic is routed to the proxy fleet, which forwards every request to the source cluster as normal while simultaneously recording the raw request/response streams to a durable queue (Kafka). The source cluster itself is never modified.
2. **Backfill** (if using Scenario 3): While traffic is being captured, a snapshot-based backfill brings historical data to the target.
3. **Traffic Replayer**: Reads captured traffic from Kafka and replays it against the target cluster, transforming requests as needed (auth headers, index names, etc.).
4. **Comparison**: The replayer can compare source and target responses to surface behavioral differences.
5. **Switchover**: Once the target is caught up and validated, client traffic is redirected from the capture proxy to the target.

### Key characteristics

- **Isolated deployment**: The capture proxy runs as its own fleet — the source cluster is untouched
- **Durable**: Kafka ensures no traffic is lost even if the replayer falls behind
- **Transformable**: Request transformers can modify headers, auth, index names, and document content during replay
- **Validating**: Response comparison helps catch behavioral differences before switchover

> **Note:** Capture and Replay requires that clients provide explicit document IDs for index and update operations. Automatically generated document IDs are not preserved during replay.

## Metadata migration

Metadata migration copies the structural definitions from your source cluster to the target:

- **Index templates** (legacy and composable)
- **Component templates**
- **Index settings** (shard count, replicas, refresh interval, analyzers)
- **Index mappings** (field types, dynamic templates)
- **Aliases**

### What's NOT migrated automatically

Some components require manual recreation on the target:

| Component | Why | What to do |
|-----------|-----|-----------|
| ISM / ILM policies | Different syntax between ES and OS | Recreate manually on target |
| Security configuration | Cluster-specific, security-sensitive | Configure separately |
| Kibana / Dashboards objects | Separate application data | Export/import via Dashboards UI |
| Ingest pipelines | May contain version-specific processors | Recreate manually |
| Data streams | Not currently supported | Recreate manually |
| Cluster settings | Cluster-specific tuning | Configure separately |

### Type mapping transformations

When migrating across major versions, some field types may need transformation:

- **ES 6.x multiple types per index**: Configurable via `multiTypeBehavior` (NONE, UNION, or SPLIT)
- **`string` → `text`/`keyword`**: Automatic in most cases
- **`dense_vector` → `knn_vector`**: May need manual mapping adjustment
- **`flattened` → `flat_object`**: OpenSearch equivalent

The metadata migration tool handles common transformations automatically. Check `workflow configure sample` for available transformation options in your version.

## Iterative migration workflows

Migrations are rarely one-shot. Plan for iteration:

### Test with a subset first

Use index allowlists to migrate a small representative set of indexes before doing the full migration. This lets you:
- Validate field type compatibility
- Estimate total migration time
- Tune worker count and resource allocation
- Verify application behavior against the target

### The iterative cycle

```
Configure → Submit → Monitor → Validate → Adjust → Repeat
```

1. **Configure**: Set up your migration with a subset of indexes
2. **Submit**: Run the workflow
3. **Monitor**: Watch progress and resource utilization
4. **Validate**: Check document counts, run test queries, verify mappings
5. **Adjust**: Tune worker count, fix mapping issues, adjust allowlists
6. **Repeat**: Run again with more indexes or the full set

### When to start over vs. resume

- **RFS backfill failed mid-shard**: The workflow can be resubmitted. RFS tracks completed shards automatically — only incomplete shards are reprocessed.
- **Metadata migration had errors**: Fix the configuration (e.g., add a transformer), clear the problematic indexes on the target, and resubmit.
- **Wrong indexes migrated**: Clear the target indexes and resubmit with corrected allowlists.
- **Everything succeeded but you want to re-run with fresh data**: Delete the target indexes first, then resubmit. RFS only performs puts (inserts/updates) — it does not delete documents that were removed from the source. Re-running without clearing the target will update existing docs and add new ones, but deleted docs will remain on the target. Deleting the target index and re-running is also faster since RFS won't need to read-then-update every existing document.

## Choosing your migration scenario

| Question | If yes... |
|----------|-----------|
| Can you pause writes during migration? | Scenario 1 (Backfill only) is simplest |
| Do you need zero downtime? | Scenario 3 (Backfill + Capture and Replay) |
| Is your data small and write-heavy? | Scenario 2 (Capture and Replay only) may suffice |
| Are you just upgrading versions with the same data? | Scenario 1 with a fresh snapshot |
| Do you need to validate target behavior before switching? | Any scenario — use `console clusters curl` to run test queries |
| Are you migrating from Apache Solr? | See [[Solr Migration Overview]] — Solr uses a different migration architecture |

## Migrating from Apache Solr

Solr migrations share the same high-level concepts — metadata, backfill, and traffic migration — but the implementation differs because Solr and OpenSearch use fundamentally different HTTP APIs, schema formats, and query syntax.

### How Solr migrations differ

| Aspect | Elasticsearch/OpenSearch migration | Solr migration |
|--------|-----------------------------------|----------------|
| **Metadata** | Direct mapping of index settings, templates, and aliases | Solr `schema.xml` field types are translated to OpenSearch mappings |
| **Document backfill** | RFS reads Elasticsearch/OpenSearch snapshots | SolrReader reads Solr backup data and extracts documents from Lucene segment files |
| **Traffic migration** | Capture Proxy records and replays raw HTTP traffic | Transformation Shim translates Solr HTTP API requests to OpenSearch `_search` API in real time |

### The Solr migration process

1. **Data migration** — Create a Solr backup, then use SolrReader to extract documents and translate the Solr schema into OpenSearch mappings. Documents are bulk-indexed into OpenSearch.
2. **Query traffic migration** — Deploy the Transformation Shim as a transparent HTTP proxy between your Solr clients and OpenSearch. The shim translates Solr select requests to OpenSearch queries and converts responses back to Solr format. Your application code does not need to change.
3. **Validation** — Use the shim's dual-target mode to send every query to both Solr and OpenSearch simultaneously, comparing responses in real time via validation headers.
4. **Cutover** — Switch the shim from Solr-primary to OpenSearch-primary. Once confident, remove the shim entirely or keep it as a long-term compatibility layer.

For the complete Solr migration guide, see [[Solr Migration Overview]].

## Next steps

- [[Architecture]] — How Migration Assistant implements these concepts
- [[Migration Paths]] — Supported source and target versions
- [[Workflow CLI Overview]] — How to configure and run migrations
