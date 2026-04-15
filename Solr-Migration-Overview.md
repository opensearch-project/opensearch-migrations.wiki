# Solr Migration Overview

This page describes how to migrate from Apache Solr 8.x to OpenSearch 3.x using Migration Assistant. Solr migrations use a different architecture than Elasticsearch migrations because Solr and OpenSearch have fundamentally different HTTP APIs, query syntax, and schema formats.

## Supported versions

| Source | Target |
|--------|--------|
| Apache Solr 8.x (SolrCloud or Standalone) | OpenSearch 3.x |

## What makes Solr migrations different

Unlike Elasticsearch — which shares a common Lucene data format and similar REST API with OpenSearch — Solr uses its own HTTP API (`/solr/{collection}/select`), schema format (`schema.xml`), and query syntax. This means Solr migrations require two specialized components that have no equivalent in the Elasticsearch migration path:

1. **SolrReader** — Reads Solr backup data and translates Solr schemas to OpenSearch mappings
2. **Transformation Shim** — A real-time HTTP proxy that translates Solr API requests to OpenSearch and back

## Migration phases

A Solr-to-OpenSearch migration has four phases. You can execute them independently depending on your needs.

### Phase 1: Data migration (backfill)

Migrate your existing documents and schema from Solr to OpenSearch.

1. **Create a Solr backup** — Use Solr's backup API for SolrCloud collections, or file-system copy for standalone cores
2. **Run SolrReader** — SolrReader reads the Solr backup's Lucene segment files, extracts documents, and translates Solr `schema.xml` field types into OpenSearch mappings
3. **Bulk-index into OpenSearch** — Documents are indexed into the target OpenSearch cluster with the translated mappings

SolrReader handles schema translation automatically:

| Solr field type | OpenSearch mapping |
|-----------------|-------------------|
| `solr.TextField` | `text` |
| `solr.StrField` | `keyword` |
| `solr.IntPointField` | `integer` |
| `solr.LongPointField` | `long` |
| `solr.FloatPointField` | `float` |
| `solr.DoublePointField` | `double` |
| `solr.BoolField` | `boolean` |
| `solr.DatePointField` | `date` |

### Phase 2: Shadow validation

Deploy the Transformation Shim in dual-target mode with Solr as the primary. Your application continues talking to Solr as normal through the shim, while the shim simultaneously sends translated queries to OpenSearch and validates the responses match.

```
Solr Client → Shim (Solr-primary) → Solr (serves response)
                                   → OpenSearch (shadow, validates)
```

Every response includes validation headers:
- `X-Validation-Status: PASS` or `FAIL`
- `X-Validation-Details: field-equality:PASS, doc-count:PASS`

This phase lets you identify and fix query translation gaps before any production cutover.

### Phase 3: Cutover

Switch the shim to OpenSearch-primary mode. OpenSearch now serves production queries. Solr remains as a safety net — if issues arise, switch back to Solr-primary with a single configuration change.

```
Solr Client → Shim (OpenSearch-primary) → OpenSearch (serves response)
                                         → Solr (safety net, validates)
```

### Phase 4: Decommission Solr

Once confident in OpenSearch, either:
- Switch to OpenSearch-only mode (remove Solr from the shim targets)
- Remove the shim entirely and point applications directly at OpenSearch (requires updating application code to use the OpenSearch API)

## Getting started

### Quick local demo (5 minutes)

The developer sandbox spins up Solr 8 + OpenSearch 3.x + the Transformation Shim locally with one command:

```bash
cd solrMigrationDevSandbox
./run.sh
```

This generates 200K synthetic documents, loads them into both clusters, and keeps the services running for manual testing. Add `--run-queries` to also execute 160 validation queries.

See [`solrMigrationDevSandbox/README.md`](https://github.com/opensearch-project/opensearch-migrations/tree/main/solrMigrationDevSandbox) for full details.

### Hands-on shim demo (30 minutes)

For a deeper walkthrough that covers building, seeding, querying all four shim modes, reading the transform code, and running tests:

```bash
cd TrafficCapture/SolrTransformations
./demo-validation.sh --no-teardown
```

See [`TrafficCapture/SolrTransformations/docs/DEMO.md`](https://github.com/opensearch-project/opensearch-migrations/tree/main/TrafficCapture/SolrTransformations/docs/DEMO.md) for the full step-by-step guide.

### Production migration

For a production Solr migration:

1. **Deploy Migration Assistant** — Follow [[Deploying to Kubernetes]] or [[Deploying to EKS]]
2. **Run data migration** — Configure the Solr source in your workflow configuration and submit a backfill workflow
3. **Deploy the Transformation Shim** — Deploy the shim alongside your Solr and OpenSearch clusters
4. **Validate in shadow mode** — Run in Solr-primary dual-target mode until validation passes consistently
5. **Cut over** — Switch to OpenSearch-primary mode
6. **Decommission** — Remove Solr once confident

## Solr-specific components

### SolrReader

The `SolrReader/` module reads Solr backup data:
- Reads Lucene segment files from Solr backups (SolrCloud collections or standalone cores)
- Translates Solr `schema.xml` field type definitions to OpenSearch index mappings
- Extracts documents and bulk-indexes them into OpenSearch
- Supports both SolrCloud backup API output and standalone filesystem copies

### Transformation Shim

The Transformation Shim is a Netty-based HTTP proxy with four operating modes:

| Mode | Port | Description |
|------|------|-------------|
| Solr-only passthrough | 8081 | Proxy to Solr with no transforms (baseline) |
| OpenSearch-only | 8082 | Transform Solr requests → OpenSearch, transform responses back |
| Dual-target, Solr-primary | 8083 | Both backends, return Solr response, validate against OpenSearch |
| Dual-target, OpenSearch-primary | 8084 | Both backends, return OpenSearch response, validate against Solr |

For the full list of supported query types, validation modes, and known limitations, see [[Running the Transform Proxy]].

## What's migrated and what's not

| Component | Migrated | Notes |
|-----------|----------|-------|
| Documents | ✓ | Extracted from Solr backup Lucene segment files |
| Schema (field types) | ✓ | `schema.xml` → OpenSearch mappings |
| Query traffic (`/select`) | ✓ | Via Transformation Shim |
| Facets, highlighting, pagination | ✓ | See [[Running the Transform Proxy]] for coverage |
| Solr plugins | ✗ | Must be reimplemented or removed |
| ZooKeeper configuration | ✗ | Not applicable to OpenSearch |
| Custom request handlers | ✗ | Only `/select` is translated |
| UpdateProcessorChain | ✗ | Replace with OpenSearch ingest pipelines |
| DIH (Data Import Handler) | ✗ | Replace with external indexing pipeline |

## Key differences from Elasticsearch migrations

| Aspect | Elasticsearch migration | Solr migration |
|--------|------------------------|----------------|
| Data migration engine | RFS (Reindex-from-Snapshot) | SolrReader |
| Traffic migration | Capture Proxy + Traffic Replayer | Transformation Shim |
| Metadata format | Index settings/mappings (JSON) | `schema.xml` (XML) |
| Query compatibility | Same REST API family | Different HTTP API — requires real-time translation |
| Cutover approach | DNS/routing switch | Shim mode switch (Solr-primary → OpenSearch-primary) |
| Rollback | Revert DNS/routing | Revert shim mode to Solr-primary |

## Known limitations

- **Terms facet offset**: OpenSearch `terms` aggregation has no `offset` equivalent. The shim over-fetches and clients must trim leading buckets. See [[Running the Transform Proxy]] for details.
- **Multi-unit date range gaps**: Gaps like `+2MONTHS` are approximated using fixed intervals (30 days/month, 365 days/year). Bucket boundaries may drift slightly.
- **Cursor pagination uniqueKey**: The shim assumes `id` as the Solr `uniqueKey` field. Deployments using a custom `uniqueKey` may see incorrect behavior.
- **Only `/select` endpoint**: The shim translates Solr select (search) requests. Update, admin, and custom handler requests are not translated.

For the complete list, see [`TrafficCapture/SolrTransformations/docs/LIMITATIONS.md`](https://github.com/opensearch-project/opensearch-migrations/tree/main/TrafficCapture/SolrTransformations/docs/LIMITATIONS.md).

## Related pages

- [[Running the Transform Proxy]] — Supported query types, validation modes, and limitations
- [[Migration Paths]] — Version compatibility matrix
- [[Architecture]] — Overall Migration Assistant architecture
- [[What Is a Migration]] — Migration concepts
