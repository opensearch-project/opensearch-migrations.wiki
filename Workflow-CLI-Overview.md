<!-- Document: Topic -->
# Workflow CLI Overview

The Workflow CLI provides a declarative, workflow-driven approach to managing OpenSearch migrations on Kubernetes. Instead of running individual commands, you define your migration configuration in YAML and submit it as a workflow that Argo Workflows orchestrates.

## What is the Workflow CLI

The Workflow CLI is a command-line tool that you run from within the Migration Console pod. It lets you:

- **Configure** migrations using declarative YAML
- **Submit** migrations as Argo Workflows
- **Monitor** workflow execution and progress
- **Manage** workflow lifecycle (approve, stop, retry)

To use the Workflow CLI, first connect to the Migration Console pod:

**For EKS deployments**, configure kubectl:

```bash
aws eks update-kubeconfig --region <REGION> --name migration-eks-cluster-<STAGE>-<REGION>
```

**Connect to the Migration Console pod:**

```bash
kubectl exec -it migration-console-0 -n ma -- /bin/bash
```

Then run `workflow` commands from within the pod. The CLI abstracts the complexity of Kubernetes and Argo Workflows, providing a simple interface for migration tasks.

## Key concepts

### Declarative configuration

Instead of running commands step-by-step, you declare what you want to migrate:

```yaml
sourceClusters:
  my-source:
    endpoint: https://source-cluster:9200
    version: "7.10.2"

targetClusters:
  my-target:
    endpoint: https://target-cluster:9200
    version: "2.11.0"

migrations:
  - sourceCluster: my-source
    targetCluster: my-target
    snapshotMigrations:
      - indices: ["logs-*", "metrics-*"]
        metadataMigration:
          enabled: true
        documentBackfill:
          enabled: true
```

The system determines how to execute the migration based on your configuration.

### Workflow templates

Pre-built workflow templates handle common migration scenarios:

| Template | Description |
|----------|-------------|
| **Full migration** | Snapshots, metadata, and document backfill |
| **Snapshot migration** | Create and restore snapshots |
| **Metadata migration** | Migrate index templates and settings |
| **Document bulk load** | Efficient document loading using RFS |

These templates are pre-deployed on your Kubernetes cluster and don't need to be managed individually.

### Argo Workflows orchestration

Argo Workflows provides:

- **Parallel execution**: Multiple migration tasks run simultaneously
- **Retry logic**: Automatic retry on transient failures
- **Progress tracking**: Visual workflow status
- **Resource management**: Controlled pod scheduling

You don't interact with Argo Workflows directly—the Workflow CLI handles this for you.

### State management

Workflow state and coordination data are stored in a distributed key-value store:

- **Configuration**: Runtime settings accessible to all workflow steps
- **Coordination**: Synchronization between parallel tasks
- **Status**: Shared state for monitoring progress

This state is managed automatically; you don't need to interact with it directly.

## How it works

### 1. Configuration phase

You create a migration configuration file using the `workflow configure` commands:

```bash
# Load a sample configuration
workflow configure sample --load

# Edit the configuration
workflow configure edit

# View the configuration
workflow configure view
```

### 2. Submission phase

Submit your configuration as a workflow:

```bash
workflow submit
```

This command:
- Validates your configuration
- Transforms it to Argo Workflow format
- Initializes workflow state
- Submits to Argo Workflows
- Returns a workflow name for tracking

### 3. Execution phase

Argo Workflows executes the migration in stages:

1. **Initialize**: Set up workflow environment
2. **Create snapshots**: Snapshot source cluster indexes
3. **Register snapshots**: Make snapshots available to target
4. **Migrate metadata**: Transfer index templates and settings
5. **Load documents**: Bulk load documents from snapshots
6. **Cleanup**: Remove temporary state

### 4. Monitoring phase

Track progress with status commands:

```bash
# View all workflows
workflow status

# Check specific workflow
workflow status migration-abc123

# Approve manual steps if needed
workflow approve migration-abc123
```

## Architecture

The Workflow CLI system architecture:

```
┌─────────────────────────────────────────┐
│   User Configuration (YAML)             │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│   Workflow CLI                          │
│   - Validation                          │
│   - Transformation                      │
│   - Submission                          │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│   Argo Workflows                        │
│   - Orchestration                       │
│   - Parallelism                         │
│   - Retry logic                         │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│   Migration Execution                   │
│   - Snapshot operations                 │
│   - Metadata migration                  │
│   - Document loading (RFS)              │
└─────────────────────────────────────────┘
```

## Command reference

### Configuration commands

| Command | Description |
|---------|-------------|
| `workflow configure sample` | Display sample configuration |
| `workflow configure sample --load` | Load sample as starting point |
| `workflow configure edit` | Edit configuration in default editor |
| `workflow configure view` | Display current configuration |
| `workflow configure clear` | Clear current configuration |

### Execution commands

| Command | Description |
|---------|-------------|
| `workflow submit` | Submit workflow for execution |
| `workflow submit --wait` | Submit and wait for completion |
| `workflow submit --wait --timeout 3600` | Submit with timeout (seconds) |

### Monitoring commands

| Command | Description |
|---------|-------------|
| `workflow status` | List all workflows |
| `workflow status <name>` | Show specific workflow status |

### Management commands

| Command | Description |
|---------|-------------|
| `workflow approve <name>` | Approve manual approval steps |
| `workflow stop <name>` | Stop a running workflow |

### Help commands

| Command | Description |
|---------|-------------|
| `workflow --help` | Show general help |
| `workflow configure --help` | Show configure subcommand help |
| `workflow submit --help` | Show submit subcommand help |
| `workflow -vv status` | Enable verbose logging |

## Benefits

### Declarative configuration

- Define what to migrate, not how
- Configuration is version-controlled
- Easy to review and audit
- Repeatable migrations

### Workflow orchestration

- Automatic parallelism
- Built-in retry logic
- State management
- Progress tracking

### Kubernetes-native

- Leverages Kubernetes scheduling
- Resource limits and requests
- Integration with Kubernetes ecosystem
- Scalable execution

## Limitations

The Workflow CLI has some limitations:

- Limited to backfill migrations (no live capture/replay)
- Requires Kubernetes deployment
- Requires Argo Workflows installation
- Configuration changes require workflow resubmission

## Next steps

1. [[Workflow CLI Getting Started]] - Step-by-step tutorial for your first workflow
2. [[Backfill Workflow]] - Detailed backfill configuration and execution
3. [[Troubleshooting]] - Common issues and solutions

## Related pages

- [[Deploying to Kubernetes]] - Generic Kubernetes deployment
- [[Deploying to EKS]] - AWS EKS deployment
- [[Migration Paths]] - Supported versions and compatibility
