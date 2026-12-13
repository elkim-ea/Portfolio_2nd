# KoreanMate Serverless Project Plan

> Related Documents: `docs/overview.md`, `docs/serverless/serverless-design.en.md`, `docs/serverless/runbook.en.md`, `docs/serverless/troubleshooting.en.md`, `docs/serverless/evidence.en.md`

---

## 1. Project Overview

KoreanMate is an AI-powered Korean language learning web application designed for non-native Korean learners.

Users can access Korean sentence correction, situational conversation generation, and level tests. Learning results and usage data are stored individually for each user.

The purpose of this project is not simply to develop an AI web application, but to design and implement an AWS Serverless operational architecture at a portfolio level.

---

## 2. Problem Definition

Korean language learners face the following challenges.

| Problem |
|---|
| Difficulty determining whether written Korean sentences sound natural |
| Difficulty creating Korean conversation examples for real-life situations such as food ordering, travel, and business |
| Difficulty receiving explanations and corrections appropriate to their Korean proficiency level |
| General AI services provide limited systematic management of learning history, usage data, and personalized settings |
| AI API costs increase with request volume, requiring usage limits |

KoreanMate addresses these challenges through AI-powered correction, conversation generation, level tests, learning history storage, and usage limits.

---

## 3. Project Goals

### 3.1 Service Goals

| Goal | Description |
|---|---|
| Writing Correction | Correct Korean sentences entered by users using AI |
| Conversation Generation | Generate Korean conversation examples based on user-provided situations |
| Level Test | Estimate the user's Korean proficiency level based on their input |
| Learning History | Store and retrieve AI-generated learning results for each user |
| Usage Limits | Control costs by enforcing user-specific daily usage limits |
| User Data Isolation | Separate user data based on Cognito authentication information |

### 3.2 Infrastructure Goals

| Goal | Description |
|---|---|
| Serverless Architecture | Build the architecture around API Gateway, Lambda, DynamoDB, S3, and CloudFront |
| IaC | Manage major AWS resources using Terraform |
| Authentication and Authorization | Use Amazon Cognito and API Gateway JWT Authorizer |
| Cost Management | Implement usage limits, DynamoDB On-demand billing, and AWS Budgets |
| Security | Use IAM, KMS, WAF, and CloudFront OAC for S3 access |
| Observability | Use CloudWatch, X-Ray, and Grafana Cloud |
| Alerting | Receive incident notifications through CloudWatch Alarms and SNS Email Notifications |
| Auditing | Record AWS API activity using CloudTrail |
| CI/CD | Separate CI and Deploy workflows in GitHub Actions |
| CI/CD Security | Eliminate long-term AWS Access Keys using GitHub OIDC and an IAM Deploy Role |

### 3.3 Portfolio Goals

* Design AWS Serverless architectures
* Configure Terraform-based Infrastructure as Code
* Design Cognito-based authentication and authorization
* Implement Lambda-based Backend APIs
* Design DynamoDB data models
* Design AI API usage limit mechanisms
* Design operational monitoring using CloudWatch, CloudTrail, and Grafana
* Configure incident notifications using SNS Email Notifications
* Automate CI/CD workflows using GitHub Actions
* Configure secure AWS deployment authentication using GitHub OIDC
* Develop technical documentation skills through Troubleshooting, Runbook, and Evidence documents

---

## 4. Target Users and Use Cases

### 4.1 Target Users

Non-native Korean learners who are studying the Korean language.

### 4.2 Basic User Scenario

1. The user signs up or logs in.
2. The user enters a Korean sentence or conversation topic.
3. The Frontend sends an API request containing a Cognito JWT.
4. API Gateway validates the JWT.
5. Lambda checks the user's usage limits.
6. If the request is within the allowed limit, Lambda invokes Amazon Bedrock.
7. AI-generated results and usage data are stored in DynamoDB.
8. The user reviews the results and recent learning records.

---

## 5. Project Scope

### 5.1 Implementation Scope

| Category | Feature |
|---|---|
| Frontend | Home / Login / Signup |
| Frontend | Dashboard |
| Frontend | Correction Page |
| Frontend | Conversation Page |
| Frontend | Level Test Page |
| Frontend | History Page |
| Frontend | Settings Page |
| Backend | Correction API |
| Backend | Conversation API |
| Backend | Level Test API |
| Backend | Profile API |
| Backend | History API |
| Backend | Usage API |
| Infrastructure | API Gateway HTTP API |
| Infrastructure | Lambda |
| Infrastructure | DynamoDB |
| Infrastructure | Cognito |
| Infrastructure | S3 + CloudFront |
| Infrastructure | SSM Parameter Store |
| Infrastructure | KMS |
| Infrastructure | CloudFront WAF |
| Infrastructure | CloudTrail |
| Infrastructure | AWS Budgets |
| CI/CD | GitHub Actions CI |
| CI/CD | GitHub Actions Deploy |
| Security | Trivy Scan |
| Security | GitHub OIDC |
| Alerting | SNS Email Notification |
| Observability | CloudWatch Logs / Alarms |
| Observability | Grafana Cloud IAM Role |

### 5.2 Future Expansion Scope

| Category | Feature | Description |
|---|---|---|
| Observability | Enhanced Grafana Dashboards | Visualize API, Lambda, and Bedrock-related metrics |
| Observability | CloudWatch Synthetics | Periodically verify the availability of major APIs |
| Alerting | Slack Notifications | Extend incident notifications through AWS Chatbot or Slack Webhooks |
| Security | Bedrock IAM Resource Restrictions | Restrict permissions to the Foundation Model ARN in use |
| Security | AI Response Schema Validation | Validate Bedrock responses at runtime using Zod |
| Data | History Pagination | Implement pagination for learning history retrieval |

### 5.3 Out of Scope

| Excluded Item | Reason |
|---|---|
| Payment Features | Not part of the core portfolio scope |
| Admin Dashboard | User learning features and infrastructure operations are prioritized |
| Mobile Application | The project focuses on a web-based Serverless portfolio |
| Large-Scale Commercial Traffic | Designed for an initial personal portfolio service |

---

## 6. Requirements Specification

### 6.1 Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | Users must be able to sign up and log in |
| FR-02 | Users must be able to enter Korean sentences and receive AI-generated corrections |
| FR-03 | Users must be able to enter conversation topics and generate situational Korean conversations |
| FR-04 | Users must be able to assess their Korean proficiency through a level test |
| FR-05 | Learning records must be stored separately for each user |
| FR-06 | Users must be able to retrieve their recent learning records |
| FR-07 | Users must be able to check their daily AI feature usage |
| FR-08 | Additional AI requests must be blocked when daily usage limits are exceeded |
| FR-09 | Users must be able to view and update their profile settings |

### 6.2 Non-Functional Requirements

| Category | Requirement |
|---|---|
| Availability | Major application features must remain reliably accessible within the personal portfolio environment |
| Scalability | Lambda and DynamoDB must support automatic scaling as request volume increases |
| Security | Only authenticated users must be allowed to access protected APIs |
| Cost Management | Fixed infrastructure costs must be minimized during periods of low usage |
| Operability | Incidents must be diagnosable through logs, metrics, alarms, and troubleshooting records |
| Deployment | CI and Deploy workflows must be separated in GitHub Actions |
| Deployment Security | GitHub Actions must assume the IAM Deploy Role through OIDC |
| Maintainability | Infrastructure resources must be managed using Terraform modules |
| Alerting | Major incident metrics must trigger notifications through CloudWatch Alarms and SNS Email |
| Auditing | AWS API activity must be recorded using CloudTrail |

---

## 7. Traffic and Operational Assumptions

This project is an initial portfolio service and is not designed around large-scale commercial traffic.

| Item | Expected Criteria |
|---|---|
| Initial Users | 1–20 users |
| Daily Requests | Approximately 50–300 requests |
| Main API Requests | correction, conversation, level-test |
| AI Invocation Limits | User-specific daily usage limits |
| Data Volume | Small-scale data consisting primarily of user learning records |
| Traffic Characteristics | Short requests followed by extended idle periods |

---

## 8. Technology Stack

| Category | Technology |
|---|---|
| Frontend | React, Vite, TypeScript, Tailwind CSS |
| Backend | Node.js, TypeScript, AWS Lambda |
| API | Amazon API Gateway HTTP API |
| Auth | Amazon Cognito, JWT Authorizer |
| AI | Amazon Bedrock |
| Database | Amazon DynamoDB |
| Storage | Amazon S3 |
| CDN | Amazon CloudFront |
| Config | AWS SSM Parameter Store |
| Security | IAM, KMS, WAF, Trivy, GitHub OIDC |
| Monitoring | CloudWatch, X-Ray, Grafana Cloud |
| Audit | CloudTrail |
| Cost | AWS Budgets, Usage Limits |
| IaC | Terraform |
| CI/CD | GitHub Actions |

---

## 9. Technology Selection Rationale

### 9.1 Serverless

Since the initial request volume is low and requests are intermittent, a Serverless architecture is more suitable for this project than continuously running infrastructure such as EC2 or EKS.

Using Lambda, API Gateway, DynamoDB, S3, and CloudFront reduces idle infrastructure costs and minimizes server management overhead.

### 9.2 S3 + CloudFront

React/Vite applications are built into static files, making S3 and CloudFront a suitable combination for Frontend hosting.

S3 stores static files, while CloudFront provides CDN-based content delivery, HTTPS, and caching.

The S3 bucket is not publicly accessible and is configured to allow CloudFront access through Origin Access Control (OAC).

### 9.3 API Gateway + Lambda

API Gateway handles authentication, CORS, and routing, while Lambda executes feature-specific business logic.

Separating Lambda functions by feature reduces the potential impact of failures and provides smaller deployment units.

### 9.4 DynamoDB

The primary data access patterns are user-based.

Therefore, Cognito `sub` is used as the userId, and learning records, usage data, and user profiles are stored using a userId-based Partition Key.

TTL is applied to the UsageLimits table to automatically remove expired usage data.

### 9.5 Cognito JWT Authorizer

Amazon Cognito is used instead of implementing a custom signup and login system.

The API Gateway JWT Authorizer validates the token, and Lambda uses the Cognito `sub` value as the userId.

### 9.6 SSM Parameter Store

The Bedrock Model ID is managed through SSM Parameter Store rather than being hardcoded directly in the application source code.

In the current architecture, Terraform passes the SSM Parameter value to Lambda through environment variables.

### 9.7 GitHub Actions CI/CD

CI and Deploy workflows are separated.

The CI Pipeline handles builds, type checking, Terraform validation, and Trivy scans.

The Deploy Pipeline is manually triggered and performs Terraform Plan/Apply, S3 uploads, and CloudFront invalidation.

The Deploy Pipeline assumes an AWS IAM Deploy Role through GitHub OIDC.

This eliminates the need to store long-term `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` values in GitHub Repository Secrets.

Temporary AWS credentials are used only during workflow execution.

### 9.8 SNS Email Notification

When CloudWatch Alarms detect operational issues such as Lambda Errors or API Gateway 5XX responses, notifications are sent to an SNS Topic.

The SNS Email Subscription delivers these notifications to the operator's email address.

Slack notifications require additional AWS Chatbot or Webhook configuration and are therefore reserved for future improvements.

---

## 10. Architecture Overview

The detailed architecture is maintained in `docs/serverless-design.en.md`.

### Architecture Summary

```text
User
  ↓
CloudFront + WAF
  ↓
S3 Static Frontend
  ↓
API Gateway HTTP API + JWT Authorizer
  ↓
Lambda Functions
  ├── correction
  ├── conversation
  ├── level-test
  ├── profile
  ├── history
  └── usage
        ↓
    DynamoDB
    ├── LearningRecords
    ├── UsageLimits
    └── UserProfiles

Lambda
  ↓
Amazon Bedrock

Operations
  ↓
CloudWatch / X-Ray / Grafana / CloudTrail / Budgets / SNS Email Notification

CI/CD Security
  ↓
GitHub Actions → GitHub OIDC → IAM Deploy Role
```

---

## 11. Data Design Overview

### 11.1 LearningRecords

| Attribute | Type | Key | Description |
|---|---|---|---|
| userId | string | PK | Cognito sub |
| recordId | string | SK | createdAt#type#uuid |
| type | string | - | correction / conversation / level-test |
| inputText | string | - | User input |
| outputText | string | - | AI-generated response |
| createdAt | string | - | ISO datetime |

### 11.2 UsageLimits

| Attribute | Type | Key | Description |
|---|---|---|---|
| userId | string | PK | Cognito sub |
| usageDate | string | SK | YYYY-MM-DD |
| correctionCount | number | - | Number of writing correction requests |
| conversationCount | number | - | Number of conversation generation requests |
| levelTestCount | number | - | Number of level test requests |
| totalCount | number | - | Total number of AI requests |
| ttl | number | - | Expiration timestamp for automatic deletion |

### 11.3 UserProfiles

| Attribute | Type | Key | Description |
|---|---|---|---|
| userId | string | PK | Cognito sub |
| currentLevel | string | - | User's current proficiency level |
| explanationLanguage | string | - | Preferred explanation language |
| conversationTone | string | - | Preferred conversation tone |
| learningGoal | string | - | Learning objective |

---

## 12. Security Requirements

| Item | Design |
|---|---|
| User Authentication | Cognito User Pool |
| API Protection | API Gateway JWT Authorizer |
| User Identification | Cognito sub-based userId |
| Frontend Access | S3 Public Access Block + CloudFront OAC |
| Edge Security | CloudFront WAF |
| Permission Management | Lambda IAM Role |
| Environment Variable Encryption | Dedicated Lambda KMS Key |
| Audit Log Encryption | Dedicated CloudTrail KMS Key |
| Configuration Management | SSM Parameter Store |
| Audit Logging | CloudTrail |
| Security Scanning | Trivy |
| CI/CD Authentication | GitHub OIDC + IAM Deploy Role |

---

## 13. Cost Optimization Strategy

| Item | Strategy |
|---|---|
| Compute | Use Lambda to minimize idle compute costs through request-based execution |
| Frontend | Use S3 and CloudFront for static Frontend hosting |
| Database | Use DynamoDB PAY_PER_REQUEST billing mode |
| Usage Data | Apply TTL to the UsageLimits table |
| AI Costs | Enforce user-specific daily usage limits |
| Logs | Configure CloudWatch Logs retention periods |
| Audit Logs | Configure CloudTrail S3 Lifecycle policies |
| Budget | Configure cost notifications using AWS Budgets |
| Incident Notifications | Receive major incident notifications through CloudWatch Alarms and SNS Email Notifications |

---

## 14. Operations and Monitoring Strategy

| Tool | Purpose |
|---|---|
| CloudWatch Logs | Inspect Lambda and API Gateway logs |
| CloudWatch Alarms | Detect Lambda Errors, Duration, and API Gateway 5XX responses |
| Amazon SNS | Deliver email notifications when CloudWatch Alarms are triggered |
| X-Ray | Trace Lambda invocations |
| Grafana Cloud | Visualize CloudWatch metrics and logs |
| CloudTrail | Audit AWS API activity |
| AWS Budgets | Detect budget threshold violations |

---

## 15. CI/CD Strategy

### 15.1 CI Pipeline

| Job | Responsibility |
|---|---|
| Backend | Typecheck, Build, Lambda Packaging |
| Frontend | React/Vite Build |
| Terraform | fmt, init -backend=false, validate |
| Trivy | Filesystem Scan, IaC Scan |

### 15.2 Deploy Pipeline

The Deploy Pipeline is manually triggered.

GitHub Actions obtains a GitHub OIDC token and assumes the AWS IAM Deploy Role through `AssumeRoleWithWebIdentity` to obtain temporary AWS credentials.

Therefore, long-term AWS Access Keys are not stored in GitHub Secrets.

| Option | Behavior |
|---|---|
| plan-only | Execute Terraform Plan only |
| apply | Execute Terraform Apply, S3 Upload, and CloudFront Invalidation |

---

## 16. WBS and Project Schedule

| Phase | Period | Category | Main Task | Deliverable |
|---:|---|---|---|---|
| 1 | Week 1 | Planning | Select the project topic and define the service direction | Project Overview |
| 2 | Week 1 | Planning | Define the problem, project goals, and functional scope | project-plan.en.md |
| 3 | Week 1 | Design | Design major page flows and user navigation | User Flow / Wireframe |
| 4 | Week 1 | Design | Design data models for learning records and usage limits | DynamoDB Table Design |
| 5 | Week 1 | Local Development | Implement the local Backend API structure | Lambda Handler / Service |
| 6 | Week 1 | Local Development | Separate Bedrock invocation logic and validate functionality using mock responses | bedrockClient mock |
| 7 | Week 2 | Local Development | Implement the Repository Layer for DynamoDB access | Repository Layer |
| 8 | Week 2 | AWS Integration | Integrate the actual Bedrock API and validate the response structure | Bedrock API invocation |
| 9 | Week 2 | AWS Integration | Implement feature-specific daily AI usage limits | UsageLimits |
| 10 | Week 2 | IaC | Configure the Terraform-based DynamoDB module | DynamoDB Module |
| 11 | Week 2 | IaC | Configure the Terraform-based Lambda module | Lambda Module |
| 12 | Week 2 | IaC | Configure API Gateway HTTP API and routes | API Module |
| 13 | Week 2 | Authentication / Security | Configure Cognito User Pool and App Client | User Pool / App Client |
| 14 | Week 3 | Authentication / Security | Integrate API Gateway JWT Authorizer and validate authenticated requests | API Authentication Architecture |
| 15 | Week 3 | Deployment | Configure static Frontend hosting using S3 and CloudFront | Frontend Hosting |
| 16 | Week 3 | Authentication / Security | Configure separate IAM Roles for Lambda execution and deployment permissions | IAM Module |
| 17 | Week 3 | Configuration Management | Manage the Bedrock Model ID separately through SSM Parameter Store | Bedrock Model ID Management |
| 18 | Week 3 | Security | Configure WAF for CloudFront and apply baseline protection rules | CloudFront WAF |
| 19 | Week 3 | Auditing | Configure CloudTrail-based AWS API activity audit logs | Audit Trail |
| 20 | Week 3 | Cost Management | Configure monthly cost notifications using AWS Budgets | Cost Notifications |
| 21 | Week 3 | Operations | Configure API and Lambda incident detection using CloudWatch Alarms | Operational Alarms |
| 22 | Week 3 | Operations | Integrate Grafana Cloud and verify CloudWatch metric visualization | CloudWatch Metrics Dashboard |
| 23 | Week 3 | Automation | Configure the GitHub Actions CI workflow | serverless-ci.yml |
| 24 | Week 3 | Automation | Configure the GitHub Actions Terraform deployment workflow | serverless-deploy.yml |
| 25 | Week 3 | Security Automation | Add Trivy-based dependency and container security scanning stages | Security Scan |
| 26 | Week 3 | CI/CD Security | Configure secure AWS deployment authentication using GitHub OIDC | OIDC Deploy Role |
| 27 | Week 4 | Operational Alerting | Configure CloudWatch Alarm notifications through SNS Email | SNS Email Notification |
| 28 | Week 4 | Documentation | Organize Serverless provisioning and validation evidence | `evidence.en.md` |
| 29 | Week 4 | Documentation | Document encountered issues and resolution processes | `troubleshooting.en.md` |
| 30 | Week 4 | Documentation | Document incident response and operational verification procedures | `runbook.en.md` |
| 31 | Week 4 | Documentation | Document Serverless architecture design objectives and components | `serverless-design.en.md` |

---

## 17. Key Risks and Mitigation Strategies

| Risk | Impact | Mitigation Strategy |
|---|---|---|
| Increased Bedrock Invocation Costs | Higher costs than expected | Enforce user-specific daily usage limits and configure AWS Budgets |
| Cognito Authentication Errors | Protected APIs become inaccessible | Investigate JWT expiration, token refresh, and Authorizer configuration separately |
| Missing Lambda Environment Variables | Runtime errors | Validate Terraform outputs, Lambda environment variables, and environment variable schemas |
| Confusion Between HTTP 401 and 429 | Delayed root cause identification | Separate authentication error messages from usage limit error messages |
| CloudFront Cache Issues | Delayed delivery of updated Frontend content | Perform CloudFront Invalidation after deployment |
| DynamoDB Data Consistency | Potential inconsistency between usage count updates and learning record storage | Evaluate DynamoDB TransactWriteItems as a future improvement |
| GitHub Actions Authentication Management | Potentially excessive OIDC Role permissions | Restrict repository and branch conditions and evaluate resource-level least privilege permissions |
| Excessive Bedrock IAM Permissions | Broader access permissions than required | Restrict permissions to specific Foundation Model ARNs in future improvements |
| Duplicate CORS Configuration | Inconsistent API access policies | Manage CORS configuration primarily through API Gateway |
| Increased Logging Costs | Higher operational costs | Configure CloudWatch Logs retention and CloudTrail S3 Lifecycle policies |

---

## 18. Limitations and Future Improvements

The current project is designed as a portfolio-focused `dev` environment.

The following improvements would be required to extend the architecture toward a production-ready environment.

| Item | Current Status | Future Improvement |
|---|---|---|
| Deployment Rollback | Automated rollback not implemented | Implement Lambda Version/Alias, previous Frontend artifact backups, and smoke test-based rollback |
| GitHub Actions Authentication Management | Potentially excessive OIDC Role permissions | Restrict repository and branch conditions and implement resource-level least privilege permissions |
| Bedrock IAM | Broad Bedrock invocation permissions | Restrict access to the Foundation Model ARN in use |
| AI Response Validation | Primarily TypeScript type-based validation | Implement Zod-based runtime schema validation |
| Data Consistency | Usage count updates and learning record storage are handled separately | Evaluate DynamoDB TransactWriteItems |
| History Retrieval | Basic retrieval functionality | Implement pagination |
| Alerting | SNS Email notifications implemented | Evaluate Slack or AWS Chatbot integration |
| Environment Separation | Dev-focused environment | Evaluate a separate production environment |
| Grafana | Basic metric visualization verified | Enhance dashboards to monitor Bedrock failure rates, HTTP 429 responses, and Lambda Duration |

---

## 19. Final Deliverables

| Document | Purpose |
|---|---|
| `README.md` | Introduce the project, technology stack, architecture summary, and execution/deployment workflows |
| `docs/serverless/project-plan.en.md` | Define project objectives, problem definition, requirements, schedule, and risks |
| `docs/serverless/serverless-design.en.md` | Document Serverless architecture, request flow, security, cost management, and observability design |
| `docs/serverless/runbook.en.md` | Document operational verification and recovery procedures for common failure scenarios |
| `docs/serverless/troubleshooting.en.md` | Document actual issues, root causes, resolution processes, and lessons learned |
| `docs/serverless/evidence.en.md` | Organize evidence of Serverless infrastructure provisioning and validation |

---

## 20. Key Project Differentiators

The key differentiators of the KoreanMate Serverless version are:

* Implemented user-specific daily usage limits for AI features
* Isolated user data based on the Cognito JWT `sub` claim
* Separated DynamoDB tables for learning records, usage data, and user profiles
* Managed major AWS resources as code using Terraform
* Deployed the Frontend using S3, CloudFront, and OAC
* Configured protected APIs using API Gateway JWT Authorizer
* Integrated CloudWatch, X-Ray, CloudTrail, Grafana, and AWS Budgets into the operational architecture
* Separated CI and Deploy workflows in GitHub Actions
* Configured secure deployment without long-term AWS Access Keys using GitHub OIDC and an IAM Deploy Role
* Configured incident notifications using CloudWatch Alarms and SNS Email Notifications
* Integrated Trivy security scanning into the CI Pipeline
* Documented operational procedures through Evidence, Runbook, and Troubleshooting documents