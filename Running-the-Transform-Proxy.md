The Transformation Shim is a Netty-based HTTP proxy that translates Apache Solr HTTP API requests into OpenSearch `_search` API requests and converts responses back to Solr format. It helps customers identify a viable migration path from Solr to OpenSearch by validating query compatibility before making application changes.

> **Preview**: Solr query translation is currently available as a preview feature. This release comes with pre-bundled transforms for common Solr query patterns and does not support custom transformations. Full support, including custom transforms and additional query coverage, will be available in a future release.

The Docker image comes with Solr-to-OpenSearch transforms pre-bundled at `/transforms/`.

## How it works

The shim intercepts Solr HTTP requests on the `/select` endpoint, runs them through a pipeline of TypeScript-based micro-transforms executed via GraalVM, and forwards the translated request to OpenSearch. The response is then converted back to Solr's response format before being returned to the client.

```
Solr Client                    Shim Proxy                     OpenSearch
    |                              |                              |
    |-- GET /solr/col/select ----->|                              |
    |                              |-- POST /col/_search -------->|
    |                              |<-- { hits: { ... } } --------|
    |<-- { response: { docs: [] } }|                              |
```

The shim rewrites:
- `/solr/{collection}/select?q=...` → `POST /{collection}/_search` with a JSON query body
- OpenSearch `hits.hits[]._source` → Solr `response.docs[]` format
- Adds a synthetic `responseHeader` with `status` and `QTime`

### Request translation

| Solr | OpenSearch |
|------|-----------|
| `GET /solr/{collection}/select?q=...` | `POST /{collection}/_search` with JSON body |
| `q=*:*` | `{"query":{"match_all":{}}}` |
| `q=title:search` | `{"query":{"term":{"title":"search"}}}` |
| `q="exact phrase"` | `{"query":{"query_string":{"query":"\"exact phrase\""}}}` |
| `fq=category:books` | Added to `bool.filter` |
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

## Prerequisites

- Docker
- An OpenSearch cluster accessible from the shim container

## Pull the image

```bash
docker pull public.ecr.aws/opensearchproject/opensearch-migrations-transformation-shim:latest
```

See [ECR Gallery](https://gallery.ecr.aws/opensearchproject/opensearch-migrations-transformation-shim) for a list of all available versions.

## Run the shim

```bash
docker run -p 8080:8080 \
  public.ecr.aws/opensearchproject/opensearch-migrations-transformation-shim:latest \
  --listenPort 8080 \
  --target opensearch=http://your-opensearch-host:9200 \
  --transformTarget opensearch \
  --primary opensearch \
  --transformerConfig '[{"SolrTransformerProvider":{"initializationScriptFile":"/transforms/solr-to-opensearch-request.js","bindingsObject":"{}"}}]' \
  --responseTransformerConfig '[{"SolrTransformerProvider":{"initializationScriptFile":"/transforms/solr-to-opensearch-response.js","bindingsObject":"{}"}}]'
```

Replace `your-opensearch-host:9200` with the address of your OpenSearch cluster.

### With OpenSearch authentication

Add `--targetAuth` for authenticated clusters:

**AWS SigV4:**
```bash
docker run -p 8080:8080 \
  -e AWS_ACCESS_KEY_ID \
  -e AWS_SECRET_ACCESS_KEY \
  -e AWS_SESSION_TOKEN \
  public.ecr.aws/opensearchproject/opensearch-migrations-transformation-shim:latest \
  --listenPort 8080 \
  --target opensearch=https://your-opensearch-domain.us-east-1.es.amazonaws.com \
  --primary opensearch \
  --transformerConfig '[{"SolrTransformerProvider":{"initializationScriptFile":"/transforms/solr-to-opensearch-request.js","bindingsObject":"{}"}}]' \
  --responseTransformerConfig '[{"SolrTransformerProvider":{"initializationScriptFile":"/transforms/solr-to-opensearch-response.js","bindingsObject":"{}"}}]' \
  --targetAuth opensearch=sigv4:es,us-east-1
```

**Basic auth:**
```bash
  --targetAuth opensearch=basic:admin:yourpassword
```

## Verify it works

Send a standard Solr query through the shim:

```bash
curl -s "http://localhost:8080/solr/myindex/select?q=*:*&wt=json" | python3 -m json.tool
```

You should get a Solr-format response with data from OpenSearch:

```json
{
    "responseHeader": {
        "status": 0,
        "QTime": 0
    },
    "response": {
        "numFound": 3,
        "start": 0,
        "docs": [
            { "id": "1", "title": "Introduction to OpenSearch" },
            { "id": "2", "title": "Migrating from Solr" }
        ]
    }
}
```

Check the response headers for diagnostic info:

```bash
curl -sD- "http://localhost:8080/solr/myindex/select?q=*:*&wt=json" 2>&1 | grep -i "x-"
```

```
X-Shim-Primary: opensearch
X-Shim-Targets: opensearch
X-Target-opensearch-StatusCode: 200
X-Target-opensearch-Latency: 45
```

## CLI reference

| Flag | Required | Description |
|------|----------|-------------|
| `--listenPort <port>` | Yes | Port the shim listens on |
| `--target <name=uri>` | Yes | Named backend target |
| `--primary <name>` | Yes | Target whose response is returned to the client |
| `--transformerConfig <json>` | No | Request transformer config JSON array |
| `--responseTransformerConfig <json>` | No | Response transformer config JSON array |
| `--targetAuth <spec>` | No | Auth: `sigv4:service,region`, `basic:user:pass`, `header:value`, `none` |
| `--watchTransforms` | No | Hot-reload transforms when files change on disk |

## Operating modes

The shim supports four operating modes:

| Mode | Description | Use case |
|------|-------------|----------|
| **Solr-only passthrough** | Proxy to Solr, no transforms | Baseline verification |
| **OpenSearch-only** | Transform requests → OpenSearch, transform responses back | Production after decommissioning Solr |
| **Dual-target, Solr-primary** | Both backends, return Solr response, validate against OpenSearch | Shadow validation before cutover |
| **Dual-target, OpenSearch-primary** | Both backends, return OpenSearch response, validate against Solr | Cutover with Solr safety net |

## Supported query features

The following features are natively translated by the shim's transform pipeline. Queries using unsupported constructs fall back to OpenSearch's `query_string` passthrough (which may or may not produce correct results depending on the query).

### Search queries

| Feature | Solr syntax | Status |
|---------|-------------|--------|
| Match all | `q=*:*` | ✓ Translated |
| Field term query | `q=title:search` | ✓ Translated |
| Phrase query | `q=title:"exact phrase"` | ✓ Translated |
| Bare term (no field) | `q=search` | ✓ Translated (via `query_string`) |
| Boolean operators | `q=title:search AND category:books` | ✓ Translated |
| Range query | `q=price:[10 TO 100]` | ✓ Translated |
| Boosting | `q=title:search^2` | ✓ Translated |
| Grouping (parentheses) | `q=(a OR b) AND c` | ✓ Translated |
| Default field | `df=title` | ✓ Applied via `solrconfig-defaults` or param |
| Filter query | `fq=category:books` | ✓ Translated |
| Wildcard | `q=titl*` | ✗ Falls back to `query_string` passthrough |
| Fuzzy | `q=serch~2` | ✗ Falls back to `query_string` passthrough |
| DisMax / eDisMax | `defType=dismax` | ✗ Not supported |
| Function queries | `{!func}` | ✗ Not supported |
| More Like This | `mlt=true` | ✗ Not supported |

### Pagination and sorting

| Feature | Solr syntax | Status |
|---------|-------------|--------|
| Rows / start | `rows=10&start=20` | ✓ Translated |
| Sort | `sort=date desc,score asc` | ✓ Translated |
| Cursor pagination | `cursorMark=*` / `cursorMark=AoE...` | ✓ Translated (assumes `id` as uniqueKey) |

### Facets (JSON Facet API only)

Only the Solr JSON Facet API (`json.facet`) is supported. Traditional facet parameters (`facet.field`, `facet.range`, `facet.pivot`) are **not** translated.

| Feature | Solr syntax | Status |
|---------|-------------|--------|
| Terms facet | `json.facet={"cat":{"type":"terms","field":"category"}}` | ✓ Translated |
| Range facet | `json.facet={"price":{"type":"range",...}}` | ✓ Translated |
| Date range facet | `json.facet={"date":{"type":"range","field":"date","gap":"+1MONTH",...}}` | ✓ Translated (single-unit gaps only; multi-unit approximated) |
| Query facet | `json.facet={"expensive":{"type":"query","q":"price:[100 TO *]"}}` | ✓ Translated |
| Nested facets | Nested `facet` within a facet definition | ✓ Translated |
| Traditional `facet.field` | `facet=true&facet.field=category` | ✗ Not supported |
| Traditional `facet.range` | `facet=true&facet.range=price` | ✗ Not supported |
| Traditional `facet.pivot` | `facet.pivot=category,brand` | ✗ Not supported |

### Other features

| Feature | Solr syntax | Status |
|---------|-------------|--------|
| Highlighting | `hl=true&hl.fl=title` | ✓ Translated |
| Field list | `fl=id,title,score` | ✓ Translated |
| `solrconfig.xml` defaults | Auto-discovered from mount path | ✓ Applied (defaults merged, invariants enforced) |

## Validation

In dual-target mode, the shim runs validators on every request and reports results in HTTP response headers.

### Validation headers

```
X-Shim-Primary: solr
X-Shim-Targets: solr,opensearch
X-Target-solr-StatusCode: 200
X-Target-opensearch-StatusCode: 200
X-Validation-Status: PASS
X-Validation-Details: field-equality(solr,opensearch):PASS, doc-count(solr,opensearch):PASS
```

### Built-in validators

| Validator | What it checks |
|-----------|---------------|
| **field-equality** | Deep JSON diff of responses |
| **doc-count** | Document count matches between targets |
| **doc-ids** | Same document IDs returned |
| **JavaScript** | Custom validator via GraalVM |

## Hot-reload

The shim supports live transform reloading with `--watchTransforms`. Edit a TypeScript transform file, and the next request uses the updated transform — no restart needed.

## Solr configuration defaults

The shim automatically discovers and applies `solrconfig.xml` request handler defaults and invariants when a `solrconfig.xml` file is present at a well-known mount path. Defaults are merged when the client doesn't provide them; invariants are always applied regardless of client parameters.

## Known limitations

| Shortcode | Summary |
|-----------|---------|
| TERMS-OFFSET | OpenSearch `terms` aggregation has no `offset` — shim over-fetches, clients must trim leading buckets |
| DATE-RANGE-GAP | Multi-unit gaps like `+2MONTHS` approximated using fixed intervals (30 days/month, 365 days/year) |
| CURSOR-UNIQUEKEY | Cursor pagination assumes `id` as Solr `uniqueKey` field |
| CURSOR-REPLAY | Offline traffic replay with `cursorMark` tokens not supported (live proxy works correctly) |
| SOLRCONFIG-REPLAYER | Traffic replayer requires manual solrConfig in bindingsObject |

A race condition in dual-target mode where both targets shared a mutable request map was fixed in version 2.9.0. Ensure you are running 2.9.0 or later if using dual-target mode.

## What's supported

The bundled Solr-to-OpenSearch transforms handle:
- `/solr/{collection}/select` queries with `q=*:*` and basic query strings
- Response format conversion (hits → docs)
- Synthetic `responseHeader` generation

Non-select endpoints (update, admin, etc.) are passed through without transformation.

For the full list of supported Solr query features, see [[Solr Query Translation Shim]].

## Related pages

- [[Solr Query Translation Shim]] — Supported query types, validation modes, and known limitations
- [[Solr Migration Overview]] — End-to-end Solr migration guide
- [[Migration Paths]] — Version compatibility matrix
- [[Architecture]] — Overall Migration Assistant architecture

**Encountering a compatibility issue or missing feature?**
- [Search existing issues](https://github.com/opensearch-project/opensearch-migrations/issues) to see if it's already reported. If it is, feel free to **upvote** and **comment**.
- Can't find it? [Create a new issue](https://github.com/opensearch-project/opensearch-migrations/issues/new/choose) to let us know.
