# Amazon S3 Storage Classes

AWS Certified Cloud Practitioner (CLF-C02) — Theory and Hands-on Notes

## 1. Overview

- A storage class determines an object's storage pricing, access characteristics and resilience.
- Storage class is an object-level property. Objects in one general purpose bucket may use different classes.
- S3 Standard is the default class for ordinary uploads.
- A class can be selected during upload or changed later through a copy operation (including the console's Edit storage class action) or eligible Lifecycle transitions.
- Choose a class based on access frequency, retrieval latency, resilience and total cost rather than storage price alone.

## 2. Durability and Availability

- Durability describes the likelihood of retaining data without loss.
- Availability describes the ability to access data when needed.
- All seven classes covered here are designed for 99.999999999% (11 nines) durability.
- Standard, Standard-IA, the Glacier classes and Intelligent-Tiering store data across multiple Availability Zones (AZs).
- One Zone-IA stores data in a single AZ and is not resilient to the destruction of that AZ, despite its designed durability rating.

## 3. Storage Classes

### S3 Standard

- Designed availability: 99.99%.
- Suitable for frequently accessed data, websites and active applications.
- Millisecond access; no restore required.
- No minimum storage duration or retrieval fee.
- Multi-AZ resilience.

### S3 Standard-Infrequent Access (Standard-IA)

- Designed availability: 99.9%.
- Suitable for infrequently accessed data that requires immediate access, such as important backups.
- Millisecond access; no restore required.
- Multi-AZ resilience.
- Minimum storage duration: 30 days.
- Minimum billable object size: 128 KB.
- Retrieval fees apply.

### S3 One Zone-Infrequent Access (One Zone-IA)

- Designed availability: 99.5%.
- Suitable for recreatable data or secondary backups that do not require multi-AZ resilience.
- Millisecond access; no restore required.
- Single-AZ storage; data may be lost if the AZ is destroyed.
- Minimum storage duration: 30 days.
- Minimum billable object size: 128 KB.
- Retrieval fees apply.

### S3 Glacier Instant Retrieval

- Designed availability: 99.9%.
- Suitable for rarely accessed archives requiring immediate access.
- Millisecond access; no restore required.
- Minimum storage duration: 90 days.
- Minimum billable object size: 128 KB.
- Retrieval fees apply.

### S3 Glacier Flexible Retrieval

- Suitable for archives and backups that can tolerate delayed access.
- Minimum storage duration: 90 days.
- Restore required before ordinary object access.
- Expedited retrieval: typically 1–5 minutes, subject to availability and object size.
- Standard retrieval: typically 3–5 hours.
- Bulk retrieval: typically 5–12 hours; bulk retrieval is free for this class.
- Other retrieval options may incur fees.

### S3 Glacier Deep Archive

- Suitable for long-term retention, compliance archives and rarely accessed historical records.
- Minimum storage duration: 180 days.
- Restore required before ordinary object access.
- Standard retrieval: typically within 12 hours.
- Bulk retrieval: typically within 48 hours.
- Retrieval fees apply.

### S3 Intelligent-Tiering

- Designed availability: 99.9%.
- Suitable for unknown, changing or unpredictable access patterns.
- Automatically moves eligible objects between access tiers based on access patterns.
- No minimum storage duration or retrieval fees; monitoring and automation fees apply to eligible objects.
- Objects smaller than 128 KB remain in Frequent Access and are not charged monitoring and automation fees.

#### Automatic access tiers

- Frequent Access: initial tier for newly uploaded objects.
- Infrequent Access: after 30 consecutive days without access.
- Archive Instant Access: after 90 consecutive days without access.
- These three tiers provide millisecond access without a restore operation.

#### Optional asynchronous archive tiers

- Archive Access: configurable from 90 to 730 days without access.
- Deep Archive Access: configurable from 180 to 730 days without access.
- These tiers must be enabled explicitly and require restoration before ordinary access.
- Standard and bulk retrievals are free; expedited retrieval from Archive Access may incur charges.
- Accessing an object in an instant-access tier moves it back to Frequent Access when the access operation qualifies.
- Restoring an object from an optional archive tier moves it back to Frequent Access after restoration completes.
- Moving between access tiers does not change the object's storage class: it remains INTELLIGENT_TIERING.
- Unlike a standalone Glacier Flexible Retrieval or Deep Archive restore, an Intelligent-Tiering restore does not create a temporary restored copy with a user-selected expiry period.

## 4. Minimum Storage Duration and Billing

- Standard and Intelligent-Tiering: no minimum storage duration.
- Standard-IA and One Zone-IA: 30 days.
- Glacier Instant Retrieval and Glacier Flexible Retrieval: 90 days.
- Glacier Deep Archive: 180 days.
- Minimum duration is a billing rule, not a restriction on deletion or access.
- Deleting, overwriting or transitioning an object out of a class before its minimum duration ends can incur a prorated charge for the remaining period.
- The minimum duration is measured from entry into the relevant storage class, not necessarily the original upload date.
- Objects are not automatically deleted when the minimum duration expires. Normal storage charges continue while they remain stored.
- Downloading an object does not itself reset the minimum duration or cause early deletion, but retrieval, request and data transfer fees may apply.

### Example A — Early deletion

- Upload an object to Standard-IA and permanently delete it after 10 days.
- Actual storage duration: 10 days.
- Early deletion charge: equivalent to the remaining 20 days.
- Total billable storage duration: 30 days.

### Example B — Changing classes

- Store an object in Standard-IA for 20 days.
- Manually move it to Glacier Deep Archive and delete it after 100 days in that class.
- Standard-IA early deletion charge: 10 days.
- Deep Archive early deletion charge: 80 days.
- Each class has its own minimum-duration calculation.

### Example C — Keeping an object beyond the minimum

- Keep a Deep Archive object for 300 days.
- The minimum duration is 180 days, but storage is billed for all 300 days.
- No early deletion charge applies when it is deleted after 300 days.

## 5. Other Cost Considerations

- Minimum billable object size is different from minimum storage duration.
- Standard-IA, One Zone-IA and Glacier Instant Retrieval bill objects smaller than 128 KB as 128 KB.
- Glacier Flexible Retrieval and Deep Archive have 40 KB of additional per-object metadata overhead: 8 KB billed at Standard rates and 32 KB at the respective archive class rate.
- Consider storage, requests, retrieval, transitions, restoration, monitoring and data transfer charges as applicable.
- Standalone Glacier Flexible Retrieval and Deep Archive restores generally create a temporary accessible copy billed at Standard rates while the original archive remains billed at its archive rate.
- Exact pricing depends on region and current AWS pricing. No live pricing or actual account charges were verified for this lab.

## 6. Exam Selection Guide

- Frequently accessed data: Standard.
- Infrequently accessed critical data requiring immediate access and multi-AZ resilience: Standard-IA.
- Infrequently accessed recreatable data requiring immediate access without multi-AZ resilience: One Zone-IA.
- Rarely accessed archives requiring immediate access: Glacier Instant Retrieval.
- Archives that can tolerate minutes or hours of retrieval delay: Glacier Flexible Retrieval.
- Long-term archives that can tolerate hours of retrieval delay: Glacier Deep Archive.
- Unpredictable access patterns: Intelligent-Tiering.
- Do not confuse durability with availability or AZ-level resilience.
- Do not confuse Intelligent-Tiering access tiers with independent storage classes.
- Manual storage class changes and Lifecycle transitions are distinct; Lifecycle has additional transition eligibility and timing rules.

## 7. Practice Exam Review

- Initial practice exam: 18/20 (90%).
- Review area 1: choose Standard-IA rather than One Zone-IA when data must survive the loss of an AZ and remain immediately accessible.
- Review area 2: calculate minimum storage duration independently for each class when an object changes classes.

## 8. Hands-on Environment

- Interface: AWS Management Console only.
- Region: Asia Pacific (Sydney), ap-southeast-2.
- Bucket: s3-storage-classes-demo-thubth (suggested lab name).
- Bucket type: General purpose.
- Test files: hello.txt and backup.txt.
- Scope: Standard and Standard-IA only, to demonstrate the two basic storage class selection methods while limiting cost.
- Glacier restoration, Intelligent-Tiering configuration and Lifecycle rules were not performed.

## 9. Hands-on Labs

### Lab 01 — Create S3 Bucket

Status: Completed (8/8 checks).

- Open Amazon S3 in the AWS Console.
- Choose General purpose buckets and Create bucket.
- Select Sydney and enter a globally unique bucket name.
- Disable ACLs using Bucket owner enforced.
- Keep Block all public access enabled.
- Leave Bucket Versioning disabled to avoid retaining old versions during the lab.
- Keep default SSE-S3 encryption.
- Create the bucket and verify that it is empty.

Result: A private, empty, unversioned general purpose bucket was prepared.

### Lab 02 — Upload Object with Default Storage Class

Status: Completed (8/8 checks).

Create hello.txt with the following content:

```text
Hello Amazon S3!
This file is used to test S3 Storage Classes.
```

- Open the bucket and choose Objects > Upload > Add files.
- Select hello.txt.
- Expand Properties and verify that Standard is selected by default.
- Upload the file successfully.
- Verify Standard in the Objects list and object properties.
- Download the object and compare its content with the original file.
- Keep the object for the next lab.

Result: hello.txt used S3 Standard and was accessible without a restore operation.

### Lab 03 — Change Object Storage Class

Status: Completed (8/8 checks).

- Open the bucket and verify that hello.txt uses Standard.
- Select hello.txt and choose Actions > Edit storage class.
- Select Standard-IA and save the changes.
- Verify the new class in the Objects list and object properties.
- Verify that the key and object size remain unchanged.
- Download the object and verify its original content.
- Keep the object in Standard-IA for cleanup.

Result: hello.txt changed from Standard to Standard-IA. Its content remained unchanged and direct download was successful.

Cost observations:

- Standard has no minimum duration, so leaving it does not trigger an early deletion charge.
- The 30-day Standard-IA minimum begins when the object enters that class.
- The console changes the class through a copy operation, which can incur request charges.
- Downloading from Standard-IA can incur retrieval charges.
- A copy operation can update object metadata such as the last-modified timestamp; unchanged content does not mean every property remains unchanged.

### Lab 04 — Upload Object with a Specific Storage Class

Status: Completed (7/7 checks).

Create backup.txt with the following content:

```text
This is a backup file.
It is uploaded directly to S3 Standard-IA.
```

- Open the bucket and choose Objects > Upload > Add files.
- Select backup.txt.
- Expand Properties and select Standard-IA instead of Standard.
- Upload the file successfully.
- Verify that both hello.txt and backup.txt use Standard-IA.
- Verify backup.txt's storage class in object properties.

Result: backup.txt was uploaded directly to Standard-IA without first entering Standard.

Comparison:

- hello.txt: uploaded to Standard, then manually changed to Standard-IA. Its minimum duration began at the class change.
- backup.txt: uploaded directly to Standard-IA. Its minimum duration began at upload.
- Both objects ended in the same class, although their upload histories differed.
- Different classes can coexist in a bucket; the final state of this particular lab contained two objects in the same class.

### Lab 05 — Clean Up Resources

Status: Completed (8/8 checks).

- Open the test bucket and verify both objects use Standard-IA.
- Select both objects and choose Delete.
- Enter the requested permanent-deletion confirmation and delete the objects.
- Verify that the bucket is empty.
- Return to General purpose buckets and select the test bucket.
- Choose Delete and enter the bucket name to confirm.
- Verify that the bucket no longer appears in the list.

Result: Both test objects and the test bucket were deleted, according to the completed checklist.

Cost observations:

- Versioning was not enabled, so ordinary deletion did not retain data versions or create delete markers.
- Both Standard-IA objects were deleted before their 30-day minimum duration expired.
- Early deletion charges apply for the remaining minimum duration; the small test files limit the expected storage cost.
- Cleanup prevents future ongoing storage charges for these resources but does not cancel incurred charges.
- Actual billing was not inspected.

## 10. Completion Summary

- Theory: all seven storage classes covered.
- Practice exam: 18/20 (90%).
- Hands-on: 5/5 labs completed, 39/39 checklist items confirmed.
- Tested: default class selection, manual class change, direct upload to a specified class, immediate retrieval and resource cleanup.
- Intentionally omitted: hands-on testing of the other five classes, Glacier restore, Intelligent-Tiering automation and Lifecycle rules.
- All lab completion results are based on learner confirmation, not independent inspection of the AWS account.

## 11. Official References

- [Amazon S3 storage classes](https://aws.amazon.com/s3/storage-classes/)
- [Understanding and managing Amazon S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
- [Amazon S3 Intelligent-Tiering](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-overview.html)
- [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)
- [Restoring archived objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects.html)

These links are provided for further reference; current prices and documentation were not independently checked during compilation.