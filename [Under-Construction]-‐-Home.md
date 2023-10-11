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
cd TrafficCapture
./gradlew :dockerSolution:composeUp
```
Running this gradle target will build images with specific tools and download other images to generate an end-to-end solution locally. After running you should see the following containers:


| Name                | Accessible Port and Protocol |
|---------------------|:--------------:|
| fetch               | TBD. |
| capture-proxy-es-1  | https://localhost:19200 |
| capture-proxy-es-1  | https://localhost:9200  |
| kafka-1             | localhost:9092  |
| opensearchtarget-1  | https://localhost:29200 |
| trafficcomparator-1 | localhost:9220  |
| zookeeper-1         | localhost:2181  |



### How to deploy to AWS



