Before starting a migration consider what is in scope. Below is a table of components that should be considered for a migration, identifies if they are supported by Migration Assistant and provides some comments and recommendations.

| Component|Supported|Comments and Recommendations|
|----------|----------|------------------|
|**Indices**|Yes||
|**Index Templates**|Yes|Adjust templates for compatibility; test extensively before deployment.|
|**Component Templates**|Yes|Adjust templates for compatibility; test extensively before deployment.||
|**Aliases**|Yes|Adjust templates for compatibility; test extensively before deployment.||
|**ISM Policies**|Expected in 2025|Manually Migrate using AWS CLI, API|
|**Elastic Kibana Dashboards**|Expected in 2025|Export JSON files from Kibana and import into OpenSearch Dashboards; before importing, use the [sanitizer](https://gitlab.aws.dev/opensearch-ssa/dashboard-sanitizer) tool on X-Pack visualizations like Canvas and Lens in Kibana Dashboards, as they may require recreation for compatibility with OpenSearch. |
|**Security Constructs**|No|Configure roles and permissions based on cloud provider recommendations, for example, if using AWS, leverage IAM for enhanced security management.|
|**Plugins**|No|Check plugin compatibility; some Elasticsearch plugins may not have direct equivalents in OpenSearch.  |
