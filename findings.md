# Findings

Each finding below covers one misconfiguration I set up on purpose: what it was, how I detected it, and how I fixed it.

---

## Finding 1: Public S3 Bucket (Anonymous Read and List)

**Resource:** `makana-misconfig-lab-7370`
**Severity:** High
**Detected by:** Manual (`curl`), IAM Access Analyzer, AWS Config

![Anonymous read access to the bucket via curl, no credentials supplied](screenshots/misconfig1-curl-anon-read.png)
*A plain curl request against the bucket, no credentials at all, returns the file contents. Confirms public read access.*

I turned off Block Public Access at the bucket level and added a bucket policy granting `s3:GetObject` to `Principal: "*"`. This is one of the most common S3 misconfigurations in the real world. Two settings have to both be permissive for this to work: the Block Public Access flag and the bucket policy itself. It's easy to satisfy both without meaning to.

![IAM Access Analyzer flags the bucket as publicly accessible](screenshots/misconfig1-access-analyzer.png)
*IAM Access Analyzer independently flags the bucket as isPublic: true, reachable by anyone.*

![AWS Config reports the bucket as NON_COMPLIANT against the S3_BUCKET_PUBLIC_READ_PROHIBITED managed rule](screenshots/misconfig1-config-compliance.png)
*AWS Config's compliance check flags the same bucket as NON_COMPLIANT, while a separate, correctly configured bucket in the same account shows COMPLIANT. Confirms the rule actually tells the difference between secure and insecure setups.*

**Remediation:** Turned Block Public Access back on at both the bucket and account level, and removed the public bucket policy.

![After remediation, the same curl request now returns 403](screenshots/misconfig1-curl-remediated.png)
*Same anonymous request now returns 403 Forbidden. Public access is closed.*

---

## Finding 2: Over Permissive IAM (AdministratorAccess, Wildcard Policy, iam:PassRole Escalation)

**Resource:** `svc-lab-overprivileged` (IAM user)
**Severity:** Critical
**Detected by:** IAM Policy Simulator

![The user has AdministratorAccess, a custom wildcard policy, and an inline PassRole escalation policy attached](screenshots/misconfig2-iam-policies-before.png)
*This service account had three over-permissive grants attached at once: the AWS managed AdministratorAccess policy, a custom policy with "Action": "*", "Resource": "*", and an inline policy combining iam:PassRole with lambda:CreateFunction.*

The third one is the most dangerous and the easiest to miss. iam:PassRole by itself looks harmless, it just lets a principal hand a role to a service. But paired with the ability to create a Lambda function, it becomes a privilege escalation path. This user could create a function, attach any role in the account to it (even one it was never directly granted), and that function then runs with that role's full permissions. A basic review that only checks for AdministratorAccess would completely miss this, since it hides in the combination of two permissions that look fine on their own.

![IAM Policy Simulator confirms iam:PassRole is allowed for this principal](screenshots/misconfig2-policy-simulator-before.png)
*Running the actual actions through IAM Policy Simulator confirms the escalation path is live. iam:PassRole comes back allowed against Resource: *.*

**Remediation:** Detached AdministratorAccess and the wildcard policy, deleted the inline PassRoleEscalation policy, and replaced all of it with one least privilege policy scoped to read only access on a single bucket.

![Policy Simulator now shows the same actions as denied](screenshots/misconfig2-policy-simulator-after.png)
*Same Policy Simulator check after remediation now returns implicitDeny. Same test, opposite result.*

![The user now has only the least-privilege reader policy attached](screenshots/misconfig2-iam-policies-remediated.png)
*list-attached-user-policies and list-user-policies now show only LeastPrivReader. No admin access, no wildcard, no escalation path.*

---

## Finding 3: Exposed AWS Access Keys

**Resource:** `svc-lab-overprivileged` access key
**Severity:** High
**Detected by:** gitleaks

I generated a long lived access key for the over-permissive user and committed it to a local git repo in two places: as plaintext in a .env file, and hardcoded directly in a Python script. This mirrors a common real world pattern where a developer means to move a credential to a secrets manager "before prod" and never actually does it.

![gitleaks detects the AWS access key and secret in both .env and the committed Python source](screenshots/misconfig3-gitleaks-output.png)
*gitleaks correctly picks up all four exposed values across both files, and matches each one to the exact commit, file, and line number. Secret values and my email are redacted here.*

**Remediation:** Deleted the exposed access key right away, treating it as compromised the moment it was committed. Rotating or deleting the key is the actual fix. Rewriting git history after the fact is just cleanup, not remediation, since any key that has ever been committed should be treated as leaked.

![The access key no longer exists for this user](screenshots/misconfig3-keys-remediated.png)
*list-access-keys for the user now comes back empty.*