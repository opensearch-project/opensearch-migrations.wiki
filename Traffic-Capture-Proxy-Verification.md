### Assumptions
- Traffic Capture Proxy deployed in ECS (not within cluster nodes)
- Target Proxy Service is deployed
- Migration Console deployed

### Source Passthrough Mode Validation
The Migrations ALB is deployed with a listener which is able to shift traffic between the source and target clusters through proxy services running. This should start in Source Passthrough mode
1. Within AWS Console, navigate to EC2 > Load Balancers
1. Navigate to MigrationAssistant ALB
1. Examine Listener on port 9200, verify 100% of traffic is directed to Source Proxy
1. Navigate to Migration ECS Cluster in AWS Console
1. Navigate to Target Proxy Service
1. Verify > 0 desired count and running
   * if not, update service to increase to at least 1 and wait for startup
1. Within "Load balancer health" on "Health and Metrics" tab, verify all targets are reporting healthy
    * This means the ALB is able to connect to the target cluster through the target proxy
1. (Reset) Update Target Proxy service desired count back to original value in ECS

### Replication setup and validation
1. Navigate to Migration ECS Cluster in AWS Console
1. Navigate to Capture Proxy Service
1. Verify > 0 desired count and running
   * if not, update service to increase to at least 1 and wait for startup
1. Within "Load balancer health" on "Health and Metrics" tab, verify all targets are reporting healthy
    * This means the ALB is able to connect to the source cluster through the capture proxy
1. Navigate to the Migration Console Terminal
1. Execute `console kafka describe-topic-records`
1. Wait 30 seconds for another elb health check to be recorded 
1. Execute `console kafka describe-topic-records` again, Verify RECORDS increased between runs
1. (Reset) Update Traffic Capture Proxy service desired count back to original value in ECS


### Limitations
* Does not validate clients/upstream network infrastructure has access to Migrations ALB
* If source cluster requires auth, will not be able to verify beyond receiving 401 status code  

### Troubleshooting
* Verify Source Cluster allows traffic ingress from Capture Proxy Security Group
* Navigate to Traffic Capture Proxy ECS Tasks to investigate failing tasks
   * Change "Filter desired status" to "Any desired status" in order to see all tasks and navigate to logs for stopped tasks

### Related Links

* [Traffic Capture Proxy Failure Modes](https://github.com/opensearch-project/opensearch-migrations/blob/main/TrafficCapture/trafficCaptureProxyServer/README.md#failure-modes)

### How to Contribute
Cut a GitHub issue referencing page and assigning to

owner: @AndreKurait