Before starting a migration consider what is in scope. Below is a table of components that should be considered for a migration, migration methods, and tools or services available.

| Component|Supported|Comments|
|----------|----------|------------------|
| **Indices**|Yes||


-----
| **Index Templates**| Manual or Automated   | AWS CLI, OpenSearch Dashboards, Migration Assistant for AOS                                     | Adjust templates for OpenSearch compatibility; test extensively before deployment.                                                                                        |
| **Component Templates** | Manual or Automated   | AWS CLI, API, Migration Assistant for AOS                                                        | Export and import templates; verify compatibility and resolve any conflicts.                                                                                              |
| **Aliases**        | Manual or Automated   | AWS CLI, API, Migration Assistant for AOS                                                      | Recreate aliases in OpenSearch using the API; simple to implement but crucial for operational continuity.                                                                 |
| **ISM Policies**   | Manual               | AWS CLI, API                                                                                   | Ensure policy actions and states are compatible with OpenSearch; might require adjustments.                                                                               |
| **Kibana Dashboards** | Manual               | OpenSearch Dashboards import/export tool                                                        | Export JSON files from Kibana and import into OpenSearch Dashboards; before importing, use the [sanitizer](https://gitlab.aws.dev/opensearch-ssa/dashboard-sanitizer) tool on X-Pack visualizations like Canvas and Lens in Kibana Dashboards, as they may require recreation for compatibility with OpenSearch. |
| **Security Constructs** | Manual               | OpenSearch security plugin, AWS CLI                                                              | Configure roles and permissions in OpenSearch, possibly leveraging AWS IAM for enhanced security management.                                                               |
| **Plugins**        | Manual               | N/A                                                                                            | Check plugin compatibility; some Elasticsearch plugins may not have direct equivalents in OpenSearch.                                                                     |
