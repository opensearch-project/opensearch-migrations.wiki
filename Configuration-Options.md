TODO: Since there are too many options available in Options.md, this page should document the most likely configurable options to run 3 independent parts of a migration.  

1. metadata migration [from snapshot, see below]
2. document migration [from snapshot, see below]
3. live traffic replication [from proxy, see below]

Notice that each of those may be dependent upon either a snapshot or capture proxy.  Also note that other than the snapshot/proxy prerequisite, each of these three migrations are independent of each other.

1. <strike>MetaMigration Only</strike>
2. <strike>MetaMigration and Backfill Migration</strike>
3. <strike>MetaMigration and Live Migration</strike>

This data will be integrated directly into the implementation guide.

For a more advanced list of options, please refer to [opensearch-migrations options.md](https://github.com/opensearch-project/opensearch-migrations/blob/main/deployment/cdk/opensearch-service-migration/options.md)


Owner: @lewijacn