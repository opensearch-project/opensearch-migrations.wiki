### Migration Guide
* [Where to Begin](https://github.com/opensearch-project/opensearch-migrations/wiki/Where-to-Begin) 
* [Migration Assistant Overview](https://github.com/opensearch-project/opensearch-migrations/wiki)

### Deploying Solution

* [AWS Solutions deployment](https://aws.amazon.com/solutions/implementations/migration-assistant-for-amazon-opensearch-service/) (External Link)
* [Configuration Options](https://github.com/opensearch-project/opensearch-migrations/wiki/Configuration-Options)
* [IAM and Security Groups for existing clusters](https://github.com/opensearch-project/opensearch-migrations/wiki/IAM-and-Security-Groups-for-Existing-Clusters)

### Accessing Migration Console

* [Accessing the Migration Console](https://github.com/opensearch-project/opensearch-migrations/wiki/Accessing-the-Migration-Console)
* [Console commands reference](https://github.com/opensearch-project/opensearch-migrations/wiki/Migration-Console-commands-references)


### Phases of a Migration

#### 1. Assessment
 - A. [Understanding Breaking Changes](https://github.com/opensearch-project/opensearch-migrations/wiki/Understanding-breaking-changes)
 - B. [Required Client Changes](https://github.com/opensearch-project/opensearch-migrations/wiki/Required-Client-Changes)

#### 2. Setup Verification
   - A. [Snapshot Creation Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Snapshot-Creation-Verification)
   - B. [Metadata Migration Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Metadata-Migration-Verification)
   - C. [Client Traffic Switchover Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Client-Traffic-Switchover-Verification)
   - D. [Capture Proxy Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Traffic-Capture-Proxy-Verification)
   - E. [Replay Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Replay-Verification)  
   - F. [Reindex-from-Snapshot Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Backfill-Reindex%E2%80%90from%E2%80%90Snapshot-Verification)
   - G. [System Reset Before Migration](https://github.com/opensearch-project/opensearch-migrations/wiki/System-Reset-Before-Migration)

#### 3. Metadata
   - A. [Metadata Migration](https://github.com/opensearch-project/opensearch-migrations/wiki/Metadata-Migration)
   - B. [Metadata Validation](https://github.com/opensearch-project/opensearch-migrations/wiki/Metadata-Validation)

#### 4. Backfill
   - A. [Capture Proxy Data Replication](https://github.com/opensearch-project/opensearch-migrations/wiki/Capture-Proxy-Data-Replication) 
   - B. [Snapshot Creation](https://github.com/opensearch-project/opensearch-migrations/wiki/Snapshot-Creation)
   - C. [Backfill Execution](https://github.com/opensearch-project/opensearch-migrations/wiki/Migrate-Existing-Data-from-Source-Cluster)  
   - D. [Backfill Result Validation](https://github.com/opensearch-project/opensearch-migrations/wiki/Backfill-Result-Validation) 

#### 5. Replay Activation and Validation
   - A. [Synchronized Cluster Validation](https://github.com/opensearch-project/opensearch-migrations/wiki/Synchronized-Cluster-Validation)  
   - B. [In-flight Validation](https://github.com/opensearch-project/opensearch-migrations/wiki/In%E2%80%90flight-Validation)

#### 6. Client Traffic Switchover
   - A. [Switching Traffic from Source to Target](https://github.com/opensearch-project/opensearch-migrations/wiki/Switching-Traffic-from-Source-to-Target)

#### 7. Post-Migration Cleanup
   - B. [Migration Infrastructure Teardown](https://github.com/opensearch-project/opensearch-migrations/wiki/Migration-Infrastructure-Teardown)


### Other Helpful Pages

* [Provisioning Source Cluster for Testing](https://github.com/opensearch-project/opensearch-migrations/wiki/Provisioning-Source-Cluster-for-Testing)

* [Loading Sample Data into Source](https://github.com/opensearch-project/opensearch-migrations/wiki/Load-sample-data-into-your-Source-Cluster)

* Migration Integration Tests

* Project Contribution Interests


