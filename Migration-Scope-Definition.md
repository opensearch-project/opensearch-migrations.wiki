Before starting a migration, consider the scope of the components involved. The table below outlines the components that should be considered for migration, indicates their support by the Migration Assistant, and provides comments and recommendations.

| Component|Supported|Comments and Recommendations|
|----------|----------|------------------|
|**Documents**|Yes||
|**Index Settings**|Yes|Migrate with Metadata Migration Tool|
|**Index Mappings**|Yes|Migrate with Metadata Migration Tool|
|**Index Templates**|Yes|Migrate with Metadata Migration Tool|
|**Component Templates**|Yes|Migrate with Metadata Migration Tool|
|**Aliases**|Yes|Migrate with Metadata Migration Tool|
|**ISM Policies**|Expected in 2025|Manually Migrate using API|
|**Elastic Kibana Dashboards**|Expected in 2025|Only needed if tooling is being used to migrate ElasticSearch Kibana Dashboards to OpenSearch Databoards. Export JSON files from Kibana and import into OpenSearch Dashboards; before importing, use the [sanitizer](https://gitlab.aws.dev/opensearch-ssa/dashboard-sanitizer) tool on X-Pack visualizations like Canvas and Lens in Kibana Dashboards, as they may require recreation for compatibility with OpenSearch. |
|**Security Constructs**|No|Configure roles and permissions based on cloud provider recommendations, for example, if using AWS, leverage IAM for enhanced security management.|
|**Plugins**|No|Check plugin compatibility; some Elasticsearch plugins may not have direct equivalents in OpenSearch.|
