<!-- Document: Topic -->
# Troubleshooting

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
