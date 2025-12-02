<!-- Document: Topic -->
# Migration Paths

This page describes the supported migration paths, version compatibility, and what components can be migrated using Migration Assistant.

## Supported source and target versions

Migration Assistant supports migrations from the following source platforms to OpenSearch:

| Source Platform | Source Versions | Target Versions |
|-----------------|-----------------|-----------------|
| Elasticsearch | 6.8.x | OpenSearch 1.x, 2.x |
| Elasticsearch | 7.10.x | OpenSearch 1.x, 2.x |
| Elasticsearch | 7.17.x | OpenSearch 1.x, 2.x |
| OpenSearch | 1.x | OpenSearch 2.x |
| OpenSearch | 2.x | OpenSearch 2.x |

### Version notes

- **Elasticsearch 6.x**: Requires additional compatibility handling for some index settings
- **Elasticsearch 7.10.x**: Most compatible path due to shared codebase with OpenSearch 1.0
- **Elasticsearch 7.17.x**: May require handling of features introduced after the fork
- **OpenSearch to OpenSearch**: Useful for cluster consolidation or major version upgrades

## Supported platforms

Migration Assistant supports the following deployment platforms:

| Platform | Source | Target |
|----------|--------|--------|
| Self-managed (on-premises) | ✓ | ✓ |
| Amazon OpenSearch Service | ✓ | ✓ |
| Amazon OpenSearch Serverless | ✗ | ✗ |
| Elastic Cloud | ✓ | N/A |
| AWS EC2 | ✓ | ✓ |

## Component support

### Fully supported

The following components are fully supported for migration:

| Component | Description |
|-----------|-------------|
| **Documents** | All documents in selected indexes |
| **Index settings** | Shard count, replica count, refresh interval, and other index-level settings |
| **Index mappings** | Field mappings, dynamic templates, and mapping parameters |
| **Index templates** | Legacy index templates (Elasticsearch 6.x/7.x style) |
| **Component templates** | Reusable template components (Elasticsearch 7.8+/OpenSearch) |
| **Index template (composable)** | Composable index templates that reference component templates |
| **Aliases** | Index aliases and their configurations |

### Not supported

The following components are **not** migrated automatically:

| Component | Reason | Workaround |
|-----------|--------|------------|
| **ISM policies** | OpenSearch-specific feature with different syntax | Manually recreate policies on target |
| **Security configuration** | Cluster-specific, security-sensitive | Configure security separately on target |
| **Kibana/Dashboards saved objects** | Separate application data | Export/import using Dashboards UI |
| **Ingest pipelines** | May contain version-specific processors | Manually recreate or export/import |
| **Snapshot repositories** | Cluster-specific configuration | Configure separately on target |
| **Cluster settings** | Cluster-specific tuning | Configure separately on target |
| **ILM policies** | Elasticsearch-specific, replaced by ISM | Create equivalent ISM policies |

## Breaking changes by version

When migrating between major versions, be aware of these breaking changes:

### Elasticsearch 6.x to OpenSearch

- **Multiple mapping types**: Elasticsearch 6.x supports multiple types per index; OpenSearch does not
- **`_all` field**: Deprecated and disabled by default
- **String field type**: Use `text` or `keyword` instead

### Elasticsearch 7.x to OpenSearch

- **Document types**: The `_type` field is removed; all documents use `_doc`
- **Mapping parameters**: Some parameters like `index: not_analyzed` are removed
- **Field data on text fields**: Must be explicitly enabled

### OpenSearch 1.x to OpenSearch 2.x

- **Java version**: OpenSearch 2.x requires Java 11+
- **Security plugin**: Some security configurations may need updates
- **API changes**: Some deprecated APIs are removed

## Index naming considerations

When migrating indexes, consider the following:

### Reserved prefixes

OpenSearch reserves certain index name prefixes:

- `.opendistro*` - OpenSearch Distro internal indexes
- `.opensearch*` - OpenSearch internal indexes
- `.kibana*` - Dashboards indexes

### System indexes

System indexes (starting with `.`) may require special handling:

- Some system indexes should not be migrated
- Security indexes should be configured separately
- Dashboards indexes should be exported/imported through the UI

## Sizing considerations

Before migration, evaluate your target cluster sizing:

| Factor | Consideration |
|--------|---------------|
| **Document count** | Target should accommodate all documents |
| **Index count** | Consider shard limits per node |
| **Shard size** | Aim for 10-50GB per shard |
| **Replica count** | May differ between source and target |

## Pre-migration checklist

Before starting your migration:

- [ ] Verify source and target versions are compatible
- [ ] Review breaking changes for your version path
- [ ] Identify components that need manual migration
- [ ] Size target cluster appropriately
- [ ] Test migration with a subset of data
- [ ] Plan for any required index mapping changes
- [ ] Document any custom configurations to recreate

## Next steps

Once you've verified your migration path is supported:

1. [[Deploying to Kubernetes]] or [[Deploying to EKS]] - Deploy Migration Assistant
2. [[Workflow CLI Overview]] - Learn about the migration workflow approach
3. [[Workflow CLI Getting Started]] - Run your first migration
