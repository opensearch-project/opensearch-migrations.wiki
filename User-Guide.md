Follow the steps below for an outline of how to perform a migration using the Migration Assistant.

# Deploying the Migration Assistant

The Migration Assistant controls, monitors, processes and verifies a migration.  This process requires infrastructure that can be removed after a migration has completed.  See the following options for deployment./ 

* [AWS Solutions deployment](https://aws.amazon.com/solutions/implementations/migration-assistant-for-amazon-opensearch-service/) [Recommended]
* [Manual CDK deployment](https://github.com/opensearch-project/opensearch-migrations/wiki/1.-Build-and-Deploy-to-AWS)

# Data Migration

With the infrastructure deploy there are two paths for migration to the new cluster, existing and live data migration.

## Migration console

To control the migration process a console environment is deployed with the Migration Assistant.  Through the command line interface the migration process is controlled.

- [Accessing the Migration Console](https://github.com/opensearch-project/opensearch-migrations/wiki/Accessing-the-Migration-Console)
- [Console commands reference](https://github.com/opensearch-project/opensearch-migrations/wiki/Migration-Console-commands-references)

## Existing data

Existing data requires selecting the data to be migrated from the source and applying it on the target, see detailed steps below.

* [Migrate Existing Data from Source Cluster](https://github.com/opensearch-project/opensearch-migrations/wiki/3.-Migrate-Existing-Data-from-Source-Cluster)

## Live Data

Live data migration requires adjustment to the network traffic configuration to the source cluster.  After the capture proxy is collecting data the live migrate can start replaying the traffic against the new cluster.

#### Steps:
1. [Install Capture Proxy](https://github.com/opensearch-project/opensearch-migrations/wiki/2.-Install-Capture-Proxy)
1. [Migrate Live Data with the Traffic Replayer](https://github.com/opensearch-project/opensearch-migrations/wiki/4.-Migrate-Live-Data-with-the-Traffic-Replayer) 

# Additional Resources

These pages offer addition resources for use when working with the Migration Assistant:

* [How to load sample data into a source cluster](https://github.com/opensearch-project/opensearch-migrations/wiki/Load-sample-data-into-your-Source-Cluster)