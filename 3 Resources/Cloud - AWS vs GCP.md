---
tags: [resource, cloud, deployment]
---

# Cloud — AWS vs GCP

The stack is portable. Both clouds offer managed PostgreSQL with pgvector and access to Claude, so **this is a business decision, not an engineering one**.

## Five items to build before any cloud move

About three days. No rewrite.

| # | Item | State |
| --- | --- | --- |
| 1 | Dockerfile for the application | Not built |
| 2 | Secrets out of source code | Not done. `rag_reader` password is in `config.py` |
| 3 | Dependency lock file | Not built. An unpinned `anthropic>=0.40.0` once resolved to 2.6.0 and broke every call |
| 4 | Object storage for PDFs and page images | Not done. Local disk today |
| 5 | Infrastructure as code | Not built |

## Service mapping

| Need | GCP | AWS |
| --- | --- | --- |
| PostgreSQL with pgvector | Cloud SQL | RDS |
| Application hosting | Cloud Run | App Runner |
| Batch ingestion jobs | Cloud Run Jobs | AWS Batch |
| Object storage | Cloud Storage | S3 |
| Secrets | Secret Manager | Secrets Manager |
| Logs and metrics | Cloud Logging | CloudWatch |
| Container registry | Artifact Registry | ECR |
| Scheduled runs | Cloud Scheduler | EventBridge |
| Claude access | Vertex AI | Bedrock |
| GPU, if the reranker is switched on | Cloud Run GPU | SageMaker |

## What actually decides it

1. **Whose account.** It should be CENGRS's, or the migration is done twice.
2. **What their IT already runs.** The cloud their team can already operate is the cheaper cloud, whatever the price list says.
3. **What each contract says about training on their data.**

## On the VPS question

Nataraj asked whether a VPS with self-managed PostgreSQL would do instead. For a pilot, yes. It stops being enough at the point where backups, failover, vector index tuning and client-controlled access all matter at once — which is the same point at which 4,000 reports arrive.

**Cost cannot be quoted until token consumption is measured.** See [[Observability plan]].

Related: [[Tech stack]], [[Security]]
