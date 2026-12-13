# KoreanMate Serverless Design

> Purpose: Describe the design objectives, AWS resource configuration, request flow, security, observability, and cost optimization of the KoreanMate Serverless version.
>
> Environment: AWS Seoul Region `ap-northeast-2`, `dev` environment, Terraform-based IaC.

---

## 1. Project Overview

KoreanMate is an AI-powered learning assistance service designed for Korean language learners.

Users can access writing correction, situational conversation generation, and level tests. The generated results are stored as learning records.

Rather than focusing solely on application functionality, this project aims to demonstrate **Serverless architecture design**, **cost control**, **authentication and security**, **observability**, and **CI/CD automation**.

### Technology Stack

| Category | Technology |
|---|---|
| Frontend | React, Vite |
| Hosting | S3, CloudFront |
| Auth | Amazon Cognito |
| API | API Gateway HTTP API |
| Compute | AWS Lambda |
| AI | Amazon Bedrock |
| Data | DynamoDB |
| Config | SSM Parameter Store |
| Security | IAM, KMS, WAF, GitHub OIDC |
| Observability | CloudWatch, X-Ray, Grafana Cloud |
| Audit | CloudTrail |
| Cost | AWS Budgets, Usage Limits |
| IaC / CI/CD | Terraform, GitHub Actions |
| Alerting | SNS Email Notification |

---

## 2. Design Goals

| Goal | Design Implementation |
|---|---|
| Reduced Operational Overhead | Adopt a Serverless architecture without direct server management |
| Cost Optimization | Use S3/CloudFront, Lambda, DynamoDB On-demand, usage limits, and AWS Budgets |
| Authentication-Based User Data Isolation | Use the Cognito JWT `sub` claim as the userId |
| AI Cost Control | Check usage limits before invoking Amazon Bedrock |
| Enhanced Security | Implement WAF, JWT Authorizer, IAM, KMS, and CloudFront OAC for S3 access |
| Operational Visibility | Configure CloudWatch Alarms, X-Ray, and Grafana Cloud |
| Incident Alerting | Integrate CloudWatch Alarms with SNS Email Notifications |
| Audit Trail | Record AWS API activity using CloudTrail |
| Reliable Deployment | Separate CI and Deploy Pipelines in GitHub Actions |
| Deployment Authentication Security | Eliminate long-term AWS Access Keys using GitHub OIDC and an IAM Deploy Role |

---

## 3. Architecture Overview

<img src="./images/serverless-design/architecture-overview.png" width="1000">

### Overall Architecture

| Layer | Components | Responsibilities |
|---|---|---|
| Frontend Layer | S3, CloudFront | Host and distribute React/Vite static files |
| Authentication Layer | Cognito | User registration, login, and JWT issuance |
| API Layer | API Gateway HTTP API | Provide API entry points and validate JWTs |
| Compute Layer | Lambda | Execute feature-specific Backend logic |
| AI Layer | Bedrock | Generate writing corrections, conversations, and level test results |
| Data Layer | DynamoDB | Store learning records, usage data, and user profiles |
| Observability / Alerting / Audit Layer | CloudWatch, X-Ray, Grafana, CloudTrail, SNS Email | Provide logging, metrics, tracing, alerting, and auditing |
| Security / Config / Cost Layer | IAM, KMS, SSM, Budgets, WAF | Manage permissions, encryption, configuration, and cost control |

---

## 4. User Flow

<img src="./images/serverless-design/user flow.png" width="800">

### Basic User Flow

1. The user accesses the Home Page.
2. The user navigates from the Home Page to the Login Page.
3. Existing users log in and proceed to the Dashboard.
4. New users create an account on the Signup Page.
5. After signing up, users complete verification on the Confirm Signup Page.
6. Once verification is complete, users return to the Login Page and log in.
7. Users who forget their passwords can reset them through the Forgot Password Page and Reset Password Page before returning to the Login Page.
8. After successful authentication, users are redirected to the Dashboard.
9. The Dashboard serves as the main hub for learning progress, daily AI usage, and recent learning records.
10. Users can access Level Test, Correction, Conversation, History, and Settings through the Dashboard or Sidebar.
11. Users can select Logout from the authenticated area to terminate their session.

---

## 5. Request Flow

<img src="./images/serverless-design/api flow.png" width="800">

### Basic Request Flow

1. The user logs in through the React Frontend.
2. Amazon Cognito issues a JWT.
3. The Frontend includes the JWT in the Authorization Header of API requests.
4. The API Gateway JWT Authorizer validates the token.
5. Only validated requests are forwarded to Lambda.
6. The Lambda Handler parses the request body and validates the input.
7. Lambda uses the Cognito `sub` claim as the userId.
8. Requests for AI features undergo a usage limit check before invoking Bedrock.
9. Amazon Bedrock is invoked only when the request is within the allowed usage limit.
10. AI-generated results and usage data are stored in DynamoDB.
11. The API response is returned to the Frontend.
12. The user views the AI-generated response on the result display.

---

## 6. Authentication Design

User authentication is managed through Amazon Cognito User Pool.

| Item | Design |
|---|---|
| Login Identifier | Email |
| Token | Access Token, ID Token, Refresh Token |
| API Authentication | API Gateway JWT Authorizer |
| User Identification | `sub` claim in the Cognito JWT |
| User Pool Client | No Client Secret for SPA compatibility |

---

## 7. API Processing Flow

The Backend is separated into feature-specific Lambda functions.

| API | Method | Lambda | Responsibility |
|---|---|---|---|
| `/correction` | POST | correction | Correct Korean writing |
| `/conversation` | POST | conversation | Generate situational Korean conversations |
| `/level-test` | POST | level-test | Assess Korean proficiency |
| `/profile` | GET / PUT | profile | Retrieve and update user profiles |
| `/history` | GET | history | Retrieve learning records |
| `/usage` | GET | usage | Retrieve daily usage data |

### Internal Lambda Processing Flow for AI Requests

```text
Handler
  ↓
Request Parsing
  ↓
Validation
  ↓
Service Layer
  ↓
Usage Limit Check
  ↓
Bedrock Client
  ↓
Repository
  ↓
HTTP Response
```

---

## 8. Data Design

DynamoDB is separated into three application data tables.

| Table | PK | SK | Responsibility |
|---|---|---|---|
| LearningRecords | userId | recordId | Store learning records |
| UsageLimits | userId | usageDate | Manage daily usage limits |
| UserProfiles | userId | None | Store user profiles |

The `recordId` attribute in LearningRecords is generated by combining the creation timestamp, feature type, and UUID.

```text
{createdAt}#{type}#{uuid}
```

---

## 9. CI/CD Design

<img src="./images/serverless-design/cicd flow.png" width="800">

GitHub Actions is separated into a CI Pipeline and a Deploy Pipeline.

| Pipeline | Trigger | Main Responsibilities |
|---|---|---|
| CI Pipeline | Pull Request, workflow_dispatch | Backend Typecheck & Build, Frontend Build, Terraform fmt/validate, Trivy FS & IaC Scan |
| Deploy Pipeline | workflow_dispatch | Backend Packaging, Frontend Build, Configure AWS Credentials with OIDC, Terraform Plan/Apply, S3 Sync, CloudFront Invalidation |

### Deploy Pipeline Authentication Flow

```text
GitHub Actions Deploy Pipeline
  ↓ Request OIDC Token
GitHub OIDC
  ↓ AssumeRoleWithWebIdentity
AWS IAM Deploy Role
  ↓ Temporary AWS Credentials
Terraform Plan / Apply
  ↓
AWS Resources
```

---

## 10. Security Design

| Layer | Configuration | Purpose |
|---|---|---|
| Edge Security | WAF | Filter common web attack patterns and excessive requests |
| Auth | Cognito | Authenticate users |
| API Authorization | JWT Authorizer | Allow only validated requests to invoke Lambda |
| IAM | Lambda Execution Role | Control access to DynamoDB, Bedrock, and X-Ray |
| Encryption | KMS | Encrypt Lambda environment variables |
| Storage Security | S3 Public Access Block, OAC | Prevent direct public access to S3 |
| CI/CD Security | GitHub OIDC, IAM Deploy Role | Use temporary credentials during GitHub Actions deployments |
| Audit | CloudTrail | Record AWS API activity |

### KMS Key Configuration

| KMS Key | Target Resource | Purpose |
|---|---|---|
| Lambda Environment KMS Key | Lambda environment variables | Encrypt environment variables required by the application runtime |
| CloudTrail KMS Key | CloudTrail log files | Encrypt AWS API audit logs |

---

## 11. Observability and Audit Design

CloudWatch, X-Ray, Grafana Cloud, and CloudTrail are used for separate operational responsibilities.

| Tool | Responsibility |
|---|---|
| CloudWatch Logs | Store Lambda and API Gateway logs |
| CloudWatch Alarms | Detect Lambda Errors, Duration thresholds, and API Gateway 5XX responses |
| Amazon SNS | Deliver email notifications when CloudWatch Alarms are triggered |
| X-Ray | Trace Lambda invocation flows |
| Grafana Cloud | Visualize CloudWatch metrics and logs |
| CloudTrail | Audit AWS API activity |

---

## 12. Cost Optimization Design

### 12.1 Cost Optimization Strategy

Cost optimization is incorporated into both infrastructure selection and application-level logic.

| Category | Cost Optimization Strategy |
|---|---|
| Frontend | Static hosting using S3 and CloudFront |
| Compute | Request-based execution using Lambda |
| Data | DynamoDB PAY_PER_REQUEST billing mode |
| Usage Data | Apply TTL to the UsageLimits table |
| AI Cost | Check usage limits before invoking Bedrock |
| Logs | Configure CloudWatch Logs retention to 14 days |
| Trail Logs | Configure CloudTrail S3 Lifecycle to 180 days |
| Budget | Configure AWS Budgets notifications based on a monthly budget of $10 |

### 12.2 Actual AWS Operating Costs

AWS Cost Explorer was used to analyze actual observed costs during the 31-day Serverless-only operating period from June 17 to July 17, 2026.

<img src="./images/serverless-design/serverless-monthly-cost.png" width="1000" alt="Daily AWS costs and service-level cost breakdown in AWS Cost Explorer">

| Item | Observed Value |
|---|---:|
| Measurement Period | 31 days |
| Total Cost (Including Tax) | $10.32 |
| Tax | $0.94 |
| Total Cost (Excluding Tax) | $9.38 |
| Average Daily Cost (Including Tax) | $0.333 |
| Average Daily Cost (Excluding Tax) | $0.303 |

The average daily cost excluding tax was calculated as $9.38 / 31, resulting in approximately **$0.30 per day**.

The higher daily cost of $1.23 recorded on July 1 included $0.94 in tax.

### 12.3 Service-Level Cost Breakdown

| AWS Service | Observed Cost |
|---|---:|
| AWS WAF | $7.11 |
| AWS KMS | $2.03 |
| CloudWatch | $0.14 |
| Amazon S3 | $0.11 |

The listed amounts are rounded, which may result in a minor difference from the reported total cost.

---

## 13. Limitations and Future Improvements

The current architecture is designed for a portfolio-focused `dev` environment.

The following improvements would be required to extend the architecture toward a production-ready environment.

| Item | Current Status | Future Improvement |
|---|---|---|
| Bedrock IAM | `Resource = "*"` | Restrict permissions to specific Foundation Model ARNs |
| CI/CD Authentication | GitHub OIDC-based Role assumption implemented | Refine Deploy Role permissions using resource-level least privilege |
| Deployment Variables | Some values are hardcoded | Automate configuration using GitHub Variables or Terraform Outputs |
| Alarm Notifications | SNS Email Notifications implemented | Evaluate Slack, AWS Chatbot, or EventBridge integration |
| AI Response Validation | TypeScript type assertions | Implement Zod-based runtime schema validation |
| Data Consistency | Usage count updates and learning record storage are handled separately | Evaluate DynamoDB TransactWriteItems |
| History Retrieval | Limited to the 20 most recent records | Implement pagination |
| User Time Zone | Daily usage calculated based on KST | Support user-specific time zones |
| Environment Separation | Dev-focused environment | Establish a separate production environment |