# KoreanMate Serverless - Troubleshooting Notes

> Documentation Structure: Problem → Troubleshooting Attempts → Comparison → Lessons Learned
>
> Environment: AWS Seoul Region `ap-northeast-2`, Serverless `dev` environment, Terraform-based IaC.

---

# 1. Existing Resource Recreation During Terraform Apply in GitHub Actions

## Problem

When the `Serverless Deploy` workflow was executed with the `apply` option in GitHub Actions, Terraform failed to recognize existing AWS resources and attempted to recreate them.

<img src="./images/troubleshooting/github-actions-apply-failed.png" width="800">

Terraform attempted to recreate existing resources, including SSM Parameters, DynamoDB tables, S3 buckets, Cognito, and WAF, resulting in `AlreadyExists` errors.

```text
ParameterAlreadyExists
ResourceAlreadyExistsException
BucketAlreadyOwnedByYou
EntityAlreadyExists
```

<img src="./images/troubleshooting/github-actions-apply-failure-summary.png" width="800">

The root cause was that the GitHub Actions runner could not access the Terraform state used in the local environment.

Although the resources already existed in AWS, they were not recorded in the Terraform state available to the GitHub Actions runner. Therefore, Terraform attempted to create them as new resources.

## Troubleshooting Attempts

### Attempt 1. Run `terraform apply` Directly in GitHub Actions

Initially, the workflow was configured to execute Terraform apply when the `apply` option was selected through `workflow_dispatch`.

However, the GitHub Actions runner did not have access to the local `terraform.tfstate` file, causing Terraform to treat existing infrastructure as new resources.

### Attempt 2. Temporarily Disable Apply and Allow Only Plan-only

To prevent duplicate resource creation, the `apply` option was temporarily disabled, allowing only `plan-only` execution.

Although this approach prevented further unintended infrastructure changes, it was not a permanent solution for CI/CD deployment automation.

### Attempt 3. Configure a Terraform Remote Backend

After identifying the Terraform state-sharing issue as the root cause, `infra/bootstrap` was separated to manage the remote backend resources.

```text
infra/bootstrap
→ S3 bucket for Terraform state storage
→ DynamoDB table for Terraform state locking
```

The Serverless dev environment was then configured to use an S3 backend with DynamoDB state locking.

```text
backend = S3
lock    = DynamoDB
region  = ap-northeast-2
```

Since a screenshot of the initial state migration was not captured, a screenshot demonstrating successful remote backend initialization was used instead.

<img src="./images/troubleshooting/terraform-remote-backend-init.png" width="800">

## Comparison

| Approach | Result | Assessment |
|---|---|---|
| Run Terraform apply directly in GitHub Actions | Attempted to recreate existing resources | Failed |
| Temporarily disable apply | Prevented further unintended changes | Temporary mitigation |
| S3 remote backend + DynamoDB state locking | Local environment and GitHub Actions access the same Terraform state | Final resolution |

After configuring the remote backend, the `Serverless Deploy` workflow completed successfully in GitHub Actions.

<img src="./images/troubleshooting/github-actions-deploy-success.png" width="800">

## Lessons Learned

When integrating Terraform with CI/CD, sharing infrastructure code alone is not sufficient.

Terraform state must also be shared through a common remote backend.

```text
Local Terraform state only
→ GitHub Actions does not recognize existing resources
→ AlreadyExists errors occur during apply

Remote backend configuration
→ Local environment and GitHub Actions use the same state
→ Consistent Terraform plan and apply operations
```

---

# 2. Removing the `dev-user-001` Fallback After Cognito Integration

## Problem

Even after integrating Cognito authentication, the development user ID `dev-user-001` remained in parts of the Backend source code.

<img src="./images/troubleshooting/dev-user-search-result.png" width="800">

The development userId fallback was identified in the following files.

```text
profile.ts
historyService.ts
usageLimitService.ts
```

Local usage verification also showed that usage data was retrieved using `dev-user-001` rather than the actual Cognito user identifier.

In this state, Cognito `sub`-based user data isolation could not be reliably demonstrated.

## Troubleshooting Attempts

### Attempt 1. Update Only Selected Lambda Functions to Use Cognito sub

The Correction, Conversation, and Level Test functions were updated to use the Cognito JWT `sub` claim as the userId.

However, fallback user IDs remained in parts of the History, Usage, and Profile processing flows.

### Attempt 2. Search for `dev-user-001` in Application Code

The source code was searched to identify remaining development user IDs.

```bash
grep -R "dev-user-001" src scripts
```

The search results confirmed that fallback user IDs remained within the `src` directory.

### Attempt 3. Make userId a Required Service Function Parameter

Before the modification, service functions used a default userId internally.

```text
Before: getUsageSummary()
After:  getUsageSummary(userId)
```

The History service was updated using the same approach.

```text
Before: getLearningHistory()
After:  getLearningHistory(userId)
```

### Attempt 4. Pass the Cognito sub Claim from the Handler to the Service

The Handler was updated to extract the Cognito `sub` claim and pass it to the Service Layer.

If the userId was unavailable, the application was configured to return an HTTP 401 Unauthorized response instead of using a fallback user ID.

```text
Cognito JWT sub
→ Handler
→ Service
→ Repository
→ DynamoDB
```

## Comparison

| Item | Before Resolution | After Resolution |
|---|---|---|
| User Identification | `dev-user-001` fallback | Cognito JWT `sub` |
| Authentication Failure Handling | Requests could continue using the fallback user | 401 Unauthorized |
| Usage Retrieval | Based on a fixed development user | Based on the authenticated user |
| History Retrieval | Based on a fixed development user | Based on the authenticated user |
| User Data Isolation | Insufficient evidence of user isolation | Cognito-based user data isolation can be verified |

## Verification Results

The actual Cognito `sub` claim was verified using a Cognito Access Token.

```bash
aws cognito-idp get-user --access-token "$TOKEN" --region ap-northeast-2
```

<img src="./images/troubleshooting/cognito-get-user-sub.png" width="800">

UsageLimits data was retrieved using the actual Cognito `sub` value.

```bash
aws dynamodb get-item --table-name koreanmate-dev-usage-limits ...
```

<img src="./images/troubleshooting/dynamodb-usage-limits-cognito-sub.png" width="800">

LearningRecords data was also retrieved using the actual Cognito `sub` value.

```bash
aws dynamodb query --table-name koreanmate-dev-learning-records ...
```

<img src="./images/troubleshooting/dynamodb-learning-records-cognito-sub.png" width="800">

## Lessons Learned

Implementing authentication and enforcing authentication-based data isolation are separate concerns.

Even if API Gateway validates JWTs through the Cognito JWT Authorizer, user data isolation is not properly enforced if Lambda continues to use a development user ID internally.

The following items should be verified.

```text
1. Does the Lambda Handler extract the Cognito sub claim?
2. Is the userId explicitly passed to the Service and Repository Layers?
3. Have all development userId fallbacks been removed from application code?
4. Is DynamoDB data stored using the actual Cognito sub value?
```

---

# 3. CloudTrail KMS Warnings Detected by Trivy IaC Scan

## Problem

After integrating Trivy security scanning into GitHub Actions, HIGH severity findings related to CloudTrail and S3 encryption were detected.

```text
AWS-0015: CloudTrail does not use a customer managed key
AWS-0132: Bucket does not encrypt data with a customer managed key
```

Initially, the S3 buckets were considered sufficiently protected because SSE-S3 encryption was already enabled.

However, the Trivy security checks recommended using a Customer Managed KMS Key to provide additional encryption control for CloudTrail audit logs.

## Troubleshooting Attempts

### Attempt 1. Add Trivy IaC Scanning to the CI Pipeline

Initially, the CI Pipeline was configured to fail when HIGH or CRITICAL severity findings were detected.

As a result, security findings related to CloudTrail and S3 bucket encryption were identified.

### Attempt 2. Evaluate Applying Customer Managed KMS Keys to All S3 Buckets

Applying Customer Managed KMS Keys to all S3 buckets was initially considered.

However, this approach introduced the following considerations.

```text
Increased KMS Key costs
Additional Key Policy management
Additional GitHub Actions IAM permissions
Potential Terraform state backend permission issues
```

In particular, applying a Customer Managed KMS Key to the Terraform state bucket could prevent GitHub Actions from accessing the Terraform state if the required KMS permissions were not configured correctly.

### Attempt 3. Prioritize Customer Managed KMS Encryption for CloudTrail

A Customer Managed KMS Key was applied specifically to the CloudTrail logs bucket, where additional encryption control provided the greatest security value.

```text
CloudTrail logs bucket
→ SSE-KMS
→ Customer Managed KMS Key
→ Key rotation enabled
```

## Comparison

| Resource | Customer Managed KMS Key | Assessment |
|---|---|---|
| CloudTrail logs bucket | Applied | Clear security requirements for audit log protection |
| Terraform state bucket | Not applied | Additional permission complexity and potential CI/CD access issues |
| Frontend S3 bucket | Not applied | Primarily contains static build artifacts; SSE-S3 retained |
| All S3 buckets | Deferred | Limited additional benefit relative to cost and operational complexity |

## Verification Results

The CloudTrail configuration was inspected to verify that a KMS Key was associated with the trail.

```bash
aws cloudtrail describe-trails \
  --trail-name-list koreanmate-dev-cloudtrail \
  --region ap-northeast-2
```

<img src="./images/troubleshooting/cloudtrail-kms-key-id.png" width="800">

The S3 bucket encryption configuration was also verified.

```bash
aws s3api get-bucket-encryption \
  --bucket koreanmate-dev-cloudtrail-127696278675
```

<img src="./images/troubleshooting/cloudtrail-bucket-sse-kms.png" width="800">

The Trivy Security Scan subsequently completed successfully.

<img src="./images/troubleshooting/trivy-security-scan-success.png" width="800">

## Lessons Learned

Both SSE-S3 and SSE-KMS provide server-side encryption, but they offer different levels of key management and operational security control.

```text
SSE-S3
→ Server-side encryption with Amazon S3-managed keys
→ Simple configuration and lower operational overhead

SSE-KMS with Customer Managed Key
→ Key policies, rotation, auditing, and access control
→ Greater control over encryption key management
```

This issue demonstrated the importance of evaluating security findings based on resource sensitivity, security requirements, cost, and operational complexity.

Rather than applying the same security configuration to every resource without considering its purpose, security improvements should be prioritized based on risk.

Any accepted security exceptions should be evaluated and documented.

---

# 4. CloudWatch Logs Permission Issues During Grafana Cloud Integration

## Problem

After adding the CloudWatch data source in Grafana Cloud and executing `Save & test`, the Metrics API test succeeded, but the Logs API test failed.

Since a screenshot of the original error was not captured, the actual error message was documented in text format.

```text
Successfully queried the CloudWatch metrics API.
CloudWatch logs query failed:
AccessDeniedException:
is not authorized to perform: logs:DescribeLogGroups
```

Grafana Cloud successfully assumed the AWS IAM Role, but the assumed Role did not have the required permissions to access CloudWatch Logs.

## Troubleshooting Attempts

### Attempt 1. Create a Least-Privilege Role for CloudWatch Metrics

Initially, the objective was to configure a CloudWatch Metrics dashboard. Therefore, only Metrics-related permissions were granted.

```text
cloudwatch:GetMetricData
cloudwatch:GetMetricStatistics
cloudwatch:ListMetrics
cloudwatch:DescribeAlarms
```

With this configuration, the CloudWatch Metrics API test succeeded.

However, the Grafana `Save & test` operation also checked the CloudWatch Logs API, which failed because the required Logs permissions were missing.

### Attempt 2. Add CloudWatch Logs Read Permissions

Read-only permissions were added to allow the Grafana CloudWatch data source to access CloudWatch Logs.

```text
logs:DescribeLogGroups
logs:DescribeLogStreams
logs:FilterLogEvents
logs:StartQuery
logs:GetQueryResults
logs:GetLogEvents
```

After applying the updated permissions, the IAM Role policy was inspected.

```bash
aws iam get-role-policy \
  --role-name koreanmate-dev-grafana-cloudwatch-readonly-role \
  --policy-name koreanmate-dev-grafana-cloudwatch-readonly-policy
```

<img src="./images/troubleshooting/grafana-iam-policy-logs-read.png" width="800">

The IAM Policy was confirmed to include the `logs:DescribeLogGroups` permission.

### Attempt 3. Refresh the Data Source Page and Retry

Although the updated permissions were present in the IAM Policy, Grafana continued to display the same error temporarily.

After refreshing the data source page and executing `Save & test` again, both API tests succeeded.

<img src="./images/troubleshooting/grafana-save-and-test-success.png" width="800">

The remaining temporary error was suspected to be related to IAM policy propagation delay or Grafana Cloud session caching rather than an incorrect Terraform configuration.

The exact cause of the temporary delay was not independently verified.

## Comparison

| Attempt | Result | Assessment |
|---|---|---|
| Grant Metrics permissions only | Metrics API succeeded, but Logs API failed | Partial dashboard functionality available, but Save & test failed |
| Add Logs read permissions | Required permissions were reflected in the IAM Policy | Correct resolution approach |
| Refresh the page and retry | Both Metrics and Logs API tests succeeded | Final resolution |

## Final Configuration

Grafana Cloud was integrated with AWS using AssumeRole and External ID rather than storing long-term AWS Access Keys directly.

<img src="./images/troubleshooting/grafana-cloudwatch-datasource-settings1.png" width="800">

```text
Grafana Cloud
→ AssumeRole
→ AWS IAM Role
→ CloudWatch Metrics / Logs
```

Both CloudWatch Metrics and Logs API tests were successfully completed.

Lambda and API Gateway metrics were subsequently verified in the Grafana Dashboard.

<img src="./images/troubleshooting/grafana-dashboard-overview-1.png" width="800">

<img src="./images/troubleshooting/grafana-dashboard-overview-2.png" width="800">

## Lessons Learned

When integrating an external SaaS platform with AWS, using AssumeRole with External ID is preferable to relying on long-term AWS Access Keys.

This approach provides temporary AWS credentials and helps reduce the risk associated with third-party cross-account access.

When troubleshooting IAM permission issues, the following investigation sequence is useful.

```text
1. Verify whether AssumeRole succeeds.
2. Verify whether the CloudWatch Metrics API succeeds.
3. Identify the specific AWS API action that failed.
4. Verify whether the required action exists in the IAM Role policy.
5. Consider IAM policy propagation delays or SaaS session caching.
```

In this case, the successful Metrics API test indicated that the Trust Policy and External ID configuration were functioning.

The remaining issues were related to missing CloudWatch Logs permissions and the temporary delay in reflecting the updated permissions.

---

# Summary

During the implementation of the KoreanMate Serverless version, the following issues were investigated and resolved.

- GitHub Actions Terraform apply failure caused by the absence of shared remote state
- Development userId fallback remaining after Cognito integration
- Missing Customer Managed KMS encryption for CloudTrail detected by Trivy IaC Scan
- Insufficient CloudWatch Logs permissions during Grafana Cloud integration

These issues were documented not simply as error resolutions, but as operational lessons related to Terraform state management, user data isolation, security scan-driven infrastructure improvements, and external observability SaaS integration.