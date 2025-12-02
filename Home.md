<!-- Document: Guide -->
# Migration Assistant for OpenSearch

Migration Assistant is a tool for migrating data from Elasticsearch and OpenSearch clusters to OpenSearch. It provides a Kubernetes-native, workflow-driven approach to orchestrate migrations using declarative YAML configuration.

## Key capabilities

Migration Assistant supports the following migration capabilities:

| Capability | Description |
|------------|-------------|
| **Metadata migration** | Migrate index templates, component templates, index settings, and aliases |
| **Document backfill** | Migrate existing documents using snapshot-based reindexing (RFS) |
| **Version compatibility** | Support for Elasticsearch 6.x/7.x and OpenSearch 1.x/2.x sources |

## Architecture overview

Migration Assistant runs on Kubernetes and uses Argo Workflows for orchestration:

```
┌─────────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                        │
│  ┌─────────────────┐    ┌─────────────────────────────────┐ │
│  │ Migration       │    │ Argo Workflows                  │ │
│  │ Console         │───▶│ - Workflow orchestration        │ │
│  │ (Workflow CLI)  │    │ - Parallel execution            │ │
│  └─────────────────┘    │ - Retry handling                │ │
│                         └─────────────────────────────────┘ │
│                                      │                       │
│                                      ▼                       │
│  ┌─────────────────────────────────────────────────────────┐│
│  │ Migration Execution                                      ││
│  │ - Snapshot creation and registration                     ││
│  │ - Metadata migration                                     ││
│  │ - Document loading (RFS)                                 ││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
         │                                    │
         ▼                                    ▼
┌─────────────────┐                ┌─────────────────┐
│ Source Cluster  │                │ Target Cluster  │
│ (ES/OpenSearch) │                │ (OpenSearch)    │
└─────────────────┘                └─────────────────┘
```

### Core components

- **Migration Console**: Command-line interface for configuring and managing migrations
- **Workflow CLI**: Declarative tool for defining migrations in YAML and submitting them as workflows
- **Argo Workflows**: Kubernetes-native workflow engine that orchestrates migration tasks
- **RFS (Reindex-from-Snapshot)**: High-performance document migration using Lucene segment files

## Getting started

### 1. Understand the architecture

Review the [[Architecture]] page to understand the end-to-end migration process and components.

### 2. Check compatibility

Review the [[Migration Paths]] page to verify your source and target versions are supported.

### 3. Deploy Migration Assistant

Choose your deployment option:
- [[Deploying to Kubernetes]] - Generic Kubernetes deployment
- [[Deploying to EKS]] - AWS EKS-specific deployment with IAM integration

### 4. Learn the Workflow CLI

Understand how to configure and run migrations:
- [[Workflow CLI Overview]] - Concepts and architecture
- [[Workflow CLI Getting Started]] - Step-by-step tutorial

### 5. Run your migration

Execute your migration workflow:
- [[Backfill Workflow]] - Document and metadata migration

## What's included

Migration Assistant 3.x focuses on snapshot-based migrations:

| Feature | Included |
|---------|----------|
| Index templates | ✓ |
| Component templates | ✓ |
| Index settings | ✓ |
| Index mappings | ✓ |
| Aliases | ✓ |
| Documents | ✓ |
| ISM policies | ✗ |
| Security configuration | ✗ |
| Kibana/Dashboards objects | ✗ |

## Getting help

- [[Troubleshooting]] - Common issues and solutions
- [GitHub Issues](https://github.com/opensearch-project/opensearch-migrations/issues) - Report bugs or request features
- [OpenSearch Forum](https://forum.opensearch.org/) - Community discussions
