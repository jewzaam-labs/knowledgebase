# S3-Compatible Object Stores: Bucket-Count Limits

Limits relevant when designing one bucket per tenant. Found while designing a multi-user web service on a home k3s cluster (source repo is not public). Values as published on 2026-12-25.

| Store | Bucket limit | Source |
| --- | --- | --- |
| MinIO | 500,000 buckets (soft limit); bucket name max 63 bytes | [MinIO thresholds](https://min.io/docs/minio/linux/operations/concepts/thresholds.html) |
| Amazon S3 | "By default, you can create up to 10,000 general purpose buckets per AWS account"; more via a Service Quotas request; above the default quota only paginated `ListBuckets` requests work | [S3 bucket restrictions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/BucketRestrictions.html) |
| Cloudflare R2 | 1,000,000 buckets per account by default; "the first 100,000 buckets are included. Each additional bucket costs $0.10 per month" | [R2 limits](https://developers.cloudflare.com/r2/platform/limits/) |

- S3 general purpose bucket names share one global namespace, so per-tenant names need a prefix plus a random id.
- Observed design consequence: a bucket per tenant lets the store enforce per-tenant policy, quota, retention and one-step deletion. It does not separate services from each other when every service credential spans all tenant buckets, and some service needs create/delete-bucket rights.
