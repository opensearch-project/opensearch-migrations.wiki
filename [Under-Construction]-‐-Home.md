OpenSearch Migrations is used to facilitate migrations to OpenSearch, upgrades to newer versions of OpenSearch, and optimizing a cluster based on traffic patterns. This package can help you can set up a proof-of-concept environment locally using Docker containers or deploy to AWS using a one-click deployment script. This empowers you to fine-tune cluster configurations and manage workloads more effectively before migration.

## Getting Started
### Build and Deploy Requirements
This solution may work with other versions of the libraries below but it has been tested with the following:
 - Java 11 (There is a restriction so that the solution will not build with other verions)
 - Gradle 8
 - Python 3 (for experimental tooling and results comparisons)
 - AWS Cloud Development Kit (CDK) 2.84 (for AWS deployments)
 - Docker version 4.12.0, Engine 20.10.17, Compose v2.10.2

### How to deploy locally with Docker

From the root the opensearch-migrations repo or downloaded package, run the following:
```
cd TrafficCapture # TODO - Make target accessible from home directory so cd is not needed.
./gradlew :dockerSolution:composeUp
```
Running this gradle target will build images with specific tools and download other images to generate an end-to-end solution locally. After running you should see the following containers:


|Name|Description|How to access|
|----|-----------|:--------------:|
|migration-console|A container that contains command-line tools used to facilitate a migration|command line drive|
|fetch|TODO|
|capture-proxy-es (Source cluster proxy)|The Traffic Capture Proxy Server acts as a middleman, capturing traffic going to a source, which can then be used by the Traffic Replayer.|https://localhost:19200|
|capture-proxy-es (Elasticsearch)|http://localhost:9200|
|replayer|The Traffic Replayer consumes streams of IP packets that were previously recorded by the Traffic Capture Proxy Server and replays the requests to another HTTP server, recording the packet traffic of the new interactions|Pulls from Kafka and Pushes to Target|
|kafka|localhost:9092|
|opensearchtarget| https://localhost:29200 |
|trafficcomparator| localhost:9220  |
|zookeeper| localhost:2181  |



### How to deploy to AWS



