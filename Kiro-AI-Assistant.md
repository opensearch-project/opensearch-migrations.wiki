# Kiro AI Assistant for OpenSearch Migrations

[Kiro](https://kiro.dev) is an AI-powered development assistant that can help with OpenSearch Migrations development, troubleshooting, and operations.

## Installation

### Install Kiro CLI

```bash
curl -fsSL https://cli.kiro.dev/install | bash
hash -r  # Refresh shell command cache
```

Check your version and compare to [latest releases](https://github.com/aws/kiro-cli/releases):
```bash
kiro-cli --version
```

### Update Kiro CLI (AWS CloudShell)

AWS CloudShell comes with an outdated version of kiro-cli. Update it with:

```bash
sudo rm $(which kiro-cli)
curl -fsSL https://cli.kiro.dev/install | bash
hash -r
kiro-cli --version  # Verify update
```

### Login to Kiro

After installation, authenticate with your AWS Builder ID:

```bash
kiro-cli login
```

This opens a browser for authentication. To logout:

```bash
kiro-cli logout
```

## Getting the Kiro Configuration

### Option 1: From Latest Release (Recommended)

Download `kiro-assistant.tar.gz` from the [latest release](https://github.com/opensearch-project/opensearch-migrations/releases):

```bash
mkdir -p ~/opensearch-migration-assistant && cd ~/opensearch-migration-assistant
curl -L https://github.com/opensearch-project/opensearch-migrations/releases/latest/download/kiro-assistant.tar.gz | tar -xz
```

### Option 2: From a Branch/Fork

To get the latest development version from a specific branch:

```bash
# From AndreKurait's kiro-integration branch (current development)
mkdir -p ~/opensearch-migration-assistant/.kiro && cd ~/opensearch-migration-assistant
curl -sL https://github.com/AndreKurait/opensearch-migrations/archive/refs/heads/kiro-integration.tar.gz | \
  tar -xz --strip-components=3 -C .kiro opensearch-migrations-kiro-integration/kiro-cli/kiro-cli-config

# From main branch (once merged)
mkdir -p ~/opensearch-migration-assistant/.kiro && cd ~/opensearch-migration-assistant
curl -sL https://github.com/opensearch-project/opensearch-migrations/archive/refs/heads/main.tar.gz | \
  tar -xz --strip-components=3 -C .kiro opensearch-migrations-main/kiro-cli/kiro-cli-config
```

### Option 3: Using Gradle (from repo clone)

If you have the repository cloned:

```bash
# Run with opensearch-migration agent
./gradlew :kiro-cli:kiroAgent

# Run without specific agent
./gradlew :kiro-cli:kiroChat

# Package for distribution
./gradlew :kiro-cli:packageKiro
```

## Running Kiro

### Basic Usage

```bash
cd ~/opensearch-migration-assistant

# With the opensearch-migration agent
kiro-cli chat --agent opensearch-migration

# Without a specific agent
kiro-cli chat
```

### AWS CloudShell

Kiro works in AWS CloudShell. After installing and extracting the config:

```bash
mkdir -p ~/opensearch-migration-assistant && cd ~/opensearch-migration-assistant
curl -L https://github.com/opensearch-project/opensearch-migrations/releases/latest/download/kiro-assistant.tar.gz | tar -xz
kiro-cli chat --agent opensearch-migration
```

## Saving and Sharing Sessions

### Using /save and /load

Within a Kiro session, you can save your conversation:

```
/save my-migration-session
```

Load a previous session:

```
/load my-migration-session
```

### Audit Logging (Recommended for Support)

Record your entire session with timestamps for sharing with the migration team:

```bash
# Create audit directory
mkdir -p ~/kiro-audit

# Start session with audit logging
script -q ~/kiro-audit/$(date +%Y%m%d-%H%M%S).log kiro-cli chat --agent opensearch-migration
```

The log file captures all input and output, which is helpful for troubleshooting.

## Getting Help

If you encounter issues during your migration, share your Kiro session logs with the migration team:

**Email:** opensearch-migration-ninjas@amazon.com

Include:
- Your audit log file (from `~/kiro-audit/`)
- Or your saved session (from `/save`)
- Description of what you were trying to accomplish
- Any error messages encountered

## What the Agent Knows

The `opensearch-migration` agent is configured with context about:

- OpenSearch Migrations architecture and components
- Migration workflows and best practices
- Deployment patterns (CDK, Kubernetes, Docker)
- Traffic capture and replay systems
- Backfill and metadata migration
- Troubleshooting common issues
