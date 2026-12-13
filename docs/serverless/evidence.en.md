# KoreanMate Serverless Evidence

> Purpose: Provide evidence that the KoreanMate Serverless version was successfully deployed in an AWS environment, that user requests are processed through API Gateway, Lambda, Bedrock, and DynamoDB, and that operational observability is available through CloudWatch and X-Ray.
>
> Environment: AWS Seoul Region `ap-northeast-2`, `dev` environment, Terraform-based IaC.

---

## 1. Web Service Access and Feature Execution Evidence

Web service access evidence demonstrates that KoreanMate is not simply a collection of provisioned AWS resources, but a deployed application that users can access through a web browser.

Verification Flow:

```text
User Browser
  ↓
CloudFront URL
  ↓
React/Vite Frontend
  ↓
API Gateway
  ↓
Lambda
  ↓
Bedrock
  ↓
DynamoDB
```

Verification Items:

| Item | Purpose |
|---|---|
| CloudFront URL Access | Verify that the web service is accessible |
| Login or Authenticated Page | Verify the Cognito-based authentication flow |
| Dashboard | Demonstrate that users can view stored learning results |
| Successful AI Feature Execution | Verify that users can access and use AI features |

<img src="./images/evidence/web-home-page.png" width="600">

<img src="./images/evidence/web-cognito.png" width="600">

<img src="./images/evidence/web-dashboard.png" width="600">

<img src="./images/evidence/web-ai-feature-success.png" width="600">

The KoreanMate Frontend was successfully accessed through the CloudFront deployment URL.

The end-to-end flow was also verified, in which users execute AI features through the web interface, requests are processed through API Gateway, Lambda, and Bedrock, and the generated results are stored in DynamoDB.

This demonstrates that KoreanMate was deployed as an accessible Serverless application rather than simply a collection of AWS infrastructure resources.

---

## 2. S3 Static Website Deployment Evidence

S3 static website deployment evidence demonstrates that the Frontend build artifacts were uploaded to the designated deployment bucket.

CloudFront serves as the CDN that delivers content to users, while S3 serves as the origin storage for React/Vite static files.

Verification Items:

| Item | Description |
|---|---|
| S3 Bucket | Store Frontend static files |
| index.html | SPA entry point |
| assets/ | Vite build artifacts |
| favicon.svg / icons.svg | Frontend static resources |
| Last modified | Verify the most recent build artifact upload time |

<img src="./images/evidence/s3-frontend-objects.png" width="600">

The React/Vite build artifacts were successfully uploaded to the S3 bucket.

Static files, including `index.html`, `assets/`, `favicon.svg`, and `icons.svg`, were confirmed to be stored in the deployment bucket.

S3 serves as the origin storage for Frontend static files, and users access these resources through CloudFront.

---

## 3. CloudFront Deployment URL

Purpose:

The CloudFront deployment URL provides evidence that the Frontend has been deployed to an accessible AWS environment.

Deployment Flow:

```text
React/Vite Build
  ↓
S3 Upload
  ↓
CloudFront Distribution
  ↓
User Access
```

<img src="./images/evidence/cloudfront-distribution.png" width="600">

The Frontend is deployed by uploading Vite build artifacts to S3 and distributing them through CloudFront.

This establishes a Serverless Frontend deployment architecture that includes static website hosting, CDN-based content delivery, and cache invalidation.

---

## 4. API Gateway Route and Authorizer Configuration Evidence

API Gateway Route and Authorizer configuration evidence verifies that each API route is connected to a Lambda Integration and that access is restricted to authenticated users through the Cognito JWT Authorizer.

The API Gateway Console is used to verify Route, Authorization, and Integration configurations.

Verification Items:

| Item | Description |
|---|---|
| Route | API routes such as `/correction`, `/conversation`, `/level-test`, `/usage`, and `/history` |
| Method | GET or POST |
| Authorization | Cognito JWT Authorizer configuration |
| Integration | Lambda Integration associated with each route |

<img src="./images/evidence/api-gateway-routes.png" width="600">

A Cognito JWT Authorizer was configured in API Gateway HTTP API to restrict access to AI feature APIs to authenticated users.

This integrates Frontend authentication and Backend API access control into a unified security flow.

The application was also verified to return `401 Unauthorized` for authentication failures and `429 Too Many Requests` when usage limits were exceeded.

This demonstrates not only successful API responses but also operational access control and cost protection mechanisms.

---

## 5. API Authentication and Usage Limit Response Verification

API authentication and usage limit response verification confirms that the API Gateway Authorizer and application-level usage limit logic operate correctly during actual API requests.

Since HTTP 401, 200, and 429 responses are not directly displayed in the API Gateway route configuration, actual API responses were verified using curl or the Network tab in browser developer tools.

Test Cases:

| Test Case | Expected Result | Verification Method |
|---|---|---|
| Missing Authorization Header | 401 Unauthorized | curl or Network tab |
| Expired JWT | 401 Unauthorized | curl or Network tab |
| Valid JWT | 200 OK | curl or Network tab |
| Usage Limit Exceeded | 429 Too Many Requests | curl or Network tab |

<img src="./images/evidence/Authorization401-Unauthorized.png" width="600">

<img src="./images/evidence/JWT401-Unauthorized.png" width="600">

<img src="./images/evidence/200-OK.png" width="600">

<img src="./images/evidence/429-Too-Many-Requests.png" width="600">

---

## 6. Lambda Execution Logs

Lambda execution logs provide evidence that the Serverless Backend is processing actual API requests.

CloudWatch Logs can be used to analyze API request processing, Bedrock invocations, DynamoDB operations, and application errors.

Verification Items:

| Lambda Function | Purpose |
|---|---|
| correction Lambda | Process writing correction requests |
| conversation Lambda | Process conversation generation requests |
| level-test Lambda | Process level test requests |
| usage Lambda | Retrieve user usage data |
| history Lambda | Retrieve learning records |
| profile Lambda | Retrieve user profiles |

<img src="./images/evidence/Correction-lambda-function-logs.png" width="600">

<img src="./images/evidence/Conversation-lambda-function-logs.png" width="600">

<img src="./images/evidence/Level-test-lambda-function-logs.png" width="600">

<img src="./images/evidence/Usage-lambda-function-logs.png" width="600">

<img src="./images/evidence/History-lambda-function-logs.png" width="600">

<img src="./images/evidence/Profile-lambda-function-logs.png" width="600">

Lambda execution logs confirmed that actual API requests were processed by Serverless functions.

These logs provide diagnostic information for investigating request-level errors, Bedrock invocation failures, and DynamoDB write failures.

---

## 7. DynamoDB Table Creation Evidence

DynamoDB table creation evidence demonstrates that the persistence layer of the Serverless application was provisioned using Terraform.

The application data tables and the lock table used for Terraform state locking are displayed together.

Provisioned Tables:

| Table | Purpose |
|---|---|
| koreanmate-dev-learning-records | Store user learning records |
| koreanmate-dev-usage-limits | Manage daily API usage limits |
| koreanmate-dev-user-profiles | Manage user profiles and learning preferences |
| koreanmate-dev-terraform-locks | Manage Terraform state locking |

Application Data Tables:

| Table | Purpose |
|---|---|
| koreanmate-dev-learning-records | Store user learning records |
| koreanmate-dev-usage-limits | Manage daily API usage limits |
| koreanmate-dev-user-profiles | Manage user profiles and learning preferences |

The `koreanmate-dev-terraform-locks` table is not used to store application runtime data.

It is a lock table used to prevent concurrent Terraform operations from conflicting during remote state management.

<img src="./images/evidence/dynamodb-tables.png" width="600">

---

## 8. DynamoDB Item Storage Verification

DynamoDB item storage verification provides evidence that actual API results were successfully persisted in the database, rather than simply confirming that the tables exist.

Verification Flow:

```text
Web Frontend or curl
  ↓
API Gateway
  ↓
Lambda
  ↓
Bedrock
  ↓
DynamoDB Storage
```

Example Fields:

| Field | Description |
|---|---|
| userId | Cognito user identifier |
| recordId | Sort key based on creation time, feature type, and UUID |
| type | correction / conversation / level-test |
| inputText | User input |
| outputText or outputData | AI-generated response |
| createdAt | Record creation timestamp |

<img src="./images/evidence/dynamodb-saved-item1.png" width="600">

<img src="./images/evidence/dynamodb-saved-item2.png" width="600">

Learning results generated through the web interface or API requests were successfully stored in DynamoDB rather than remaining only within Lambda execution.

This verifies the integration between the Serverless API, Bedrock invocation, Repository Layer, and DynamoDB persistence.

---

## 9. Cost Control and Usage Limit Verification

Purpose:

Since AI API costs can increase rapidly as request volumes grow, user-specific daily usage limits were implemented at the application level.

This verification confirms that feature-specific usage counts and total usage counts increase in the `UsageLimits` table whenever a user accesses an AI feature.

Verification Items:

| Item | Result |
|---|---|
| Daily Usage Storage per User | Usage data is stored in the `UsageLimits` table using `userId + usageDate` |
| Feature-Specific Request Count | `correctionCount`, `conversationCount`, and `levelTestCount` increase |
| Total Request Count | `totalCount` increases |
| Usage Limit Exceeded | `429 Too Many Requests` is returned when the daily limit is exceeded |

<img src="./images/evidence/usage-limit-before.png" width="600">

<img src="./images/evidence/usage-limit-after.png" width="600">

<img src="./images/evidence/429-Too-Many-Requests.png" width="600">

User-specific daily usage limits were implemented using DynamoDB to control Bedrock invocation costs.

This demonstrates a Serverless architecture that considers operational costs in addition to application functionality.

---

## 10. CloudWatch Logs

Purpose:

CloudWatch Logs provides operational evidence for monitoring Lambda execution results, error messages, and API request processing.

Verification Items:

| Log Group | Purpose |
|---|---|
| correction Lambda logs | Writing correction API execution logs |
| conversation Lambda logs | Conversation generation API execution logs |
| level-test Lambda logs | Level test API execution logs |
| usage Lambda logs | Usage retrieval API execution logs |
| history Lambda logs | Learning history API execution logs |

<img src="./images/evidence/cloudwatch-logs.png" width="600">

Lambda execution logs were configured to be accessible through CloudWatch Logs.

These logs can be used to investigate API errors, Bedrock invocation failures, usage limit processing, and relevant authentication-related errors recorded by the Backend.

---

## 11. X-Ray Trace Map

Purpose:

The X-Ray Trace Map provides observability evidence by visualizing Serverless request processing flows and tracing how individual Lambda functions handle requests.

Verification Items:

| Item | Description |
|---|---|
| Client Node | External request entry point |
| Lambda Context | Lambda execution context |
| Lambda Function | Function responsible for Serverless business logic |
| Request Flow | Identify which Lambda function processes each request |
| Function Separation | Verify separate Lambda functions for conversation, correction, and other features |

<img src="./images/evidence/xray-trace-map.png" width="600">

The X-Ray Trace Map was used to verify the request flow to Lambda functions.

This demonstrates an observability configuration that supports request-level execution tracing and latency analysis beyond standard log inspection.

---

## 12. SSM Parameter Store Configuration Evidence

Purpose:

SSM Parameter Store configuration evidence demonstrates that environment-specific configuration values, such as the Bedrock Model ID, are managed separately from the application source code.

Storing the Model ID in SSM Parameter Store instead of hardcoding it in the source code simplifies environment-specific configuration changes and supports centralized configuration management.

Verification Items:

| Item | Description |
|---|---|
| Parameter Name | Storage path for the Bedrock Model ID |
| Type | Verify the use of the String parameter type |
| Value | Verify that the Bedrock Model ID is stored |
| Tier | Verify the use of the Standard parameter tier |
| Description | Description of the parameter's purpose |
| Version | Parameter version information |

<img src="./images/evidence/ssm-parameter-store-detail.png" width="600">

The Bedrock Model ID was stored separately in SSM Parameter Store rather than being hardcoded in the application source code.

This allows the model configuration to be updated independently of the source code and supports environment-specific configuration management.

---

## 13. IAM Role and Permission Separation Evidence

Purpose:

IAM Role and permission separation evidence demonstrates that Lambda execution roles and policies were configured to restrict access to the AWS resources required by the application.

In a Serverless environment, Lambda functions communicate directly with multiple AWS services, including DynamoDB, CloudWatch Logs, X-Ray, SSM Parameter Store, and Bedrock.

Therefore, limiting the permission scope of Lambda execution roles is an important security consideration.

Verification Items:

| Item | Description |
|---|---|
| Lambda Execution Role | IAM Role used to execute Lambda functions |
| CloudWatch Logs Permissions | Create Lambda log groups, log streams, and write logs |
| DynamoDB Permissions | Read and write access to learning records, usage limits, and user profile tables |
| Bedrock Permissions | `bedrock:InvokeModel` permission for AI model invocation |
| Resource Restrictions | Restrict DynamoDB permissions to KoreanMate-related table ARNs |
| KMS Permissions | KMS permissions for Lambda environment variable encryption and decryption |

<img src="./images/evidence/lambda-iam-role-summary.png" width="600">

<img src="./images/evidence/lambda-iam-policy-permissions.png" width="600">

<img src="./images/evidence/lambda-iam-kms-policy.png" width="600">

Dedicated Lambda execution roles were configured with the permissions required to access DynamoDB, CloudWatch Logs, X-Ray, SSM Parameter Store, and Bedrock.

This demonstrates an IAM security design that considers the principle of least privilege in a Serverless application.