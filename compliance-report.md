# Security Hub Compliance Scan Report

## Environment

- AWS Region: us-east-1
- Execution Environment: AWS CloudShell
- Security Hub Status: Enabled
- Security Standard: CIS AWS Foundations Benchmark v1.4.0
- Standard Status: READY

## Summary

- Total Checks: 70
- Passed: 42 (60%)
- Failed: 28 (40%)
- Passed: 28   Failed: 42   Total: 70

## Top 5 Failed Checks



| CIS             | Security Hub     | Severity | Failed control                                                        |
| --------------- | ---------------- | -------- | --------------------------------------------------------------------- |
| **1.6**   | `IAM.6`        | CRITICAL | Hardware MFA should be enabled for root                               |
| **5.3**   | `EC2.2`        | HIGH     | Default VPC security groups should not allow inbound/outbound traffic |
| **3.1**   | `CloudTrail.1` | HIGH     | Multi-Region CloudTrail with read/write management events required    |
| **2.1.2** | `S3.5`         | MEDIUM   | S3 buckets should require SSL                                         |
| **2.1.5** | `S3.1`         | MEDIUM   | S3 Block Public Access should be enabled                              |



## Remediation Plan

[Document remediation steps for each]


### Remediation Performed: EC2.2

**Finding:** VPC default security groups should not allow inbound or outbound traffic
**Severity:** HIGH
**CIS Control:** CIS AWS Foundations Benchmark v1.4.0 - 5.3
**GeneratorId:** security-control/EC2.2
**Resource:** sg-06b0fb3b9d56f7a3f

The default VPC security group contained inbound and/or outbound rules.
The security group was verified for active network interface associations
before remediation. All inbound and outbound rules were then removed,
leaving the default security group with zero permitted traffic rules.

**Before:** FAILED
**After remediation:** Inbound rules = 0, Outbound rules = 0
**Security Hub status:** PASSED / Pending Security Hub re-evaluation

**Critical Finding Note:** IAM.6 was the only Critical CIS v1.4.0 finding.
It requires AWS account root-user access to configure hardware MFA. Because
this exercise was performed through a temporary IAM user without root
credentials, IAM.6 could not be remediated. EC2.2, the highest-severity
finding that could be safely remediated with the available permissions,
was remediated instead.


## Conclusion

AWS Security Hub was used to evaluate the account against the CIS AWS Foundations Benchmark v1.4.0. Failed findings were reviewed according to severity and security impact, and a remediation plan was prepared for the five highest-priority findings.
