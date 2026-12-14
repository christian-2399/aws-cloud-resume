# AWS Cloud Resume Website

🌐 **Live site:** https://dz8lavtzcn9rf.cloudfront.net

My personal resume website, hosted on AWS with a security-first design: a **private S3 bucket** served only through **CloudFront** using **Origin Access Control (OAC)**, with HTTPS enforced and WAF protection.

## Architecture

```mermaid
flowchart LR
    U[Visitor] -->|HTTPS| CF[CloudFront CDN<br/>+ WAF]
    CF -->|Signed request via OAC| S3[(Private S3 Bucket<br/>us-east-2)]
    U -.->|Direct access blocked| S3
```

## AWS Services Used
| Service | Purpose |
|---|---|
| **Amazon S3** | Stores the site files (HTML, CSS, PDF resume) |
| **Amazon CloudFront** | Global CDN, HTTPS, caching, compression |
| **Origin Access Control (OAC)** | Lets only my CloudFront distribution read the bucket |
| **AWS WAF** | Filters common web attacks |
| **AWS CloudShell / CLI** | Created and populated the bucket from the command line |

## Security Decisions
- **Bucket is fully private:** all four S3 Block Public Access settings are enabled. Direct S3 URLs return `AccessDenied`.
- **Least-privilege bucket policy:** CloudFront may only `s3:GetObject`, and only when the request comes from my specific distribution (`AWS:SourceArn` condition), which protects against the confused-deputy problem.
- **HTTPS only:** viewer protocol policy redirects HTTP → HTTPS.
- **Read-only edge:** only `GET` and `HEAD` methods are allowed.
- **No long-lived credentials:** all work was done with temporary role credentials via CloudShell. No access keys were created.

## How I Built It
1. Created the S3 bucket with the AWS CLI in CloudShell and verified Block Public Access
2. Uploaded only the files the site needs (`index.html`, `style.css`, resume PDF)
3. Created a CloudFront distribution with OAC, which generated the scoped bucket policy
4. Set `index.html` as the default root object and enforced HTTPS
5. Verified the site loads through CloudFront while direct S3 access is denied

## Challenges & What I Learned
- **Service Control Policy (SCP) region restriction:** creating the bucket in `us-east-1` failed with an *explicit deny in a service control policy*. I read the error, recognized the block came from the AWS Organization (not my IAM permissions), and redeployed in the allowed region, `us-east-2`. Lesson: an explicit deny always overrides an allow.
- **Migrating accounts:** my original version used a public bucket with a hardcoded S3 URL. Switching to a relative link (`href="Christian_Hogue_Resume.pdf"`) made the site portable across accounts and buckets.

## Roadmap
- [ ] Visitor counter (API Gateway + Lambda + DynamoDB)
- [ ] Infrastructure as Code (Terraform or CloudFormation)
- [ ] CI/CD with GitHub Actions to deploy on every push
- [ ] Custom domain with Route 53 + ACM certificate

## Files
| File | Description |
|---|---|
| `index.html` | Site content |
| `style.css` | Styling |
