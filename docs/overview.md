# KoreanMate Overview: Serverless vs EKS

> Purpose: Explain why KoreanMate has two versions, how they differ, what each version validated, and what the measured costs show.
>
> Environment: AWS Seoul Region `ap-northeast-2`, `dev` environment, Terraform-based IaC.

---

## 1. Why Two Versions

KoreanMate is an AI-powered Korean learning web app for non-native learners. It offers writing correction, situational conversation generation, and level tests. Results and usage data are stored per user.

The project was built twice on the same application logic, and each version answers a different question.

| Version | Question It Answers | Status |
|---|---|---|
| **Serverless** | How do you run a low-traffic AI service on AWS securely, observably, and cheaply? | Running |
| **EKS** | Can the same backend be run as a container on Kubernetes, with GitOps, IRSA, and cluster observability? | Validated, documented, then decommissioned |

The EKS version does not replace the Serverless version. It adds no application features: it containerizes the existing backend APIs and validates a Kubernetes operating model around them.

---

## 2. Shared Application Layer

| Item | Both Versions |
|---|---|
| Backend Language | Node.js, TypeScript |
| AI | Amazon Bedrock |
| Data | DynamoDB (learning records, usage limits, user profiles) |
| Config | SSM Parameter Store (Bedrock Model ID) |
| Identity | Amazon Cognito; the JWT `sub` claim is used as the userId |
| Core APIs | `/correction`, `/conversation`, `/level-test` |
| IaC | Terraform |
| CI/CD Authentication | GitHub OIDC (no long-term AWS Access Keys) |

---

## 3. Architecture Comparison

### 3.1 Request Path

**Serverless**

<img src="./serverless/images/serverless-design/architecture-overview.png" width="900" alt="KoreanMate Serverless architecture">

```text
User → CloudFront + WAF → S3 (Frontend)
     → API Gateway HTTP API → Cognito JWT Authorizer
     → Lambda (per feature) → Usage Limit Check → Bedrock → DynamoDB
```

**EKS**

<img src="./eks/images/eks-design/eks-architecture-overview.png" width="900" alt="KoreanMate EKS architecture">

```text
API Client → ALB :80 → Target Group (Pod IP) → Backend Pod :3000 (Express)
           → Usage Limit Check → Bedrock → DynamoDB   (AWS access through IRSA)
```

Logically, the EKS route is ALB → Ingress → Service `:80` → Pod `:3000`. Because the target type is `ip`, the ALB actually forwards traffic straight to the Pod IP addresses.

### 3.2 Component Comparison

| Area | Serverless | EKS |
|---|---|---|
| Compute | 6 Lambda functions (correction, conversation, level-test, profile, history, usage) | 1 Express Pod (`replicas: 1`) on t3.small nodes, scaled from 1 to 3 nodes during validation |
| Runtime Model | Runs per request | Long-running HTTP server |
| API Entry | API Gateway HTTP API | ALB created from a Kubernetes Ingress (`internet-facing`, HTTP) |
| Authentication Enforcement | JWT Authorizer at API Gateway; only valid requests reach Lambda | Designed to use JWT data in Express middleware or handlers |
| Frontend | S3 + CloudFront (OAC) | Out of scope; the frontend can stay hosted separately |
| AWS Permissions | Lambda Execution Role | IRSA: `koreanmate/backend` for the Backend Pod and `kube-system/aws-load-balancer-controller` for the ALB Controller |
| Config Injection | Terraform passes values as Lambda environment variables (encrypted with KMS) | Deployment `env` in `deploy/k8s/backend/deployment.yaml` |
| Deployment | GitHub Actions CI + manual Deploy (Terraform Plan/Apply, S3 Sync, CloudFront Invalidation) | GitHub Actions build → Trivy → ECR Push; Argo CD syncs `deploy/k8s/backend` from the `eks` branch |
| Logs / Metrics | CloudWatch Logs, CloudWatch Metrics, X-Ray, Grafana Cloud | `kubectl logs`, Prometheus, Grafana, kube-state-metrics, node-exporter |
| Alerting | CloudWatch Alarms → SNS Email | Not configured (Alertmanager was installed, but no alert routing is documented) |
| Audit | CloudTrail (encrypted with a KMS Customer Managed Key) | Not covered in the EKS documents |
| Edge Protection | AWS WAF on CloudFront | Not configured |
| Security Scan | Trivy FS + IaC scan in CI | Trivy image scan in the image build workflow |

---

## 4. What Each Version Validated

### 4.1 Serverless

| Validation | Result |
|---|---|
| Web access through CloudFront | Home, login, dashboard, and an AI feature all worked |
| API Gateway authorization | `401` for a missing header or expired JWT, `200` for a valid JWT |
| Usage limit | Usage counters increased per request; `429` returned once the limit was exceeded |
| Persistence | Learning records stored in DynamoDB under the Cognito `sub` |
| Observability | Logs for all 6 Lambda functions, an X-Ray trace map, and Grafana Cloud dashboards |
| Config / IAM | Bedrock Model ID stored in SSM; Lambda IAM policies scoped to the KoreanMate table ARNs |

### 4.2 EKS

| Validation | Result |
|---|---|
| Cluster | Worker nodes `Ready` |
| Image pipeline | GitHub Actions build, Trivy scan, and ECR push succeeded |
| IRSA | Role ARN annotation on the ALB Controller ServiceAccount; Backend role trust limited to `system:serviceaccount:koreanmate:backend` |
| Traffic | `/health` reached through Service port-forward and through the ALB; `/correction`, `/conversation`, and `/level-test` succeeded through the ALB |
| GitOps | Argo CD Application `koreanmate-backend` was `Synced` / `Healthy` |
| Observability | Prometheus targets `UP`; Grafana showed namespace and Backend Pod CPU, memory, and network metrics |
| Cleanup | AWS CLI showed no remaining EKS cluster, ALB, available EBS volume, NAT Gateway, ECR repository, or `/aws/eks` log group |

---

## 5. Cost Comparison

All figures come from AWS Cost Explorer. Displayed amounts are rounded.

### 5.1 EKS Validation Period (June 10 to 16, 2026)

<img src="./eks/images/eks-design/daily-cost-comparison.png" width="900" alt="Daily AWS service costs from June 10 to June 16, 2026">

| Item | Value |
|---|---:|
| Total AWS cost for the period | $54.00 |
| Amazon EKS service cost for the period | $43.30 |
| Days with EKS charges | June 11 to 14 |
| Peak day (June 13): total AWS cost | $17.90 |
| Peak day: EKS cost | $14.40 |
| Of which, base cluster (`AmazonEKS-Hours:perCluster`) | $2.40 |
| Of which, Extended Support (`AmazonEKS-Hours:extendedSupport`) | $12.00 |

Period totals include other AWS services and are not only EKS.

<img src="./eks/images/eks-design/eks-usage-type-cost.png" width="900" alt="EKS base cluster and Extended Support costs on June 13, 2026">

**Finding:** Extended Support made up 83.3% of the EKS cost and about 67.0% of the total AWS cost on June 13. It is charged when the cluster's Kubernetes version has moved out of Standard Support. Picking a version that is still in Standard Support would have removed about $12.00 per day. That figure is an estimate and was not tested by actually upgrading the cluster.

### 5.2 Serverless Operating Period (June 17 to July 17, 2026)

<img src="./serverless/images/serverless-design/serverless-monthly-cost.png" width="900" alt="Serverless daily AWS costs and service-level breakdown">

| Item | Value |
|---|---:|
| Total cost (including tax) | $10.32 |
| Tax | $0.94 |
| Total cost (excluding tax) | $9.38 |
| Average daily cost (excluding tax) | $0.303 |
| AWS WAF | $7.11 |
| AWS KMS | $2.03 |
| CloudWatch | $0.14 |
| Amazon S3 | $0.11 |

**Finding:** AWS WAF was the largest Serverless cost, at about 76% of the pre-tax total ($7.11 / $9.38). Compute, API, and database costs did not appear as major line items over this period.

### 5.3 Side by Side

| Item | Serverless | EKS Validation Environment |
|---|---:|---:|
| Observed daily AWS cost | $0.303 (31-day average, excluding tax) | $17.90 (total cost on June 13) |
| Daily cost multiplied by 30 | $9.08 | $537.00 |
| Status | Running | Decommissioned |

On these figures, the Serverless daily average was about 98.3% lower than the EKS peak day.

**Limits of this comparison:**
- The two measurement periods are different, and the workloads were not identical.
- The June 13 figure is the peak day, not an average.
- The tax treatment of the June 13 cost and the share of cost belonging to this project alone were not checked separately.
- The 30-day amounts are daily cost multiplied by 30, not real bills.

This is not a benchmark under the same workload, and it does not promise a cost reduction rate.

---

## 6. Decision

| Decision | Reason |
|---|---|
| Keep the Serverless version running | The traffic is low and comes in bursts (designed for 1 to 20 users and about 50 to 300 requests per day), so paying per request fits |
| Decommission the EKS version | The control plane, nodes, and ALB cost money for as long as they exist, even with no traffic. The validation goals were met and documented. |

---

## 7. Troubleshooting Index

| # | Version | Issue | Root Cause |
|---|---|---|---|
| 1 | Serverless | `AlreadyExists` errors during Terraform apply in GitHub Actions | The runner could not see the local Terraform state. Fixed with an S3 remote backend and a DynamoDB lock table. |
| 2 | Serverless | `dev-user-001` fallback left in the code | Some services used a default userId. The Cognito `sub` is now passed from the handler, and `401` is returned if it is missing. |
| 3 | Serverless | Trivy findings AWS-0015 and AWS-0132 | A Customer Managed KMS Key was applied to CloudTrail; the other buckets were kept on SSE-S3 for documented reasons |
| 4 | Serverless | Grafana Cloud `logs:DescribeLogGroups` denied | The role allowed metrics only. Logs read permissions were added. |
| 5 | EKS | Backend Pod `ZodError` | `BEDROCK_MODEL_ID` was missing from the Deployment `env` |
| 6 | EKS | GitHub OIDC assume-role failed, then ECR login failed | The trust policy allowed only `main` (work was on `eks`), and `ecr:GetAuthorizationToken` plus the push permissions were missing |
| 7 | EKS | Argo CD `CreateContainerConfigError` | The `argocd-redis` Secret was missing |
| 8 | EKS | Pods `Pending` | A t3.small node allows 11 Pods; Pod count ran out before CPU or memory did |

Details: [Serverless Troubleshooting](./serverless/troubleshooting.md) · [EKS Troubleshooting](./eks/troubleshooting.md)

---

## 8. Limitations

| Version | Main Limitations | Planned Improvements |
|---|---|---|
| Serverless | Bedrock IAM `Resource = "*"`; usage counts and records are written separately; AI responses are checked by type only; history is limited to the 20 most recent records; no automated rollback | Model-ARN scoped IAM, `TransactWriteItems`, Zod runtime validation, pagination, Lambda Version/Alias rollback |
| EKS | HTTP only through the ALB DNS name; single replica; manual node scaling; secrets kept in Deployment env; default networking; manual cleanup | ACM HTTPS + Route 53, HPA, Cluster Autoscaler or Karpenter, External Secrets, NetworkPolicy, automated cleanup |

---

## 9. Reading Guide

| If you want to see... | Read |
|---|---|
| Goals, scope, requirements, schedule, risks | [Serverless Plan](./serverless/project-plan.en.md) · [EKS Plan](./eks/project-plan.en.md) |
| Architecture and design decisions | [Serverless Design](./serverless/serverless-design.en.md) · [EKS Design](./eks/eks-design.en.md) |
| Screenshots and CLI proof | [Serverless Evidence](./serverless/evidence.en.md) · [EKS Evidence](./eks/evidence.en.md) |
| How incidents would be diagnosed | [Serverless Runbook](./serverless/runbook.en.md) · [EKS Runbook](./eks/runbook.en.md) |
| Real problems and how they were solved | [Serverless Troubleshooting](./serverless/troubleshooting.en.md) · [EKS Troubleshooting](./eks/troubleshooting.en.md) |

Back to [README](../README.md)