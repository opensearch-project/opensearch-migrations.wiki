<!-- Document: Topic -->
# Troubleshooting

This page covers common issues you may encounter when using Migration Assistant and their solutions.

## Configuration issues

### YAML syntax errors

**Problem:** Configuration fails to save or parse.

**Symptoms:**
- Error message mentioning YAML parsing
- Editor closes but configuration isn't saved

**Solutions:**
1. Validate YAML syntax using an online validator
2. Check for common issues:
   - Incorrect indentation (use spaces, not tabs)
   - Missing colons after keys
   - Unquoted special characters
3. Use `workflow configure view` to see the current valid configuration

### Invalid cluster configuration

**Problem:** Cluster endpoints or credentials are incorrect.

**Symptoms:**
- Connection refused errors
- Authentication failures
- Timeout errors

**Solutions:**
1. Verify endpoint URLs are correct and accessible:
   ```bash
   curl -k https://your-cluster:9200
   ```
2. Test credentials manually:
   ```bash
   curl -k -u username:password https://your-cluster:9200
   ```
3. Check for typos in cluster names referenced in migrations

### Missing required fields

**Problem:** Configuration is missing required fields.

**Symptoms:**
- Validation errors on submit
- "Required field missing" messages

**Solutions:**
1. Review the sample configuration:
   ```bash
   workflow configure sample
   ```
2. Ensure all required fields are present:
   - `sourceClusters` with at least one cluster
   - `targetClusters` with at least one cluster
   - `migrations` with at least one migration definition

## Workflow submission errors

### No workflow configuration found

**Problem:** Attempting to submit without a configuration.

**Symptoms:**
- Error: "No workflow configuration found"

**Solutions:**
1. Create a configuration first:
   ```bash
   workflow configure sample --load
   workflow configure edit
   ```
2. Verify configuration exists:
   ```bash
   workflow configure view
   ```

### Workflow templates not found

**Problem:** Required workflow templates are not deployed.

**Symptoms:**
- Error: "WorkflowTemplate not found"
- Workflow fails immediately after submission

**Solutions:**
1. Check if templates are deployed:
   ```bash
   kubectl get workflowtemplates -n migration-assistant
   ```
2. If missing, reinstall Migration Assistant:
   ```bash
   helm upgrade --install migration-assistant opensearch-migrations/migration-assistant \
     --namespace migration-assistant \
     --values values.yaml
   ```

### Insufficient permissions

**Problem:** Service account lacks required permissions.

**Symptoms:**
- Error: "forbidden" or "unauthorized"
- Workflow pods fail to start

**Solutions:**
1. Check service account permissions:
   ```bash
   kubectl auth can-i create pods --as=system:serviceaccount:migration-assistant:migration-assistant-sa -n migration-assistant
   ```
2. Verify RBAC roles are correctly configured
3. For EKS, verify IRSA is properly set up

## Workflow stuck states

### Workflow stuck in pending

**Problem:** All workflow steps remain in Pending state.

**Symptoms:**
- Status shows all steps as `○` (Pending)
- No pods are created for workflow steps

**Solutions:**
1. Check Argo Workflows controller:
   ```bash
   kubectl get pods -n argo
   kubectl logs -n argo -l app=argo-workflows-controller
   ```
2. Check for resource constraints:
   ```bash
   kubectl describe nodes
   kubectl top nodes
   ```
3. Verify workflow was submitted correctly:
   ```bash
   kubectl get workflows -n migration-assistant
   ```

### Workflow stuck waiting for approval

**Problem:** Workflow is waiting for manual approval.

**Symptoms:**
- Status shows `⟳` (waiting for approval)
- Workflow progress has stopped

**Solutions:**
1. Approve the workflow to continue:
   ```bash
   workflow approve <workflow-name>
   ```
2. If approval was unintentional, review workflow configuration

### Step running indefinitely

**Problem:** A workflow step runs much longer than expected.

**Symptoms:**
- Step shows `▶` (Running) for extended period
- No progress in logs

**Solutions:**
1. Check step pod logs:
   ```bash
   kubectl logs -n migration-assistant -l workflows.argoproj.io/workflow=<workflow-name>
   ```
2. Check pod status:
   ```bash
   kubectl get pods -n migration-assistant -l workflows.argoproj.io/workflow=<workflow-name>
   ```
3. Consider stopping and resubmitting:
   ```bash
   workflow stop <workflow-name>
   ```

## Snapshot issues

### Snapshot creation fails

**Problem:** Unable to create snapshot on source cluster.

**Symptoms:**
- Snapshot step fails
- Error messages about repository or permissions

**Solutions:**
1. Verify snapshot repository is configured on source:
   ```bash
   curl -k -u user:pass https://source:9200/_snapshot/_all
   ```
2. Check S3 bucket permissions (if using S3)
3. Ensure sufficient disk space for snapshot
4. Check source cluster health:
   ```bash
   curl -k -u user:pass https://source:9200/_cluster/health
   ```

### Snapshot registration fails

**Problem:** Unable to register snapshot on target cluster.

**Symptoms:**
- Register snapshot step fails
- Target cluster cannot access snapshot

**Solutions:**
1. Verify target cluster can access snapshot storage
2. Check IAM permissions for S3 access
3. Ensure snapshot repository settings match between clusters
4. Verify network connectivity to S3

### Snapshot restore fails

**Problem:** Unable to restore indexes from snapshot.

**Symptoms:**
- Document loading step fails
- Errors about index conflicts or mapping issues

**Solutions:**
1. Check if indexes already exist on target:
   ```bash
   curl -k -u user:pass https://target:9200/_cat/indices
   ```
2. Delete conflicting indexes if safe to do so
3. Check for mapping compatibility issues
4. Review [[Migration Paths]] for version compatibility

## Document loading issues

### Slow document loading

**Problem:** Document migration is slower than expected.

**Symptoms:**
- Restore step takes very long
- Low throughput in logs

**Solutions:**
1. Check target cluster health:
   ```bash
   curl -k -u user:pass https://target:9200/_cluster/health
   ```
2. Monitor indexing rate:
   ```bash
   curl -k -u user:pass https://target:9200/_cat/indices?v
   ```
3. Check for resource constraints on target cluster
4. Consider increasing target cluster capacity

### Document count mismatch

**Problem:** Target cluster has different document count than source.

**Symptoms:**
- Verification shows fewer documents on target
- Some indexes are missing documents

**Solutions:**
1. Compare document counts:
   ```bash
   # Source
   curl -k -u user:pass https://source:9200/_cat/count/<index>
   
   # Target
   curl -k -u user:pass https://target:9200/_cat/count/<index>
   ```
2. Check for indexing errors in workflow logs
3. Verify all indexes were included in migration configuration
4. Re-run migration for missing indexes

### Mapping conflicts

**Problem:** Index mappings are incompatible with target version.

**Symptoms:**
- Metadata migration fails
- Errors about unsupported field types

**Solutions:**
1. Review breaking changes in [[Migration Paths]]
2. Manually adjust mappings before migration
3. Use metadata-only migration first to identify issues
4. Consider migrating documents without metadata and recreating mappings

## Kubernetes/pod issues

### Pods failing to start

**Problem:** Workflow pods fail to start or crash immediately.

**Symptoms:**
- Pods in CrashLoopBackOff or Error state
- ImagePullBackOff errors

**Solutions:**
1. Check pod events:
   ```bash
   kubectl describe pod <pod-name> -n migration-assistant
   ```
2. Check pod logs:
   ```bash
   kubectl logs <pod-name> -n migration-assistant
   ```
3. Verify image registry access
4. Check resource limits and requests

### Out of memory errors

**Problem:** Pods are killed due to memory limits.

**Symptoms:**
- OOMKilled status
- Pods restart frequently

**Solutions:**
1. Increase memory limits in Helm values:
   ```yaml
   migrationConsole:
     resources:
       limits:
         memory: "4Gi"
   ```
2. Upgrade Helm release:
   ```bash
   helm upgrade migration-assistant opensearch-migrations/migration-assistant \
     --namespace migration-assistant \
     --values values.yaml
   ```

### Persistent volume issues

**Problem:** Unable to create or mount persistent volumes.

**Symptoms:**
- Pods stuck in Pending
- PVC not bound

**Solutions:**
1. Check PVC status:
   ```bash
   kubectl get pvc -n migration-assistant
   ```
2. Verify storage class exists:
   ```bash
   kubectl get storageclass
   ```
3. Check available storage capacity

## Network connectivity issues

### Cannot connect to source cluster

**Problem:** Migration console cannot reach source cluster.

**Symptoms:**
- Connection timeout errors
- DNS resolution failures

**Solutions:**
1. Test connectivity from migration console:
   ```bash
   kubectl exec -it migration-console-0 -n migration-assistant -- \
     curl -v https://source-cluster:9200
   ```
2. Check DNS resolution:
   ```bash
   kubectl exec -it migration-console-0 -n migration-assistant -- \
     nslookup source-cluster
   ```
3. Verify network policies allow egress
4. Check firewall rules

### Cannot connect to target cluster

**Problem:** Migration console cannot reach target cluster.

**Symptoms:**
- Connection refused to target
- TLS/SSL errors

**Solutions:**
1. Test connectivity:
   ```bash
   kubectl exec -it migration-console-0 -n migration-assistant -- \
     curl -v https://target-cluster:9200
   ```
2. For Amazon OpenSearch Service, verify VPC configuration
3. Check security group rules
4. Verify TLS certificates if using custom CA

## Getting additional help

If you cannot resolve your issue:

1. **Enable verbose logging:**
   ```bash
   workflow -vv status
   ```

2. **Collect diagnostic information:**
   ```bash
   # Workflow status
   workflow status <workflow-name>
   
   # Pod logs
   kubectl logs -n migration-assistant -l workflows.argoproj.io/workflow=<workflow-name>
   
   # Pod descriptions
   kubectl describe pods -n migration-assistant
   ```

3. **Search existing issues:**
   [GitHub Issues](https://github.com/opensearch-project/opensearch-migrations/issues)

4. **Create a new issue:**
   [Create Issue](https://github.com/opensearch-project/opensearch-migrations/issues/new/choose)

   Include:
   - Migration Assistant version
   - Kubernetes version
   - Source and target cluster versions
   - Error messages and logs
   - Steps to reproduce

## Related pages

- [[Workflow CLI Overview]] - CLI concepts and architecture
- [[Workflow CLI Getting Started]] - Step-by-step tutorial
- [[Backfill Workflow]] - Document backfill details
- [[Migration Paths]] - Version compatibility
