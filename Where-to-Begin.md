## Introduction

This guide is focused on Migration Assistant for Amazon OpenSearch. Before determining if this is the right tool for you, it's essential to understand your specific needs and the current tools available to perform an upgrade or migration.

Migration Assistant fills gaps that exist in other current migration solutions, but there are cases where other solutions might be recommended.

If you are interested in moving more than one major version, for example, from Elasticsearch 6.8 to OpenSearch 2.3, Migration Assistant offers the ability to do this in a single hop. Alternative tools, such as rolling upgrades or snapshot restore, would require multiple upgrades since they cannot jump more than one major version without reindexing your data. If you are interested in capturing live traffic and having a means to perform a zero-downtime migration, this solution is also right for you.

## Supported Migration Paths

### Tested Source and Target Versions
* Elasticsearch 6.8 to OpenSearch 2.13 (Undergoing testing)
* Elasticsearch 7.10.2 to OpenSearch 2.13
* OpenSearch 1.3 to OpenSearch 2.13

> [!NOTE]  
> We expect minor versions within the specified major versions above (i.e., Elasticsearch 6 and 7 and OpenSearch 1 and 2) to be supported, but the versions above are tested.

### Supported Source and Target Platforms
* Self-managed (hosted by cloud provider or on-premises)
* AWS OpenSearch

> [!NOTE] 
> The tooling is designed to work with other cloud provider platforms, but it is not officially tested with these other platforms. If you would like to add support, please contact one of the maintainers on [GitHub](https://github.com/opensearch-project/opensearch-migrations/blob/main/MAINTAINERS.md).

## Supported Components

Before starting a migration, consider the scope of the components involved. The table below outlines the components that should be considered for migration, indicates their support by the Migration Assistant, and provides comments and recommendations.

| Component                        | Supported           | Comments and Recommendations                                                                                                                                                                         |
|----------------------------------|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Documents**                    | Yes                 | Migrate existing data with Reindex-from-Snapshot and live traffic with Capture-and-Replay                                                                                                           |
| **Index Settings**               | Yes                 | Migrate with Metadata Migration Tool                                                                                                                                                                |
| **Index Mappings**               | Yes                 | Migrate with Metadata Migration Tool                                                                                                                                                                |
| **Index Templates**              | Yes                 | Migrate with Metadata Migration Tool                                                                                                                                                                |
| **Component Templates**          | Yes                 | Migrate with Metadata Migration Tool                                                                                                                                                                |
| **Aliases**                      | Yes                 | Migrate with Metadata Migration Tool                                                                                                                                                                |
| **ISM Policies**                 | Expected in 2025    | Manually migrate using API                                                                                                                                                                          |
| **Elasticsearch Kibana Dashboards** | Expected in 2025 | Only needed if tooling is being used to migrate Elasticsearch Kibana Dashboards to OpenSearch Dashboards. Export JSON files from Kibana and import into OpenSearch Dashboards; before importing, use the [sanitizer](https://github.com/arunx2/dashboard-sanitizer) tool on X-Pack visualizations like Canvas and Lens in Kibana Dashboards, as they may require recreation for compatibility with OpenSearch. |
| **Security Constructs**          | No                  | Configure roles and permissions based on cloud provider recommendations. For example, if using AWS, leverage IAM for enhanced security management.                                                  |
| **Plugins**                      | No                  | Check plugin compatibility; some Elasticsearch plugins may not have direct equivalents in OpenSearch.                                                                                              |


### Questions Asked Before Beginning and Why they Matter

