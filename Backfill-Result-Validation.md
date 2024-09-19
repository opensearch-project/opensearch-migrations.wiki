<!-- Document: Topic -->
### Verifying the document migration

Before examining the contents of the Target Cluster, it is recommended to run a `_refresh` ([docs here](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/indices-refresh.html)) and `_flush` ([docs here](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/indices-flush.html)) on the Target.  This will help ensure that the contents of the Cluster will be accurate portrayed.

You can check the contents of the Target Cluster after the migration using the Console CLI:

```
console clusters cat-indices
```

This will display the number of documents on each of the indices on the Target Cluster.  It is further recommended to run some queries against the Target Cluster that mimic your production workflow and closely examine the results returned.

### Troubleshooting

### Related Links

### How to Contribute

owner: @chelma