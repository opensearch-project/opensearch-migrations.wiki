# Kiro AI Assistant

An AI assistant that walks you through deploying and operating OpenSearch Migrations on EKS — from infrastructure setup to traffic replay. Supports migrations from Elasticsearch (1.x–8.x), OpenSearch (1.x–2.x), and Apache Solr (8.x) to OpenSearch.

## Getting Started

Run this in your terminal:

```bash
curl -sL https://github.com/opensearch-project/opensearch-migrations/releases/latest/download/bootstrap-kiro-agent.sh | bash
```

To pin to a specific release version:

```bash
curl -sL https://github.com/opensearch-project/opensearch-migrations/releases/download/2.9.0/bootstrap-kiro-agent.sh | bash -s -- --version 2.9.0
```

Works on Linux and macOS (x64 and ARM). Also works in [AWS CloudShell](https://console.aws.amazon.com/cloudshell).

### Developer mode

If you have a local checkout of the repository, you can build and run the agent from source:

```bash
./bootstrap-kiro-agent.sh --build
```

This runs `gradle :kiro-cli:packageKiro` to build the agent configuration from the repo and launches the assistant using the local build.

## What Happens

The bootstrap script automatically:

1. Installs [Helm](https://helm.sh) and [Kiro CLI](https://kiro.dev) if they're not already on your machine
2. Downloads `kiro-assistant.tar.gz` from the GitHub release (or builds it from source with `--build`)
3. Extracts the `.kiro/` agent configuration directory
4. Launches an interactive chat session with the `opensearch-migration` agent

On first run, you'll be prompted to sign in with your **AWS Builder ID**.

## What You Can Do

Once the assistant is running, you can ask it to help with:

- **Deploy** — set up the Migration Assistant on EKS with your source and target clusters
- **Migrate** — create and run metadata, backfill, and traffic replay operations
- **Solr migration** — migrate from Apache Solr using SolrReader for data backfill and the Transformation Shim for live query translation (see [[Solr Migration Overview]])
- **Troubleshoot** — diagnose issues with your migration components
- **Operate** — check status, scale workers, and manage the migration lifecycle

## Agent Configuration

The agent configuration is packaged as `kiro-assistant.tar.gz` in each [GitHub release](https://github.com/opensearch-project/opensearch-migrations/releases). It extracts to a `.kiro/` directory:

```
.kiro/
├── agents/opensearch-migration.json   # Agent definition (model, prompt, tools, resources)
├── prompts/start.md                   # Conversation starter prompt
├── settings/hooks.json                # Agent spawn hooks (auto-clones the project wiki)
└── steering/                          # Reference docs loaded by the agent
    ├── deployment.md                  # EKS deployment guidance
    ├── migration-prompt.md            # Migration planning context
    ├── opensearch-migration-assistant-eks.sop.md  # Standard operating procedure
    ├── product.md                     # Product context
    └── workflow.md                    # Workflow CLI guidance
```

The agent follows a standard operating procedure ([SOP](https://github.com/opensearch-project/opensearch-migrations/blob/main/agent-sops/opensearch-migration-assistant-eks.sop.md)) that covers discovery, deployment, data migration, validation, and cutover. The steering documents provide context about the Migration Assistant's architecture, deployment patterns, and workflow CLI.
