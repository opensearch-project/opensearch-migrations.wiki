<!-- Document: Guide -->
# Deploying to Kubernetes

> [!WARNING]
> TODO, this should be updated to be similar to aws-bootstrap.sh perhaps (k8s-bootstrap.sh) and rewritten similar to [Deploying to EKS](https://github.com/opensearch-project/opensearch-migrations/wiki/Deploying-to-EKS).

This guide covers deploying Migration Assistant to a generic Kubernetes cluster. For AWS EKS-specific deployment (recommended), see [[Deploying to EKS]].

## Overview

Migration Assistant can be deployed to any Kubernetes cluster that meets the requirements. The EKS deployment path is the most documented and tested option. For other Kubernetes distributions, the general approach is similar but may require adjustments for your specific environment.

## Prerequisites

Before deploying Migration Assistant, ensure you have:

- **Kubernetes cluster**: Version 1.24 or later
- **kubectl**: Configured to access your cluster
- **Network access**: Connectivity from the cluster to both source and target OpenSearch/Elasticsearch clusters
- **Storage**: Persistent volume support for state management
- **S3-compatible storage**: For snapshot storage (or alternative snapshot repository)

## General deployment approach

Migration Assistant deployment involves:

1. **Infrastructure setup**: Kubernetes cluster with appropriate networking
2. **Component installation**: Migration Console, Argo Workflows, and supporting services
3. **Configuration**: Cluster connectivity and authentication settings

For detailed installation steps, refer to the [opensearch-migrations repository](https://github.com/opensearch-project/opensearch-migrations) deployment documentation.

## Accessing the Migration Console

The Migration Console is a Kubernetes pod that serves as the primary interface for interacting with Migration Assistant. You connect to this pod to run the Workflow CLI and manage your migrations.

### Connect to the Migration Console pod

```bash
kubectl exec -it migration-console-0 -n ma -- /bin/bash
```

Once connected, you should see the following prompt:

```
Welcome to the Migration Assistant Console
(22:30:20) migration-console (~) ->
```

You'll run all migration commands (configure, submit, status, etc.) from within this pod.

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

For clusters with custom certificates or self-signed certificates:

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

## Network requirements

Ensure the following network connectivity:

| From | To | Port | Purpose |
|------|-----|------|---------|
| Migration Console | Source cluster | 9200/443 | Source cluster access |
| Migration Console | Target cluster | 9200/443 | Target cluster access |
| Migration Console | Snapshot storage | 443 | S3/snapshot repository |
| Workflow pods | Source cluster | 9200/443 | Migration operations |
| Workflow pods | Target cluster | 9200/443 | Migration operations |

## Troubleshooting deployment

### Cannot connect to clusters

Verify network connectivity from the migration console:

```bash
kubectl exec -it migration-console-0 -n ma -- curl -k https://source-cluster:9200
```

Common issues:
- **Network policies**: Ensure policies allow egress to cluster endpoints
- **DNS resolution**: Verify cluster hostnames resolve correctly
- **Firewall rules**: Check that ports 9200/443 are accessible

### Pods not starting

Check pod events:

```bash
kubectl describe pod <pod-name> -n ma
```

Check pod logs:

```bash
kubectl logs <pod-name> -n ma
```

## Next steps

After deploying Migration Assistant:

1. [[Workflow CLI Overview]] - Learn about the Workflow CLI concepts
2. [[Workflow CLI Getting Started]] - Run your first migration
3. [[Backfill Workflow]] - Configure and execute document backfill
