<!-- Document: Topic -->
After a migration is complete all resources should be removed except for the target cluster, and optionally your Cloudwatch Logs, and Replayer logs.

> [!IMPORTANT]
If the given `CONTEXT_ID` has created a target cluster Domain and has the retention policy for the OpenSearch Domain set to `DESTROY`, it will remove this resource and all its data when the stack is deleted. In order to retain the Domain on stack deletion the `domainRemovalPolicy` would need to remain at the default value of `RETAIN`.

To remove all the CDK stack(s) which get created during a deployment you can execute a command similar to below within the CDK directory

```
cdk destroy "*" --c contextId=<CONTEXT_ID>
```
Or to remove an individual stack from the deployment we can execute

```
cdk destroy migration-console --c contextId=<CONTEXT_ID>
```

Where `CONTEXT_ID` is the id of the context block to use, see below:

<img width="463" alt="Screenshot 2024-08-12 at 10 00 33 AM" src="https://github.com/user-attachments/assets/d0991189-21b6-47a8-ba94-97699ef75333">
