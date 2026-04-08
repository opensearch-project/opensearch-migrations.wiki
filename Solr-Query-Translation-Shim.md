# Solr Query Translation Shim

The Transformation Shim is a Netty-based HTTP proxy that translates Apache Solr HTTP API requests into OpenSearch `_search` API requests and converts responses back to Solr format. It enables Solr clients to query OpenSearch without application code changes.

## How it works

The shim intercepts Solr HTTP requests, applies TypeScript-based transforms executed via GraalVM, and forwards the translated request to OpenSearch. The response is then converted back to Solr's response format before being returned to the client.

```
Solr Client                    Transformation Shim              OpenSearch
    │                                │                              │
    │ GET /solr/demo/select?q=*:*   │                              │
    │──────────────────────────────►│                              │
    │                                │ POST /demo/_search           │
    │                                │ {"query":{"match_all":{}}}   │
    │                                │─────────────────────────────►│
    │                                │                              │
    │                                │◄─────────────────────────────│
    │                                │ {"hits":{"total":{"value":3},│
    │                                │  "hits":[{"_source":{...}}]}}│
    │                                │                              │
    │◄──────────────────────────────│                              │
    │ {"responseHeader":{"status":0},│                              │
    │  "response":{"numFound":3,     │                              │
    │   "docs":[{...}]}}             │                              │
```

### Request translation

| Solr | OpenSearch |
|------|-----------|
| `GET /solr/{collection}/select?q=...` | `POST /{collection}/_search` with JSON body |
| `q=*:*` | `{"query":{"match_all":{}}}` |
| `q=title:search` | `{"query":{"query_string":{"query":"title:search"}}}` |
| `fq=category:books` | `{"query":{"bool":{"filter":[...]}}}` |
| `rows=10&start=20` | `{"size":10,"from":20}` |
| `sort=date desc` | `{"sort":[{"date":"desc"}]}` |
| `fl=id,title` | `{"_source":["id","title"]}` |

### Response translation

| OpenSearch | Solr |
|-----------|------|
| `hits.total.value` | `response.numFound` |
| `hits.hits[]._source` | `response.docs[]` |
| HTTP status code | `responseHeader.status` |
| — | `responseHeader.QTime` (synthesized) |
| `aggregations` | `facet_counts` |
| `highlight` | `highlighting` |

## Operating modes

The shim supports four operating modes:

| Mode | Description | Use case |
|------|-------------|----------|
| **Solr-only passthrough** | Proxy to Solr, no transforms | Baseline verification |
| **OpenSearch-only** | Transform requests → OpenSearch, transform responses back | Production after decommissioning Solr |
| **Dual-target, Solr-primary** | Send to both, return Solr response, validate against OpenSearch | Shadow validation before cutover |
| **Dual-target, OpenSearch-primary** | Send to both, return OpenSearch response, validate against Solr | Cutover with Solr safety net |

### Switching modes

The migration follows a progression through these modes:

1. **Shadow validation** → Solr-primary dual-target: Solr serves production, OpenSearch validates in the background
2. **Cutover** → OpenSearch-primary dual-target: OpenSearch serves production, Solr is the safety net
3. **Direct** → OpenSearch-only: Solr decommissioned

Rolling back from step 2 to step 1 requires only a configuration change — no data migration needed.

## Supported query types

The shim supports a broad range of Solr query features:

### Search queries

| Feature | Solr syntax | Status |
|---------|-------------|--------|
| Match all | `q=*:*` | ✓ |
| Term query | `q=title:search` | ✓ |
| Phrase query | `q="exact phrase"` | ✓ |
| Boolean operators | `q=title:search AND category:books` | ✓ |
| Wildcard | `q=titl*` | ✓ |
| Fuzzy | `q=serch~2` | ✓ |
| Range | `q=price:[10 TO 100]` | ✓ |
| Boosting | `q=title:search^2` | ✓ |
| Default field | `df=title` | ✓ |
| Filter query | `fq=category:books` | ✓ |
| Multiple filter queries | `fq=category:books&fq=price:[10 TO *]` | ✓ |

### Pagination and sorting

| Feature | Solr syntax | Status |
|---------|-------------|--------|
| Rows / start | `rows=10&start=20` | ✓ |
| Sort | `sort=date desc,score asc` | ✓ |
| Cursor pagination | `cursorMark=*` / `cursorMark=AoE...` | ✓ |
| Deep pagination | Large `start` values | ✓ |

### Facets

| Feature | Solr syntax | Status |
|---------|-------------|--------|
| Terms facet | `facet.field=category` | ✓ |
| Range facet | `facet.range=price` | ✓ |
| Date range facet | `facet.range=date` with date gap | ✓ |
| JSON facets | `json.facet={...}` | ✓ |
| Pivot facets | `facet.pivot=category,brand` | ✓ |
| Facet with filter | `facet.query=...` | ✓ |
| Multi-facet | Multiple `facet.field` params | ✓ |

### Other features

| Feature | Solr syntax | Status |
|---------|-------------|--------|
| Highlighting | `hl=true&hl.fl=title` | ✓ |
| Advanced highlighting | `hl.snippets`, `hl.fragsize`, etc. | ✓ |
| Field list | `fl=id,title,score` | ✓ |
| Function queries | `{!func}` | ✓ |
| DisMax / eDisMax | `defType=dismax` | ✓ |
| More Like This | `mlt=true` | ✓ |

## Validation

In dual-target mode, the shim runs validators on every request and reports results in HTTP response headers.

### Validation headers

```
X-Shim-Primary: solr
X-Shim-Targets: solr,opensearch
X-Target-solr-StatusCode: 200
X-Target-solr-Latency: 12
X-Target-solr-ClusterLatency: 12
X-Target-opensearch-StatusCode: 200
X-Target-opensearch-Latency: 45
X-Target-opensearch-ClusterLatency: 38
X-Target-opensearch-RequestTransformLatency: 3
X-Target-opensearch-ResponseTransformLatency: 4
X-Validation-Status: PASS
X-Validation-Details: field-equality(solr,opensearch):PASS, doc-count(solr,opensearch):PASS
```

### Built-in validators

| Validator | What it checks | CLI flag |
|-----------|---------------|----------|
| **field-equality** | Deep JSON diff of responses, with configurable ignore paths | `--validator field-equality:solr,opensearch:ignore=responseHeader.QTime` |
| **doc-count** | Document count matches between targets | `--validator doc-count:solr,opensearch:assert=solr==opensearch` |
| **doc-ids** | Same document IDs returned, optionally in same order | `--validator doc-ids:solr,opensearch:ordered` |
| **JavaScript** | Custom validator via GraalVM | `--validator js:solr,opensearch:script=custom.js` |

### Latency headers

Each target gets per-request timing headers:
- `X-Target-{name}-Latency` — Total round-trip time (ms)
- `X-Target-{name}-ClusterLatency` — Time the backend took to respond (ms)
- `X-Target-{name}-RequestTransformLatency` — Time transforming the request (ms)
- `X-Target-{name}-ResponseTransformLatency` — Time transforming the response (ms)

## Hot-reload

The shim supports live transform reloading with `--watchTransforms`:

1. Edit a TypeScript transform file
2. The `transform-watcher` container rebuilds the JavaScript output
3. The shim's file watcher detects the change
4. The new transform is atomically swapped in
5. The next request uses the updated transform — no restart needed

## Known limitations

### TERMS-OFFSET

**Problem**: OpenSearch `terms` aggregation has no `offset` parameter. Solr's JSON Facet API supports `offset` + `limit` for paginating through facet buckets.

**Workaround**: The shim sets `size = offset + limit` to fetch enough buckets. Clients that relied on Solr's `offset` must discard the first `offset` buckets from the response.

### DATE-RANGE-GAP

**Problem**: Multi-unit calendar gaps like `+2MONTHS` or `+3YEARS` cannot be directly expressed in OpenSearch. `calendar_interval` only accepts single units; `fixed_interval` doesn't handle variable-length months/years.

**Workaround**: The shim approximates using fixed intervals (30 days/month, 365 days/year). Single-unit gaps like `+1MONTH` map exactly to `calendar_interval`. A warning is emitted when approximation is applied.

### CURSOR-UNIQUEKEY

**Problem**: The cursor pagination transform hardcodes `id` as the Solr `uniqueKey` field. Deployments with a custom `uniqueKey` may see incorrect tiebreaker behavior.

**Workaround**: None currently. Most Solr deployments use the default `id`.

### CURSOR-REPLAY

**Problem**: Solr `cursorMark` tokens from captured traffic cannot be decoded for offline replay. Only the initial page (`cursorMark=*`) works during traffic replay.

**Workaround**: The live shim proxy handles cursor pagination correctly using its own tokens. This limitation only affects offline traffic replay.

## Running the shim

### Build

```bash
# Build the shim Docker image
./gradlew :TrafficCapture:transformationShim:jibDockerBuild

# Build the TypeScript transforms
cd TrafficCapture/SolrTransformations/transforms
npm install
npm run build
```

### Start (Docker Compose)

```bash
cd TrafficCapture/SolrTransformations

# Full validation stack (all 4 modes)
docker compose -f docker/docker-compose.validation.yml up -d

# Single-mode stack
docker compose -f docker/docker-compose.yml up -d
```

### Test

```bash
# Shim unit tests (Java — validators, proxy, regression)
./gradlew :TrafficCapture:transformationShim:test

# E2E tests (requires Docker — uses Testcontainers with real Solr + OpenSearch)
./gradlew :TrafficCapture:SolrTransformations:isolatedTest

# TypeScript unit tests
cd TrafficCapture/SolrTransformations/transforms
npm test
```

### Teardown

```bash
docker compose -f docker/docker-compose.validation.yml down -v
```

## Error handling

- **Primary target fails** → Client gets the error (same as any proxy)
- **Secondary target fails** → Primary response returned normally, `X-Target-{name}-Error` header set, `X-Validation-Status: ERROR`
- **Validator throws** → `X-Validation-Status: ERROR`, details in `X-Validation-Details`
- **Transform error** → Request is passed through untransformed (passthrough-on-error mode)

The primary target is never timeout-bounded. Only secondary targets have the `--timeout` constraint (default: 30s).

## Detailed documentation

For deeper technical details, see the in-repo documentation:

- [`DEMO.md`](https://github.com/opensearch-project/opensearch-migrations/tree/main/TrafficCapture/SolrTransformations/docs/DEMO.md) — 30-minute hands-on walkthrough
- [`TRANSFORMS.md`](https://github.com/opensearch-project/opensearch-migrations/tree/main/TrafficCapture/SolrTransformations/docs/TRANSFORMS.md) — Transform design and build system
- [`LIMITATIONS.md`](https://github.com/opensearch-project/opensearch-migrations/tree/main/TrafficCapture/SolrTransformations/docs/LIMITATIONS.md) — Complete limitation details with workarounds
- [`ARCHITECTURE.md`](https://github.com/opensearch-project/opensearch-migrations/tree/main/TrafficCapture/transformationShim/docs/ARCHITECTURE.md) — Full shim architecture with diagrams

## Related pages

- [[Solr Migration Overview]] — End-to-end Solr migration guide
- [[Migration Paths]] — Version compatibility matrix
- [[Architecture]] — Overall Migration Assistant architecture
