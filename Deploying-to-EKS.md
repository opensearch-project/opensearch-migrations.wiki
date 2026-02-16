<!-- Document: Guide -->
# Deploying to EKS

This guide covers deploying Migration Assistant to Amazon Elastic Kubernetes Service (EKS) using CloudFormation and the bootstrap script.

For generic Kubernetes deployment, see [[Deploying to Kubernetes]].

## Prerequisites

Before deploying Migration Assistant to EKS, ensure you have:

- **AWS account** with appropriate permissions
- **One of the following**:
  - **AWS CloudShell** (recommended) - provides a pre-configured terminal environment
  - **Local terminal** with AWS CLI 2.x and kubectl installed, configured with the same credentials and region used for deployment

## Deployment options

Migration Assistant on EKS can be deployed using CloudFormation with two VPC options:

1. **Create VPC**: Creates a new VPC with all required networking
2. **Import VPC**: Uses an existing VPC (requires proper subnet and security group configuration)

## Installation

### Step 1: Deploy the CloudFormation template

Before deploying, ensure you are logged into the AWS Console with an IAM role that has permissions to deploy CloudFormation stacks in the account where you want to deploy Migration Assistant.

Deploy the Migration Assistant infrastructure using one of the CloudFormation quick-launch links below:

| Deployment Option | Description | Launch Link |
|-------------------|-------------|-------------|
| **Create VPC** | Creates a new VPC with all required networking | [Launch in new VPC](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/new?templateURL=https://solutions-reference.s3.amazonaws.com/migration-assistant-for-amazon-opensearch-service/latest/migration-assistant-for-amazon-opensearch-service-create-vpc-eks.template&redirectId=SolutionWeb) |
| **Import VPC** | Uses an existing VPC (requires proper subnet and security group configuration) | [Launch in existing VPC](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/new?templateURL=https://solutions-reference.s3.amazonaws.com/migration-assistant-for-amazon-opensearch-service/latest/migration-assistant-for-amazon-opensearch-service-import-vpc-eks.template&redirectId=SolutionWeb) |

> **Note**: The links above default to the `us-east-1` region. After clicking a link, update the region in the AWS Console header if you want to deploy in a different region.

Follow the CloudFormation wizard to configure parameters and deploy the stack.

<details>
<summary><strong>Building from source code (advanced)</strong></summary>

If you need to deploy from source code (e.g., for development or customization), you can generate the CloudFormation templates locally:

```bash
# Within the opensearch-migrations repo
cd deployment/migration-assistant-solution
npm install --dev
npx cdk synth "*"
```

This generates the following templates in the `cdk.out` folder:
- `Migration-Assistant-Infra-Create-VPC-eks` - Creates a new VPC
- `Migration-Assistant-Infra-Import-VPC-eks` - Uses an existing VPC

Deploy the template via the AWS CloudFormation Console:
1. Navigate to CloudFormation in the AWS Console
2. Click **Create stack** → **With new resources**
3. Select **Upload a template file**
4. Upload the appropriate template from `cdk.out`
5. Follow the wizard to configure parameters and deploy

</details>

### Step 2: Access AWS CloudShell

Open AWS CloudShell from the AWS Console. This provides a terminal with AWS CLI pre-configured.

> **Alternative**: If you don't have access to CloudShell, you can run the commands from any terminal with the AWS CLI and kubectl installed. Ensure you have the same credentials loaded that you used to deploy the CloudFormation stack, and that your CLI is configured for the same region.

**Note**: See the [Debugging kubectl access](#debugging-kubectl-access) section if you encounter issues performing kubectl commands.

### Step 3: Run the bootstrap script

Download and run the bootstrap script to install Migration Assistant into EKS:

```bash
rm -f aws-bootstrap.sh && rm -rf opensearch-migrations
curl -s -o aws-bootstrap.sh https://raw.githubusercontent.com/opensearch-project/opensearch-migrations/main/deployment/k8s/aws/aws-bootstrap.sh && chmod +x aws-bootstrap.sh
./aws-bootstrap.sh
```

<details>
<summary><strong>Build images from source (optional)</strong></summary>

See [this README](https://github.com/opensearch-project/opensearch-migrations/blob/main/deployment/k8s/aws/README.md) if need to build container images from source (e.g., for development or testing unreleased changes).

</details>

### Step 4: Access the Migration Console

At the completion of the bootstrap script, the Helm chart should be installed and you're ready to start using the Migration Assistant.  You can connect to the Migration Console with these commands.  These commands can be run from the cloudshell or anywhere else that you have credentials loaded and kubectl installed.

```bash
aws eks update-kubeconfig --region <REGION> --name migration-eks-cluster-<STAGE>-<REGION>
kubectl exec -it migration-console-0 -n ma -- /bin/bash
```

The first command above sets a global context for the current user and the second one runs a bash shell on the Migration Console pod.  You should see the following message followed by a prompt.

```
Welcome to the Migration Assistant Console
```

## Next steps

After deploying Migration Assistant on EKS:

1. [[Workflow CLI Overview]] - Learn about the Workflow CLI concepts
2. [[Workflow CLI Getting Started]] - Run your first migration
3. [[Backfill Workflow]] - Configure and execute document backfill

---

## Appendix

The following sections provide additional reference information for troubleshooting and advanced configuration. You can skip these sections during initial setup.

<details>
<summary><strong>IAM and security groups</strong></summary>

### EKS access entries

An EKS access entry links an IAM role to Kubernetes RBAC groups and permissions. Access entries are required to give IAM roles the ability to perform kubectl commands.

**List access entries for your EKS cluster:**

```bash
aws eks list-access-entries --cluster-name migration-eks-cluster-<STAGE>-<REGION>
```

**Get your current IAM identity:**

```bash
aws sts get-caller-identity
```

**Create an access entry for an IAM role:**

```bash
aws eks create-access-entry \
  --cluster-name migration-eks-cluster-<STAGE>-<REGION> \
  --principal-arn arn:aws:iam::<ACCOUNT-ID>:role/<ROLE-NAME> \
  --type STANDARD
```

**Grant EKS Admin permissions to the IAM role:**

```bash
aws eks associate-access-policy \
  --cluster-name migration-eks-cluster-<STAGE>-<REGION> \
  --principal-arn arn:aws:iam::<ACCOUNT-ID>:role/<ROLE-NAME> \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSAdminPolicy \
  --access-scope type=cluster
```

**Configure kubectl for the cluster:**

```bash
aws eks update-kubeconfig --region <REGION> --name migration-eks-cluster-<STAGE>-<REGION>
```

### Required IAM permissions for managing access entries

The IAM role that manages access entries needs the following permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowManageEKSAccessEntries",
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
      "Resource": [
        "arn:aws:eks:<REGION>:<ACCOUNT-ID>:cluster/<CLUSTER-NAME>"
      ]
    }
  ]
}
```

### Pod identity associations

Pod identity associations link IAM roles to Kubernetes service accounts. When a pod identity association exists between an IAM role and a service account, pods using that service account automatically have the IAM role's permissions.

### Security groups

**Cluster security group**: Auto-created by EKS, this unified security group controls communications between the Kubernetes control plane and compute resources. It is applied to:
- All EC2 instances created by EKS
- Network-level access to the EKS API server (when API server endpoint access is private)

**Source/target cluster access**: The source and target OpenSearch/Elasticsearch cluster security groups must allow inbound traffic from the EKS cluster security group to enable Migration Assistant pods to connect.

### Kubernetes API server endpoint access

| Option | Description |
|--------|-------------|
| **Public only** | Anyone can attempt kubectl commands (can be restricted with CIDR range) |
| **Private only** | Requires VPC access to perform kubectl commands |
| **Public and private** | Anyone can attempt kubectl commands; worker node traffic stays within VPC |

For detailed information, see the [AWS documentation on cluster endpoint access](https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html).

</details>

<details>
<summary><strong>Debugging kubectl access</strong></summary>

### General requirements

For any setup:

1. **Access entry required**: An EKS access entry must be created for any IAM role that did not perform the CloudFormation deployment
2. **Security group configuration**: Source and target cluster security groups must allow ingress from the EKS cluster security group

### Public API server endpoint

If the EKS API server endpoint has public access enabled:
- kubectl commands can be performed from anywhere with internet access
- Works with standard CloudShell terminal

### Private API server endpoint

If the EKS API server endpoint only has private access:
- kubectl commands must be performed from within the VPC
- Use CloudShell VPC environment terminal configured with:
  - Same VPC as the EKS cluster
  - EKS cluster security group attached

</details>

<details>
<summary><strong>Finding S3 bucket and snapshot role for AWS managed sources</strong></summary>

When migrating from Amazon OpenSearch Service or Amazon Elasticsearch Service, you need the S3 bucket URI and snapshot role ARN for your workflow configuration.

### Default S3 bucket

The EKS deployment automatically creates an S3 bucket for snapshots with the naming convention:

```
s3://migrations-default-<ACCOUNT_ID>-<STAGE>-<REGION>
```

For example: `s3://migrations-default-123456789012-dev-us-east-1`

### Snapshot role ARN

The CloudFormation stack creates a snapshot role. To find it:

```bash
# Get the MigrationsExportString output from CloudFormation
aws cloudformation describe-stacks \
  --stack-name <YOUR_STACK_NAME> \
  --query "Stacks[0].Outputs[?contains(OutputKey,'MigrationsExportString')].OutputValue" \
  --output text
```

The output contains `SNAPSHOT_ROLE=arn:aws:iam::<ACCOUNT>:role/<CLUSTER_NAME>-snapshot-role`.

Alternatively, find the role directly:

```bash
aws iam list-roles --query "Roles[?contains(RoleName,'snapshot-role')].Arn" --output text
```

### Example configuration for AWS managed source

```yaml
sourceClusters:
  my-source:
    endpoint: "https://my-source-domain.us-east-1.es.amazonaws.com"
    version: "ES 7.10"
    authConfig:
      sigv4:
        region: "us-east-1"
        service: es
    snapshotRepo:
      awsRegion: "us-east-1"
      s3RepoPathUri: "s3://migrations-default-123456789012-dev-us-east-1/snapshots"
      s3RoleArn: "arn:aws:iam::123456789012:role/migration-eks-cluster-dev-us-east-1-snapshot-role"

targetClusters:
  my-target:
    endpoint: "https://my-target-domain.us-east-1.es.amazonaws.com"
    version: "OS 2.11"
    authConfig:
      sigv4:
        region: "us-east-1"
        service: es

migrationConfigs:
  - fromSource: my-source
    toTarget: my-target
    snapshotExtractAndLoadConfigs:
      - snapshotConfig:
          snapshotNameConfig:
            snapshotNamePrefix: "migration"
        createSnapshotConfig: {}
        migrations:
          - metadataMigrationConfig: {}
            documentBackfillConfig: {}
```

</details>

<details>
<summary><strong>Connecting to Amazon OpenSearch Service</strong></summary>

### IAM authentication

For Amazon OpenSearch Service domains with IAM authentication, configure your workflow with SigV4:

```yaml
targetClusters:
  my-aos-target:
    endpoint: https://search-my-domain-xxx.us-east-1.es.amazonaws.com
    version: "2.11"
    authConfig:
      sigv4:
        region: us-east-1
        service: es
```

### Fine-grained access control

If your OpenSearch Service domain uses fine-grained access control, map the Migration Assistant IAM role to an OpenSearch role using the Security API or Dashboards UI.

</details>

<details>
<summary><strong>Reconnecting to the Migration Console</strong></summary>

If you need to reconnect to the Migration Console after the initial setup:

### Step 1: Configure kubectl for your EKS cluster

```bash
aws eks update-kubeconfig --region <REGION> --name migration-eks-cluster-<STAGE>-<REGION>
```

Replace:
- `<REGION>` with your AWS region (e.g., `us-east-1`)
- `<STAGE>` with your deployment stage (e.g., `dev`, `prod`)

Verify the connection:

```bash
kubectl get pods -n ma
```

### Step 2: Connect to the Migration Console pod

```bash
kubectl exec -it migration-console-0 -n ma -- /bin/bash
```

Once connected, you should see the following prompt:

```
Welcome to the Migration Assistant Console
(22:30:20) migration-console (~) ->
```

You'll run all migration commands (configure, submit, status, etc.) from within this pod.

</details>
