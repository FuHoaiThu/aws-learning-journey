# Amazon S3 Replication

AWS Certified Cloud Practitioner --- Theory & Hands-on Notes

**Completion:** 9/9 labs completed \| **Date:** 2026-12-13 \| **Method:** AWS Management Console only

CRR was studied in theory but intentionally excluded from hands-on practice to avoid unnecessary inter-Region transfer charges.

## 1. Overview

- Amazon S3 Replication automatically and asynchronously copies eligible objects and object versions between S3 buckets.
- Replication is configured on the source bucket through replication rules.
- Replication is one-way by default; it is not a bidirectional synchronization mechanism.
- A source bucket can replicate to multiple destination buckets.
- Both buckets may belong to the same or different AWS accounts.

## 2. Types of Replication

---

Feature SRR (Same-Region Replication) CRR (Cross-Region Replication)

---

Region Same AWS Region Different AWS Regions

Versioning required Both buckets Both buckets

IAM permissions required Yes Yes

Asynchronous Yes Yes

Cross-account supported Yes Yes

Inter-Region transfer charges No Yes

Hands-on Completed Skipped

---

### SRR use cases

- Aggregate logs into a central bucket within the same Region.
- Replicate production data into a test account or environment.
- Maintain separate copies for account-level isolation.

### CRR use cases

- Meet geographic data residency or compliance requirements where applicable.
- Reduce read latency for users in another Region when applications access the regional replica.
- Maintain geographically separated copies for disaster recovery.
- Replicate data across accounts and Regions.

## 3. Requirements and configuration

- Enable S3 Versioning on both source and destination buckets.
- Configure an enabled replication rule with an appropriate destination and scope (all objects or eligible filtered objects).
- Grant Amazon S3 permission to assume an IAM role and read source versions and replicate into the destination.
- For cross-account replication, the destination bucket policy must also grant the required permissions to the source replication role.
- SSE-KMS objects require additional replication configuration and KMS permissions.
- Keep Block Public Access enabled; public access is not required.
- Replication is asynchronous; standard replication does not guarantee a fixed completion time.

### Optional features

- Delete marker replication: copies eligible user-created delete markers when enabled; not supported for tag-based rules.
- S3 Replication Time Control (RTC): designed to replicate 99.99% of new objects within 15 minutes; its SLA covers 99.9% within 15 minutes. Additional charges apply.
- Replication metrics: monitor replication latency, pending operations/bytes and failures.
- Replica modification sync: synchronizes supported replica metadata changes when appropriately configured; it is not automatic bidirectional object replication.
- Destination storage class override: optionally choose a storage class for replicas.

## 4. Live Replication vs S3 Batch Replication

---

Feature Live Replication S3 Batch Replication

---

New eligible objects/versions Automatically replicated Can process eligible existing versions on demand

Objects created before rule Not automatically replicated Can be replicated

Previously failed replication Not automatically retried after terminal failure Can be reprocessed

Execution Continuous, asynchronous On-demand batch job

---

Existing objects are not automatically copied when a live replication rule is created. Use S3 Batch Replication when existing eligible objects must be copied.

## 5. Replication status

---

Status Meaning

---

`PENDING` Source version is awaiting replication or replication is in progress

`COMPLETED` Source version has replicated successfully to all applicable destinations

`FAILED` Replication failed

`REPLICA` Destination version was created by replication

---

S3 Replication preserves the object key, content and version ID of replicated object versions. Each eligible new version is replicated, not only the latest version.

## 6. Deletion behavior

Assume Versioning is enabled on both buckets.

---

Source action Destination behavior

---

Upload new eligible object Replicated

Upload new eligible version Replicated

Normal delete without Version ID Delete marker replicated if enabled and eligible

Normal delete with delete marker replication disabled Destination remains unchanged

Permanently delete a data version by Version ID Deletion is not replicated

Permanently delete a delete marker by Version ID Deletion is not replicated

Lifecycle expiration creates a delete marker Marker is not replicated

---

A delete marker hides the object from ordinary object listings and unversioned GET requests, but previous data versions remain accessible by Version ID with appropriate permissions. Removing a delete marker can restore the previous data version if it becomes current. Removing it in the source does not automatically restore the destination.

Replication is not a complete backup strategy: unwanted new versions and eligible delete markers can also be replicated.

## 7. Hands-on environment

Resource Configuration

---

Source `onyra-s3-replication-source`
Destination `onyra-s3-replication-destination`
Region Singapore (`ap-southeast-1`) for both
Account Same AWS account
Bucket type General purpose
Object Ownership ACLs disabled
Public access Block all public access
Encryption SSE-S3
Object Lock Disabled
Rule `srr-replication-rule`

All operations were performed using AWS Console. V1, V2 and V3 below are human-readable labels, not literal AWS Version IDs.

## 8. Hands-on labs

### Lab 01 --- Create Source & Destination Buckets (8/8)

1.  Open Amazon S3 Console and create the source bucket in Singapore.
2.  Create the destination bucket in the same Region and account.
3.  Use the settings in Section 7, initially leaving Versioning disabled.
4.  Verify both buckets exist and are empty.

**Result:** Both buckets created successfully.

### Lab 02 --- Enable Versioning (8/8)

1.  Open each bucket → Properties → Bucket Versioning → Edit.
2.  Select Enable and save changes.
3.  Verify Versioning is Enabled on both buckets.
4.  Allow propagation time before uploading objects (AWS recommends waiting 15 minutes after first enabling Versioning).

**Result:** Both buckets versioned; no objects or replication rules yet.

### Lab 03 --- Upload Objects Before Replication (8/8)

Create `existing-object.txt`:

```text
Amazon S3 Replication Lab
This object was uploaded before enabling replication.
Version: 1
```

Upload it to the source bucket. Enable Show versions and verify a unique Version ID. Confirm the destination remains empty.

**Result:** One source data version, zero destination versions.

### Lab 04 --- Configure Replication Rule & IAM Role (12/12)

1.  Source bucket → Management → Replication rules → Create replication rule.
2.  Configure the following settings and save.

Setting Value

---

Name `srr-replication-rule`
Status Enabled
Scope All objects
Destination `onyra-s3-replication-destination` in this account
IAM role Create new role
SSE-KMS replication Disabled
Storage class override Disabled
RTC / metrics Disabled
Delete marker replication Enabled
Replica modification sync Disabled
Replicate existing objects No

**Result:** Rule enabled; destination still empty. Existing object not replicated.

### Lab 05 --- Test New Object Replication (10/10)

Create `hello.txt`:

```text
Amazon S3 Replication Lab
This object was uploaded after enabling replication.
Version: 1
```

1.  Upload only to the source bucket.
2.  Open object Properties and wait for replication status `COMPLETED`.
3.  Refresh destination Objects and verify `hello.txt` appears automatically.
4.  Verify destination status `REPLICA`, content and Version ID.
5.  Confirm `existing-object.txt` is absent from destination.

**Result:** Source has two data versions; destination has one.

### Lab 06 --- Test Object Version Replication (11/11)

Update the local `hello.txt` and upload to the same source key twice, using the following content for V2 and then changing the final line to `Version: 3` for V3.

```text
Amazon S3 Replication Lab
This object was updated after enabling replication.
Version: 2
```

Wait for each version to replicate before uploading the next for easier verification. Enable Show versions in both buckets, compare corresponding Version IDs and download all three destination versions to check their contents.

**Result:** Both buckets contain V1, V2 and V3 of `hello.txt`; V3 is current. The source additionally contains `existing-object.txt`.

### Lab 07 --- Test Delete Marker Replication (11/11)

1.  Verify Delete marker replication is Enabled.
2.  Source → Objects → turn Show versions OFF.
3.  Select `hello.txt` and perform a normal Delete.
4.  Turn Show versions ON and verify a current delete marker plus three data versions.
5.  Wait for replication and verify the same state in the destination.
6.  Download destination V3 using Show versions to confirm the data remains accessible.

**Result:** `hello.txt` is hidden in both buckets; both retain three data versions and one delete marker.

### Lab 08 --- Test Permanent Version Deletion (12/12)

**Part A --- Permanently delete V2**

1.  Source → Objects → Show versions ON.
2.  Select only V2 of `hello.txt` by its Version ID and delete permanently.
3.  Verify V2 is absent in source but still present in destination.
4.  Download destination V2 and verify its content.

**Part B --- Permanently delete the delete marker**

1.  Select only the source delete marker and delete permanently.
2.  Turn Show versions OFF and verify `hello.txt` reappears with V3 content.
3.  Verify the destination still has its delete marker and remains hidden in normal listings.

**Result:** Neither permanent deletion was replicated.

Item Source Destination

---

`existing-object.txt` V1 Absent
`hello.txt` V1 Retained Retained
`hello.txt` V2 Deleted Retained
`hello.txt` V3 Current Noncurrent
Delete marker Absent Current
Visible objects 2 0
Total data versions 3 3

### Lab 09 --- Clean Up Resources (10/10)

1.  Record the IAM role name used by the replication rule.
2.  Delete `srr-replication-rule` from the source bucket.
3.  Empty the source bucket using the S3 Console Empty action and confirm permanent deletion.
4.  Empty the destination bucket, including all noncurrent versions and delete markers.
5.  Verify both buckets are empty with Show versions enabled.
6.  Delete both buckets, confirming their exact names.
7.  Delete the IAM role created exclusively for this lab and any dedicated unused customer-managed policy, if present.
8.  Verify no lab resources remain. Billing information may be delayed.

**Result:** Cleanup completed as confirmed by the learner. No CRR resources were required.

## 9. Lab progress summary

Lab Topic Checklist Status

---

01 Create buckets 8/8 Completed
02 Enable Versioning 8/8 Completed
03 Upload before replication 8/8 Completed
04 Configure rule and IAM 12/12 Completed
05 New object replication 10/10 Completed
06 Version replication 11/11 Completed
07 Delete marker replication 11/11 Completed
08 Permanent version deletion 12/12 Completed
09 Cleanup 10/10 Completed
--- CRR hands-on --- Intentionally skipped

**Total: 9/9 labs; 90/90 checklist items.**

## 10. Exam quick review

- Same Region → SRR; different Regions → CRR.
- Both buckets require Versioning and appropriate IAM permissions.
- Replication is asynchronous and supports cross-account destinations.
- Existing objects → S3 Batch Replication.
- New eligible versions → Live Replication.
- Normal delete → configurable delete marker replication.
- Permanent deletion by Version ID → not replicated.
- Lifecycle-generated delete markers → not replicated.
- CRR incurs inter-Region data transfer charges; both types can incur storage and replication request charges.
- Delete all versions and delete markers during cleanup, not just visible objects.

## 11. Official AWS reference links

- [S3 Replication overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html)
- [What S3 Replication does and does not replicate](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-what-is-isnot-replicated.html)
- [Replication status](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-status.html)
- [S3 Replication Time Control](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-time-control.html)
- [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)

Notes are consolidated from the study session and learner-reported results; AWS account state, actual Version IDs, billing and current documentation were not independently inspected. The RTC SLA distinction corrects the earlier study note.
