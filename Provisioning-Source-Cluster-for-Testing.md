This guide walks through steps to provision an Elasticsearch cluster on EC2. The CDK that will provision this cluster can be found on the `migration-es` branch of the `opensearch-cluster-cdk` Github [forked repo](https://github.com/lewijacn/opensearch-cluster-cdk/tree/migration-es)

1. Download repository for source cluster CDK
```
git clone https://github.com/lewijacn/opensearch-cluster-cdk.git && cd opensearch-cluster-cdk && git checkout migration-es
```

2. Configure cluster dimensions


Owner: @lewijacn