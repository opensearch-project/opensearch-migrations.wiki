<!-- Document: Guide -->
# Deploying to Kubernetes

This guide covers deploying Migration Assistant to a generic Kubernetes cluster. For AWS EKS-specific deployment with IAM integration, see [[Deploying to EKS]].

## Prerequisites

Before deploying Migration Assistant, ensure you have:

- **Kubernetes cluster**: Version 1.24 or later
- **kubectl**: Configured to access your cluster
- **Helm**: Version 3.x installed
- **Storage**: A storage class that supports ReadWriteOnce persistent volumes
- **Network access**: Connectivity from the cluster to both source and target OpenSearch/Elasticsearch clusters

### Cluster requirements

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| Nodes | 2 | 3+ |
| CPU per node | 4 cores | 8 cores |
| Memory per node | 8 GB | 16 GB |
| Storage | 100 GB | 500 GB+ |

## Installation

### Step 1: Add the Helm repository

```bash
helm repo add opensearch-migrations https://opensearch-project.github.io/opensearch-migrations/charts
helm repo update
```

### Step 2: Create a namespace

```bash
kubectl create namespace migration-assistant
```

### Step 3: Configure values

Create a `values.yaml` file with your configuration:

```yaml
# values.yaml
global:
  # Namespace for all resources
  namespace: migration-assistant

# Migration console configuration
migrationConsole:
  enabled: true
  replicas: 1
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
  server:
    replicas: 1

# etcd for state management
etcd:
  enabled: true
  replicas: 1
  persistence:
    enabled: true
    size: 10Gi

# Snapshot storage configuration
snapshotStorage:
  # For S3-compatible storage
  type: s3
  s3:
    bucket: "your-snapshot-bucket"
    region: "us-east-1"
    # For non-AWS S3-compatible storage
    endpoint: ""
    accessKey: ""
    secretKey: ""
  
  # For local/NFS storage
  # type: pvc
  # pvc:
  #   storageClass: "standard"
  #   size: "500Gi"
```

### Step 4: Install Migration Assistant

```bash
helm install migration-assistant opensearch-migrations/migration-assistant \
  --namespace migration-assistant \
  --values values.yaml
```

### Step 5: Verify the deployment

Check that all pods are running:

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

## Accessing the migration console

### Option 1: kubectl exec

Connect directly to the migration console pod:

```bash
kubectl exec -it migration-console-0 -n migration-assistant -- bash
```

Verify the Workflow CLI is available:

```bash
workflow --help
```

### Option 2: Port forwarding

Forward the migration console port to your local machine:

```bash
kubectl port-forward svc/migration-console -n migration-assistant 8080:8080
```

Then access via your local terminal or browser.

## Configuration options

### Source and target cluster authentication

Configure authentication for your clusters in the workflow configuration:

#### Basic authentication

```yaml
sourceClusters:
  my-source:
    endpoint: https://source-cluster:9200
    version: "7.10.2"
    authConfig:
      basic:
        username: admin
        password: your-password
```

#### No authentication

```yaml
sourceClusters:
  my-source:
    endpoint: http://source-cluster:9200
    version: "7.10.2"
    authConfig:
      none: {}
```

### TLS/SSL configuration

For clusters with custom certificates:

```yaml
sourceClusters:
  my-source:
    endpoint: https://source-cluster:9200
    version: "7.10.2"
    authConfig:
      basic:
        username: admin
        password: your-password
    # Skip TLS verification (not recommended for production)
    insecure: true
```

For custom CA certificates, mount them as a secret:

```bash
kubectl create secret generic source-ca-cert \
  --from-file=ca.crt=/path/to/ca.crt \
  -n migration-assistant
```

Then reference in your values.yaml:

```yaml
migrationConsole:
  extraVolumes:
    - name: source-ca
      secret:
        secretName: source-ca-cert
  extraVolumeMounts:
    - name: source-ca
      mountPath: /etc/ssl/certs/source-ca.crt
      subPath: ca.crt
```

### Snapshot storage options

#### S3-compatible storage

```yaml
snapshotStorage:
  type: s3
  s3:
    bucket: "migration-snapshots"
    region: "us-east-1"
    # For MinIO or other S3-compatible storage
    endpoint: "http://minio:9000"
    accessKey: "minioadmin"
    secretKey: "minioadmin"
```

#### Persistent volume storage

```yaml
snapshotStorage:
  type: pvc
  pvc:
    storageClass: "standard"
    size: "500Gi"
    accessMode: ReadWriteOnce
```

## Upgrading

To upgrade Migration Assistant to a new version:

```bash
helm repo update
helm upgrade migration-assistant opensearch-migrations/migration-assistant \
  --namespace migration-assistant \
  --values values.yaml
```

## Uninstalling

To remove Migration Assistant:

```bash
helm uninstall migration-assistant -n migration-assistant
kubectl delete namespace migration-assistant
```

**Note**: This will delete all migration state and configurations. Ensure you have completed or backed up any in-progress migrations.

## Troubleshooting deployment

### Pods not starting

Check pod events:

```bash
kubectl describe pod <pod-name> -n migration-assistant
```

Common issues:
- **Insufficient resources**: Increase node capacity or reduce resource requests
- **Storage class not found**: Verify your storage class exists
- **Image pull errors**: Check network connectivity and image registry access

### Cannot connect to clusters

Verify network connectivity from the migration console:

```bash
kubectl exec -it migration-console-0 -n migration-assistant -- \
  curl -k https://source-cluster:9200
```

Common issues:
- **Network policies**: Ensure policies allow egress to cluster endpoints
- **DNS resolution**: Verify cluster hostnames resolve correctly
- **Firewall rules**: Check that ports 9200/443 are accessible

### Argo Workflows not running

Check Argo controller logs:

```bash
kubectl logs -l app=argo-workflows-controller -n migration-assistant
```

Verify workflow templates are installed:

```bash
kubectl get workflowtemplates -n migration-assistant
```

## Next steps

After deploying Migration Assistant:

1. [[Workflow CLI Overview]] - Learn about the Workflow CLI concepts
2. [[Workflow CLI Getting Started]] - Run your first migration
3. [[Backfill Workflow]] - Configure and execute document backfill
