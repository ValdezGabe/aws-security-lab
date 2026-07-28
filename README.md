# AWS Security Lab

Hands on work demonstrating cloud security fundamentals on AWS. I broke things on purpose, detected the damage using real AWS tooling, fixed it, and put controls in place so it can't happen again. This was my first hands on cloud security project.

## What's here

**Cloud misconfiguration work.** I stood up an AWS account and intentionally introduced a set of common, high impact misconfigurations: a publicly readable S3 bucket, an over permissive IAM user with AdministratorAccess, a wildcard action policy, and an iam:PassRole privilege escalation path, and exposed long lived access keys committed to a git repo. I detected each finding using native AWS tooling, IAM Access Analyzer, AWS Config, and gitleaks for the leaked keys, then remediated everything and put preventive controls in place so the same misconfiguration can't come back.

Full writeup with screenshots is in [`findings.md`](./findings.md).

**Least privilege IAM design (in progress).** A design exercise modeling least privilege access for a fictional org, diagrammed in draw.io and backed by real IAM policy JSON, including an explicit iam:PassRole restriction that closes the escalation path found in the misconfiguration work above.

## Why this matters

Most security scanners are built to find vulnerabilities, known bugs in software, missing patches, outdated packages. Misconfigurations are different. Nothing is broken in the code, the system is working exactly as configured, it is just configured wrong. A scanner won't always catch a public bucket or an over permissive IAM policy the way it catches a CVE, but those misconfigurations are just as likely, if not more likely, to cause an outage or a breach in a real cloud environment.

Finding a misconfiguration after the fact is one skill. Designing access correctly from the start is a different one. This project covers both: react to something already broken, then design something that avoids the problem entirely.

## Structure

```
aws-security-lab/
├── README.md
├── findings.md       misconfigurations, detection method, remediation, evidence
├── screenshots/      proof of exploit, detection, and post remediation state
└── diagrams/         draw.io diagrams for the least privilege design work
```

## Environment

All work done in a personal AWS account, isolated from any institutional or work environment. All test data is synthetic and clearly labeled as such.
