### Deploying Solution

* [AWS Solutions deployment](https://aws.amazon.com/solutions/implementations/migration-assistant-for-amazon-opensearch-service/) (External Link)
* [Configuration Options](https://github.com/opensearch-project/opensearch-migrations/wiki/Configuration-Options)

### Accessing Migration Console

* [Accessing the Migration Console](https://github.com/opensearch-project/opensearch-migrations/wiki/Accessing-the-Migration-Console)
* [Console commands reference](https://github.com/opensearch-project/opensearch-migrations/wiki/Migration-Console-commands-references)


### Phases of a Migration

#### 1. Assessment
 - A. [Migration Scope Definition](https://github.com/opensearch-project/opensearch-migrations/wiki/Migration-Scope-Definition)  
 - B. Breaking Change Analysis  


#### 2. Setup Verification
   - A. [Capture Proxy Setup Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Traffic-Capture-Proxy-Setup)  
   - B. [Snapshot Creation Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Snapshot-Creation-Verification)
   - C. [Metadata Migration Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Metadata-Migration-Verification)
   - D. [Reindex-from-Snapshot Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Backfill-Reindex%E2%80%90from%E2%80%90Snapshot-Verification)
   - E. [Replay Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Replay-Verification)
   - F. [Teardown Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Teardown-Verification)

#### 3. System Reset
   - A. [System Reset Before Migration](https://github.com/opensearch-project/opensearch-migrations/wiki/System-Reset-Before-Migration)

#### 4. Backfill
   - A. [Snapshot Creation](https://github.com/opensearch-project/opensearch-migrations/wiki/Snapshot-Creation)
   - A. Capture Proxy Enablement 
   - B. Metadata Migration Execution  
   - C. [Backfill Execution](https://github.com/opensearch-project/opensearch-migrations/wiki/Migrate-Existing-Data-from-Source-Cluster)  
   - D. Backfill Result Validation  

#### 5. Replay Activation and Validation
   - A. Catch-up Mode Initiation  
   - B. Synchronized Cluster Validation  
   - C. In-flight Validation  

#### 6. Client Traffic Switchover
   - A. Switching Traffic from Source to Target

#### 8. Post-Migration Cleanup
   - B. [Migration Infrastructure Teardown](https://github.com/opensearch-project/opensearch-migrations/wiki/Migration-Infrastructure-Teardown)


### Other Helpful Pages
* Limitations

* [Provisioning Source Cluster for Testing](https://github.com/opensearch-project/opensearch-migrations/wiki/Provisioning-Source-Cluster-for-Testing)

* [Loading Sample Data into Source](https://github.com/opensearch-project/opensearch-migrations/wiki/Load-sample-data-into-your-Source-Cluster)

* Migration Integration Tests

* Project Contribution Interests


