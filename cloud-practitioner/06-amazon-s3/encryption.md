# Amazon S3 Encryption

## Overview

- Encryption protects the contents of objects stored in Amazon S3.
- Two main approaches are Server-Side Encryption (SSE) and Client-Side Encryption (CSE).

## Server-Side Encryption (SSE)

- The client uploads an object to Amazon S3.
- S3 encrypts the data before storing it.
- S3 decrypts the object when an authorized request meets the applicable encryption requirements.
- Applications do not need to implement their own encryption logic.

### Encryption Types

- **SSE-S3:** Uses encryption keys managed by Amazon S3.
- **SSE-KMS:** Uses keys in AWS Key Management Service (AWS KMS).
- **DSSE-KMS:** Applies two layers of server-side encryption using AWS KMS.
- **SSE-C:** Uses encryption keys supplied by the customer. The customer must supply the appropriate key when retrieving the object.

### Default Encryption

- Since January 5, 2023, all new S3 object uploads are automatically encrypted at rest.
- SSE-S3 is the baseline default unless another supported encryption configuration applies.
- SSE-S3 has no additional encryption charge.
- Changing the default encryption configuration does not automatically re-encrypt existing objects.

## Client-Side Encryption (CSE)

- The client encrypts the data before uploading it to Amazon S3.
- S3 receives already encrypted data.
- The client is responsible for encryption, decryption, and managing access to encryption keys.
- The client may use AWS KMS to help manage encryption keys.
- S3 can apply an additional layer of server-side encryption to client-encrypted objects.

## Encryption at Rest vs. Encryption in Transit

- **Encryption at Rest:** Protects data while it is stored.
- **Encryption in Transit:** Protects data while it travels across a network, typically using HTTPS/TLS.
- Server-side encryption does not replace HTTPS/TLS.

## Exam Key Points

- SSE: Encryption occurs on the server side after data is received.
- CSE: Encryption occurs on the client side before upload.
- SSE-S3: S3-managed keys.
- SSE-KMS: AWS KMS keys.
- SSE-C: Customer-provided keys.
- DSSE-KMS: Two layers of server-side encryption.
- Default S3 encryption: SSE-S3.
- HTTPS/TLS: Encryption in transit.

## References

- [Protecting data with encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingEncryption.html)
- [Default bucket encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-encryption.html)