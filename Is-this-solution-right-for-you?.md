<!-- Document: Guide -->
## Introduction

Before deciding if this is the right tool for you, it's important to assess your specific needs and understand the available tools for performing an upgrade or migration.

Migration Assistant addresses gaps found in other migration solutions, but in some cases, alternative tools may be a better fit.

For instance, if you need to upgrade more than one major version—such as moving from Elasticsearch 6.8 to OpenSearch 2.3—Migration Assistant allows you to do this in a single hop. In contrast, other options like rolling upgrades or snapshot restore would require multiple steps, as they cannot handle major version jumps without reindexing your data. Additionally, if you need to capture live traffic and perform a zero-downtime migration, Migration Assistant would be the right choice.

There are also tools available for migrating cluster configuration, templates, and aliases, which can be helpful depending on the complexity of your setup. These tools streamline the migration process by preserving critical settings and custom configurations.

## Supported Migration Paths

### Tested Source and Target Versions
* Elasticsearch 6.8.23 to OpenSearch 2.14.0
* Elasticsearch 7.10.2 to OpenSearch 2.14.0
* Elasticsearch 7.17.22 to OpenSearch 2.14.0
* OpenSearch 1.3.16 to OpenSearch 2.14.0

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
| **Elasticsearch Kibana Dashboards** | Expected in 2025 | Only needed if tooling is being used to migrate Elasticsearch Kibana Dashboards to OpenSearch Dashboards. Export JSON files from Kibana and import into OpenSearch Dashboards; before importing, use the [dashboardsSanitizer](https://github.com/opensearch-project/opensearch-migrations/tree/main/dashboardsSanitizer) tool on X-Pack visualizations like Canvas and Lens in Kibana Dashboards, as they may require recreation for compatibility with OpenSearch. |
| **Security Constructs**          | No                  | Configure roles and permissions based on cloud provider recommendations. For example, if using AWS, leverage IAM for enhanced security management.                                                  |
| **Plugins**                      | No                  | Check plugin compatibility; some Elasticsearch plugins may not have direct equivalents in OpenSearch.                                                                                              |

## Questions Asked Before Beginning and Why They Matter

### 1. What are the source and target platforms and their versions?
**Why this matters:** A user needs to confirm that their migration tooling works with the intended source and target migration paths to avoid compatibility issues and ensure a smooth migration process.

### 2. By when do you expect the migration to be completed?
**Why this matters:** If using Migration Assistant or other tooling, there may be additional features/enhancements that improve your experience. Alternatively, a limitation might be addressed in future updates. Opening a feature request can also help address blockers that hinder migration.

[Feature request link](https://github.com/opensearch-project/opensearch-migrations/issues/new/choose)

### 3. How much data is stored in the cluster?
**Why this matters:** Migration Assistant is designed for clusters up to 100TB. Knowing the size of the cluster helps in estimating the total cost of the migration and ensuring your tooling is appropriately scaled. Efficient execution minimizes cost and risk.

### 4. Could you specify the mean and peak throughput of the cluster?
**Why this matters:** For Capture and Replay, the peak throughput of your cluster determines if the proxy can handle traffic without lag. The replayer should process traffic faster than it was initially sent to ensure both clusters remain synchronized, which impacts your migration's efficiency and downtime.

### 5. Provide a breakdown of nodes in the cluster. (e.g., Total nodes, number of coordinating nodes, and number of data nodes.)
**Why this matters:** The deployment of the Traffic Capture Proxy depends on the cluster's node structure. Properly distributing the proxy ensures traffic reaches the target server without disruptions.

### 6. What version of the Lucene index are you currently using?
**Why this matters:** If your migration involves multiple major version hops, you may need to perform index upgrades to avoid data corruption or loss.

### 7. What's the main application of your cluster? (e.g., search, logging, or other)
**Why this matters:** Different applications have different migration needs. For example, logging systems can often be migrated with minimal backfill, whereas search systems with frequent updates require careful synchronization to avoid data loss.

### 8. How much downtime can you afford during the migration?
**Why this matters:** Zero-downtime migrations are possible but come with increased infrastructure costs. Planning for downtime helps optimize the migration approach and resource allocation.

### 9. What's your level of acceptance for discrepancies during the upgrade? For example, if relevancy is re-ordered because the two clusters aren't exactly in sync, is this tolerable?
**Why this matters:** Understanding the tolerance for slight discrepancies between source and target clusters helps in determining acceptable sync delays and minimizes user impact during migration.

### 10. Are there any SLAs in place for downstream users or services?
**Why this matters:** Even small hits to latency, such as a 30ms delay, can impact SLAs. Identifying these ahead of time ensures proper planning for any performance impacts.

### 11. Provide the details of the most recent upgrade, including versions involved. If available, a history of all upgrade paths would be beneficial.
**Why this matters:** A history of upgrades helps identify potential issues like multiple Lucene versions, which can complicate migrations.

### 12. How many client applications connect to the cluster? Are you aware of any potential upgrade compatibility concerns?
**Why this matters:** Client applications may need to be reconfigured during migration. Understanding compatibility concerns helps in planning for smooth client integration post-migration.

### 13. Are you utilizing Kibana or any other visualization tools?
**Why this matters:** Visualization tools like Kibana may be out of scope for a migration, but it is important to account for them to avoid loss of functionality.

### 14. List any plugins in use that will require migration.
**Why this matters:** Not all plugins available on the source cluster may exist on the target. It's important to map functionalities and find replacements for unsupported plugins.

### 15. Is inter-node encryption active within the cluster?
**Why this matters:** If you plan to install the capture proxy on individual coordinator nodes, support for encrypted traffic must be configured properly to avoid any communication issues during migration.

### 16. Do you have data encryption at rest enabled?
**Why this matters:** Migrating clusters with data encryption at rest requires special handling to ensure data security during migration.

### 17. Which authentication and authorization mechanisms are in place?
**Why this matters:** Migration Assistant supports BasicAuth, SigV4, and noauth. Proper configuration of these mechanisms is critical to ensure secure access post-migration.

### 18. Are there schematic diagrams showcasing how Elasticsearch/OpenSearch integrates with your entire system?
**Why this matters:** Diagrams can help identify dependencies and interactions that could be affected by the migration, ensuring a smoother process by addressing potential bottlenecks early.

### 19. Is Logstash or DataPrepper part of your current setup?
**Why this matters:** These tools can affect data flow and performance. Understanding their role helps in ensuring they are correctly configured post-migration.

### 20. Do you possess a dedicated environment for trial upgrades before the production shift? Please outline your typical upgrade process.
**Why this matters:** Trial upgrades can help you identify any issues before they impact production, reducing risks during the actual migration.

### 21. Share any specifics about the requests directed at your cluster that might pose migration challenges (e.g., request format, payload size).
**Why this matters:** Understanding potential challenges helps in configuring the proxy and replayer to handle specific request types and payloads, avoiding bottlenecks.

### 22. Would you be open to a trusted proxy preceding your source cluster, even if it adds a 10-30ms latency?
**Why this matters:** A trusted proxy adds security but also latency. Knowing whether this is acceptable helps in configuring the right balance between performance and security.

### 23. Do clients hit source domains directly or is there a layer of indirection (e.g., Load Balancer)?
**Why this matters:** If a load balancer or other intermediary layer exists, it could affect how traffic is routed during migration. Proper planning ensures smooth transitions for client requests.

### 24. Are retention policies in place? If so, for how long, and is it on all indices?
**Why this matters:** Retention policies can impact how much data needs to be migrated or synchronized, helping optimize the overall migration timeline and cost.

### 25. Do you have the option to rebuild your cluster from source? In other words, is your data stored in some other persistent storage that you can load into a target cluster?
**Why this matters:** Rebuilding from source can reduce downtime and migration complexity by allowing for parallel setup of the target cluster.

### 26. What are the transactions per second? How about indices per second, queries per second?
**Why this matters:** Understanding transaction and query load helps in configuring the migration tools to handle peak loads efficiently, minimizing performance impacts during migration.

### 27. Do source documents contain a _source field?
**Why this matters:** Tools that need to rebuild an index, such as RFS, cannot operate if the _source field is absent. This affects the feasibility of certain migration approaches.