# KoreanMate Serverless Runbook

> Purpose: Document diagnostic procedures, root cause analysis, temporary mitigation, and recovery procedures for major incidents that may occur during KoreanMate Serverless operations.
>
> Environment: AWS Seoul Region `ap-northeast-2`, `dev` environment, Terraform-based Serverless architecture.

---

## 1. Runbook Overview

KoreanMate is a Serverless application with a React/Vite-based Frontend deployed through S3 and CloudFront, and a Backend built using API Gateway HTTP API, Lambda, DynamoDB, and Amazon Bedrock.

When an operational issue occurs, investigate the following components in order.

```text
User Interface
  ↓
CloudFront / S3
  ↓
API Gateway
  ↓
Cognito JWT Authorizer
  ↓
Lambda
  ↓
DynamoDB / Bedrock
  ↓
CloudWatch / X-Ray / Grafana / CloudTrail
```

### Incident Response Principles

| Principle | Description |
|---|---|
| Impact Assessment | Identify whether the issue originates from the Frontend, API, or authentication layer |
| Recent Changes | Review recent deployments, Terraform apply operations, and GitHub Actions execution history |
| Evidence-Based Analysis | Investigate issues using CloudWatch Logs, API response codes, and Grafana metrics rather than assumptions |
| Service Recovery First | Prioritize restoring service availability before conducting detailed root cause analysis when user access is disrupted |
| Recurrence Prevention | Document root causes, mitigation steps, and improvements in `troubleshooting.en.md` |

---

## 2. Operational Tools

| Tool | Purpose |
|---|---|
| CloudWatch Logs | Inspect Lambda execution logs |
| CloudWatch Metrics | Monitor Lambda and API Gateway metrics |
| CloudWatch Alarms | Detect error rates, latency, and HTTP 5XX responses |
| X-Ray | Trace Lambda invocation flows |
| Grafana Cloud | Visualize CloudWatch metrics |
| CloudTrail | Review AWS API activity and resource change history |
| AWS Budgets | Monitor budget threshold violations |
| GitHub Actions | Review CI/CD execution results |
| Terraform | Inspect infrastructure state and perform recovery operations |

---

## 3. Common Incident Investigation Procedures

When an incident occurs, follow the procedures below.

### 3.1 Identify Symptoms

| Symptom | Possible Cause |
|---|---|
| Service inaccessible | CloudFront URL access failure |
| Broken user interface | Frontend static file loading failure |
| API failure | HTTP 401, 403, 429, or 500 responses |
| AI response failure | No results returned from correction, conversation, or level-test APIs |
| Data retrieval failure | Failure to retrieve history, usage, or profile data |

### 3.2 Review Recent Changes

Check recent Git changes:

```bash
git log --oneline -5
```

Review GitHub Actions execution results:

```text
GitHub Repository
→ Actions
→ serverless-ci.yml / serverless-deploy.yml
→ Review recently failed jobs
```

Check Terraform changes:

```bash
cd infra/serverless/envs/dev
terraform plan
```

### 3.3 Check AWS Resource Status

```bash
aws sts get-caller-identity
aws apigatewayv2 get-apis --region ap-northeast-2
aws lambda list-functions --region ap-northeast-2
aws dynamodb list-tables --region ap-northeast-2
```

---

## 4. Frontend Access Issues

### Symptoms

| Symptom | Possible Cause |
|---|---|
| CloudFront URL inaccessible | CloudFront distribution issue |
| 403 Access Denied | CloudFront OAC or S3 Bucket Policy issue |
| Outdated Frontend content remains visible | CloudFront caching issue |
| JS/CSS loading failure | Missing S3 objects or incorrect build artifacts |

### Investigation Procedure

Check the CloudFront response:

```bash
curl -I https://<cloudfront-domain>
```

Check Frontend build artifacts in S3:

```bash
aws s3 ls s3://<frontend-bucket-name> --recursive
```

Inspect the CloudFront Distribution:

```bash
aws cloudfront get-distribution --id <distribution-id>
```

### Mitigation

Rebuild the Frontend:

```bash
cd apps/frontend
npm install
npm run build
```

Upload the build artifacts to S3 again:

```bash
aws s3 sync dist/ s3://<frontend-bucket-name> --delete
```

Invalidate the CloudFront cache:

```bash
aws cloudfront create-invalidation \
  --distribution-id <distribution-id> \
  --paths "/*"
```

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| CloudFront URL returns HTTP 200 | `curl -I` |
| Updated Frontend content is displayed | Refresh the browser |
| JS/CSS files load successfully | Inspect the Network tab in browser developer tools |

---

## 5. API 401 Unauthorized

### Symptoms

An HTTP 401 Unauthorized response is returned when accessing an API.

| Symptom | Possible Cause |
|---|---|
| Missing JWT | Authorization Header is missing |
| Expired JWT | Access Token has expired |
| Incorrect Token | Incorrect use of ID Token or Access Token |
| Cognito configuration error | Issuer, audience, or Client ID mismatch |
| API Gateway Authorizer configuration error | Incorrect or missing JWT Authorizer configuration |

### Investigation Procedure

Inspect the request Header in browser developer tools:

```text
Authorization: Bearer <token>
```

Check API Gateway Authorizer configuration:

```bash
aws apigatewayv2 get-authorizers \
  --api-id <api-id> \
  --region ap-northeast-2
```

Check the Cognito User Pool Client:

```bash
aws cognito-idp describe-user-pool-client \
  --user-pool-id <user-pool-id> \
  --client-id <client-id> \
  --region ap-northeast-2
```

### Mitigation

1. Verify that the Frontend includes the Authorization Header in API requests.
2. If the token has expired, log in again or inspect the refresh token handling logic.
3. Verify the issuer and audience values configured in the API Gateway JWT Authorizer.
4. Verify that the Cognito User Pool ID and Client ID match the Frontend environment variables.

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| Authenticated API requests return HTTP 200 | Log in and retry the API request |
| Unauthenticated requests return HTTP 401 | Remove the token and retry the API request |
| Lambda receives the Cognito `sub` claim | Verify through CloudWatch Logs if the relevant information is logged |

---

## 6. API 429 Too Many Requests

### Symptoms

An HTTP 429 response is returned when requesting an AI feature.

| Symptom | Possible Cause |
|---|---|
| API Gateway Throttling 429 | API Gateway request throttling limit |
| Application Usage Limit 429 | User-specific daily AI usage limit |

### Investigation Procedure

Inspect the response body:

```json
{
  "message": "You have used all of today's writing correction attempts."
}
```

A feature-specific usage limit message indicates an application-level HTTP 429 response.

Check API Gateway throttling configuration:

```bash
aws apigatewayv2 get-stages \
  --api-id <api-id> \
  --region ap-northeast-2
```

Check the DynamoDB UsageLimits table:

```bash
aws dynamodb scan \
  --table-name <usage-limits-table-name> \
  --region ap-northeast-2
```

### Mitigation

For application-level usage limit responses:

1. Identify the response as expected application behavior.
2. Check the usage count associated with the corresponding `userId` and `usageDate` in the DynamoDB UsageLimits table.
3. If required, remove usage data for a designated test account or retry the test on the following day.

Example of test usage data deletion:

```bash
aws dynamodb delete-item \
  --table-name <usage-limits-table-name> \
  --key '{"userId":{"S":"<user-id>"},"usageDate":{"S":"YYYY-MM-DD"}}' \
  --region ap-northeast-2
```

For API Gateway throttling responses:

1. Review the Stage throttling configuration.
2. If abnormal request volumes are detected, inspect applicable WAF rate-based rules and CloudWatch Metrics.
3. If legitimate request volumes are high, evaluate whether the throttling limits should be adjusted.

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| Requests within the allowed usage limit return HTTP 200 | Retry the API after resetting test usage data |
| Requests exceeding the usage limit return HTTP 429 | Perform repeated API requests |
| Unnecessary Bedrock invocations are prevented | Inspect CloudWatch Logs |

---

## 7. API 500 Internal Server Error

### Symptoms

An HTTP 500 response is returned when accessing an API.

| Symptom | Possible Cause |
|---|---|
| Missing Lambda environment variables | Missing table names, Model ID, or other required configuration values |
| Insufficient IAM permissions | Failure to access DynamoDB, Bedrock, or X-Ray |
| Bedrock invocation failure | Model permissions, Region, or request format issue |
| DynamoDB request failure | Key Schema or UpdateExpression issue |
| Code deployment failure | Lambda ZIP package or Handler configuration issue |

### Investigation Procedure

Check Lambda logs:

```bash
aws logs tail /aws/lambda/<lambda-function-name> \
  --follow \
  --region ap-northeast-2
```

Check Lambda environment variables:

```bash
aws lambda get-function-configuration \
  --function-name <lambda-function-name> \
  --region ap-northeast-2
```

Check the Lambda IAM Role:

```bash
aws lambda get-function-configuration \
  --function-name <lambda-function-name> \
  --query 'Role' \
  --region ap-northeast-2
```

Check CloudWatch Metrics:

```text
CloudWatch
→ Metrics
→ Lambda
→ Errors / Duration / Invocations
```

Check Grafana Cloud:

```text
Grafana Cloud
→ CloudWatch Data Source
→ Lambda / API Gateway Dashboard
→ Review Errors, Duration, and 5XX metrics
```

### Mitigation

1. Identify the actual error message in CloudWatch Logs.
2. If environment variables are missing, inspect Terraform variables or Lambda module configuration.
3. If an IAM AccessDenied error occurs, inspect the Lambda Execution Role Policy.
4. If a Bedrock ValidationException occurs, verify the Model ID, AWS Region, and model access configuration.
5. If a DynamoDB ValidationException occurs, verify the Key Schema and UpdateExpression.
6. If the issue occurred after a recent deployment, revert to the previous stable commit and redeploy.

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| API returns HTTP 200 | curl or Frontend testing |
| Lambda errors decrease | CloudWatch / Grafana |
| Data is stored successfully | Inspect DynamoDB tables |
| AI-generated results are returned | Test correction, conversation, and level-test features |

---

## 8. Bedrock Invocation Failure

### Symptoms

AI response generation fails, or Bedrock-related errors occur in Lambda.

| Symptom | Possible Cause |
|---|---|
| Bedrock Model Access unavailable | Required model access or prerequisites are not satisfied |
| Incorrect Model ID | Incorrect SSM Parameter or environment variable value |
| Insufficient IAM permissions | Missing `bedrock:InvokeModel` permission |
| Incorrect Request Format | Bedrock API request body format mismatch |
| Region mismatch | Model availability does not match the configured AWS Region |

### Investigation Procedure

Check Lambda environment variables:

```bash
aws lambda get-function-configuration \
  --function-name <lambda-function-name> \
  --query 'Environment.Variables' \
  --region ap-northeast-2
```

Check the SSM Parameter:

```bash
aws ssm get-parameter \
  --name /<project>/<env>/bedrock/model-id \
  --region ap-northeast-2
```

Check the IAM Policy:

```bash
aws iam get-role-policy \
  --role-name <lambda-execution-role-name> \
  --policy-name <policy-name>
```

Inspect Bedrock-related errors in CloudWatch Logs:

```bash
aws logs tail /aws/lambda/<lambda-function-name> \
  --region ap-northeast-2
```

### Mitigation

1. Verify the model availability and applicable access requirements in the Amazon Bedrock Console.
2. Verify that the `BEDROCK_MODEL_ID` value references an available model.
3. Verify that the Lambda IAM Role includes the `bedrock:InvokeModel` permission.
4. Inspect the request body format in the Backend source code.
5. If the Model ID has changed, run Terraform apply and verify that the Lambda environment variables have been updated.

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| Bedrock invocation successful | Invoke an AI feature API |
| No relevant Lambda errors | CloudWatch Logs |
| Generated results stored in DynamoDB | Inspect the LearningRecords table |

---

## 9. DynamoDB Write or Retrieval Failure

### Symptoms

AI-generated results are returned, but learning records are not stored, or History / Usage retrieval fails.

| Symptom | Possible Cause |
|---|---|
| Missing table name environment variables | Lambda cannot identify the required DynamoDB table |
| Insufficient IAM permissions | Missing DynamoDB PutItem, Query, or UpdateItem permissions |
| Key Schema mismatch | Incorrect Partition Key or Sort Key names |
| Missing userId | Failure to extract the Cognito `sub` claim |
| UpdateExpression error | Usage count update logic issue |

### Investigation Procedure

Check the list of DynamoDB tables:

```bash
aws dynamodb list-tables --region ap-northeast-2
```

Inspect LearningRecords:

```bash
aws dynamodb scan \
  --table-name <learning-records-table-name> \
  --region ap-northeast-2
```

Inspect UsageLimits:

```bash
aws dynamodb scan \
  --table-name <usage-limits-table-name> \
  --region ap-northeast-2
```

Check Lambda logs:

```bash
aws logs tail /aws/lambda/<lambda-function-name> \
  --region ap-northeast-2
```

### Mitigation

1. Verify the table names configured in Lambda environment variables.
2. Compare the table names in Terraform outputs with the actual DynamoDB table names.
3. Verify that the Lambda IAM Role includes the required DynamoDB permissions.
4. Verify that Query conditions match the Partition Key and Sort Key design.
5. If a UsageLimits UpdateExpression error occurs, correct the usage count update logic.

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| Learning records stored after AI requests | LearningRecords scan/query |
| Usage count increases | UsageLimits scan/query |
| History retrieval successful | Invoke the `/history` API |
| Usage retrieval successful | Invoke the `/usage` API |

---

## 10. GitHub Actions CI Failure

### Symptoms

The CI Pipeline fails during a Pull Request or manual workflow execution.

| Symptom | Possible Cause |
|---|---|
| TypeScript error | Type checking failure |
| Frontend build failure | Vite build issue |
| Backend build failure | esbuild or tsconfig issue |
| Terraform validate failure | Terraform syntax or Provider configuration issue |
| Trivy Scan failure | Security vulnerabilities or IaC security findings |

### Investigation Procedure

```text
GitHub Repository
→ Actions
→ serverless-ci.yml
→ Select the failed job
→ Review failed step logs
```

Reproduce the issue locally using the same commands.

Backend build:

```bash
cd apps/backend
npm install
npm run build
```

Frontend build:

```bash
cd apps/frontend
npm install
npm run build
```

Terraform validation:

```bash
cd infra/serverless/envs/dev
terraform fmt -check
terraform init -backend=false
terraform validate
```

### Mitigation

1. Identify the failed CI job.
2. Reproduce the issue locally using the same commands.
3. For TypeScript errors, correct type definitions or optional value handling.
4. For Terraform errors, inspect module inputs and outputs, Provider configuration, and missing variables.
5. For Trivy failures, assess the actual security risk, resolve the findings, or document the justification for any accepted exceptions.

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| All CI jobs successful | GitHub Actions |
| Backend build successful | `npm run build` |
| Frontend build successful | `npm run build` |
| Terraform validation successful | `terraform validate` |

---

## 11. GitHub Actions Deploy Failure

### Symptoms

One or more stages fail during the Deploy Pipeline, including Terraform apply, Lambda packaging, S3 upload, or CloudFront invalidation.

| Symptom | Possible Cause |
|---|---|
| Missing GitHub Secrets or configuration values | Missing deployment configuration, API URL, or Cognito values |
| AWS authentication failure | GitHub OIDC or IAM Deploy Role configuration issue |
| Missing Lambda package | ZIP package generation failure |
| Terraform apply failure | AWS resource conflicts or insufficient permissions |
| S3 upload failure | Incorrect Bucket name or insufficient permissions |
| CloudFront invalidation failure | Incorrect Distribution ID or invalid path format |

### Investigation Procedure

```text
GitHub Repository
→ Actions
→ serverless-deploy.yml
→ Review failed step logs
```

Check GitHub Secrets and variables:

```text
GitHub Repository
→ Settings
→ Secrets and variables
→ Actions
```

Check Terraform plan:

```bash
cd infra/serverless/envs/dev
terraform plan
```

Check CloudFront Distributions:

```bash
aws cloudfront list-distributions
```

### Mitigation

1. Identify the root cause based on the failed workflow step.
2. Verify that the required GitHub Secrets and configuration variables are available.
3. For AWS authentication failures, inspect the GitHub OIDC configuration, IAM Deploy Role Trust Policy, and workflow permissions.
4. Verify that the Lambda ZIP package is generated successfully.
5. If Terraform apply fails, inspect the error message for resource conflicts, state issues, or insufficient IAM permissions.
6. Verify that CloudFront invalidation paths begin with `/`.

Example of a valid CloudFront invalidation command:

```bash
aws cloudfront create-invalidation \
  --distribution-id <distribution-id> \
  --paths "/*"
```

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| Deploy Pipeline successful | GitHub Actions |
| API responds successfully | curl or Frontend testing |
| Updated Frontend content is displayed | Access the CloudFront URL |
| Updated Lambda code is deployed | CloudWatch Logs or API test responses |

---

## 12. Cost Increase Management

### Symptoms

AWS costs increase more rapidly than expected.

| Symptom | Possible Cause |
|---|---|
| Increased Bedrock invocations | Excessive AI requests |
| Increased CloudWatch Logs | Excessive log generation |
| Increased CloudTrail S3 storage | Accumulated audit logs |
| Increased DynamoDB requests | Repeated testing or uncontrolled API requests |
| Increased CloudFront requests | Abnormal traffic or cache misses |

### Investigation Procedure

Check AWS Budgets:

```text
AWS Console
→ Billing and Cost Management
→ Budgets
```

Review AWS Cost Explorer:

```text
AWS Console
→ Billing and Cost Management
→ Cost Explorer
→ Review costs by AWS service
```

Check CloudWatch Logs storage usage:

```text
CloudWatch
→ Logs
→ Log groups
→ Review Stored bytes
```

Inspect UsageLimits data:

```bash
aws dynamodb scan \
  --table-name <usage-limits-table-name> \
  --region ap-northeast-2
```

### Mitigation

1. Identify the AWS service responsible for the cost increase using Cost Explorer.
2. If Bedrock costs increase, verify that user-specific daily usage limits operate correctly.
3. If CloudWatch Logs costs increase, reduce unnecessary log generation and review log retention periods.
4. For CloudTrail logs, review S3 Lifecycle configuration.
5. If abnormal request volumes are detected, inspect applicable WAF rate-based rules.

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| AWS service responsible for increased costs identified | Cost Explorer |
| Bedrock invocation limits operate correctly | Inspect UsageLimits |
| Log retention policies applied | CloudWatch Log Groups |
| Budget notifications operate correctly | AWS Budgets |

---

## 13. CloudWatch / Grafana Monitoring Criteria

### CloudWatch Metrics

| Resource | Key Metrics |
|---|---|
| Lambda | Invocations, Errors, Duration, Throttles |
| API Gateway | Count, 4XX, 5XX, Latency |
| DynamoDB | ConsumedReadCapacityUnits, ConsumedWriteCapacityUnits, ThrottledRequests |
| CloudFront | Requests, 4xxErrorRate, 5xxErrorRate |
| WAF | BlockedRequests, AllowedRequests |

### Grafana Monitoring Metrics

| Dashboard Category | Monitoring Items |
|---|---|
| API Gateway | Request count, 4XX, 5XX, Latency |
| Lambda | Invocation count, Error count, Execution duration |
| DynamoDB | Read/write requests and throttling status |
| CloudFront | Request count and Error rates |
| Cost Management | Verify AWS Budgets and cost notifications through the AWS Console |

Grafana Cloud is integrated with the CloudWatch Data Source.

Metric collection can be verified by executing API requests and observing corresponding changes in Grafana Dashboard graphs.

---

## 14. Incident Documentation Template

When an incident occurs, document the issue in `docs/serverless/troubleshooting.en.md` using the following format.

```text
## Issue Title

### Symptoms
- Describe the affected feature and observed symptoms.

### Root Cause
- Document the identified root cause based on logs and metrics.

### Resolution
- Document the mitigation and recovery actions performed.

### Results
- Document the recovery status and verification methods.

### Lessons Learned
- Identify improvements required to prevent recurrence.
```

---

## 15. Emergency Recovery Checklist

- [ ] Verify that the CloudFront URL is accessible
- [ ] Test the API Gateway URL directly
- [ ] Verify that the Authorization Header is included after login
- [ ] Check Lambda errors in CloudWatch Logs
- [ ] Review API Gateway and Lambda metrics in Grafana
- [ ] Verify that data is stored in DynamoDB tables
- [ ] Check for Bedrock invocation errors
- [ ] Check for recent GitHub Actions deployment failures
- [ ] Review recent Terraform apply changes
- [ ] Check for unexpected AWS cost increases

---

## 16. Future Operational Improvements

The current Runbook is designed for operational incident response in the `dev` environment.

The following improvements are planned to enhance operational capabilities.

| Improvement | Description |
|---|---|
| Slack Notifications | Extend the existing SNS Email notification configuration with Slack integration |
| Enhanced Grafana Dashboards | Build dashboards focused on Lambda, API Gateway, Bedrock, and HTTP 429 responses |
| GitHub OIDC Security | Refine the existing GitHub OIDC configuration and apply more granular least-privilege permissions to the IAM Deploy Role |
| Bedrock IAM Restrictions | Restrict permissions to specific Foundation Model ARNs |
| DynamoDB Transactions | Improve consistency between usage count updates and learning record storage |
| History Pagination | Improve learning history retrieval efficiency through pagination |
| Production Environment Separation | Establish separate dev and prod infrastructure environments |