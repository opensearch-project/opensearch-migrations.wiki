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
   - [ ] [Traffic Capture Proxy Setup Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Traffic-Capture-Proxy-Setup)  
   - [ ] [Snapshot Creation Verification](https://github.com/opensearch-project/opensearch-migrations/wiki/Snapshot-Creation-Verification)
   - [ ] Metadata Migration Verification  
   - [ ] Backfill Operation Verification  
   - [ ] Replay Verification
   - [ ] Cleanup Verification

#### 3. System Reset
   - [ ] Proxy Reset to Passthrough Mode  
   - [ ] Target System Reset  
   - [ ] Kafka Reset  
   - [ ] Replayer Stoppage  

#### 4. Backfill
   - [ ] Proxy Passthrough to Capture  
   - [ ] Metadata Migration Execution  
   - [ ] [Backfill Execution](https://github.com/opensearch-project/opensearch-migrations/wiki/Migrate-Existing-Data-from-Source-Cluster)  
   - [ ] Backfill Result Validation  
   - [ ] Proxy Verification  

#### 5. Replay Activation
   - [ ] Catch-up Mode Initiation  

#### 6. Synchronization and Validation
   - [ ] Synchronized Cluster Validation  
   - [ ] In-flight Validation  

#### 7. Client Traffic Switchover

#### 8. Post-Migration Cleanup
   - [ ] Conduct cleanup operations post-migration.


### Other Helpful Pages
* Limitations

* Source cluster setup for testing

* [Loading Sample Data into Source](https://github.com/opensearch-project/opensearch-migrations/wiki/Load-sample-data-into-your-Source-Cluster)


