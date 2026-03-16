# Troubleshooting

## Connectivity issues

### Symptoms

- Workflow fails immediately with connection errors
- `console clusters connection-check` reports failures
- Timeout errors when accessing source or target cluster

### Diagnosis

Test connectivity from the Migration Console:

```bash
# Check all cluster connections
console clusters connection-check

# Test specific cluster with curl
console clusters curl --path '/' --cluster source
console clusters curl --path '/' --cluster target
```

### Common causes

**Security groups (EKS deployments)**

Source and target cluster security groups must allow inbound traffic from the EKS cluster security group.

1. Find the EKS cluster security group:
   ```bash
   aws eks describe-cluster --name migration-eks-cluster-<STAGE>-<REGION> \
     --query "cluster.resourcesVpcConfig.clusterSecurityGroupId" --output text
   ```

2. Add an inbound rule to your source/target cluster security group allowing traffic from the EKS cluster security group on port 443 (or 9200).

**Network policies**

If using Kubernetes network policies, ensure the Migration Console pod can reach the cluster endpoints.

**DNS resolution**

Verify the cluster endpoint resolves:
```bash
nslookup <cluster-endpoint>
```

**TLS/certificate issues**

If using self-signed certificates, set `allowInsecure: true` in your cluster configuration:
```bash
workflow configure edit
```

---

## Authentication failures

### Basic auth

**Symptoms**: 401 Unauthorized errors

**Verify the secret exists:**
```bash
kubectl get secret <secret-name> -n ma
```

**Check secret keys** — must be `username` and `password`:
```bash
kubectl get secret <secret-name> -n ma -o jsonpath='{.data}' | jq 'keys'
```

**Verify credentials:**
```bash
kubectl get secret <secret-name> -n ma -o jsonpath='{.data.username}' | base64 -d
kubectl get secret <secret-name> -n ma -o jsonpath='{.data.password}' | base64 -d
```

### SigV4 (AWS IAM)

**Symptoms**: 403 Forbidden or signature errors

**Verify IAM role association:**
```bash
kubectl describe serviceaccount migration-console -n ma | grep -A5 "Annotations"
```

**Check pod identity:**
```bash
kubectl exec -it migration-console-0 -n ma -- aws sts get-caller-identity
```

**Verify service type** — use `es` for Amazon OpenSearch Service, `aoss` for OpenSearch Serverless:
```yaml
auth:
  type: sigv4
  sigv4:
    region: us-east-1
    service: es  # or 'aoss' for Serverless
```

**For fine-grained access control**, map the Migration Assistant IAM role to an OpenSearch role with appropriate permissions.

### mTLS

**Verify certificates exist:**
```bash
kubectl get secret <cert-secret-name> -n ma
```

**Check certificate validity:**
```bash
kubectl get secret <cert-secret-name> -n ma -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -noout -dates
```

---

## Workflow failures

### Diagnosis

```bash
# Check overall status
workflow status

# View logs for failed steps
workflow output

# Stream logs in real-time
workflow output --follow

# Filter logs by task type
workflow output -l task=snapshot
workflow output -l task=metadata
workflow output -l task=rfs
```

### Snapshot creation failures

**S3 permissions**: Verify the snapshot role has `s3:PutObject`, `s3:GetObject`, `s3:ListBucket` on the bucket.

**Repository not registered**: The workflow registers the repository automatically, but check source cluster logs if registration fails.

**Disk space**: Source cluster needs sufficient disk space for snapshot operations.

### Metadata migration failures

**Version incompatibility**: Some index settings don't transfer between major versions. Check logs for specific field errors.

**Field type conflicts**: Target cluster may reject mappings with incompatible field types. Review the metadata migration logs for details.

### Document backfill failures

**Target cluster capacity**: Ensure target cluster has sufficient disk space and indexing capacity.

**Mapping conflicts**: If indexes already exist on target with different mappings, backfill will fail. Delete conflicting indexes or adjust mappings.

**Memory pressure**: RFS workers may OOM if documents are very large. Check pod resource limits.

### Retrying failed workflows

1. Stop the failed workflow:
   ```bash
   workflow stop
   ```

2. Fix the underlying issue (configuration, permissions, capacity)

3. Resubmit:
   ```bash
   workflow submit
   ```

RFS checkpoints allow document backfill to resume from where it left off.

---

## Pod issues

### Pods not starting

**Check pod events:**
```bash
kubectl describe pod <pod-name> -n ma
```

Look for events indicating scheduling failures, image pull errors, or resource constraints.

### CrashLoopBackOff

**Check pod logs:**
```bash
kubectl logs <pod-name> -n ma

# For previous crashed instance
kubectl logs <pod-name> -n ma --previous
```

Common causes:
- Invalid configuration
- Missing secrets
- Insufficient permissions

### Pending pods

**Check node capacity:**
```bash
kubectl describe nodes | grep -A5 "Allocated resources"
```

**Check for resource constraints:**
```bash
kubectl get events -n ma --sort-by='.lastTimestamp'
```

Pending pods often indicate insufficient CPU, memory, or node capacity in the cluster.

---

## Configuration issues

### Schema validation errors

The `workflow configure edit` command validates against the configuration schema. Common errors:

**Invalid version format** — must be `ES 7.10` or `OS 2.11` (prefix + major.minor):
```yaml
# Correct
version: "ES 7.10"
version: "OS 2.11"

# Wrong
version: "7.10"
version: "Elasticsearch 7.10"
```

**Invalid secret name** — must follow Kubernetes naming (lowercase, alphanumeric, hyphens, dots):
```yaml
# Correct
secretName: my-cluster-auth

# Wrong
secretName: My_Cluster_Auth
```

### Viewing the schema

```bash
workflow configure sample
```

This shows the complete configuration schema with inline documentation for your installed version.

---

## Performance issues

### Slow backfill

**Check RFS worker count**: More workers increase parallelism. Since RFS reads from the snapshot in S3 (not the source cluster), adding workers has no impact on the source — the bottleneck is almost always the target cluster's indexing capacity.

**Monitor target cluster**:
- Indexing rate (documents/second)
- CPU and memory utilization
- Disk I/O
- Rejected indexing requests (thread pool queue full)

**S3 read throughput**: Rarely a bottleneck, but cross-region reads are slower. Ensure the snapshot S3 bucket is in the same region as the migration workers.

### Slow snapshots

The initial snapshot creation is the only step that touches the source cluster.

**Source cluster load**: Snapshot creation does compete with production traffic on the source. Consider running during low-traffic periods or throttling with `maxSnapshotRateMbPerNode`.

**S3 throughput**: Large snapshots may be limited by S3 request rates.

**Snapshot size**: Initial snapshots are full; subsequent snapshots are incremental and faster.

---

## Getting additional help

If you cannot resolve your issue:

1. **Enable verbose logging:**
   ```bash
   workflow -v status
   ```

2. **Collect diagnostic information:**
   ```bash
   # Workflow status
   workflow status
   
   # Pod logs
   workflow output
   
   # Pod descriptions
   kubectl describe pods -n ma
   ```

3. **Search existing issues:**
   [GitHub Issues](https://github.com/opensearch-project/opensearch-migrations/issues)

4. **Create a new issue:**
   [Create Issue](https://github.com/opensearch-project/opensearch-migrations/issues/new/choose)

   Include:
   - Migration Assistant version (`console --version`)
   - Kubernetes version
   - Source and target cluster versions
   - Error messages and logs
   - Steps to reproduce
