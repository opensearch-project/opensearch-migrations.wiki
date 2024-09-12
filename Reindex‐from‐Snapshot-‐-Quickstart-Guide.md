

## Prerequisites and Assumptions
* Source cluster must be deployed with the S3 plugin.
* Target cluster must be deployed.
* A snapshot will be taken and stored in S3 in this guide, and the following assumptions are made about this snapshot:
  * The `_source` flag is enabled on all indices to be migrated.
  * The snapshot includes the global cluster state (`include_global_state` is `true`).
  * Shard sizes up to approximately 80GB are supported. Larger shards will not be able to migrate. If this is a blocker, please consult the migrations team.
* Migration Assistant is installed in the same region and has access to both the source snapshot and target cluster.

---

## Step 1 - Installing Bootstrap EC2 Instance (~10 mins)
1. Log into the target AWS account where you want to deploy the Migration Assistant.
2. Click [here](https://signin.aws.amazon.com/signin?redirect_uri=https%3A%2F%2Fus-east-1.console.aws.amazon.com%2Fcloudformation%2Fhome%3FhashArgs%3D%2523%252Fstacks%252Fnew%253FtemplateURL%253Dhttps%253A%252F%252Fsolutions-reference.s3.amazonaws.com%252Fmigration-assistant-for-amazon-opensearch-service%252Flatest%252Fmigration-assistant-for-amazon-opensearch-service.template%2526redirectId%253DSolutionWeb%26isauthcode%3Dtrue%26oauthStart%3D1726111216442%26region%3Dus-east-1%26state%3DhashArgsFromTB_us-east-1_0ddbd1620f6556df&client_id=arn%3Aaws%3Asignin%3A%3A%3Aconsole%2Fcloudformation&forceMobileApp=0&code_challenge=Fh0nVzbuEtYtLXAU2ff6yjaMCaspSvys59fLdh_YwY8&code_challenge_method=SHA-256) to load the CloudFormation (Cfn) template.
3. Follow the CloudFormation stack wizard:
   * **Stack Name:** `MigrationBootstrap`
   * **Stage Name:** `dev`
   * Hit **Next** on each step, acknowledge on the fourth screen, and hit **Submit**.
4. Verify that the bootstrap stack exists and is set to `CREATE_COMPLETE`. This process takes around 10 minutes.

---

## Step 2 - Setup Bootstrap Instance Access (~5 mins)
1. After deployment, find the EC2 instance ID for the `bootstrap-dev-instance`.
2. Create an IAM policy using the snippet below, replacing `<aws-region>`, `<aws-account>`, and `<ec2-instance-id>`:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "ssm:StartSession",
            "Resource": [
                "arn:aws:ec2:<aws-region>:<aws-account>:instance/<ec2-instance-id>",
                "arn:aws:ssm:<aws-region>:<aws-account>:document/SSM-<stage>-BootstrapShell"
            ]
        }
    ]
}
```

3. Name the policy, e.g., `SSM-OSMigrationBootstrapAccess`, and create the policy.

---

## Step 3 - Login to Bootstrap and Build (~15 mins)
### Prerequisites:
* AWS CLI and AWS Session Manager Plugin installed.
* AWS credentials configured (`aws configure`).

1. Load AWS credentials into your terminal.
2. Login to the instance using the command below, replacing `<instance-id>` and `<aws-region>`:
```bash
aws ssm start-session --document-name SSM-dev-BootstrapShell --target <instance-id> --region <aws-region>
```
3. Run the following to build:
```bash
./initBootstrap.sh && cd deployment/cdk/opensearch-service-migration
```
4. After a successful build, remember the path for infrastructure deployment in the next step.

---

## Step 4 - Configuring and Deploying for RFS Use Case (~1 hr)
1. Add the target cluster password to AWS Secrets Manager. Copy the secret ARN for deployment.
2. Modify the `cdk.context.json` file on the bootstrap instance with the following template:

```json
{
  "cisco": {
    "vpcId": "<TARGET CLUSTER VPC ID>",
    "vpcSecurityGroupIds": ["<TARGET CLUSTER SECURITY GROUPS>"],
    "targetClusterEndpoint": "<TARGET CLUSTER ENDPOINT>",
    "fineGrainedManagerUserName": "<TARGET CLUSTER USERNAME>",
    "fineGrainedManagerUserSecretManagerKeyARN": "<TARGET CLUSTER PASSWORD SECRET>",
    "sourceClusterEndpoint": "<SOURCE CLUSTER ENDPOINT>",
    "reindexFromSnapshotExtraArgs": "<RFS PARAMETERS>",
    "stage": "dev",
    "otelCollectorEnabled": true,
    "migrationConsoleServiceEnabled": true,
    "reindexFromSnapshotServiceEnabled": true,
    "migrationAssistanceEnabled": true
  }
}
```

3. Bootstrap the account with the following command:
```bash
cdk bootstrap --c contextId=cisco --require-approval never --concurrency 5
```
4. Deploy the stacks:
```bash
cdk deploy "*" --c contextId=cisco --require-approval never --concurrency 3
```
5. Verify that all CloudFormation stacks were installed successfully.

---

## Snapshot Parameters
* If creating a snapshot using migration tooling, these parameters are auto-configured:
```bash
--s3-repo-uri s3://<bucket-name>/<repo> --s3-region <region> --snapshot-name <name>
```

---

## ReindexFromSnapshot Parameters
* Set `<BULK_REQUEST_SIZE>` to `5000` and `<MAX_CONNECTIONS>` to `5`.

---

## Deploying the Migration Assistant for Main Migration
1. Bootstrap the account:
```bash
cdk bootstrap --c contextId=cisco --require-approval never --concurrency 5
```
2. Deploy the stacks when `cdk.context.json` is fully configured:
```bash
cdk deploy "*" --c contextId=cisco --require-approval never --concurrency 3
```

### Stacks Deployed:
* Migration Assistant Network stack
* Reindex From Snapshot stack
* Migration Console stack

---

## Accessing the Migration Console
Run the following command to access the migration console:
```bash
./accessContainer.sh migration-console dev us-east-1
```

---

## Checking Connection to Target Cluster
To verify the connection to the target cluster, run:
```bash
console clusters connection-check
```

### Expected Output:
* **Source Cluster:** Connection failure (if not configured)
* **Target Cluster:** Successfully connected!

---

## Snapshot Settings
Modify the `/etc/migration_services.yaml` file to specify the snapshot:
```yaml
snapshot:
  uri: <S3 URI>
  repo: <repo-name>
```

---

## Metadata Migration
Run the following command to migrate metadata:
```bash
console metadata migrate
```

---

## RFS Document Migration
Start the backfill process:
```bash
console backfill start
```

Scale up the number of workers:
```bash
console backfill scale <NUM_WORKERS>
```

Check the status:
```bash
console backfill status
```

To stop the workers:
```bash
console backfill stop
```

---

## Monitoring
Use the following command for detailed monitoring:
```bash
console backfill status --deep-check
```

### Example Output:
```text
BackfillStatus.RUNNING
Running=9
Pending=1
Desired=10
Shards total: 62
Shards completed: 46
Shards incomplete: 16
Shards in progress: 11
Shards unclaimed: 5
```

Logs and metrics are available in CloudWatch in the OpenSearchMigrations log group.

---

## Finding Failed Documents
Use the following query in CloudWatch Logs Insights to identify failed documents:
```bash
fields @message
| filter @message like "Bulk request succeeded, but some operations failed."
| sort @timestamp desc
| limit 10000
```
