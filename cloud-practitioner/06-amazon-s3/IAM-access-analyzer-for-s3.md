# Amazon S3 --- IAM Access Analyzer

## Overview

- IAM Access Analyzer for S3 helps identify potentially unintended
  external access to S3 buckets.
- It helps administrators verify that access is granted to intended
  principals.
- It is powered by AWS IAM Access Analyzer.

## Main Capabilities

- Identify publicly accessible S3 buckets.
- Identify buckets shared with AWS accounts outside the analyzer's
  zone of trust.
- Generate findings describing external access permissions.
- Help administrators review and remediate unintended access.

## Evaluated Access Configurations

- S3 Bucket Policies.
- S3 Access Control Lists (ACLs).
- S3 Access Point Policies.

## How It Works

- An external access analyzer uses an AWS account or organization as
  its zone of trust.
- It analyzes resource permissions to identify potential access from
  outside that boundary.
- A finding indicates that access is permitted, not that someone has
  actually accessed the data.
- Even an empty bucket can have an external access finding.

## Practical Scenarios

### Public Access

- A bucket policy grants public `s3:GetObject` access, and no
  applicable protection blocks that access.
- Access Analyzer identifies the public access and generates a
  finding.

### Cross-Account Access

- Account A grants Account B access to an S3 bucket.
- If Account B is outside the analyzer's zone of trust, an external
  access finding can be generated.

## Managing Findings

- Intended access: review and archive the finding if appropriate.
- Unintended access: review and modify the permissions responsible for
  the access.
- Archiving a finding does not revoke permissions.
- Removing the external access can resolve the finding after
  reevaluation.

## Important Characteristics

- Does not automatically block public or cross-account access.
- Does not automatically modify bucket policies or ACLs.
- Does not replace S3 Block Public Access.
- Analyzes permissions rather than actual access activity.
- A finding does not necessarily indicate a security vulnerability.

## Comparison with Other AWS Features

- **IAM Access Analyzer:** identifies potential external access.
- **S3 Block Public Access:** prevents public access through
  applicable restrictions.
- **S3 Bucket Policy / ACL:** defines or grants access permissions.
- **AWS CloudTrail:** records API activity, including S3 object-level
  activity when relevant data events are configured.
- **S3 Encryption:** protects data through encryption.

## AWS Cloud Practitioner Exam Tips

- Identify publicly accessible buckets → IAM Access Analyzer for S3.
- Detect unintended external access → IAM Access Analyzer.
- Prevent public access → S3 Block Public Access.
- Approved external access → Review and archive the finding.
- Unintended external access → Review and remediate permissions.
- Investigate actual API activity → AWS CloudTrail.

## Practice Exam Results

- Total questions: 10.
- Single-select: 7/7 correct.
- Multiple-select: 3/3 correct.
- Final score: 10/10 (100%).
- Result: Passed.
- Answer key: 1. C; 2. A, C, E; 3. B; 4. D; 5. A; 6. B, D; 7. C; 8.
  D; 9. A, D; 10. B.

## Learning Status

- Theory: Completed.
- Practice exam: Completed.
- Hands-on: Skipped as requested.
- Assessment: Strong understanding of the introductory concepts
  covered by this quiz. Advanced configurations and practical skills
  were not assessed.
