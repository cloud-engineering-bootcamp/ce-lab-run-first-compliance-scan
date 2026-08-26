# Lab Solution
aws securityhub get-findings \
  --filters '{"ComplianceStatus": [{"Value": "FAILED", "Comparison": "EQUALS"}]}' \
  --max-results 50 \
  --query 'Findings[].[Title,Resources[0].Id]' --output table
--------------------------------------------------------------------------------------------------------------------------------------------
|                                                                GetFindings                                                               |
+-----------------------------------------------------------------------------------------------------------+------------------------------+
|  AWS Config should be enabled and use the service-linked role for resource recording                      |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for AWS Config configuration changes                          |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for S3 bucket policy changes                                  |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for disabling or scheduled deletion of customer created CMKs  |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for AWS Management Console authentication failures            |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for CloudTrail configuration changes                          |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for IAM policy changes                                        |  AWS::::Account:193281220051 |
|  A log metric filter and alarm should exist for usage of the "root" user                                  |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for Management Console sign-in wit:...skipping...
--------------------------------------------------------------------------------------------------------------------------------------------
|                                                                GetFindings                                                               |
+-----------------------------------------------------------------------------------------------------------+------------------------------+
|  AWS Config should be enabled and use the service-linked role for resource recording                      |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for AWS Config configuration changes                          |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for S3 bucket policy changes                                  |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for disabling or scheduled deletion of customer created CMKs  |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for AWS Management Console authentication failures            |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for CloudTrail configuration changes                          |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for IAM policy changes                                        |  AWS::::Account:193281220051 |
|  A log metric filter and alarm should exist for usage of the "root" user                                  |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for Management Console sign-in without MFA                    |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for VPC changes                   :...skipping...
--------------------------------------------------------------------------------------------------------------------------------------------
|                                                                GetFindings                                                               |
+-----------------------------------------------------------------------------------------------------------+------------------------------+
|  AWS Config should be enabled and use the service-linked role for resource recording                      |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for AWS Config configuration changes                          |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for S3 bucket policy changes                                  |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for disabling or scheduled deletion of customer created CMKs  |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for AWS Management Console authentication failures            |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for CloudTrail configuration changes                          |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for IAM policy changes                                        |  AWS::::Account:193281220051 |
|  A log metric filter and alarm should exist for usage of the "root" user                                  |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for Management Console sign-in without MFA                    |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for VPC changes                                               |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for route table changes                                       |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for changes to network gateways                               |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for changes to Network Access Control Lists (NACL)            |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for security group changes                                    |  AWS::::Account:193281220051 |
|  Ensure a log metric filter and alarm exist for unauthorized API calls                                    |  AWS::::Account:193281220051 |
+-----------------------------------------------------------------------------------------------------------+------------------------------+

Passed: 0   Failed: 15   Total: 15