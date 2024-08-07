### Assumptions
* The Migration Assistant has been deployed with support for replaying captured traffic (see [trafficReplayerServiceEnabled](../Configuration-Options)).
* The Capture Proxy is capturing traffic, writing it to the Kafka cluster.
* The Target Cluster is running and accepting requests

### Replayer Configurations

[Replayer settings](../Configuration-Options) are configured with the deployment of the Migration Assistant.  

Make sure to set the authentication mode for the replayer so that it works with the target cluster.  See the Limitations below for how this setting will be interpreted for various forms of traffic.

Also of note is the --speedup-factor that is passed via trafficReplayerExtraArgs.  The speedup factor will cause the replayer to speed up wait times between requests.  For example, if requests are sent to the source cluster once a minute and a speedup factor of 2 is used, the replayer will send a request, then the next request 30 seconds after the previous request rather than 60 seconds.  A scale factor of 0.5 would cause the same stream of source requests to be spaced 2 minutes apart.  This value can be used to stress test a cluster and to 'catch up' to real time traffic to prepare for source-target client switchover.

### When to run the Replayer

Upon the initial deployment of the solution, the replayer task isn't running.  After all metadata and documents have been migrated, the user can start the Replayer.  The Replayer should only be started after those other migration processes have finished to guarantee that the most recent changes to the source cluster will also be the latest changes to the target cluster.  Consider the case where a document may have been deleted _after_ a snapshot was made.  If the Replayer has started before the Document Migration has finished, the replayed deletion request may run before the document has been added to the target.  Running the Replayer after everything else guarantees that once the replayed traffic passes the point that any snapshots were performed, the target cluster should be consistent with the source cluster at the time that traffic was captured.

### Using the Replayer

Running/Stopping the replayer is controlled via the `console replay` command.  `console replay start` will start the replayer with the options that were specified at deployment time.  To check if it is running or not, run `console replay status`.  Notice that responses will include the terms "Running", "Pending", and "Desired".  The Running value indicates how many container instances are actively running.  Pending indicates the number of instances that ECS is provisioning.  Pending nodes should transition to Running instances.  Desired will indicate the number of instances that should be running once all hardware has been provisioned and tasks begin.

Notice that the Replayer pulls traffic from Kafka and advances its commit cursor after messages have been committed to the target cluster, making the Replayer resilient to instance failures, providing an "at least once" delivery guarantee.  This guarantee is that requests will be replayed, not that their final result will be successful.  Users will need to observe metrics, tuple output, or use external validation to confirm that the contents of the target cluster are as expected.

Example interactions to manage the Replay are as follows.
```
root@ip-10-0-2-66:~# console replay status
(<ReplayStatus.STOPPED: 4>, 'Running=0\nPending=0\nDesired=0')
```
```
root@ip-10-0-2-66:~# console replay start
Replayer started successfully.
Service migration-dev-traffic-replayer-default set to 1 desired count. Currently 0 running and 0 pending.
```
```
root@ip-10-0-2-66:~# console replay stop
Replayer stopped successfully.
Service migration-dev-traffic-replayer-default set to 0 desired count. Currently 0 running and 0 pending.
```

### Time Scaling

<!-- The Replayer Notice that the period between the beginning of requests is scaled, while still keeping -->

### Limitations



### Troubleshooting

### Related Links

### How to Contribute

owner: gregschohn