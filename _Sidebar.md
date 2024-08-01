### Deploying Solution

[AWS Solutions deployment](https://aws.amazon.com/solutions/implementations/migration-assistant-for-amazon-opensearch-service/)

### Accessing Migration Console

* [Accessing the Migration Console](https://github.com/opensearch-project/opensearch-migrations/wiki/Accessing-the-Migration-Console)
* [Console commands reference](https://github.com/opensearch-project/opensearch-migrations/wiki/Migration-Console-commands-references)

### Phases of a Migrations

# Migration Process Outline

## 1. Assessment
   - **Breaking Change Analysis**
   - **Migration Scope Definition**
     - **Gap Mitigation Plan**
## 2. Setup Verification
   - **Proxy Function Verification**
     - **Coordinate Node Traffic Verification**
     - **Passthrough Mode Traffic Check**
     - **Replication Mode Traffic Check**
     - **Target Cluster Client Behavior Check**
   - **Backfill Operation Verification**
   - **Metadata Migration Capability**
   - **Replay**

## 3. System Reset
   - **Proxy Reset to Passthrough Mode**
   - **Target System Reset**
   - **Kafka Reset**
   - **Replayer Stoppage**

## 4. Backfill
   - **Proxy Passthrough to Capture**
   - **Metadata Migration Execution**
   - **Backfill Execution**
   - **Backfill Result Validation**
   - **Proxy Verification**


## 5. Replay Activation
   - **Catch-up Mode Initiation**

## 6. Synchronization and Validation
   - **Synchronized Cluster Validation**
   - **In-flight Validation**

## 7. Client Traffic Switchover
 
## 8. Post-Migration Cleanup
   - Conduct cleanup operations post-migration.


### Other Helpful Pages

* [Loading Sample Data into Source](https://github.com/opensearch-project/opensearch-migrations/wiki/Load-sample-data-into-your-Source-Cluster)


