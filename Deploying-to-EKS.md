<!-- Document: Guide -->
# Deploying to EKS

This guide covers deploying Migration Assistant to Amazon Elastic Kubernetes Service (EKS) with AWS-specific integrations including IAM roles for service accounts (IRSA) and native S3 snapshot storage.

For generic Kubernetes deployment, see [[Deploying to Kubernetes]].

## Prerequisites

Before deploying Migration Assistant to EKS, ensure you have:

- **AWS account** with appropriate permissions
- **eksctl**: Version 0.150.0 or later
- **kubectl**: Configured for your EKS cluster
- **Helm**: Version 3.x installed
- **AWS CLI**: Version 2.x configured with credentials

### Required AWS permissions

Your AWS user/role needs permissions to:

- Create and manage EKS clusters
- Create IAM roles and policies
- Create and manage S3 buckets
- Create VPC resources (if creating a new cluster)

## EKS cluster setup

### Option 1: Create a new EKS cluster

Create a cluster with eksctl:

```bash
eksctl create cluster \
  --name migration-assistant \
  --region us-east-1 \
  --version 1.28 \
  --nodegroup-name workers \
  --node-type m5.xlarge \
  --nodes 3 \
  --nodes-min 2 \
  --nodes-max 5 \
  --with-oidc
```

**Note**: The `--with-oidc` flag is required for IAM roles for service accounts (IRSA).

### Option 2: Use an existing EKS cluster

If using an existing cluster, ensure OIDC is enabled:

```bash
# Check if OIDC provider exists
aws eks describe-cluster --name <cluster-name> --query "cluster.identity.oidc.issuer" --output text

# If not enabled, associate OIDC provider
eksctl utils associate-iam-oidc-provider --cluster <cluster-name> --approve
```

## IAM configuration

### Create S3 bucket for snapshots

```bash
aws s3 mb s3://migration-assistant-snapshots-<account-id> --region us-east-1
```

### Create IAM policy for Migration Assistant

Create a policy file `migration-assistant-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
      "Resource": [
        "arn:aws:s3:::migration-assistant-snapshots-<account-id>",
        "arn:aws:s3:::migration-assistant-snapshots-<account-id>/*"
      ]
    }
  ]
}
```

Create the policy:

```bash
aws iam create-policy \
  --policy-name MigrationAssistantPolicy \
  --policy-document file://migration-assistant-policy.json
```

### Create IAM role for service account

```bash
eksctl create iamserviceaccount \
  --name migration-assistant-sa \
  --namespace migration-assistant \
  --cluster migration-assistant \
  --attach-policy-arn arn:aws:iam::<account-id>:policy/MigrationAssistantPolicy \
  --approve \
  --override-existing-serviceaccounts
```

## Installation

### Step 1: Add the Helm repository

```bash
helm repo add opensearch-migrations https://opensearch-project.github.io/opensearch-migrations/charts
helm repo update
```

### Step 2: Create namespace

```bash
kubectl create namespace migration-assistant
```

### Step 3: Configure values for EKS

Create a `values-eks.yaml` file:

```yaml
# values-eks.yaml
global:
  namespace: migration-assistant
  # Use the IRSA service account
  serviceAccount:
    name: migration-assistant-sa
    create: false  # Already created by eksctl

# Migration console configuration
migrationConsole:
  enabled: true
  replicas: 1
  serviceAccount:
    name: migration-assistant-sa
  resources:
    requests:
      cpu: "500m"
      memory: "512Mi"
    limits:
      cpu: "2"
      memory: "2Gi"

# Argo Workflows configuration
argoWorkflows:
  enabled: true
  controller:
    replicas: 1
    serviceAccount:
      name: migration-assistant-sa
  server:
    replicas: 1

# etcd for state management
etcd:
  enabled: true
  replicas: 1
  persistence:
    enabled: true
    size: 10Gi
    storageClass: gp3

# S3 snapshot storage (native AWS)
snapshotStorage:
  type: s3
  s3:
    bucket: "migration-assistant-snapshots-<account-id>"
    region: "us-east-1"
    # No credentials needed - uses IRSA
```

### Step 4: Install Migration Assistant

```bash
helm install migration-assistant opensearch-migrations/migration-assistant \
  --namespace migration-assistant \
  --values values-eks.yaml
```

### Step 5: Verify the deployment

```bash
kubectl get pods -n migration-assistant
```

Expected output:

```
NAME                                    READY   STATUS    RESTARTS   AGE
migration-console-0                     1/1     Running   0          2m
argo-workflows-controller-xxx           1/1     Running   0          2m
argo-workflows-server-xxx               1/1     Running   0          2m
etcd-0                                  1/1     Running   0          2m
```

Verify IRSA is working:

```bash
kubectl exec -it migration-console-0 -n migration-assistant -- \
  aws sts get-caller-identity
```

## Connecting to Amazon OpenSearch Service

### IAM authentication

For Amazon OpenSearch Service domains with IAM authentication:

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

Ensure the Migration Assistant IAM role has permissions to access the OpenSearch domain:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "es:ESHttpGet",
        "es:ESHttpPut",
        "es:ESHttpPost",
        "es:ESHttpDelete",
        "es:ESHttpHead"
      ],
      "Resource": "arn:aws:es:us-east-1:<account-id>:domain/my-domain/*"
    }
  ]
}
```

### Fine-grained access control

If your OpenSearch Service domain uses fine-grained access control:

1. Map the Migration Assistant IAM role to an OpenSearch role
2. Use the OpenSearch Dashboards Security UI or API

```bash
# Example: Map IAM role to all_access
curl -XPUT "https://search-my-domain-xxx.us-east-1.es.amazonaws.com/_plugins/_security/api/rolesmapping/all_access" \
  -H "Content-Type: application/json" \
  -d '{
    "backend_roles": ["arn:aws:iam::<account-id>:role/migration-assistant-sa"]
  }'
```

## Security groups

### EKS cluster security group

Ensure the EKS cluster security group allows:

| Direction | Port | Source/Destination | Purpose |
|-----------|------|-------------------|---------|
| Outbound | 443 | OpenSearch endpoints | HTTPS to OpenSearch |
| Outbound | 9200 | Self-managed clusters | OpenSearch REST API |
| Outbound | 443 | S3 endpoints | Snapshot storage |

### OpenSearch Service domain

Configure the OpenSearch Service domain access policy or security group to allow connections from the EKS cluster:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<account-id>:role/migration-assistant-sa"
      },
      "Action": "es:*",
      "Resource": "arn:aws:es:us-east-1:<account-id>:domain/my-domain/*"
    }
  ]
}
```

## VPC considerations

### Same VPC deployment

If your EKS cluster and OpenSearch Service domain are in the same VPC:

- Ensure security groups allow traffic between them
- Use private endpoints for OpenSearch

### Cross-VPC deployment

If in different VPCs:

1. **VPC Peering**: Create a peering connection between VPCs
2. **Transit Gateway**: Use AWS Transit Gateway for complex networking
3. **PrivateLink**: Create VPC endpoints for OpenSearch Service

## Accessing the migration console

### kubectl exec

```bash
kubectl exec -it migration-console-0 -n migration-assistant -- bash
```

### AWS Systems Manager Session Manager

If you have SSM agent installed on nodes:

```bash
# Get node instance ID
kubectl get nodes -o wide

# Connect via SSM
aws ssm start-session --target <instance-id>
```

## Monitoring with CloudWatch

### Enable Container Insights

```bash
eksctl utils update-cluster-logging \
  --enable-types all \
  --cluster migration-assistant \
  --approve
```

### View logs in CloudWatch

Migration logs are available in CloudWatch Logs:

- Log group: `/aws/eks/migration-assistant/cluster`
- Workflow logs: Filter by pod name prefix `migration-`

## Cost optimization

### Use Spot instances for workers

```yaml
# In eksctl cluster config
managedNodeGroups:
  - name: spot-workers
    instanceTypes: ["m5.xlarge", "m5a.xlarge", "m4.xlarge"]
    spot: true
    minSize: 2
    maxSize: 10
```

### Right-size resources

Monitor resource usage and adjust:

```bash
kubectl top pods -n migration-assistant
```

### Clean up after migration

Remove resources when migration is complete:

```bash
helm uninstall migration-assistant -n migration-assistant
eksctl delete iamserviceaccount --name migration-assistant-sa --namespace migration-assistant --cluster migration-assistant
aws s3 rb s3://migration-assistant-snapshots-<account-id> --force
```

## Troubleshooting EKS-specific issues

### IRSA not working

Verify the service account annotation:

```bash
kubectl describe sa migration-assistant-sa -n migration-assistant
```

Should show:

```
Annotations: eks.amazonaws.com/role-arn: arn:aws:iam::<account-id>:role/...
```

### Cannot access OpenSearch Service

Check VPC connectivity:

```bash
kubectl exec -it migration-console-0 -n migration-assistant -- \
  curl -v https://search-my-domain-xxx.us-east-1.es.amazonaws.com
```

Verify IAM permissions:

```bash
kubectl exec -it migration-console-0 -n migration-assistant -- \
  aws es describe-elasticsearch-domain --domain-name my-domain
```

### S3 access denied

Verify bucket policy and IAM role:

```bash
kubectl exec -it migration-console-0 -n migration-assistant -- \
  aws s3 ls s3://migration-assistant-snapshots-<account-id>/
```

## Next steps

After deploying Migration Assistant on EKS:

1. [[Workflow CLI Overview]] - Learn about the Workflow CLI concepts
2. [[Workflow CLI Getting Started]] - Run your first migration
3. [[Backfill Workflow]] - Configure and execute document backfill
