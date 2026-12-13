# KoreanMate

**An AI-powered Korean learning web app, built on AWS twice to compare two ways of running it: Serverless (kept running) and Amazon EKS (validated, then decommissioned).**

> AWS Seoul Region `ap-northeast-2` · `dev` environment · Terraform IaC · GitHub Actions with GitHub OIDC

---

## What KoreanMate Does

KoreanMate helps people who are learning Korean as a second language.

- **Writing Correction**: corrects Korean sentences the user writes, using Amazon Bedrock
- **Conversation Generation**: creates Korean conversation examples for real-life situations
- **Level Test**: estimates the user's Korean proficiency
- **Learning History**: saves each result per user in DynamoDB
- **Daily Usage Limits**: caps AI requests per user and returns `429 Too Many Requests` once the limit is reached
- **User Data Isolation**: identifies each user by their Amazon Cognito `sub` claim

---

## Two Versions at a Glance

The application features are the same in both versions. What changes is how the backend is run, deployed, secured, and observed.

| | Serverless Version | EKS Version |
|---|---|---|
| **Status** | Running | Decommissioned after validation |
| **Purpose** | Run the service at low cost | Validate Kubernetes operations |
| **Compute** | 6 Lambda functions, one per feature | Express (Node.js/TypeScript) container on an EKS Managed NodeGroup |
| **API Entry** | API Gateway HTTP API + Cognito JWT Authorizer | ALB provisioned by AWS Load Balancer Controller (Ingress, `ip` target type) |
| **Frontend** | React/Vite on S3 + CloudFront (OAC) | Not deployed (out of scope) |
| **AWS Access** | Lambda Execution Role | IRSA (separate roles for the Backend Pod and the ALB Controller) |
| **CI/CD** | GitHub Actions CI + manual Deploy (Terraform Plan/Apply, S3 Sync, CloudFront Invalidation) | GitHub Actions image build → Trivy → ECR Push, then Argo CD GitOps sync |
| **Observability** | CloudWatch, X-Ray, Grafana Cloud, CloudTrail, SNS Email alarms | Prometheus, Grafana, kube-state-metrics, node-exporter |
| **Security** | WAF, KMS Customer Managed Keys, CloudFront OAC, Trivy FS/IaC scans, GitHub OIDC | IRSA, dedicated ServiceAccount, Namespace isolation, Trivy image scan, GitHub OIDC |
| **Observed AWS Cost** | About **$0.30/day** (31-day average, excluding tax) | **$17.90** total AWS cost on the peak day (June 13, 2026) |

See [`docs/overview.md`](docs/overview.md) for the full comparison and how the cost figures were measured.

---

## Architecture

### Serverless Version

<img src="docs/serverless/images/serverless-design/architecture-overview.png" width="900" alt="KoreanMate Serverless architecture">

```text
User
  ↓
CloudFront + WAF → S3 (React/Vite static files)
  ↓
API Gateway HTTP API + Cognito JWT Authorizer
  ↓
Lambda: correction · conversation · level-test · profile · history · usage
  ↓
DynamoDB (LearningRecords · UsageLimits · UserProfiles) / Amazon Bedrock / SSM Parameter Store
```

### EKS Version

<img src="docs/eks/images/eks-design/eks-architecture-overview.png" width="900" alt="KoreanMate EKS architecture">

```text
API Client
  ↓
Application Load Balancer (created from Kubernetes Ingress)
  ↓
Target Group (Pod IP) → Backend Pod :3000 (Express)
  ↓
IRSA → DynamoDB / SSM Parameter Store / Amazon Bedrock

GitHub Actions → Docker Build → Trivy Scan → Amazon ECR
GitHub (eks branch, deploy/k8s/backend) → Argo CD → EKS
Prometheus → Grafana → Cluster / Namespace / Pod metrics
```

---

## Key Results

**Serverless**
- Verified the full path from the browser through CloudFront, API Gateway, Lambda, and Bedrock to DynamoDB
- Verified `401` for a missing or expired JWT, `200` for a valid JWT, and `429` when the daily limit is exceeded
- Observed cost of $9.38 over 31 days (June 17 to July 17, 2026, excluding tax). AWS WAF accounted for $7.11 of that.

**EKS**
- Provisioned the EKS Cluster, NodeGroup, ECR, and IRSA with Terraform
- Called `/correction`, `/conversation`, and `/level-test` successfully through the ALB Ingress
- Confirmed the Argo CD Application as `Synced` / `Healthy` and the Prometheus targets as `UP`, and viewed Backend Pod metrics in Grafana
- Used Cost Explorer to trace the high daily EKS cost to **Kubernetes Extended Support**: $12.00 of the $14.40 EKS cost on June 13 (83.3%)
- After decommissioning, confirmed with the AWS CLI that no EKS cluster, ALB, available EBS volume, NAT Gateway, ECR repository, or `/aws/eks` log group remained

---

## Repository Structure

```text
Portfolio_2nd/
├── README.md
├── apps/
│   ├── backend/        # Node.js/TypeScript backend (Lambda handlers + Express server entrypoint)
│   └── frontend/       # React/Vite frontend
├── infra/
│   ├── bootstrap/      # Terraform remote backend (S3 state bucket + DynamoDB lock table)
│   ├── serverless/     # Terraform for the Serverless version (envs/dev)
│   └── eks/            # Terraform for the EKS version (envs/dev)
├── deploy/
│   └── k8s/backend/    # Kubernetes manifests synced by Argo CD
└── docs/
    ├── overview.md     # Comparison of the two versions
    ├── serverless/     # Serverless documents + images
    └── eks/            # EKS documents + images
```

> The EKS work was developed on the `eks` branch, which is also the Argo CD target revision.

---

## Documentation

| Document | Serverless | EKS |
|---|---|---|
| Overview and comparison | [overview.md](docs/overview.md) | [overview.md](docs/overview.md) |
| Project Plan | [project-plan.md](docs/serverless/project-plan.en.md) | [project-plan.md](docs/eks/project-plan.en.md) |
| Architecture Design | [serverless-design.md](docs/serverless/serverless-design.en.md) | [eks-design.md](docs/eks/eks-design.en.md) |
| Evidence | [evidence.md](docs/serverless/evidence.en.md) | [evidence.md](docs/eks/evidence.en.md) |
| Runbook | [runbook.md](docs/serverless/runbook.en.md) | [runbook.md](docs/eks/runbook.en.md) |
| Troubleshooting | [troubleshooting.md](docs/serverless/troubleshooting.en.md) | [troubleshooting.md](docs/eks/troubleshooting.en.md) |

---

## Troubleshooting Highlights

| Version | Issue | Lesson |
|---|---|---|
| Serverless | Terraform apply in GitHub Actions tried to recreate existing resources | Terraform state must be shared through a remote backend (S3 + DynamoDB lock) |
| Serverless | A `dev-user-001` fallback remained after Cognito integration | Authentication and per-user data isolation are separate concerns |
| Serverless | Trivy IaC scan flagged CloudTrail encryption | Apply a Customer Managed KMS Key where the risk justifies it, and document the exceptions |
| Serverless | Grafana Cloud could not read CloudWatch Logs | Check the trust policy and the permission policy separately |
| EKS | Backend Pod failed with a `ZodError` (`BEDROCK_MODEL_ID` missing) | A local `.env` file is not injected into a Pod |
| EKS | GitHub OIDC role assumption failed, then ECR login failed | Trust Policy (branch condition) and Permission Policy are separate layers |
| EKS | Argo CD `CreateContainerConfigError` | A missing `argocd-redis` Secret; `kubectl describe` Events showed it |
| EKS | Pods stuck in `Pending` on t3.small | The per-node Pod limit (11) was reached before CPU or memory |

---

## Tech Stack

| Category | Technology |
|---|---|
| Frontend | React, Vite, TypeScript, Tailwind CSS |
| Backend | Node.js, TypeScript, AWS Lambda, Express |
| Auth | Amazon Cognito, API Gateway JWT Authorizer |
| AI | Amazon Bedrock |
| Data / Config | DynamoDB, SSM Parameter Store |
| Container / Orchestration | Docker, Amazon ECR, Amazon EKS, AWS Load Balancer Controller |
| Security | IAM, IRSA, KMS, WAF, Trivy, GitHub OIDC |
| Observability | CloudWatch, X-Ray, Grafana Cloud, CloudTrail, SNS, Prometheus, Grafana |
| IaC / CI/CD / GitOps | Terraform, GitHub Actions, Argo CD |

---

## Limitations

Both versions are `dev` environments built for a portfolio. Planned improvements include restricting Bedrock IAM permissions to specific model ARNs, DynamoDB transactions for usage counts, and Zod validation of AI responses (Serverless). For EKS, they include HTTPS with ACM, HPA and Karpenter, NetworkPolicy, and External Secrets. Each design document lists them in full.