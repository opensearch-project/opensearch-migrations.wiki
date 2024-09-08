The Replayer is a long-running process that makes requests to a target cluster so that it can both stay in sync with the source cluster and so that a user can compare the performance between the two clusters.  There are currently two main ways to determine how the target requests are being handled: through logs and through metrics.

Logs are sent to (fill this in)...

A variety of OpenTelemetry metrics are emitted into CloudWatch and traces are sent through AWS X-Ray.  The Replayer emits dozens of types of metrics and traces.  Below are some useful metrics to show how a cluster is doing.

<img width="442" alt="Screenshot 2024-09-06 at 11 06 49 PM" src="https://github.com/user-attachments/assets/679006fc-871d-4d30-942c-2dfd023355fa">

"sourceStatusCode" will have attributes (dimensions) for the HTTP verb (GET, POST, etc) and for the source and target status code families (200-299 are all recorded as 200).  Having different dimensions allows for a quick understanding of why status codes may not be matching (DELETE 200s are now 4xxs, GET 4xx errors are now 5xx errors, etc).  Notice that the extra dimensions are not automatically folded together with CloudWatch, but the greater granularity allows for more precision.

<img width="448" alt="Screenshot 2024-09-06 at 11 06 34 PM" src="https://github.com/user-attachments/assets/83538739-f36e-4382-85ce-d9da3594c758">

lagBetweenSourceAndTargetRequests will show the delay for requests to hit the target cluster.  With a speedup-factor > 1 and a target cluster that can service requests quickly enough, this value should go downward as a replay progresses.  This value will show the "staleness" of the replayed data on the target cluster.

Other statistics that can be tracked include 
* bytesWrittenToTarget and bytesReadFromTarget for the throughput to the cluster.  
* numRetriedRequests shows the number of requests that were retried (due to a worse status-code result than what the source returned)
* (*)Count shows the number of specific events that have completed.  For each of these events, there is also a trace that can be observed in X-Ray.
* (*)Duration shows the duration that each step has taken.  Like all CloudWatch/OpenTelemetry metrics, these will be quantized as histograms.
* (*)ExceptionCount will show the number of exceptions that have occurred for each phase of processing.

Generally, the configuration that pushes logs to CloudWatch may have around a 5 minute visibility lag.

### Limitations

### Troubleshooting

### Related Links

### How to Contribute

owner: @gregschohn