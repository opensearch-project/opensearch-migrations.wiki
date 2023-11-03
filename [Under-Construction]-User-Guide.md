Please keep in mind that this document is still under construction.

The following steps demonstrate how to use the solution to perform a complete migration, including backfill and continuous traffic capture. This method words without disrupting traffic intended for your source cluster by making the following assumptions:

* The proxy can be installed on multiple coordinator nodes in a rolling deployment way. At least one coordinating node has to be enabled at all times
* A “last modified” timestamp field must exist on all migrated documents for optimistic locking. TODO: Specify request format. 

### 1. Prerequisite: Setup proxy on each coordinating node 

To install a capture proxy on a coordinator node, the following needs to happen:

   1-	Reassign the coordinator node’s port to a different port (so that the Capture Proxy can take over that port and start listening on it) 

   2-   Assign the original to the Capture Proxy

   3-	Bind the Capture Proxy to the node’s new port (command?)

   4-	The Capture Proxy will now capture the incoming traffic, store it in kafka and forward it to the coordinator node on it’s new port.

This is the command that runs the Capture Proxy:
`/runJavaWithClasspath.sh org.opensearch.migrations.trafficcapture.proxyserver.CaptureProxy  --kafkaConnection kafka:9092 --destinationUri  https://localhost:19200  --insecureDestination --listenPort 9200 --sslConfigFile /usr/share/elasticsearch/config/proxy_tls.yml`

### 2. Run Index Configuration Migration Tool
Run the following command from the Migration-Console
`python metadata_migration.py -r ~/fetch_migration_logstash/dp_pipeline.yaml`

### 3. Trial Run: Client Requests
Allow traffic intended for your source cluster to be proxied to source and sent to target via Migration Assistant network path (I.e., Capture Proxy, MSK, Replayer, and Target). Verify HTTP requests to the Target cluster are returning expected reponses. TODO: Mikayla needs to specify how to verify.

### 4. Begin Migration – Suspend Replayer Container
From the AWS console, go to Amazon Elastic Container Service, then open your respective migration cluster, open the Tasks tab. Stop the “migration-{stage}-traffic-replayer”.

### 5. Reset Kafka
From the migration console, run the following commands from “kafka/bin directory”

   1- List Kafka topics
     `./kafka-topics.sh --bootstrap-server "$MIGRATION_KAFKA_BROKER_ENDPOINTS" –list --command-config ../../aws/msk-iam-auth.properties`

   2- Delete the topic listed in the previous command
      `./kafka-topics.sh --bootstrap-server "$MIGRATION_KAFKA_BROKER_ENDPOINTS" --delete --topic <TOPIC_NAME_HERE> --command-config ../../aws/msk-iam-auth.properties`
Question for Greg and Tanner: How does the proxy handle Kafka reset
### 6. Complete Historical Backfill using Data Prepper
TODO: Kartik/ Brian
### 7. Start Replayer
From the AWS console, go to Amazon Elastic Container Service, then open your respective migration cluster, open the Tasks tab. Start the “migration-{stage}-traffic-replayer”.

### 8. Verify Results
TODO: Mikayla
### 9. Remove Migration Assistant Cloud Formation Stacks
Refer to the “Uninstall the solution” section of this guide.
