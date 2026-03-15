# CloudPosture — AI-Powered Cloud Security Posture Checker

A browser-based Cloud Security Posture Management (CSPM) tool that uses Claude AI to analyze AWS, Azure, and GCP configurations — identifying misconfigurations, security gaps, and compliance violations across identity, storage, networking, and compute resources.

## Features

- **4 cloud providers** — AWS, Azure, GCP, Multi-Cloud
- **12 service categories** — S3/Blob, IAM, EC2/VMs, RDS, VPC, Lambda, CloudTrail, KMS, and more
- **8 compliance frameworks** — CIS Benchmarks, AWS Well-Architected, SOC 2, PCI DSS, HIPAA, ISO 27001, NIST CSF, FedRAMP
- **Risk scoring** — 0–100 risk score with overall posture rating (Critical / High / Medium / Low)
- **Expandable findings** — Click any finding for full description, impact, and remediation steps
- **Compliance mapping** — Pass/Partial/Fail status per framework
- **Prioritized remediation** — Ordered action plan to fix issues
- **Zero dependencies** — Single HTML file, runs in any browser

## Common Misconfigurations Detected

- S3/Blob buckets with public access enabled
- Overly permissive IAM policies (wildcards, no MFA)
- Security groups with SSH/RDP open to 0.0.0.0/0
- Unencrypted storage and databases
- Publicly accessible database instances
- Disabled logging and CloudTrail
- Missing MFA enforcement
- Weak TLS versions
- No backup retention configured
- Missing deletion protection
- Unrestricted outbound rules

## Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/cloud-posture-checker.git
cd cloud-posture-checker
```

### 2. Get an Anthropic API key
Sign up at [console.anthropic.com](https://console.anthropic.com) and create a free API key.

### 3. Open in browser
```bash
open cloud-posture.html
```

### 4. Check your posture
1. Enter your API key
2. Select your cloud provider (AWS / Azure / GCP)
3. Tag the services you want checked
4. Select compliance frameworks
5. Paste your configuration or click **Load sample**
6. Click **Check Security Posture**

## Example Output

For a misconfigured AWS environment:

```
Risk Score:   87/100 — CRITICAL

Findings:
  [CRITICAL] S3 Bucket Publicly Accessible
             Service: S3
             BlockPublicAcls and BlockPublicPolicy are both false
             Impact: Any internet user can read/write bucket contents
             Fix: Enable all four S3 Block Public Access settings

  [CRITICAL] IAM Wildcard Policy — Full Admin Access
             Service: IAM
             Action: ["*"] on Resource: ["*"] with no MFA requirement
             Impact: Any compromised credential = full account takeover
             Fix: Apply least-privilege — restrict to required actions/resources

  [HIGH]     SSH Open to Internet (0.0.0.0/0)
             Service: EC2 / Security Groups
             Port 22 accessible from any IP address
             Impact: Enables brute force and credential stuffing attacks
             Fix: Restrict to known IP ranges or use AWS Systems Manager

  [HIGH]     RDS Instance Publicly Accessible + No Encryption
             Service: RDS
             PubliclyAccessible: true, StorageEncrypted: false
             Fix: Disable public access, enable encryption at rest

Compliance:
  CIS Benchmarks     FAIL — 6 critical controls violated
  SOC 2              PARTIAL — Logging and access controls insufficient
  PCI DSS            FAIL — Unencrypted cardholder data environment

Remediation Priorities:
  1. Enable S3 Block Public Access on all buckets immediately
  2. Remove wildcard IAM policies and enforce MFA
  3. Restrict security groups — remove 0.0.0.0/0 on ports 22 and 3389
  4. Enable RDS encryption and disable public accessibility
  5. Enable CloudTrail multi-region logging with validation
```

## Supported Input Formats

- AWS CLI output (`aws s3api get-bucket-policy`, `aws iam get-policy`, etc.)
- AWS Config exported JSON
- Azure CLI output (`az storage account show`, `az vm list`, etc.)
- Terraform plan output
- Manual description of configuration settings
- Exported YAML/JSON resource definitions

## Security Note

**Never paste real credentials, access keys, secrets, or passwords.** This tool analyzes configuration settings only. Resource configurations (bucket policies, security group rules, IAM policies) are safe to paste — authentication credentials are not.

## Technologies

- Vanilla HTML / CSS / JavaScript (zero dependencies)
- [Anthropic Claude API](https://docs.anthropic.com) — `claude-sonnet-4-20250514`
- IBM Plex Mono + IBM Plex Sans fonts (Google Fonts)

## Learning Concepts

This project demonstrates practical knowledge of:
- Cloud Security Posture Management (CSPM)
- AWS and Azure security best practices
- IAM least-privilege principles
- Network security groups and firewall rules
- Encryption at rest and in transit
- Logging and monitoring requirements
- Cloud compliance frameworks (CIS, SOC 2, PCI DSS, HIPAA)
- Shared responsibility model

## License

MIT
