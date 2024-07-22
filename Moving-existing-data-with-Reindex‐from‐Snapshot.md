## What is Reindex-from-Snapshot?

Reindex-from-Snapshot (RFS) is a novel solution for migrating documents from one Elasticsearch/OpenSearch cluster to another.  The premise of RFS is that we can take a snapshot of a source cluster then have a separate process (or processes) parse the snapshot to extract the documents and metadata and reindex them on the target cluster without having to involve the source cluster again after the snapshot is finished.  The format of Elasticsearch/OpenSearch indices is such that each shard of each index can be parsed, extracted, and  independently, meaning the work can be fanned out at the shard level.  

This approach improves the migration experience by:
* Removing load from the source cluster during backfill migration after the source cluster snapshot is taken
* Enabling “hopping” across multiple major versions without having to pass through the intermediate versions
* Creating a migration path from post-fork versions of Elasticsearch to OpenSearch
* Increasing the speed of backfill migration by parallelizing work at the shard level
* Making pausing/resuming a migration trivial

You can gain more context on the problem it solves by looking at [this RFC](https://github.com/opensearch-project/OpenSearch/issues/12667) and [this design doc](https://github.com/opensearch-project/opensearch-migrations/blob/main/RFS/docs/DESIGN.md).

