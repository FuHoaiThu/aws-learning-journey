# AWS Storage Gateway — AWS Certified Cloud Practitioner (CLF-C02)

## 1. Hybrid Cloud for Storage

- **Hybrid Cloud** combines on-premises infrastructure with cloud infrastructure.
  - Part of the infrastructure runs on-premises.
  - Part of the infrastructure runs in the AWS Cloud.
- Reasons for using Hybrid Cloud:
  - Long Cloud Migrations
  - Security Requirements
  - Compliance Requirements
  - IT Strategy
- **AWS Storage Gateway** helps organizations build hybrid cloud storage solutions.

## 2. AWS Cloud Native Storage Options

- **Block Storage**
  - Amazon EBS
  - EC2 Instance Store
- **File Storage**
  - Amazon EFS
  - Amazon FSx
- **Object Storage**
  - Amazon S3
  - S3 Glacier storage classes

## 3. AWS Storage Gateway

- A **Hybrid Cloud Storage Service** that connects on-premises environments with AWS Cloud Storage.
- Allows on-premises applications to use AWS Cloud Storage through standard storage protocols.
- Helps organizations extend existing storage infrastructure to AWS without major application changes.
- Can use **Local Cache** to provide low-latency access to frequently accessed data.
- Common use cases:
  - Backup and Restore
  - Disaster Recovery
  - Tiered Storage
  - Hybrid Cloud Storage

### Types of Storage Gateway

- File Gateway
- Volume Gateway
- Tape Gateway

## 4. Key Exam Takeaways

- **Hybrid Cloud** = on-premises infrastructure + cloud infrastructure.
- **AWS Storage Gateway** = hybrid cloud storage integration.
- **Block Storage** = Amazon EBS, EC2 Instance Store.
- **File Storage** = Amazon EFS, Amazon FSx.
- **Object Storage** = Amazon S3, S3 Glacier storage classes.
- **Local Cache** = low-latency access to frequently accessed data.
- **Main use cases** = backup and restore, disaster recovery, tiered storage, hybrid cloud storage.
- **Three gateway types** = File Gateway, Volume Gateway, Tape Gateway.

## 5. Practice Exam Result

- Exam: AWS Cloud Practitioner — AWS Storage Gateway
- Total questions: 10
- Question types: 7 single-select and 3 multiple-select
- Correct answers: **10/10**
- Score: **100%**
- Result: **Completed**
- Incorrect questions: **None**

### Exam Coverage

- Hybrid Cloud for Storage: Questions 1, 3 — **2/2**
- AWS Cloud Native Storage Options: Questions 4, 5, 9 — **3/3**
- AWS Storage Gateway: Questions 2, 6, 7, 8, 10 — **5/5**

## 6. Study Scope

This note intentionally covers only the material studied so far. The following details are **out of scope for now**:

- NFS, SMB, and iSCSI protocol details
- Cached Volumes vs. Stored Volumes
- Virtual Tape Library (VTL) implementation
- Gateway deployment and operational configuration
- In-depth comparisons with AWS DataSync and other transfer services

## 7. Official References

- AWS Storage Gateway: https://aws.amazon.com/storagegateway/
- AWS Storage Gateway Documentation: https://docs.aws.amazon.com/storagegateway/
- AWS Certified Cloud Practitioner: https://aws.amazon.com/certification/certified-cloud-practitioner/