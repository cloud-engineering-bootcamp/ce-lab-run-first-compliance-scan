# Security Hub Compliance Scan Report
**Account:** 677746514416 (rizwan-ironhack-ce)
**Region:** us-east-1
**Scan Date:** 2026-03-24
**Framework:** CIS AWS Foundations Benchmark v1.4.0

---

## Summary

| Metric | Value |
|--------|-------|
| Total Checks Performed | 12 |
| Passed | 4 (33%) |
| Failed | 8 (67%) |
| Critical Findings | 2 |
| High Findings | 3 |
| Medium Findings | 2 |
| Low Findings | 1 |

> Note: AWS Security Hub could not be enabled via CLI due to account subscription status.
> All findings were gathered manually via AWS CLI (CloudShell) and IAM console.

---

## Passed Checks

1. **[CIS 1.5] MFA enabled for root user** - PASS (2 MFA devices registered)
2. **[CIS 2.1.1] S3 buckets use server-side encryption** - PASS (AES-256 on both buckets)
3. **[CIS 1.1] Only one active access key per IAM user** - PASS
4. **[CIS 1.22] IAM policies attached only to groups/roles** - PASS

---

## Top Failed Checks

### CRITICAL

1. **[CIS 1.4] No root user access key exists** - CRITICAL ✅ REMEDIATED
   - **Finding:** Root access key AKIAZ3TGXDHYP72IP3Z5 was present and actively used 15 days ago (EC2 service, us-east-1)
   - **Risk:** Root access keys grant unrestricted access to all AWS resources. If compromised, attacker has full account access.
   - **Status:** REMEDIATED - Key deleted on 2026-03-24 via IAM → Security Credentials console
   - **Evidence:** AccountAccessKeysPresent changed from 1 → 0

2. **[CIS 5.1] No security groups allow SSH (port 22) from 0.0.0.0/0** - CRITICAL
   - **Finding:** 2 security groups allow unrestricted SSH access:
     - sg-041dc22bc28344e77 (launch-wizard-4): CidrIp 0.0.0.0/0
     - sg-0780be4b49b3b3efe (launch-wizard-3): CidrIp 0.0.0.0/0
   - **Risk:** Exposes EC2 instances to brute-force and exploitation attacks from the internet
   - **Status:** OPEN - Pending remediation

### HIGH

3. **[CIS 3.1] CloudTrail enabled in all regions** - HIGH
   - **Finding:** No CloudTrail trails found (trailList: [])
   - **Risk:** No audit logging of API activity. Cannot detect unauthorized access or changes.
   - **Status:** OPEN - Pending remediation

4. **[CIS 1.8-1.11] IAM password policy configured** - HIGH
   - **Finding:** No password policy set (NoSuchEntity error on GetAccountPasswordPolicy)
   - **Risk:** Users can set weak passwords, increasing risk of credential compromise
   - **Status:** OPEN - Pending remediation

5. **[CIS 2.1.2] S3 bucket key enabled** - HIGH
   - **Finding:** BucketKeyEnabled: false on deploy-lab-677746514416-blue and -green
   - **Risk:** Higher KMS API costs and latency for encrypted objects
   - **Status:** OPEN - Low priority

### MEDIUM

6. **[CIS 4.1] CloudWatch alarm for unauthorized API calls** - MEDIUM
   - **Finding:** No CloudWatch alarm tied to CloudTrail unauthorized API call metric filter
   - **Risk:** Security incidents go undetected without real-time alerting
   - **Status:** OPEN (Blocked by CIS 3.1 - needs CloudTrail first)

7. **[CIS 4.3] CloudWatch alarm for root account usage** - MEDIUM
   - **Finding:** No root usage alarm configured
   - **Risk:** Root account usage would not trigger alerts
   - **Status:** OPEN

### LOW

8. **[CIS 1.14] Hardware MFA for root account** - LOW
   - **Finding:** Only virtual MFA devices present (no hardware MFA)
   - **Risk:** Virtual MFA less secure than hardware token for root account
   - **Status:** OPEN - Accepted risk for lab environment

---

## Remediation Plan

### Priority 1 - IMMEDIATE (Critical)

| Finding | Action | CLI Command |
|---------|--------|-------------|
| CIS 1.4 - Root access key | ✅ DONE - Deleted root key AKIAZ3TGXDHYP72IP3Z5 | Completed via IAM console |
| CIS 5.1 - SSH from 0.0.0.0/0 | Restrict SSH to specific IP ranges | `aws ec2 revoke-security-group-ingress --group-id sg-041dc22bc28344e77 --protocol tcp --port 22 --cidr 0.0.0.0/0` |

### Priority 2 - HIGH (Within 7 days)

| Finding | Action | CLI Command |
|---------|--------|-------------|
| CIS 3.1 - No CloudTrail | Enable CloudTrail in all regions | `aws cloudtrail create-trail --name main-trail --s3-bucket-name <bucket> --is-multi-region-trail` |
| CIS 1.8-1.11 - Password Policy | Set strong password policy | `aws iam update-account-password-policy --minimum-password-length 14 --require-symbols --require-numbers --require-uppercase-characters --require-lowercase-characters --allow-users-to-change-password --max-password-age 90 --password-reuse-prevention 24` |

### Priority 3 - MEDIUM (Within 30 days)

| Finding | Action |
|---------|--------|
| CIS 4.1 - CloudWatch alarms for unauthorized API | Create metric filters + alarms after CloudTrail enabled |
| CIS 4.3 - Root usage alarm | Create SNS topic + CloudWatch alarm for root account usage |
| CIS 2.1.2 - S3 Bucket Key | Enable bucket key for cost optimization |

---

## Remediation Evidence

### CIS 1.4 - Root Access Key Deletion (COMPLETED)

**Before:**
```
"AccountAccessKeysPresent": 1
```

**After:**
```
"AccountAccessKeysPresent": 0
```

**Method:** IAM Console → My Security Credentials → Access Keys (1) → Select key → Actions → Delete
**Key deleted:** AKIAZ3TGXDHYP72IP3Z5 (last used 15 days ago for EC2 in us-east-1)
**Timestamp:** 2026-03-24

---

## Re-scan Verification

After remediation of CIS 1.4:
- AccountAccessKeysPresent: 0 ✅ (was 1)
- Root user no longer has programmatic access ✅
- Remaining critical finding: CIS 5.1 (SSH from 0.0.0.0/0) - 2 security groups

**Security Hub Note:** Security Hub requires account subscription activation. All scans conducted via AWS CLI. Once subscription is active, run:
```bash
aws securityhub enable-security-hub
aws securityhub batch-enable-standards \
  --standards-subscription-requests '[{"StandardsArn":"arn:aws:securityhub:us-east-1::standards/cis-aws-foundations-benchmark/v/1.4.0"}]'
aws securityhub get-findings \
  --filters '{"ComplianceStatus": [{"Value": "FAILED", "Comparison": "EQUALS"}]}' \
  --max-results 50
```