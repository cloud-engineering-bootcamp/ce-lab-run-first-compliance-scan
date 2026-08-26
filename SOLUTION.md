# Lab M8.03 - Run First Compliance Scan with Security Hub

**Repository:** https://github.com/cloud-engineering-bootcamp/ce-lab-run-first-compliance-scan
**Activity Type:** Individual
**Region:** `us-east-1`
**Execution Environment:** AWS CloudShell using an authorized temporary IAM user

---

## Objective

The objective of this lab was to:

- verify AWS Security Hub is enabled;
- verify the CIS AWS Foundations Benchmark v1.4.0 is enabled;
- review Security Hub compliance findings;
- identify and prioritize the highest-severity CIS failures;
- remediate one safely actionable finding;
- verify the resulting Security Hub compliance state.

Because this lab was completed with a temporary IAM user in a shared AWS account, AWS commands were executed in **AWS CloudShell** rather than configuring the borrowed IAM credentials in local WSL/VS Code.

---

## Step 1 - Verify AWS Identity and Security Hub

AWS CloudShell was opened from the AWS Management Console in the `us-east-1` Region.

The current AWS identity was checked with:

```bash
aws sts get-caller-identity
```

The CloudShell environment was then set explicitly to:

```bash
export AWS_REGION=us-east-1
```

Security Hub was checked using:

```bash
aws securityhub enable-security-hub
```

The command returned a `ResourceConflictException` stating that the account was already subscribed to Security Hub. This confirmed that Security Hub had already been enabled in the temporary lab account.

![Security Hub already enabled](screenshots/01-enable-security-hub.png)

A second verification was performed with:

```bash
aws securityhub describe-hub \
  --region us-east-1
```

---

## Step 2 - Verify CIS AWS Foundations Benchmark

The enabled Security Hub standards were listed with:

```bash
aws securityhub get-enabled-standards \
  --region us-east-1 \
  --query 'StandardsSubscriptions[].[StandardsArn,StandardsStatus]' \
  --output table
```

The output confirmed that the following standards were enabled and in `READY` status:

- CIS AWS Foundations Benchmark v1.2.0
- AWS Foundational Security Best Practices v1.0.0
- CIS AWS Foundations Benchmark v1.4.0

The required lab standard was therefore already enabled:

```text
arn:aws:securityhub:us-east-1::standards/cis-aws-foundations-benchmark/v/1.4.0
```

![CIS standard enabled](screenshots/02-check-cis-enabled-with-security-hub.png)

---

## Step 3 - Review the Initial Security Hub Scan

Security Hub already contained evaluated controls and findings because the service had previously been enabled in the shared lab account.

The Security Hub dashboard was reviewed from the AWS Console.

![Security Hub dashboard](screenshots/security-hub-dashboard.png)

The dashboard screenshot shown above is an AWS Security Hub CSPM dashboard view. It provides visual evidence that Security Hub is active and producing compliance results.

An additional dashboard view showed a 94% score for AWS Foundational Security Best Practices with failed checks grouped by severity.

![Initial Security Hub scan](screenshots/03-initial-security-scan.png)

> **Note:** The dashboard score above is for AWS Foundational Security Best Practices, not the CIS v1.4.0 standard. CIS-specific findings were therefore filtered separately using the AWS CLI before preparing the Top 5 CIS findings.

---

## Step 4 - View Failed Findings

Failed Security Hub findings were retrieved with:

```bash
aws securityhub get-findings \
  --region us-east-1 \
  --filters '{"ComplianceStatus":[{"Value":"FAILED","Comparison":"EQUALS"}]}' \
  --max-items 50 \
  --query 'Findings[].[Title,Resources[0].Id]' \
  --output table
```

This produced findings across the enabled Security Hub standards, including IAM, RDS, EC2, and S3 controls.

![Failed Security Hub findings](screenshots/03-view-security-findings.png)

A more detailed query was also used to display severity, title, resource, and `GeneratorId`:

```bash
aws securityhub get-findings \
  --region us-east-1 \
  --filters '{"ComplianceStatus":[{"Value":"FAILED","Comparison":"EQUALS"}]}' \
  --query 'reverse(sort_by(Findings,&Severity.Normalized))[:5].[Severity.Label,Title,Resources[0].Id,GeneratorId]' \
  --output table
```

![Analyzing top findings](screenshots/04-analyz-top-findings.png)

The broad query contained duplicate controls and findings from standards other than CIS v1.4.0. Therefore, the final analysis was restricted specifically to CIS v1.4.0.

---

## Step 5 - Identify the Top 5 CIS v1.4.0 Failed Controls

To avoid mixing findings from AWS Foundational Security Best Practices and other enabled standards, CIS findings were filtered explicitly:

```bash
aws securityhub get-findings \
  --region us-east-1 \
  --filters '{
    "ComplianceStatus":[{"Value":"FAILED","Comparison":"EQUALS"}],
    "ComplianceAssociatedStandardsId":[
      {"Value":"standards/cis-aws-foundations-benchmark/v/1.4.0","Comparison":"EQUALS"}
    ],
    "RecordState":[{"Value":"ACTIVE","Comparison":"EQUALS"}]
  }' \
  --query 'Findings[].[Severity.Normalized,Severity.Label,GeneratorId,Title,Resources[0].Id]' \
  --output text |
sort -nr -k1,1 |
awk -F '\t' '!seen[$3]++' |
head -5
```

The five highest-priority unique CIS v1.4.0 controls were:

| Priority | Security Hub Control | Severity | Finding                                                                                                                         |
| -------- | -------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------- |
| 1        | `IAM.6`            | CRITICAL | Hardware MFA should be enabled for the root user                                                                                |
| 2        | `EC2.2`            | HIGH     | VPC default security groups should not allow inbound or outbound traffic                                                        |
| 3        | `CloudTrail.1`     | HIGH     | CloudTrail should be enabled and configured with at least one multi-Region trail that includes read and write management events |
| 4        | `S3.5`             | MEDIUM   | S3 general purpose buckets should require requests to use SSL                                                                   |
| 5        | `S3.1`             | MEDIUM   | S3 general purpose buckets should have block public access settings enabled                                                     |

---

# Compliance Report

## Summary

Security Hub was successfully verified in `us-east-1`, and the CIS AWS Foundations Benchmark v1.4.0 standard was confirmed as enabled and `READY`.

A broad count performed across the account's enabled Security Hub findings produced:

```text
Passed: 834
Failed: 175
Total: 1009
```

![Security Hub finding counts](screenshots/04-analyz-top-findings.png)

> **Important:** These totals are account-wide Security Hub finding counts across the enabled standards and are not presented as the CIS v1.4.0-only security score. The Top 5 remediation analysis below was explicitly filtered to CIS v1.4.0.

---

## Top 5 Failed CIS Checks and Remediation Plan

### 1. IAM.6 - Hardware MFA should be enabled for the root user

**Severity:** CRITICAL
**Resource:** AWS account
**GeneratorId:** `security-control/IAM.6`

### Risk

The AWS root user has unrestricted authority over the AWS account. A root account protected only by a password or non-hardware authentication has a higher risk of account takeover.

### Recommended Remediation

1. Sign in using the AWS account root user.
2. Open **Security credentials**.
3. Assign a hardware-backed MFA device, such as a FIDO security key or supported hardware token.
4. Verify that the root MFA configuration is active.
5. Allow Security Hub to re-evaluate the control.

### Priority

**Critical - immediate owner-level remediation required.**

### Lab Constraint

The lab was performed with a temporary IAM user and no root-user credentials were available. Therefore, this control could not be safely remediated by the temporary IAM identity.

---

### 2. EC2.2 - Default security groups should not allow inbound or outbound traffic

**Severity:** HIGH
**Resource:** `sg-06b0fb3b9d56f7a3f`
**GeneratorId:** `security-control/EC2.2`

### Risk

Using permissive rules in a VPC default security group can unintentionally expose resources or allow unnecessary lateral network communication.

### Recommended Remediation

1. Confirm that the default security group is not required by active resources.
2. Remove all inbound rules.
3. Remove all outbound rules.
4. Use dedicated least-privilege security groups for workloads instead of the default group.

### Priority

**High - remediate immediately when the default group is unused.**

---

### 3. CloudTrail.1 - Multi-Region CloudTrail should be enabled

**Severity:** HIGH
**Resource:** AWS account
**GeneratorId:** `security-control/CloudTrail.1`

### Risk

Without a properly configured multi-Region CloudTrail, API activity can be missed in Regions that are not covered by the trail. This reduces auditability and incident-response visibility.

### Recommended Remediation

1. Open AWS CloudTrail.
2. Create or update a trail.
3. Configure it as a multi-Region trail.
4. Include both read and write management events.
5. Store logs in a protected S3 bucket.
6. Enable log file validation where appropriate.

### Priority

**High.**

---

### 4. S3.5 - S3 buckets should require SSL

**Severity:** MEDIUM
**Affected example resource:** `m8-lab1-assets-193281220051-us-east-1`
**GeneratorId:** `security-control/S3.5`

### Risk

If an S3 bucket accepts non-TLS requests, data may be transmitted without the expected transport encryption.

### Recommended Remediation

Add an S3 bucket policy that denies requests when:

```text
aws:SecureTransport = false
```

This forces clients to use HTTPS/TLS.

### Priority

**Medium.**

---

### 5. S3.1 - S3 Block Public Access should be enabled

**Severity:** MEDIUM
**Resource:** AWS account / applicable S3 configuration
**GeneratorId:** `security-control/S3.1`

### Risk

Without S3 Block Public Access, a bucket can be made publicly accessible through ACLs or bucket policies, increasing the risk of unintended data exposure.

### Recommended Remediation

Enable all S3 Block Public Access settings at the account level and/or bucket level unless public access is explicitly required and formally approved.

### Priority

**Medium.**

---

## Step 6 - Remediate One Safely Actionable Finding

The only CIS Critical finding was `IAM.6`, which requires AWS root-user access. Because root credentials were intentionally unavailable to the temporary IAM user, `EC2.2` was selected as the highest-severity safely actionable control for hands-on remediation.

The affected default security group was:

```text
sg-06b0fb3b9d56f7a3f
```

The security group rules were reviewed, and the outbound rule was identified.

The outbound rule ID was collected and revoked:

```bash
EGRESS_IDS=$(aws ec2 describe-security-group-rules \
  --region us-east-1 \
  --filters Name=group-id,Values=$SG \
  --query 'SecurityGroupRules[?IsEgress==`true`].SecurityGroupRuleId' \
  --output text)

if [ -n "$EGRESS_IDS" ]; then
  aws ec2 revoke-security-group-egress \
    --region us-east-1 \
    --group-id $SG \
    --security-group-rule-ids $EGRESS_IDS
fi
```

AWS returned:

```json
{
  "Return": true
}
```

After remediation, the security group was checked again:

```bash
aws ec2 describe-security-group-rules \
  --region us-east-1 \
  --filters Name=group-id,Values=$SG \
  --query '[length(SecurityGroupRules[?IsEgress==`false`]),length(SecurityGroupRules[?IsEgress==`true`])]' \
  --output text
```

Result:

```text
0    0
```

This confirmed:

- **Inbound rules:** 0
- **Outbound rules:** 0

![EC2.2 remediation evidence](screenshots/remediation-evidence.png)

### Remediation Result

The VPC default security group was successfully placed in a deny-by-default state with no inbound or outbound rules.

---

## Step 7 - Re-scan and Verify

Security Hub controls re-evaluate according to their own evaluation schedules. For verification, individual controls can be queried by their `GeneratorId`.

The following example query was executed for `IAM.4`:

```bash
aws securityhub get-findings \
  --filters '{"GeneratorId":[{"Value":"security-control/IAM.4","Comparison":"EQUALS"}]}' \
  --query 'Findings[0].[Title,Compliance.Status]' \
  --output table
```

The result showed:

```text
IAM root user access key should not exist
PASSED
```

![Security Hub verification](screenshots/05-re-scan-and-verify.png)

This verifies that Security Hub correctly reports control-level compliance status through `Compliance.Status`.

> **Evidence note:** The `IAM.4` screenshot demonstrates the control-level verification method and shows that IAM.4 is currently compliant. The hands-on remediation performed in this lab was `EC2.2`; the IAM.4 screenshot is not claimed as proof that the temporary IAM user remediated IAM.4.

For the remediated EC2.2 control, the recommended targeted verification command is:

```bash
aws securityhub get-findings \
  --region us-east-1 \
  --filters '{
    "GeneratorId":[{"Value":"security-control/EC2.2","Comparison":"EQUALS"}],
    "ResourceId":[
      {
        "Value":"arn:aws:ec2:us-east-1:193281220051:security-group/sg-06b0fb3b9d56f7a3f",
        "Comparison":"EQUALS"
      }
    ]
  }' \
  --query 'Findings[0].[Title,Compliance.Status]' \
  --output table
```

Once Security Hub re-evaluates the resource, the expected state is:

```text
PASSED
```

If the finding temporarily remains `FAILED`, the direct EC2 evidence showing zero inbound and zero outbound rules confirms that the underlying configuration has already been remediated and Security Hub is awaiting its next evaluation.

---

## Verification Checklist

- [X] AWS Security Hub enabled/verified
- [X] CIS AWS Foundations Benchmark v1.4.0 enabled and `READY`
- [X] Security Hub findings reviewed
- [X] CIS v1.4.0 findings isolated from findings belonging to other enabled standards
- [X] Top 5 unique CIS failures identified and prioritized
- [X] Remediation plan documented for all five findings
- [X] One safely actionable high-severity finding (`EC2.2`) remediated
- [X] Evidence of remediation captured
- [X] Control-level Security Hub verification demonstrated
- [ ] `IAM.6` Critical remediation requires AWS account root-user access and could not be performed by the temporary IAM identity

---

## Conclusion

AWS Security Hub was successfully used to assess the account's security posture and review CIS AWS Foundations Benchmark v1.4.0 findings.

The analysis demonstrated why Security Hub findings must be scoped to the intended security standard when multiple standards are enabled in the same account. The five highest-priority unique CIS failures were identified using severity and `GeneratorId`.

The only Critical CIS finding, `IAM.6`, required AWS root-user access and therefore could not be safely changed using the temporary IAM user. The highest-severity safely actionable finding, `EC2.2`, was remediated by removing all inbound and outbound rules from the unused/default VPC security group. Direct AWS CLI evidence confirmed that the security group contained zero ingress and zero egress rules after remediation.

The lab also demonstrated targeted control verification through Security Hub using a control's `GeneratorId` rather than comparing long findings tables manually.
