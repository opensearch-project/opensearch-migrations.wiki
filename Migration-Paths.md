<!-- Document: Topic -->
# Migration Paths

This page describes the supported migration paths, version compatibility, and what components can be migrated using Migration Assistant.

## Supported source and target versions

Migration Assistant supports migrations from the following source platforms to OpenSearch:

| Source Platform | Source Versions | Target Versions |
|-----------------|-----------------|-----------------|
| Elasticsearch | 1.x - 8.x | OpenSearch 1.x, 2.x, 3.x |
| OpenSearch | 1.x | OpenSearch 1.x, 2.x, 3.x |
| OpenSearch | 2.x | OpenSearch 2.x, 3.x |

### Version notes

- **Elasticsearch 1.x - 5.x**: Legacy versions may require additional compatibility handling
- **Elasticsearch 6.x**: Requires handling for multiple mapping types per index
- **Elasticsearch 7.x**: Most compatible path due to shared codebase with OpenSearch 1.0
- **Elasticsearch 8.x**: Supported with compatibility handling for post-fork features
- **OpenSearch to OpenSearch**: Useful for cluster consolidation or major version upgrades

## Supported platforms

Migration Assistant supports the following deployment platforms:

| Platform | Source | Target |
|----------|--------|--------|
| Self-managed (on-premises) | ✓ | ✓ |
| Amazon OpenSearch Service | ✓ | ✓ |
| Amazon OpenSearch Serverless | ✗ | ✓ |
| Elastic Cloud | ✓ | ✓ |
| AWS EC2 | ✓ | ✓ |

> **Note:** Amazon OpenSearch Serverless is supported as a target for document backfill and index metadata migration. Serverless collections must be pre-created via the AWS API; index creation within a collection is handled by the metadata migration tool. A dedicated RFS work coordinator is required (default behavior when `useTargetClusterForWorkCoordination` is `false`). TIMESERIES and VECTOR collection types use server-generated document IDs; SEARCH collections preserve source IDs.

## Component support

### Fully supported

The following components are fully supported for migration:

| Component | Description |
|-----------|-------------|
| **Documents** | All documents in selected indexes |
| **Index settings** | Shard count, replica count, refresh interval, and other index-level settings |
| **Index mappings** | Field mappings, dynamic templates, and mapping parameters |
| **Index templates** | Legacy index templates |
| **Component templates** | Reusable template components (Elasticsearch 7.8+/OpenSearch) |
| **Index template (composable)** | Composable index templates that reference component templates |
| **Aliases** | Index aliases and their configurations |

### Not supported

The following components are **not** migrated automatically:

| Component | Reason | Workaround |
|-----------|--------|------------|
| **Data Streams** | Not currently supported | Manually recreate data streams on target |
| **ISM policies** | OpenSearch-specific feature with different syntax | Manually recreate policies on target |
| **Security configuration** | Cluster-specific, security-sensitive | Configure security separately on target |
| **Kibana/Dashboards saved objects** | Separate application data | Export/import using Dashboards UI |
| **Ingest pipelines** | May contain version-specific processors | Manually recreate or export/import |
| **Snapshot repositories** | Cluster-specific configuration | Configure separately on target |
| **Cluster settings** | Cluster-specific tuning | Configure separately on target |
| **ILM policies** | Elasticsearch-specific, replaced by ISM | Create equivalent ISM policies |
| **Amazon OpenSearch Service UltraWarm** | Not supported as source or target tier | UltraWarm data will be migrated into hot indexes |

## Pre-migration checklist

Before starting your migration:

- [ ] Verify source and target versions are compatible
- [ ] Identify components that need manual migration
- [ ] Test migration with a subset of data
- [ ] Document any custom configurations to recreate

## Next steps

Once you've verified your migration path is supported:

1. [[Deploying to Kubernetes]] or [[Deploying to EKS]] - Deploy Migration Assistant
2. [[Workflow CLI Overview]] - Learn about the migration workflow approach
3. [[Workflow CLI Getting Started]] - Run your first migration
