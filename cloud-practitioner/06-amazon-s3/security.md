# Amazon S3 Security

## Security Overview

### User-Based Permissions

- **IAM Policies** define which API actions IAM users, groups, or roles are allowed or denied to perform.
- Example: `s3:GetObject` allows reading an object when other applicable policies do not block it.

### Resource-Based Permissions

- **Bucket Policies:** JSON policies attached to an S3 bucket; useful for public access and cross-account permissions.
- **Object ACLs:** Legacy permissions attached to individual objects.
- **Bucket ACLs:** Legacy permissions attached to buckets; less commonly used.
- For new buckets, ACLs are disabled by default with **Object Ownership = Bucket owner enforced**.
- AWS recommends IAM Policies and Bucket Policies for most use cases.

### Permission Evaluation

- Within the same AWS account, an applicable IAM-based or resource-based Allow can grant access, subject to applicable limits.
- **Explicit Deny overrides Allow.** With no applicable Allow, access is implicitly denied.
- Direct cross-account access by an IAM principal generally requires authorization from both the principal's account and the resource owner's account.
- SCPs, permissions boundaries, and other applicable policies can restrict access.

## S3 Bucket Policies

### JSON Policy Elements

- `Version`: Policy language version, typically `2012-10-17`.
- `Statement`: One or more permission statements.
- `Sid`: Optional statement identifier.
- `Effect`: `Allow` or `Deny`.
- `Principal`: Who the resource-based policy applies to; `"*"` means everyone, including anonymous callers where public access is permitted.
- `Action`: API actions to allow or deny.
- `Resource`: Bucket or object ARNs to which the statement applies.
- `Condition`: Optional additional requirements.

### Common Uses

- Grant public read access to objects when explicitly intended.
- Grant cross-account access.
- Enforce certain request requirements (for example, particular encryption headers).

### S3 Resource ARNs

- **Bucket ARN:** `arn:aws:s3:::my-bucket` — for bucket-level actions such as `s3:ListBucket`.
- **Object ARN:** `arn:aws:s3:::my-bucket/*` — for object-level actions such as `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`.
- `*` matches all object keys inside the bucket.
- `s3:ListBucket` does not grant `s3:GetObject`, and vice versa.

## Block Public Access (BPA)

- Helps prevent accidental public exposure of S3 buckets and objects.
- Can be configured at account and bucket levels; the most restrictive applicable settings take effect.
- New buckets normally have all four BPA settings enabled.

| Setting                 | Purpose                                                                                 |
| ----------------------- | --------------------------------------------------------------------------------------- |
| `BlockPublicAcls`       | Rejects attempts to create new public ACLs. Does not remove existing ACLs.              |
| `IgnorePublicAcls`      | Ignores public grants in ACLs, including older ACLs.                                    |
| `BlockPublicPolicy`     | Rejects new or updated bucket policies that AWS considers public.                       |
| `RestrictPublicBuckets` | Restricts public and cross-account access through bucket policies classified as public. |

- Disabling bucket-level BPA **does not override** an enabled account-level BPA restriction.
- Disabling BPA does **not automatically make objects public**; an applicable policy or ACL must also grant access.
- BPA does not automatically block legitimate, authorized private access.
- Keep all four settings enabled for buckets that do not need public access.

## Encryption — Overview

- Encryption protects stored object data; access control determines who can access it.
- New S3 objects are encrypted by default with SSE-S3.
- SSE-KMS offers additional control over encryption keys.
- More detailed encryption options belong to the separate S3 Encryption topic.

---

# Hands-on — S3 Bucket Policy (AWS Management Console)

## Objective

Practice granting **public read-only access** using a bucket policy, then restore the bucket's private security posture.

## Resources

- Region: `ap-southeast-2` (Sydney), as used in the lab.
- Test bucket: `s3-security-thubth-2026` (use the actual bucket name if different).
- Test object: `security-test.txt`.

## What I Practiced

1. Created a dedicated S3 security test bucket and uploaded `security-test.txt`.
2. Located **Permissions → Block public access (bucket settings)**.
3. Disabled the applicable Block Public Access restrictions for the public-read experiment. Account-level restrictions also need to permit public-read policy use.
4. Opened **Permissions → Bucket policy → Edit**.
5. Created a bucket policy with `Principal: "*"`, `Action: "s3:GetObject"`, and an object ARN ending with `/*`.
6. Saved the public-read bucket policy.

### Public Read Bucket Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowPublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::s3-security-thubth-2026/*"
    }
  ]
}
```

**Meaning:** Anyone can request `GetObject` for objects in this bucket, provided no other applicable restriction denies the request. This policy does **not** grant `PutObject`, `DeleteObject`, or `ListBucket`.

## Validation

- Open the **Object URL** for `security-test.txt` in a private/incognito browser session.
- **Expected with public-read policy effective:** Object content is accessible without AWS sign-in.
- **Expected after removing public access:** The same anonymous request returns `AccessDenied`.

> Note: The public-read policy was applied in the hands-on exercise. The exact anonymous URL result and final cleanup are not independently confirmed in these notes.

## Clean Up and Restore Security

- Remove the public `s3:GetObject` bucket policy.
- Re-enable all four **bucket-level Block Public Access** settings.
- Check that any account-level settings changed for this exercise are restored to their intended secure values.
- Test the Object URL in an incognito window; anonymous access should be denied.
- Delete the test object and bucket if no longer needed to avoid unnecessary charges.

## Key Takeaways

- Bucket Policy is a **resource-based** policy.
- `Principal: "*"` grants permissions to everyone; use only for deliberately public resources.
- `s3:GetObject` is an **object-level action**, so the `Resource` must be an **object ARN**.
- Both the bucket policy and the applicable BPA settings affect public access.
- A public-read policy grants reading, **not** listing, uploading, or deleting by itself.
- Restore private settings immediately after the experiment.
