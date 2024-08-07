### Migration Guide
* [Where to Begin](https://github.com/opensearch-project/opensearch-migrations/wiki/Where-to-Begin) 
* [Migration Assistant Overview](https://github.com/opensearch-project/opensearch-migrations/wiki)

### Deploying Solution

* [AWS Solutions deployment](https://aws.amazon.com/solutions/implementations/migration-assistant-for-amazon-opensearch-service/) (External Link)
* [Configuration Options](https://github.com/opensearch-project/opensearch-migrations/wiki/Configuration-Options)

### Accessing Migration Console

* [Accessing the Migration Console](https://github.com/opensearch-project/opensearch-migrations/wiki/Accessing-the-Migration-Console)
* [Console commands reference](https://github.com/opensearch-project/opensearch-migrations/wiki/Migration-Console-commands-references)


### Phases of a Migration

#### 1. Assessment
 - A. [Understanding Breaking Changes](https://github.com/opensearch-project/opensearch-migrations/wiki/Understanding-breaking-changes)
 - B. [Required Client Changes](https://github.com/opensearch-project/opensearch-migrations/wiki/Required-Client-Changes)

#### 2. Setup Verification
   - A. [Snapshot Creation Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Snapshot-Creation-Verification)
   - A. [Metadata Migration Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Metadata-Migration-Verification)
   - A. [Client Traffic Switchover Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Client-Traffic-Switchover-Verification)
   - A. [Capture Proxy Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Traffic-Capture-Proxy-Verification)
   - A. [Replay Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Replay-Verification)  
   - A. [Reindex-from-Snapshot Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Backfill-Reindex%E2%80%90from%E2%80%90Snapshot-Verification)
   - A. [System Reset Before Migration](https://github.com/opensearch-project/opensearch-migrations/wiki/System-Reset-Before-Migration)

#### 3. Backfill
   - A. [Capture Proxy Data Replication](https://github.com/opensearch-project/opensearch-migrations/wiki/Capture-Proxy-Data-Replication) 
   - B. [Snapshot Creation](https://github.com/opensearch-project/opensearch-migrations/wiki/Snapshot-Creation)
   - C. [Metadata Migration](https://github.com/opensearch-project/opensearch-migrations/wiki/Metadata-Migration)
   - D. [Backfill Execution](https://github.com/opensearch-project/opensearch-migrations/wiki/Migrate-Existing-Data-from-Source-Cluster)  
   - E. [Backfill Result Validation](https://github.com/opensearch-project/opensearch-migrations/wiki/Backfill-Result-Validation) 

#### 4. Replay Activation and Validation
   - A. [Catch-up Mode Initiation](https://github.com/opensearch-project/opensearch-migrations/wiki/Catch%E2%80%90up-Mode-Initiation)  
   - B. [Synchronized Cluster Validation](https://github.com/opensearch-project/opensearch-migrations/wiki/Synchronized-Cluster-Validation)  
   - C. [In-flight Validation](https://github.com/opensearch-project/opensearch-migrations/wiki/In%E2%80%90flight-Validation)

#### 5. Client Traffic Switchover
   - A. [Switching Traffic from Source to Target](https://github.com/opensearch-project/opensearch-migrations/wiki/Switching-Traffic-from-Source-to-Target)

#### 6. Post-Migration Cleanup
   - B. [Migration Infrastructure Teardown](https://github.com/opensearch-project/opensearch-migrations/wiki/Migration-Infrastructure-Teardown)


### Other Helpful Pages

* [Provisioning Source Cluster for Testing](https://github.com/opensearch-project/opensearch-migrations/wiki/Provisioning-Source-Cluster-for-Testing)

* [Loading Sample Data into Source](https://github.com/opensearch-project/opensearch-migrations/wiki/Load-sample-data-into-your-Source-Cluster)

* Migration Integration Tests

* Project Contribution Interests


