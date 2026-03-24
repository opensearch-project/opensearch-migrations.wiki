# Deploying to EKS

This guide covers deploying Migration Assistant to Amazon Elastic Kubernetes Service (EKS) using CloudFormation and the bootstrap script.

For generic Kubernetes deployment, see [[Deploying to Kubernetes]].

## Prerequisites

- **AWS account** with appropriate permissions
- **One of the following**:
  - **AWS CloudShell** (recommended) — pre-configured terminal environment
  - **Local terminal** with AWS CLI 2.x and kubectl installed

## Understanding STAGE

Throughout this guide, `<STAGE>` refers to a user-chosen deployment label (e.g., `dev`, `staging`, `prod`). This label:
- Distinguishes multiple deployments in the same account/region
- Appears in resource names: `migration-eks-cluster-<STAGE>-<REGION>`
- Is set via the `--stage` flag in the bootstrap script (defaults to `dev`)

Choose a stage name that reflects your environment purpose.

## Installation

### Step 1: Access AWS CloudShell

Open AWS CloudShell from the AWS Console using the account and identity for the deployment.

> **Alternative**: Run from any terminal with AWS CLI and kubectl installed with credentials loaded.

### Step 2: Run the bootstrap script

Download and run the bootstrap script from the latest release:

```bash
rm -f aws-bootstrap.sh && rm -rf opensearch-migrations
curl -sL -o aws-bootstrap.sh "https://github.com/opensearch-project/opensearch-migrations/releases/latest/download/aws-bootstrap.sh" && chmod +x aws-bootstrap.sh
```

<details>
<summary><strong>Download from a specific branch</strong></summary>

To use the bootstrap script from a specific branch (e.g. for testing unreleased changes):

```bash
rm -f aws-bootstrap.sh && rm -rf opensearch-migrations
BRANCH="main"
curl -sL -o aws-bootstrap.sh "https://raw.githubusercontent.com/opensearch-project/opensearch-migrations/${BRANCH}/deployment/k8s/aws/aws-bootstrap.sh" && chmod +x aws-bootstrap.sh
```

Replace `main` with the desired branch name.

</details>

The script deploys an EKS cluster via CloudFormation, installs the Helm chart, and configures CloudWatch dashboards.

```bash
./aws-bootstrap.sh --help
```

Shows available options including:
- `--deploy-create-vpc-cfn` — Create a new VPC
- `--deploy-import-vpc-cfn` — Use an existing VPC
- `--stage <name>` — Set the deployment stage label

The script prompts for any required values (VPC IDs, subnet IDs, etc.) if not provided.

<details>
<summary><strong>CloudFormation templates</strong></summary>

Two templates are available:
- **Create VPC**: Creates a new VPC with all required networking
- **Import VPC**: Uses an existing VPC (requires proper subnet and security group configuration)

If deploying CloudFormation manually via the AWS Console, use `--skip-cfn-deploy` when running the bootstrap script.
</details>

<details>
<summary><strong>Building from source (advanced)</strong></summary>

For development or customization:

```bash
git clone https://github.com/opensearch-project/opensearch-migrations
./opensearch-migrations/deployment/k8s/aws/aws-bootstrap.sh --deploy-create-vpc-cfn --stack-name STACK_NAME --build-cfn --build-images --build-chart-and-dashboards
```

See the [deployment README](https://github.com/opensearch-project/opensearch-migrations/blob/main/deployment/k8s/aws/README.md) for details.
</details>

### Step 3: Verify deployment

After the bootstrap script completes, verify the deployment is healthy:

```bash
aws eks update-kubeconfig --region <REGION> --name migration-eks-cluster-<STAGE>-<REGION>
kubectl get pods -n ma
```

Expected output for a healthy deployment:

```
NAME                                    READY   STATUS    RESTARTS   AGE
argo-workflows-server-xxxxxxxxx-xxxxx   1/1     Running   0          5m
argo-workflows-workflow-controller-xx   1/1     Running   0          5m
migration-console-0                     1/1     Running   0          5m
```

All pods should show `Running` status with `READY` showing full readiness (e.g., `1/1`).

### Step 4: Access the Migration Console

```bash
kubectl exec -it migration-console-0 -n ma -- /bin/bash
```

You should see:

```
Welcome to the Migration Assistant Console
```

### Error recovery: Bootstrap failures

If the bootstrap script fails:

1. **Check CloudFormation status**:
   ```bash
   aws cloudformation describe-stacks --stack-name <STACK_NAME> --query "Stacks[0].StackStatus"
   ```

2. **For partial failures** (stack in `ROLLBACK_COMPLETE` or `CREATE_FAILED`):
   ```bash
   aws cloudformation delete-stack --stack-name <STACK_NAME>
   aws cloudformation wait stack-delete-complete --stack-name <STACK_NAME>
   ```
   Then re-run the bootstrap script.

3. **For Helm failures** (CloudFormation succeeded but Helm failed):
   ```bash
   # Re-run bootstrap with --skip-cfn-deploy to retry only the Helm installation
   ./aws-bootstrap.sh --skip-cfn-deploy --stage <STAGE>
   ```

4. **Check pod logs** if pods aren't starting:
   ```bash
   kubectl describe pod <pod-name> -n ma
   kubectl logs <pod-name> -n ma
   ```

---

## Post-Deployment: Snapshot Configuration

When migrating from Amazon OpenSearch Service or Amazon Elasticsearch Service, you need the S3 bucket URI and snapshot role ARN for your workflow configuration.

### Default S3 bucket

The EKS deployment automatically creates an S3 bucket:

```
s3://migrations-default-<ACCOUNT_ID>-<STAGE>-<REGION>
```

Example: `s3://migrations-default-123456789012-dev-us-east-1`

### Snapshot role ARN

Find the snapshot role created by CloudFormation:

```bash
aws cloudformation describe-stacks \
  --stack-name <YOUR_STACK_NAME> \
  --query "Stacks[0].Outputs[?contains(OutputKey,'MigrationsExportString')].OutputValue" \
  --output text
```

The output contains `SNAPSHOT_ROLE=arn:aws:iam::<ACCOUNT>:role/<CLUSTER_NAME>-snapshot-role`.

Alternatively:

```bash
aws iam list-roles --query "Roles[?contains(RoleName,'snapshot-role')].Arn" --output text
```

### Using these values

When configuring your migration, use these values in the source cluster's snapshot repository configuration. Run `workflow configure sample` on the Migration Console to see the exact schema for your installed version — the sample includes fields for S3 bucket URI and snapshot role ARN with inline documentation.

---

## Next steps

1. [[Workflow CLI Overview]] — Learn about the Workflow CLI concepts
2. [[Workflow CLI Getting Started]] — Run your first migration
3. [[Backfill Workflow]] — Configure and execute document backfill

---

## Appendix

<details>
<summary><strong>IAM and security groups</strong></summary>

### EKS access entries

An EKS access entry links an IAM role to Kubernetes RBAC permissions. Required for any IAM role that did not perform the CloudFormation deployment.

**List access entries:**

```bash
aws eks list-access-entries --cluster-name migration-eks-cluster-<STAGE>-<REGION>
```

**Get your current IAM identity:**

```bash
aws sts get-caller-identity
```

**Create an access entry:**

```bash
aws eks create-access-entry \
  --cluster-name migration-eks-cluster-<STAGE>-<REGION> \
  --principal-arn arn:aws:iam::<ACCOUNT-ID>:role/<ROLE-NAME> \
  --type STANDARD
```

**Grant admin permissions:**

```bash
aws eks associate-access-policy \
  --cluster-name migration-eks-cluster-<STAGE>-<REGION> \
  --principal-arn arn:aws:iam::<ACCOUNT-ID>:role/<ROLE-NAME> \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSAdminPolicy \
  --access-scope type=cluster
```

### Required IAM permissions for managing access entries

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "eks:CreateAccessEntry",
        "eks:DeleteAccessEntry",
        "eks:AssociateAccessPolicy",
        "eks:DisassociateAccessPolicy",
        "eks:ListAccessEntries",
        "eks:DescribeAccessEntry",
        "eks:ListAssociatedAccessPolicies",
        "eks:ListClusters",
        "eks:DescribeCluster"
      ],
      "Resource": ["arn:aws:eks:<REGION>:<ACCOUNT-ID>:cluster/<CLUSTER-NAME>"]
    }
  ]
}
```

### Security groups

- **Cluster security group**: Auto-created by EKS, controls communication between control plane and compute resources
- **Source/target cluster access**: Security groups must allow inbound traffic from the EKS cluster security group

### Kubernetes API server endpoint access

| Option | Description |
|--------|-------------|
| Public only | kubectl from anywhere (can restrict with CIDR) |
| Private only | Requires VPC access for kubectl |
| Public and private | kubectl from anywhere; worker traffic stays in VPC |

See [AWS documentation on cluster endpoint access](https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html).

</details>

<details>
<summary><strong>Debugging kubectl access</strong></summary>

### General requirements

1. **Access entry required**: For any IAM role that did not perform the CloudFormation deployment
2. **Security group configuration**: Source and target cluster security groups must allow ingress from the EKS cluster security group

### Public API server endpoint

kubectl commands can be performed from anywhere with internet access.

### Private API server endpoint

kubectl commands must be performed from within the VPC. Use CloudShell VPC environment configured with:
- Same VPC as the EKS cluster
- EKS cluster security group attached

</details>

<details>
<summary><strong>Reconnecting to the Migration Console</strong></summary>

```bash
aws eks update-kubeconfig --region <REGION> --name migration-eks-cluster-<STAGE>-<REGION>
kubectl get pods -n ma
kubectl exec -it migration-console-0 -n ma -- /bin/bash
```

</details>

<details>
<summary><strong>Connecting to Amazon OpenSearch Service</strong></summary>

For Amazon OpenSearch Service domains with IAM authentication, configure SigV4 auth in your workflow configuration. Run `workflow configure sample` to see the exact schema.

If your domain uses fine-grained access control, map the Migration Assistant IAM role to an OpenSearch role using the Security API or Dashboards UI.

</details>
