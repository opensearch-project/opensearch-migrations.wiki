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

--- WIP ---
This document lays out the options for ...

Notice that each of these migrations may be dependent upon either a snapshot or capture proxy. Also note that other than the snapshot/proxy prerequisite, each of these three migrations are independent of each other.

### Metadata Migration Options

### Document Migration Options
| Name                              | Example                                                              | Description                                                                                                                              |
|-----------------------------------|----------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------|
| reindexFromSnapshotServiceEnabled | true                                                                 | Create resources for deploying and configuring the RFS ECS service                                                                       |
| reindexFromSnapshotExtraArgs      | "--target-aws-region us-east-1 --target-aws-service-signing-name es" | Extra arguments to provide to the Document Migration command with space separation. See RFS Extra Arguments below for available options. Boolean negation is used, so --no-insecure can be passed to remove the --insecure flag if present. |
| sourceClusterEndpoint             | `"https://source-cluster.elb.us-east-1.endpoint.com"`                | The endpoint for the source cluster from which RFS will take a snapshot                                                                  |

| Argument                          | Description                                                                                                                                             |
|-----------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------|
| --snapshot-name                   | The name of the snapshot to migrate                                                                                                                     |
| --snapshot-local-dir              | The absolute path to the directory on local disk where the snapshot exists                                                                              |
| --s3-local-dir                    | The absolute path to the directory on local disk to download S3 files to                                                                                |
| --s3-repo-uri                     | The S3 URI of the snapshot repo, like: s3://my-bucket/dir1/dir2                                                                                         |
| --s3-region                       | The AWS Region the S3 bucket is in, like: us-east-2                                                                                                     |
| --lucene-dir                      | The absolute path to the directory where we'll put the Lucene docs                                                                                      |
| --index-allowlist                 | The list of index names to migrate (e.g. 'logs_2024_01, logs_2024_02')                                                                                  |
| --max-shard-size-bytes            | The maximum shard size in bytes to allow when performing the document migration                                                                         |
| --max-initial-lease-duration      | The maximum time for the first attempt to migrate a shard's documents                                                                                   |
| --otel-collector-endpoint         | The endpoint (host:port) for the OpenTelemetry Collector to which metrics logs should be forwarded                                                      |
| --target-host                     | The target host and port (e.g. http://localhost:9200)                                                                                                   |
| --target-username                 | The username for target cluster authentication                                                                                                          |
| --target-password                 | The password for target cluster authentication                                                                                                          |
| --target-aws-region               | The AWS region for the target cluster. Required if using SigV4 authentication                                                                           |
| --target-aws-service-signing-name | The AWS service signing name (e.g. 'es' for Amazon OpenSearch Service, 'aoss' for Amazon OpenSearch Serverless). Required if using SigV4 authentication |
| --target-insecure                 | Flag to allow untrusted SSL certificates for target cluster                                                                                             |

### Live Traffic Replication Options <TODO>
| Name                                 | Example                                                                                | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|--------------------------------------|----------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| trafficReplayerServiceEnabled        | true                                                                                   | Enable deploying the given service, via a new CloudFormation stack                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| trafficReplayerGroupId               | "logging-group-default"                                                                | The Kafka consumer group ID the Replayer will use, if not specified a default ID will be used                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| trafficReplayerUserAgentSuffix       | "AWS/test/v1.0.0"                                                                      | A custom user agent that will be provided to the Replayer using the `--user-agent` flag. This will append the provided user agent to any existing user agents when requests are made to the target cluster. This setting could also be specified with the `trafficReplayerExtraArgs` option                                                                                                                                                                                                                                                                                                                                        |
| trafficReplayerMaxUptime             | "P1D"                                                                                  | The maximum uptime for the Traffic Replayer service, specified in ISO 8601 duration format. This controls how long the Traffic Replayer will run before automatically shutting down. Example values: "PT1H" (hourly), "P1D" (daily). When this duration is reached, ECS will initiate the startup of a new Traffic Replayer task to ensure continuous operation. This mechanism ensures that the Traffic Replayer service can manage its resources effectively and prevent issues associated with long running processes. Set to the greater of the given value 5 minutes. When not specified, the replayer will run continuously. |
| trafficReplayerExtraArgs             | "--sigv4-auth-header-service-region es,us-east-1 --speedup-factor 5"                   | Extra arguments to provide to the Replayer command. This includes auth header options and other parameters supported by the [Traffic Replayer](../../../TrafficCapture/trafficReplayer/src/main/java/org/opensearch/migrations/replay/TrafficReplayer.java).                                                                                                                                                                                                                                                                                                                                                                       |

For a complete list of options, please refer to opensearch-migrations [options.md](https://github.com/opensearch-project/opensearch-migrations/blob/main/deployment/cdk/opensearch-service-migration/options.md)