<!-- Document: Meta -->
### Migration Guide
* [[Migration Assistant Overview|Home]]
* [[Is Migration Assistant Right for You?|Is-migration-assistant-right-for-you?]]
* [[Existing Data Migration - Quick Start Guide|Existing-Data-Migration---Quick-Start-Guide]]

### Deploying Solution

* [AWS Solutions deployment](https://aws.amazon.com/solutions/implementations/migration-assistant-for-amazon-opensearch-service/) ↗
* [[Configuration Options|Configuration-Options]]
   - A. [[Existing S3 Snapshot Repo Configuration]]
* [[IAM and Security Groups for existing clusters|IAM-and-Security-Groups-for-Existing-Clusters]]

### Accessing Migration Console

* [[Accessing the Migration Console|Accessing-the-Migration-Console]]
* [[Console commands reference|Migration-Console-commands-references]]

### Phases of a Migration

#### 1. Assessment
 - A. [[Understanding Breaking Changes]]
 - B. [[Required Client Changes]]

#### 2. Setup Verification
   - A. [[Snapshot Creation Verification]]
   - B. [[Client Traffic Switchover Verification]]
   - C. [[Traffic Capture Verification]]
   - D. [[System Reset Before Migration]]

#### 3. Metadata
   - A. [[Snapshot Creation]]
   - B. [[Metadata Migration]]

#### 4. Backfill
   - A. [[Capture Proxy Data Replication]] 
   - B. [[Snapshot Creation]]
   - C. [[Backfill Execution]]  
   - D. [[Backfill Result Validation]] 

#### 5. Replay Activation and Validation
   - A. [[Synchronized Cluster Validation]]  
   - B. [[In-flight Validation]]

#### 6. Client Traffic Switchover
   - A. [[Switching Traffic from Source to Target]]

#### 7. Post-Migration Cleanup
   - A. [[Migration Infrastructure Teardown]]

### Other Helpful Pages

* [[Provisioning Source Cluster for Testing]]
* [[Load Sample Data into Source Cluster]]
* [[Migration Timelines]]