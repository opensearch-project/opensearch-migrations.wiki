# Capture and Replay Workflow

This page describes the mental model and architecture for live traffic capture and replay. Capture and Replay enables zero-downtime migrations by recording ongoing traffic to the source cluster and replaying it on the target, keeping both clusters in sync.

> **Note:** Capture and Replay support is version-dependent. Run `console --version` and check your release notes to confirm availability. Use `workflow configure sample` to see if the `traffic` configuration section is present in your version's schema.

## When to use Capture and Replay

Use Capture and Replay when:
- You cannot pause writes during migration (zero-downtime requirement)
- You want to validate that the target cluster handles real production traffic correctly before switching over
- You need to keep the target synchronized with ongoing source changes during a backfill

If you can tolerate a brief write pause, [[Backfill Workflow]] alone is simpler.

## Architecture

Capture and Replay deploys three components, all managed by Migration Assistant on Kubernetes:

```
                    ┌──────────────┐
Clients ──────────► │ Capture Proxy│──────────► Source Cluster
                    │   (fleet)    │
                    └──────┬───────┘
                           │ records traffic
                           ▼
                    ┌──────────────┐
                    │    Kafka     │
                    └──────┬───────┘
                           │ replays traffic
                           ▼
                    ┌──────────────┐
                    │   Traffic    │──────────► Target Cluster
                    │   Replayer   │
                    └──────────────┘
```

### Capture Proxy

An isolated fleet of proxy instances deployed as a Kubernetes Deployment. The source cluster is never modified — the proxy fleet is deployed separately and client traffic is routed to it.

The proxy:
- Terminates TLS from clients
- Forwards every request to the source cluster, preserving normal behavior
- Simultaneously records the raw request/response byte streams to Kafka
- Is designed for minimal latency impact — it offloads data to Kafka asynchronously

Traffic routing to the proxy fleet is handled via a Kubernetes Service (typically backed by an NLB on EKS). You redirect clients by updating DNS, load balancer targets, or Kubernetes Service selectors — the source cluster's configuration is untouched.

### Kafka

A durable message queue that buffers captured traffic between the proxy and the replayer. Migration Assistant can manage Kafka automatically via [Strimzi](https://strimzi.io/) (the Kafka operator for Kubernetes), or you can point it at an existing Kafka cluster.

Key properties:
- **Durability**: Traffic is persisted to disk — the replayer can fall behind without losing data
- **Ordering**: Per-connection ordering is preserved
- **Scalability**: Kafka partitions allow parallel consumption

When using auto-created Kafka (`kafkaClusterConfiguration.<name>.autoCreate`), the workflow handles cluster creation, topic setup, and authentication. See `workflow configure sample` for available Kafka configuration options.

### Traffic Replayer

Reads captured traffic from Kafka and replays it against the target cluster. The replayer:
- Reconstructs HTTP requests from the captured byte streams
- Applies request transformations (auth headers, index names, document content)
- Sends requests to the target cluster with configurable concurrency
- Can compare source and target responses to surface behavioral differences
- Tracks Kafka consumer offsets for resumability

## The capture and replay process

### With backfill (zero-downtime migration)

This is the most common scenario — Scenario 3 from [[What Is a Migration]]:

1. **Deploy the capture proxy** and route client traffic through it. The source cluster continues operating normally.
2. **Start the backfill** (snapshot → metadata → RFS document load). While backfill runs, the proxy is recording all new writes.
3. **Start the replayer** after backfill completes. It reads from the beginning of the Kafka topic and replays all captured traffic against the target, catching it up to real-time.
4. **Monitor convergence**. The replayer will eventually catch up to the live traffic stream. At this point, the target is synchronized with the source.
5. **Validate** the target: compare document counts, run test queries, check response differences.
6. **Switch over**: Redirect client traffic from the capture proxy directly to the target cluster.

### Replay only (validation or small datasets)

For smaller clusters or when you just want to validate target behavior:

1. Deploy the capture proxy and route traffic through it
2. Start the replayer pointing at the target
3. Compare responses between source and target
4. Switch over when satisfied

## Key considerations

### Document IDs

Capture and Replay requires that clients provide explicit document IDs for index and update operations. Automatically generated document IDs are not preserved during replay — the target cluster would generate different IDs, causing data divergence.

### Request transformations

The replayer supports transforming requests during replay:
- **Authentication**: Replace source auth headers with target-appropriate credentials (e.g., basic auth → SigV4)
- **Index names**: Remap index names if the target uses a different naming scheme
- **Document content**: Transform document fields if needed

Configure transformers via the replayer configuration in your workflow. See `workflow configure sample` for available options.

### Ordering and consistency

- Requests are replayed in per-connection order, matching the original client behavior
- The replayer uses configurable concurrency (`maxConcurrentRequests`) to balance throughput and ordering
- For write-heavy workloads, the replayer's `speedupFactor` can accelerate replay to catch up faster

### Scaling

- **Proxy**: Scale horizontally by increasing `podReplicas` — each proxy instance is stateless
- **Replayer**: Scale by increasing `podReplicas` — Kafka partitions are distributed across replayer instances
- **Kafka**: Scale by increasing partitions and broker count

## Configuration

Capture and Replay is configured in the `traffic` section of your workflow configuration. Run `workflow configure sample` to see the full schema for your version.

The configuration defines:
- **Proxies**: Which source cluster to capture from, proxy settings (TLS, listen port, concurrency)
- **Kafka**: Auto-create a managed cluster or connect to an existing one
- **Replayers**: Which proxy's traffic to replay, which target to replay against, transformer configuration

## Monitoring

```bash
# Interactive TUI
workflow manage

# Check workflow status
workflow status

# Stream logs (use tab-completion on -l for available filters)
workflow output --follow
```

## Next steps

- [[What Is a Migration]] — Overview of migration scenarios
- [[Backfill Workflow]] — Snapshot-based document migration
- [[Workflow CLI Overview]] — Full command reference
- [[Troubleshooting]] — Common issues and solutions
