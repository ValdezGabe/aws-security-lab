# Findings

| ID | Finding | Resource | Severity | Detected By | Remediation | Evidence |
|----|---------|----------|----------|-------------|--------------|----------|
| 1  | Public S3 bucket — anonymous read + list enabled | `makana-misconfig-lab-7370` | High | Manual (`curl`, no auth) | Re-enabled Block Public Access (bucket + account level), removed public bucket policy | `screenshots/misconfig1-curl-anon-read.png` |
