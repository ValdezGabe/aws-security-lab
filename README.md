# AWS Security Labs

Two hands-on labs demonstrating cloud security fundamentals on AWS: breaking, detecting, and fixing common misconfigurations, followed by a least-privilege IAM design exercise.

## What's here

**Lab A — Cloud Misconfiguration Lab.** I stood up an AWS account and intentionally introduced a set of common, high-impact misconfigurations: a publicly readable S3 bucket, an over-permissive IAM user (`AdministratorAccess`, a wildcard-action policy, and an `iam:PassRole` privilege-escalation path), and exposed long-lived access keys. I then detected each finding using native AWS tooling — IAM Access Analyzer, AWS Config, Security Hub, GuardDuty, and CloudTrail — before remediating and, where possible, putting a preventive control in place (Block Public Access at the account level, least-privilege IAM policies scoped to a single resource) so the same misconfiguration can't recur.

**Lab B — Least-Privilege IAM Design (in progress).** A design exercise modeling least-privilege access for a fictional org, diagrammed in draw.io and backed by real IAM policy JSON — including an explicit `iam:PassRole` restriction that closes the escalation path found in Lab A.

## Why this pairing

Lab A is reactive: break something, find it, fix it. Lab B is proactive: design the access model correctly from the start. Together they show both sides of the same skill — recognizing a misconfiguration and knowing how to prevent it by design.

This work is also the manual, investigative counterpart to a separate project I'm building: an **automated S3 threat detection and remediation engine** (CloudTrail → EventBridge → Lambda), which operationalizes one specific finding from this lab — public bucket exposure — into a near-real-time, auto-remediating pipeline with Slack alerting. Where this lab shows breadth (many services, manual detection across several tools), that project shows depth (one finding, fully automated, production-shaped).

## Findings

See [`findings.md`](./findings.md) for the full table of misconfigurations, how each was detected, and how each was remediated.

## Structure

```
aws-security-lab/
├── README.md
├── findings.md      # misconfigurations, detection method, remediation, evidence
├── screenshots/      # proof of exploit, detection, and post-remediation state
├── policies/         # IAM policy JSON used to build and fix each finding
└── diagrams/         # draw.io diagrams for the Lab B least-privilege design
```

## Environment

All work done in a personal AWS account, isolated from any institutional or work environment. All uploaded/test data is synthetic and clearly labeled as such.
