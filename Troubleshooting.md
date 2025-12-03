<!-- Document: Topic -->
# Troubleshooting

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
