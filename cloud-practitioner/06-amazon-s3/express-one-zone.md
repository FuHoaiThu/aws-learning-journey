# Amazon S3 Express One Zone

## Overview

- A high-performance storage class designed for frequently accessed data and latency-sensitive workloads.
- Uses directory buckets to store objects within a single Availability Zone (AZ).

## Main Characteristics

- Consistent single-digit millisecond request latency.
- Supports hundreds of thousands of requests per second and scales automatically.
- Up to 10 times faster data access than S3 Standard.
- Designed for 99.999999999% (11 nines) durability and 99.95% availability.
- Lower request costs than S3 Standard do not necessarily mean lower total costs. Storage usage, request types, and access patterns affect the total bill.
- Exact request limits and pricing should be checked against current AWS documentation.

## Storage Architecture

- Uses directory buckets rather than general purpose buckets.
- Directory buckets organize objects using a hierarchical namespace.
- Users select a specific AZ when creating an Express One Zone directory bucket.
- Data is stored redundantly across multiple devices within that AZ.
- Co-locating compute resources and storage in the same AZ helps minimize latency.
- To move data from a general purpose bucket to an Express One Zone directory bucket, copy the objects to the destination bucket.

## Limitations

- No multi-AZ redundancy; physical destruction of the entire AZ may result in data loss.
- Does not support S3 Versioning, S3 Replication, static website hosting, or Lifecycle storage class transitions.
- Objects can be accessed directly without an archive restoration process.

## Comparison with Other Storage Classes

### S3 Standard

- General purpose bucket.
- Data stored across at least three AZs.
- Designed for 11 nines of durability and 99.99% availability.
- Suitable for frequently accessed data and general-purpose workloads.

### S3 One Zone-IA

- General purpose bucket.
- Data stored in one AZ.
- Designed for 11 nines of durability and 99.5% availability.
- Optimized for infrequently accessed data and lower storage costs.

### S3 Express One Zone

- Directory bucket.
- Data stored in one AZ.
- Designed for 11 nines of durability and 99.95% availability.
- Optimized for frequently accessed data, high request rates, and low latency.

## Use Cases

- Latency-sensitive and request-intensive applications.
- AI and machine learning training.
- Financial modeling.
- Interactive analytics.
- Image and video processing.
- High-performance computing (HPC).

## AWS Service Integration

- Amazon EC2: compute workloads co-located with storage.
- Amazon SageMaker: machine learning training.
- Amazon Athena: interactive data queries.
- Amazon EMR: large-scale data processing.
- AWS Glue Data Catalog: data catalog integration.

## Exam Key Points (CLF-C02)

- Single-digit millisecond latency + directory bucket = S3 Express One Zone.
- High-performance workloads in one AZ = S3 Express One Zone.
- Infrequently accessed data in one AZ = S3 One Zone-IA.
- Co-locate storage and compute in the same AZ to reduce latency.
- High durability does not imply protection against the destruction of an entire AZ.
- Lower request costs do not guarantee lower total costs.

## Practice Exam Result

- Exam format: English, single-response and multiple-response questions.
- Difficulty: Easy to Medium.
- Score: 10/10 (100%).
- Correct answers: 1. C; 2. B; 3. B, C; 4. D; 5. A; 6. B; 7. C, D; 8. C; 9. D; 10. B, D.
- All questions answered correctly.
- Topics assessed: performance, bucket architecture, co-location, storage class comparison, use cases, limitations, data protection, and pricing.

## Hands-on

- Status: Skipped by choice to avoid unnecessary AWS charges.
- No hands-on exercises were performed for this topic.

## Learning Progress

- [x] Theory completed.
- [x] Practice exam completed (10/10).
- Hands-on: Skipped.
- Overall status: Completed.

## Official References

- [Amazon S3 Express One Zone](https://aws.amazon.com/s3/storage-classes/express-one-zone/)
- [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)
- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)