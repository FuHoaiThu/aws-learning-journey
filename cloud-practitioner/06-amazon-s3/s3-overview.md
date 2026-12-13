# Amazon S3 --- Overview & Hands-on

AWS Certified Cloud Practitioner (CLF-C02) \| Completed: 2026-12-03

## 1. Overview

- Amazon Simple Storage Service (S3) is a managed object storage service.
- Automatically scales without provisioning storage capacity. A general purpose bucket has no fixed limit on total stored data or number of objects.
- Designed for 99.999999999% durability; durability is different from availability.
- Strong read-after-write consistency for object writes, deletes and listings.
- New buckets are private by default; new uploads are encrypted at rest by default (SSE-S3 unless another encryption configuration applies).

## 2. Use Cases

- Backup and storage; disaster recovery; archiving.
- Hybrid cloud storage; application and media hosting.
- Data lakes and big data analytics; software distribution; static website hosting (requires appropriate configuration).

## 3. Buckets

- Objects are stored in buckets. A general purpose bucket belongs to one AWS Region, although S3 has a global-facing console.
- Shared Global Namespace: bucket names must be unique across accounts and Regions within an AWS partition. Deleting a bucket may release its name for another account to claim; emptying it does not.
- Account Regional Namespace: names include an account and Region suffix, e.g. `company-backup-123456789012-ap-southeast-2-an`. The same chosen prefix can be reused across Regions, but the full names differ. Other accounts cannot claim names in your account regional namespace.
- General purpose bucket naming: 3--63 characters, lowercase letters, numbers, hyphens and periods; begin and end with a letter or number; no underscores, uppercase, adjacent periods or IP-address format. Reserved prefixes/suffixes include `xn--` and `-s3alias`; additional AWS restrictions apply.

## 4. Objects, Keys and Prefixes

- An object contains data, a key and metadata; it may also have tags and a version ID.
- Maximum object size: 50 TB (course limit; see current AWS documentation for service limits). A single PUT supports up to 5 GB; larger objects require multipart upload.
- General purpose buckets have a flat key namespace, not a real directory hierarchy.
- Object key = complete name within the bucket, including any slash-separated prefix. Example: `documents/2026/report.txt`.
- S3 URI: `s3://s3-demo-thubth/documents/2026/report.txt`. The bucket name is not part of the object key.
- Console folders may be represented by zero-byte objects ending in `/` (folder markers).
- Keys and prefixes are case-sensitive. `Documents/report.txt` and `documents/report.txt` are distinct objects.
- Prefix filtering matches the beginning of a key, like JavaScript `startsWith()`, not `includes()`.

Key Matches `documents/2026`?

---

documents/2026/report.txt Yes
documents/2026-summary.pdf Yes
Documents/2026/report.txt No
archive/documents/2026/report.txt No

Adding a trailing slash (`documents/2026/`) excludes `documents/2026-summary.pdf`. Console navigation can group results by folder and search relative to the current location.

## 5. Multipart Upload

- Recommended for objects around 100 MB or larger; required above the single PUT limit of 5 GB.
- Initiate upload → upload parts (possibly in parallel) → complete upload to assemble one object.
- Retry failed parts independently instead of uploading the entire object again; uploads can be paused and resumed with the required upload state.
- Incomplete uploaded parts incur storage charges until the upload is completed or aborted.
- S3 Lifecycle can abort incomplete multipart uploads automatically (concept only; detailed Lifecycle configuration is deferred).
- Hands-on status: theory only; no large-file or API/CLI multipart experiment was performed.

## 6. Object Metadata

Metadata describes an object using key-value information.

---

Type Examples Notes

---

System-defined, S3-controlled Content-Length, Last-Modified, ETag Not directly user-editable

System-defined, user-configurable Content-Type, Cache-Control, Content-Disposition Can be specified when writing/copying an object

User-defined x-amz-meta-author, x-amz-meta-description Custom metadata; 2 KB limit for user-defined metadata in PUT requests

---

- REST API user-defined metadata uses the `x-amz-meta-` prefix; S3 stores user-defined metadata keys in lowercase.
- ETag is not always an MD5 checksum (e.g. multipart uploads).
- User-defined metadata cannot be edited in place. Copy/rewrite the object with new metadata, preserving other desired metadata when replacing it.
- With Versioning enabled, rewriting metadata creates a new full object version.

## 7. Object Tags

- Custom key-value pairs for categorization and management; maximum 10 tags per object.
- Keys and values are case-sensitive; Unicode is supported within AWS tagging constraints.
- Tags can be updated independently without rewriting object data or creating a new version ID.
- Tags are associated with individual object versions; a new upload does not automatically inherit previous tags.
- Tags can be used in supported IAM policy conditions and Lifecycle filters. Tags alone do not change permissions or retention.

Feature Metadata Tags

---

Main purpose Describe object Categorize/manage object
Independent update No (user-defined) Yes
New version on update (enabled) Yes, via rewrite No
Last-Modified on update Changes via rewrite Unchanged
Lifecycle tag filtering No Yes
Limit 2 KB user-defined 10 tags/object

## 8. Versioning and Version ID

- Versioning is configured at bucket level. Initial state: unversioned (disabled).
- Existing objects retain the `null` version ID when Versioning is first enabled.
- New writes to the same key create new versions with S3-generated version IDs; old versions are retained.
- Current version = latest version; noncurrent versions = older versions.
- GET without a version ID retrieves the current data version (unless a delete marker is current). GET with a version ID retrieves that specific data version.
- Show versions is only a console display option; hiding versions does not delete them.
- After enabling Versioning for the first time, AWS recommends waiting 15 minutes before writes/deletes.
- Once enabled, Versioning can be suspended and re-enabled, but cannot return to the original unversioned state.
- Suspension retains existing versions and their storage charges. New writes while suspended use the null version ID and can replace an existing null version.

### Delete Marker and Recovery

- A simple DELETE without a version ID in an enabled bucket creates a delete marker as the current version; previous data versions remain.
- A normal GET returns 404 when the current version is a delete marker (assuming appropriate permissions).
- Removing the current delete marker reveals the preceding version; recovery succeeds if that version contains data.
- Deleting a specific version ID permanently removes that version, subject to permissions and retention protections.
- Restore old content by copying or re-uploading it as a new current version. Re-uploading content does not automatically restore metadata or tags.
- A delete marker has its own version ID and consumes storage based on the UTF-8 byte length of the key.

### Versioning Storage Costs

- Each data version stores the full object, not just differences (no delta storage assumption).
- Total data storage = sum of all current and noncurrent data version sizes.
- Example: a 10 MB object uploaded three times with Versioning enabled consumes 30 MB of object data.
- Simple deletion and suspension do not remove old versions or their charges.
- Permanently delete unnecessary versions, or use Lifecycle noncurrent version expiration (detailed configuration deferred).
- Charges may also include requests, tags, data transfer and delete marker storage.

## 9. Hands-on Environment

- AWS Management Console only; Region: Asia Pacific (Sydney), `ap-southeast-2`.
- Bucket: `s3-demo-thubth`; general purpose, Shared Global Namespace.
- S3 Standard, SSE-S3, Block Public Access enabled, ACLs disabled (bucket owner enforced).
- Small TXT files; no EC2, KMS, Transfer Acceleration or large multipart experiment required.
- Versioning initially disabled, enabled in Lab 06.

### Lab 01 --- Create S3 Bucket (7/7)

- Create the bucket with the settings above; verify Region, privacy, encryption and initial Versioning state.
- Result: bucket created successfully.

### Lab 02 --- Upload & Manage Objects (8/8)

- Upload `hello.txt`, `report.txt`, `notes.txt` to the root.
- Inspect object key, S3 URI, size, storage class and last modified time.
- Download and verify content. An unsigned object URL returns AccessDenied for the private object.
- Overwrite `hello.txt` with `Hello Amazon S3! This is version 2.` while Versioning is disabled.
- Result: three file objects; previous content is not retained by S3 Versioning.

### Lab 03 --- Object Key & Prefix Filtering (8/8)

- Create folders `documents/`, `archive/`, `Documents/`, `documents/2026/`, `documents/2025/`.
- Upload six additional files:
  - `documents/report.txt`
  - `documents/2026/report.txt`
  - `documents/2026/notes.txt`
  - `documents/2025/report.txt`
  - `Documents/report.txt`
  - `archive/report.txt`
- Test prefixes `doc`, `Doc`, `documents/`, `documents/2026/`, `report`, `2026`, `archive/`.
- Result: nine file objects and five expected folder markers; verified full keys and case sensitivity.

### Lab 04 --- Object Metadata (8/8)

- Inspect system-defined metadata on `hello.txt`.
- Actions → Copy → same bucket/root → Specify settings → Replace all metadata.
- Preserve `Content-Type: text/plain`; add `x-amz-meta-author: AWS Student` and `x-amz-meta-description: S3 Hands-on Lab`.
- Repeat copy to change author to `Cloud Practitioner`.
- Result: key, file size and content unchanged; last modified updated; metadata changed through object rewrite.

### Lab 05 --- Object Tags (8/8)

- Properties → Tags → Edit; add Environment=Development, Project=AWS-Learning, Department=Engineering.
- Change Environment to Production; verify metadata, ETag and last modified remain unchanged.
- Add `environment=Testing` to verify case sensitivity; remove it afterward.
- Test the 10-tag limit in the console without saving all ten tags.
- Result: three retained tags on the original version; no object rewrite required.

### Lab 06 --- S3 Versioning & Version ID (11/11)

- Enable Bucket Versioning; inspect existing null versions with Show versions.
- Upload V2 and V3 of `hello.txt` with distinct test content. Download all three versions independently.
- Recorded sizes: V1=53 B, V2=38 B, V3=38 B; total 129 B.
- Update V3 tags: no new version. Copy V3 with new metadata: creates V4.
- Suspend Versioning and confirm existing versions remain; re-enable before next lab.
- Result: four data versions; estimated total 167 B (V4 assumed same size as V3).

### Lab 07 --- Delete Marker & Object Recovery (11/11)

- With Show versions OFF, delete `hello.txt`; enable Show versions to inspect the delete marker and four retained data versions.
- Download V4 while the key is hidden; delete only the marker to restore V4.
- Permanently delete V2 by version ID; remaining estimated data storage: 129 B.
- Download V1 (null) and re-upload as V5 to restore its content while retaining history.
- Result: V1, V3, V4, V5; four data versions, no delete marker, Versioning enabled. Estimated data storage: 182 B.

### Lab 08 --- Clean Up Resources (completed)

- Select the practice bucket → Empty → confirm permanent deletion.
- Verify Show versions ON has no objects, versions, folder markers or delete markers.
- Delete the empty bucket; refresh the bucket list; review Billing and Cost Management.
- Result: user confirmed cleanup completed. No ongoing storage charges expected from this deleted bucket; previously incurred charges may still appear later.
- Counts and storage estimates above are based on reported lab results, not a live AWS account inspection.

## 10. CLF-C02 Exam Traps

---

Common trap Correct understanding

---

S3 is global, so buckets have no Region Buckets are regional

Emptying a bucket releases its name Only deletion may release a shared global name

Prefix means any substring Prefix matches the start of a key

Folders are real directories General purpose buckets use flat keys

Retry the entire multipart upload Retry failed parts independently

Incomplete uploads are free Uploaded parts incur storage charges

Metadata and tags update the same way Metadata requires rewrite; tags do not

Tag keys/values ignore case Both are case-sensitive

Enabling Versioning changes old null IDs Existing null IDs remain

Versioning stores only changed bytes Each version stores full data

Simple delete frees old version storage Creates a marker; data remains

Suspend removes old versions Old versions remain and incur charges

Show versions OFF means no old versions It only changes display

---

## 11. Learning Assessment

- Eight core theory topics completed, with Vietnamese and English reinforcement questions.
- Comprehensive English practice exam: 19/20 (95%).
- Main error: assuming version storage uses differences rather than full object sizes. Targeted follow-up practice completed with three consecutive correct answers.
- Eight hands-on labs completed, including cleanup. Completion is based on user confirmation.
- Deferred: detailed S3 Lifecycle Rules, Storage Classes and direct multipart upload experiment. Lifecycle was mentioned only as a relevant theory concept, not completed as a lab.

## References

- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Bucket naming rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html)
- [Object keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-keys.html)
- [Multipart upload overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [Object metadata](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingMetadata.html)
- [Object tagging](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-tagging.html)
- [Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- [Delete markers](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DeleteMarker.html)
- [Emptying a bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html)
