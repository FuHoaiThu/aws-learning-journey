# Amazon S3 --- Static Website Hosting

> AWS Certified Cloud Practitioner \| Theory & Hands-on \| 2026-12-09

## 1. Quick Summary

- Amazon S3 can host static websites and make them accessible on the Internet.
- S3 stores and serves HTML, CSS, JavaScript, images and other static assets.
- S3 does not execute server-side application code.
- Client-side JavaScript runs in the browser and can call external backend APIs (subject to CORS and authentication requirements).
- Enable Static Website Hosting and configure Index Document and optional Error Document.
- If the website returns 403 Forbidden, check Bucket Policy and Block Public Access.
- S3 Website Endpoint supports HTTP only, not HTTPS.
- CloudFront can provide HTTPS, caching and global distribution.

## 2. Use Cases

---

Suitable for S3 Not supported directly by S3

---

Landing pages, portfolios, documentation Node.js/PHP/Python backend

HTML/CSS/JS websites Server-side rendering per request

Built Vue/React SPA Database queries executed on server

Generated Nuxt SSG pages Nuxt SSR server runtime

---

Static website does not mean non-interactive website. A static frontend may display dynamic data fetched from an external API. Use compute services such as EC2, ECS or Lambda (with a suitable architecture) for server-side logic.

## 3. Website Configuration

- Index Document: default page for root and directory-style requests, e.g. `index.html`.
- Error Document: optional custom HTML for 4xx errors, e.g. `error.html`.
- Names are case-sensitive and must match object keys.
- Redirection rules: optional routing/redirect configuration.
- Uploading files does not automatically enable website hosting or public access.

### Endpoint comparison

---

Feature REST Endpoint Website Endpoint

---

Example `https://bucket.s3.region.amazonaws.com/index.html` `http://bucket.s3-website-region.amazonaws.com/`

HTTPS Yes No

Index/Error Document behavior No Yes

Authenticated private object access Yes No

CloudFront OAC Yes No

Static Website Hosting required No Yes

---

Endpoint formats vary by region; copy the actual endpoint from the console.

## 4. S3 Security Review

- IAM policies are identity-based; Bucket Policy is resource-based.
- Access requires an applicable Allow and no overriding explicit Deny or other restriction. Cross-account authenticated access generally requires permissions on both sides.
- Bucket ARN: `arn:aws:s3:::bucket-name` (bucket-level actions).
- Object ARN: `arn:aws:s3:::bucket-name/*` (object-level actions).
- `s3:GetObject` allows reading objects, not listing, uploading or deleting them.
- ACLs are not required; keep Object Ownership = Bucket owner enforced (ACLs disabled).

### Block Public Access (BPA)

---

Setting Purpose Lab public website setting

---

BlockPublicAcls Reject new public ACLs ON

IgnorePublicAcls Ignore public ACLs ON

BlockPublicPolicy Reject new public bucket policies OFF

RestrictPublicBuckets Restrict access to buckets with public policies OFF

---

The most restrictive applicable account/bucket settings apply. Bucket-level changes cannot override account-level restrictions. Organization-level restrictions may also apply. Disabling BPA does not grant permissions by itself.

### Public read policy (demo only)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::s3-website-demo-thubth/*"
    }
  ]
}
```

This policy makes all current and future objects under the specified bucket publicly readable, subject to other restrictions. Use only public demo assets. Do not weaken account-level security on shared/company accounts.

## 5. CloudFront and HTTPS

Recommended production pattern: Browser (HTTPS) → CloudFront → private S3 REST origin using Origin Access Control (OAC).

- Keep S3 Block Public Access enabled; authorize the CloudFront distribution in the bucket policy.
- Static Website Hosting is not required for this pattern.
- Configure CloudFront Default Root Object (e.g. `index.html`) and routing/error behavior separately.
- If using the S3 Website Endpoint as a CloudFront custom origin, OAC is not supported; the origin uses HTTP and must be publicly readable for normal website access.
- HTTPS at CloudFront does not make the website endpoint itself support HTTPS.

## 6. Frontend Deployment Notes

- Vue 3/Vite: `npm run build` → upload contents of `dist/` to S3.
- Nuxt SSG: generate static output → upload contents of `.output/public/` (standard Nuxt output; verify project configuration).
- Nuxt SSR requires a compatible compute runtime.
- History-mode SPA routes such as `/about` can fail on direct access or reload because S3 looks for an object rather than running Vue Router.
- Options: Hash Mode (`/#/about`), generated HTML per route, CloudFront rewrite of appropriate navigation requests to `/index.html`, or S3 Error Document = `index.html` (response may still be 404).
- Avoid rewriting missing assets indiscriminately to HTML.

## 7. Hands-on --- AWS Management Console

**Status:** 9/9 labs completed, based on learner verification. No AWS CLI used.

### Lab 01 --- Create S3 Bucket

- Create general purpose bucket `s3-website-demo-thubth` (use unique suffix if necessary), in study region.
- Object Ownership: Bucket owner enforced; ACLs disabled.
- Block all public access: ON; Versioning: Disabled; SSE-S3; Object Lock: Disabled.
- Verify empty bucket. Completed: 8/8 checks.

### Lab 02 --- Prepare Static Website Files

Create `s3-static-website/` containing the four files below. Open `index.html` locally and verify CSS and counter. Completed: 8/8 checks.

#### index.html

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Amazon S3 Static Website</title>
    <link rel="stylesheet" href="./style.css" />
    <script src="./script.js" defer></script>
  </head>
  <body>
    <main class="container">
      <span class="badge">AWS HANDS-ON</span>
      <h1>Hello, Amazon S3!</h1>
      <p>This website is hosted on Amazon S3.</p>
      <p>No EC2. No web server to manage.</p>
      <button id="demo-button">Click me</button>
      <p id="message"></p>
    </main>
  </body>
</html>
```

#### style.css

```css
* {
  box-sizing: border-box;
}
body {
  margin: 0;
  min-height: 100vh;
  display: grid;
  place-items: center;
  font-family: Arial, sans-serif;
  background: #232f3e;
  color: #ffffff;
}
.container {
  width: min(90%, 600px);
  padding: 40px;
  text-align: center;
  background: #ffffff;
  color: #232f3e;
  border-radius: 16px;
}
.badge {
  color: #a85c00;
  font-weight: bold;
  font-size: 14px;
}
button {
  padding: 12px 24px;
  background: #ff9900;
  color: #232f3e;
  border: none;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
}
#message {
  min-height: 24px;
  color: #16803c;
}
```

#### script.js

```javascript
const button = document.getElementById("demo-button");
const message = document.getElementById("message");
let count = 0;
button.addEventListener("click", () => {
  count++;
  message.textContent = `You clicked ${count} time(s)!`;
});
```

#### error.html

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Website Error</title>
    <link rel="stylesheet" href="/style.css" />
  </head>
  <body>
    <main class="container">
      <h1>Oops!</h1>
      <p>The requested page could not be loaded.</p>
      <a href="/">Back to homepage</a>
    </main>
  </body>
</html>
```

### Lab 03 --- Upload Website Files

- Bucket → Objects → Upload → Add files → select four files (not the enclosing folder).
- Keep Standard storage class, private access, bucket default encryption.
- Verify four root object keys and Content-Type metadata: HTML `text/html`, CSS `text/css`, JS `application/javascript` or `text/javascript`.
- Keep BPA enabled and website hosting disabled. Completed: 9/9 checks.

### Lab 04 --- Enable Static Website Hosting

- Bucket → Properties → Static website hosting → Edit → Enable.
- Hosting type: Host a static website.
- Index document: `index.html`; Error document: `error.html`; redirection rules empty.
- Save and copy actual Bucket Website Endpoint. Keep bucket private. Completed: 9/9 checks.

### Lab 05 --- Test Website Endpoint (403 Forbidden)

- Open HTTP website endpoint in Incognito.
- DevTools → Network → reload → inspect main document status: 403 Forbidden / AccessDenied.
- Custom error document may also fail because it is private.
- Hosting is enabled but anonymous GetObject is not allowed. Completed: 8/8 checks.

### Lab 06 --- Configure Block Public Access & Bucket Policy

- Permissions → Block public access → Edit: keep ACL-related settings ON, turn policy-related settings OFF (see section 4).
- Save; retest: still 403 without an Allow policy.
- Permissions → Bucket policy → Edit → paste policy from section 4, adjust bucket ARN → Save.
- Reload endpoint in Incognito; verify main document returns 200 OK and assets load.
- If blocked, inspect effective BPA and other permissions; do not blindly disable account-wide protections. Completed: 10/10 checks.

### Lab 07 --- Test Website & JavaScript Interaction

- DevTools → Network → Disable cache → reload; verify document, CSS and JS return 200.
- Clear network log; click button five times: `You clicked 5 time(s)!`.
- No new S3 request is needed for this counter; browser executes JavaScript and updates DOM.
- Reload and click once: counter starts at 1. State is not persisted in S3. Completed: 8/8 checks.

### Lab 08 --- Test Custom Error Document

- Verify Index Document and Error Document settings.
- Visit `/not-found.html` → custom error page, HTTP 404.
- Visit `/error.html` directly → same content, HTTP 200.
- Click Back to homepage → HTTP 200 and working JS.
- Custom error content does not automatically change response status. Completed: 9/9 checks.

### Lab 09 --- Clean Up Resources

- Delete public Bucket Policy; retest endpoint (403).
- Restore all four bucket BPA settings; restore original account settings only if changed during lab.
- Disable Static Website Hosting.
- Verify correct demo bucket; Empty → type `permanently delete` → verify zero objects.
- Delete bucket → confirm actual bucket name → verify absent from bucket list.
- Policy removal, BPA restoration and disabling hosting are educational steps, not prerequisites for bucket deletion.
- Disabling hosting alone does not remove objects or storage charges. Completed: 10/10 checks.

## 8. HTTP Status Review

Scenario Expected status

---

Private website object 403 Forbidden
BPA policy restrictions removed but no Allow 403 Forbidden
Public readable index and assets 200 OK
Missing object on website endpoint 404 Not Found
Direct request to readable error.html 200 OK

These are website endpoint lab results; REST endpoint missing-object behavior can depend on permissions (e.g. ListBucket).

## 9. Quiz Review --- 8/10 (80%)

Correct: Q1--Q7 and Q10. Incorrect: Q8 and Q9.

- Q8: CloudFront OAC works with S3 REST origin, not Website Endpoint. Bucket can remain private and Static Website Hosting is not required. Correct choices: C, D.
- Q9: Account-level BPA restrictions still apply even if bucket-level BPA is disabled. Enabling hosting does not bypass permissions. Correct choice: D.

## 10. Exam Cheat Sheet

- Static files + minimal infrastructure management → Amazon S3.
- 403 after enabling hosting → check Bucket Policy and BPA.
- Public read only → `s3:GetObject` on object ARN.
- HTTPS + private S3 origin → CloudFront + OAC + REST endpoint.
- Default page → Index Document; custom 4xx body → Error Document.
- Server-side rendering / backend execution → Compute, not S3.
- Empty bucket before deletion; storage charges may continue while objects remain.

## 11. AWS Documentation

- https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteEndpoints.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html
- https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html

Notes: This is a standalone topic summary, not a modification of earlier S3 notes. Lab completion is based on learner confirmations, not direct AWS account inspection. CloudFront and framework deployment are theory extensions, not completed labs. CSS formatting is condensed without changing its behavior.
