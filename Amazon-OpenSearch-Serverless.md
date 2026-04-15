# Amazon OpenSearch Serverless

Migration Assistant supports Amazon OpenSearch Serverless (AOSS) collections as a migration target. All three migration types are supported: metadata migration, document backfill, and capture and replay.

**Supported source versions:** Elasticsearch 1.x–8.x, OpenSearch 1.x–2.x.

## Collection types

AOSS collections come in three types. Migration Assistant auto-detects the collection type and adjusts behavior accordingly.

| Collection type | Document IDs |
|----------------|-------------|
| **SEARCH** | Preserves source document IDs |
| **TIMESERIES** | Server-generated IDs (source IDs not preserved) |
| **VECTORSEARCH** | Server-generated IDs (source IDs not preserved) |

If your source data relies on specific document IDs (e.g., for lookups or deduplication), we recommend using a **SEARCH** collection.

When migrating to a **VECTORSEARCH** collection, `knn_vector` field mappings are automatically converted to Faiss HNSW for serverless compatibility, and `model_id` references are removed (serverless does not support training APIs).

## Connecting your collection to Migration Assistant

Two things are required for Migration Assistant to access your AOSS collection:

1. The migration IAM role must have `aoss:APIAccessAll` in its IAM policy (the EKS deployment handles this automatically)
2. The migration IAM role must be listed as a **principal** in your collection's **data access policy** (you must configure this)

### Step 1: Find the migration role ARN

The EKS deployment creates a role named `<eks-cluster-name>-migrations-role`. Find it with:

```bash
aws iam list-roles --query "Roles[?contains(RoleName,'migrations-role')].{Name:RoleName,Arn:Arn}" --output table
```

### Step 2: Update your collection's data access policy

Add the migration role as a principal in your collection's data access policy. The role needs both collection-level and index-level permissions.

**Using the AWS Console:**

1. Open the **Amazon OpenSearch Service** console
2. Under **Serverless** → **Security** → **Data access policies**, find the policy for your collection
3. Add the migration role ARN as a principal
4. Grant collection permissions and index permissions (`aoss:*` for both, or the specific permissions below)

**Using the AWS CLI**, create or update a data access policy:

```bash
aws opensearchserverless create-access-policy \
  --name migration-access \
  --type data \
  --policy '[{
    "Rules": [
      {
        "ResourceType": "collection",
        "Resource": ["collection/<COLLECTION-NAME>"],
        "Permission": [
          "aoss:CreateCollectionItems",
          "aoss:DeleteCollectionItems",
          "aoss:UpdateCollectionItems",
          "aoss:DescribeCollectionItems"
        ]
      },
      {
        "ResourceType": "index",
        "Resource": ["index/<COLLECTION-NAME>/*"],
        "Permission": [
          "aoss:CreateIndex",
          "aoss:DeleteIndex",
          "aoss:UpdateIndex",
          "aoss:DescribeIndex",
          "aoss:ReadDocument",
          "aoss:WriteDocument"
        ]
      }
    ],
    "Principal": ["<MIGRATION-ROLE-ARN>"]
  }]'
```

Replace `<COLLECTION-NAME>` with your collection name and `<MIGRATION-ROLE-ARN>` with the ARN from Step 1.

> If your collection already has a data access policy, use `update-access-policy` instead to add the migration role to the existing Principal list. See [Data access control for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html) for details.

### Step 3: Configure the workflow

Configure your AOSS collection as the target in your workflow configuration. The key difference from a managed OpenSearch Service target is `service: aoss` (instead of `service: es`):

```bash
workflow configure edit
```

Set the target cluster:

```yaml
targetClusters:
  target:
    endpoint: "https://<collection-id>.<region>.aoss.amazonaws.com"
    authConfig:
      sigv4:
        region: "<region>"
        service: "aoss"
```

Then follow the standard workflow: [[Workflow CLI Getting Started]].

## Related pages

- [[Migration Paths]] — Supported source and target versions
- [[Workflow CLI Getting Started]] — Configure and run your migration
- [[Capture and Replay Workflow]] — Live traffic capture and replay
- [Data access control for Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html) — AWS documentation
