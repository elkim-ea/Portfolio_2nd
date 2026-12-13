# KoreanMate EKS Design

> Purpose: Describe the design objectives, Kubernetes resource configuration, request flow, GitOps deployment flow, IRSA-based AWS access control, observability, security, and cost management of the KoreanMate EKS version.
>
> Environment: AWS Seoul Region `ap-northeast-2`, EKS `dev` environment, Terraform-based IaC.

---

## 1. Project Overview

The KoreanMate EKS version is designed to run the KoreanMate backend in a containerized environment and validate Kubernetes operations on Amazon EKS.

The main objective of this architecture is not simply to run the application in a container, but to integrate **EKS-based deployment**, **ALB Ingress**, **IRSA-based access control**, **GitOps**, **container image security scanning**, and **Kubernetes observability** into a unified operational workflow.

### Technology Stack

| Category | Technology |
|---|---|
| Frontend | React, Vite |
| Auth | Amazon Cognito |
| Backend | Node.js, TypeScript, Express |
| Container | Docker |
| Image Registry | Amazon ECR |
| Orchestration | Amazon EKS |
| Kubernetes | Namespace, ServiceAccount, Deployment, Service, Ingress |
| Load Balancing | AWS Load Balancer Controller, Application Load Balancer |
| AWS Access Control | IAM, IRSA |
| AI | Amazon Bedrock |
| Data | DynamoDB |
| Config | SSM Parameter Store |
| CI/CD | GitHub Actions, GitHub OIDC |
| Security Scan | Trivy |
| GitOps | Argo CD |
| Observability | Prometheus, Grafana, kube-state-metrics, node-exporter |
| IaC | Terraform |

---

## 2. Design Goals

| Goal | Description |
|---|---|
| Containerization | Containerize the backend application using Docker |
| Image Management | Store and manage Docker images using Amazon ECR |
| IaC | Provision the EKS Cluster and NodeGroup using Terraform |
| Kubernetes Operations | Deploy and manage the application using Deployment, Service, and Ingress |
| Load Balancing | Integrate ALB Ingress using AWS Load Balancer Controller |
| Access Control | Manage Pod-level AWS resource access using IRSA |
| CI/CD | Automate Docker image build, scan, and push using GitHub Actions |
| CI/CD Security | Scan container image vulnerabilities using Trivy and eliminate long-term AWS Access Keys using GitHub OIDC |
| GitOps | Manage Kubernetes deployment states using Argo CD |
| Observability | Monitor the Kubernetes environment using Prometheus and Grafana |
| Cost Management | Analyze EKS operating costs and clean up resources after validation |

---

## 3. Architecture Overview

<img src="./images/eks-design/eks-architecture-overview.png" width="1000">

### Overall Architecture

| Layer | Components | Responsibilities |
|---|---|---|
| Client Layer | User, React Frontend | User input, login, and API requests |
| Authentication Layer | Amazon Cognito | User authentication and JWT issuance |
| Load Balancing Layer | Application Load Balancer | Handle external HTTP requests according to EKS Ingress rules |
| Kubernetes Network Layer | Ingress, Service | Define routing from the ALB to Backend Pods |
| Workload Layer | Deployment, Backend Pod | Run the Express-based Backend API |
| AWS Managed Services Layer | DynamoDB, SSM Parameter Store, Bedrock | Data storage, configuration management, and AI response generation |
| Container Registry Layer | Amazon ECR | Store Backend Docker images |
| IAM Layer | IRSA, IAM Role | Control Pod-level AWS API access |
| GitOps Layer | Argo CD | Synchronize Kubernetes manifests with the Git repository |
| Observability Layer | Prometheus, Grafana | Collect and visualize Cluster, Namespace, and Pod metrics |

---

## 4. User Flow

<img src="./images/eks-design/user-flow.png" width="800">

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

<img src="./images/eks-design/request-flow.png" width="800">

### Basic Request Flow

1. The user submits a login request through the React Frontend.
2. Amazon Cognito issues a JWT.
3. The Frontend includes the JWT in the Authorization Header of API requests.
4. The request is sent to the Application Load Balancer.
5. The ALB routes the request according to Kubernetes Ingress rules.
6. The Ingress configuration identifies the Backend Service as the routing destination.
7. The Backend Service identifies the target Backend Pods. With the ALB target type set to `ip`, the ALB forwards traffic directly to the registered Pod IP addresses.
8. The Express API Handler inside the Backend Pod receives the request.
9. The Handler parses the Request Body and Header.
10. Request Validation verifies the input data.
11. Requests for AI features first undergo a Usage Limit Check.
12. The Backend uses the model configuration managed in SSM Parameter Store.
13. The Backend invokes Amazon Bedrock to generate an AI response.
14. The Backend stores learning records and usage data in DynamoDB.
15. The API Response is generated and returned to the Frontend.
16. The user views the result through the React Result Display.

---

## 6. Kubernetes Resource Design

### 6.1 Namespace

| Item | Value |
|---|---|
| Name | `koreanmate` |
| Purpose | Isolate Backend application resources |

### 6.2 ServiceAccount

| Item | Value |
|---|---|
| Name | `backend` |
| Namespace | `koreanmate` |
| Associated Role | Backend Pod IRSA Role |
| Purpose | Provide Backend Pods with access to AWS services |

### 6.3 Deployment

| Item | Value |
|---|---|
| Name | `backend` |
| Namespace | `koreanmate` |
| Replicas | `1` |
| Image | ECR `koreanmate-dev-backend:dev` |
| Container Port | `3000` |
| Runtime | Node.js Express |
| Health Endpoint | `/health` |

### 6.4 Service

| Item | Value |
|---|---|
| Name | `backend` |
| Type | `ClusterIP` |
| Port | `80` |
| Target Port | `3000` |
| Purpose | Provide a stable internal service endpoint and identify Backend Pods for Ingress routing |

### 6.5 Ingress

| Item | Value |
|---|---|
| Controller | AWS Load Balancer Controller |
| Load Balancer | Application Load Balancer |
| Scheme | `internet-facing` |
| Target Type | `ip` |
| Health Check Path | `/health` |
| Backend Service | `backend:80` |

---

## 7. Port and Traffic Design

### Port Configuration

| Component | Port | Description |
|---|---:|---|
| ALB HTTP | 80 | Entry point for external API requests |
| Kubernetes Service | 80 | Backend Service port referenced by the Ingress |
| Backend Container | 3000 | Port used by the Express server inside the Pod |
| Backend local port-forward | 8081 → 80 | Local Service health check validation |
| Argo CD local port-forward | 8082 → 443 | Access the Argo CD UI |
| Prometheus local port-forward | 9090 → 9090 | Check Prometheus Targets |
| Grafana local port-forward | 3002 → 80 | Access Grafana Dashboards |

### Logical Routing Configuration

```text
ALB :80
  ↓
Kubernetes Ingress
  ↓
Kubernetes Service :80
  ↓
Backend Pod :3000
```

### Actual Traffic Path (IP Target Mode)

```text
ALB :80
  ↓
Target Group (Pod IP)
  ↓
Backend Pod :3000
```

---

## 8. Authentication and Authorization Design

| Item | Design |
|---|---|
| Authentication | Amazon Cognito |
| Token | JWT |
| Frontend Request | `Authorization: Bearer <JWT>` |
| Backend Processing | Use JWT-based user information through Express Middleware or Handlers |
| User Identification | Cognito `sub` as userId |

---

## 9. IRSA and IAM Design

The EKS version uses two types of IRSA Roles.

| Component | ServiceAccount | IAM Role | Purpose |
|---|---|---|---|
| AWS Load Balancer Controller | `kube-system/aws-load-balancer-controller` | ALB Controller Role | Manage ALBs, Target Groups, and Listeners based on Ingress configuration |
| Backend Pod | `koreanmate/backend` | Backend Pod Role | Access DynamoDB, SSM Parameter Store, and Bedrock |

### Required Backend Pod Permissions

| AWS Service | Purpose |
|---|---|
| DynamoDB | Store learning records, retrieve and increment usage data |
| SSM Parameter Store | Retrieve configuration values such as the Bedrock Model ID |
| Amazon Bedrock | Generate AI responses |

---

## 10. Container Image and ECR Design

The Backend is built as a Docker image and stored in Amazon ECR.

| Item | Design |
|---|---|
| Image Name | `koreanmate-dev-backend` |
| Tag | `dev` |
| Build Tool | Docker |
| Registry | Amazon ECR |
| Runtime | Node.js Express |
| Security Scan | Trivy |

---

## 11. CI/CD and GitOps Design

<img src="./images/eks-design/cicd-gitops-flow.png" width="1000">

### 11.1 Image Build Pipeline

```text
Developer
  ↓
GitHub Repository
  ↓
GitHub Actions
  ↓
GitHub OIDC
  ↓
IAM Deploy Role
  ↓
Amazon ECR Login
  ↓
Docker Build
  ↓
Trivy Scan
  ↓
Amazon ECR Push
```

| Stage | Responsibility |
|---|---|
| Checkout | Check out the source code |
| Configure AWS Credentials | Authenticate with AWS using GitHub OIDC |
| ECR Login | Authenticate with Amazon ECR |
| Docker Build | Build the Backend image |
| Trivy Scan | Scan the image for security vulnerabilities |
| Docker Push | Push the image to ECR with the `dev` tag |

### 11.2 GitOps Sync

```text
GitHub Repository
  ↓
Argo CD
  ↓
Kubernetes Manifest Sync
  ↓
EKS Backend Deployment
```

| Item | Value |
|---|---|
| Application | `koreanmate-backend` |
| Repository | GitHub Repository |
| Target Revision | `eks` |
| Path | `deploy/k8s/backend` |
| Destination | `in-cluster` |
| Namespace | `koreanmate` |
| Desired Status | `Synced`, `Healthy` |

---

## 12. Observability Design

EKS observability is primarily implemented using Prometheus and Grafana.

| Tool | Responsibility |
|---|---|
| Prometheus | Collect Kubernetes metrics |
| Grafana | Visualize Cluster, Namespace, and Pod metrics |
| kube-state-metrics | Provide Kubernetes object state metrics |
| node-exporter | Provide Node CPU, Memory, and Network metrics |
| kubectl logs | Inspect Pod-level logs |
| kubectl describe | Inspect Events, Scheduling, Probes, and Image Pull status |

### Monitoring Targets

| Category | Monitoring Items |
|---|---|
| Node | Ready status, CPU and Memory usage |
| Namespace | Resource usage in `koreanmate`, `argocd`, `monitoring`, and `kube-system` |
| Backend Pod | CPU, Memory, Network receive/transmit |
| Prometheus Targets | Target `UP` status |
| Argo CD | Application `Synced` and `Healthy` status |
| Ingress | ALB DNS creation and Target Health |

---

## 13. Security Design

EKS security is organized into container image security, AWS access control, Kubernetes resource separation, and deployment authentication.

| Layer | Design | Purpose |
|---|---|---|
| Image Security | Trivy Image Scan | Identify container image vulnerabilities |
| Registry Security | ECR | Control image registry access using IAM |
| Pod AWS Access | IRSA | Grant Pod-level AWS permissions |
| Controller AWS Access | ALB Controller IRSA | Separate ALB management permissions |
| Runtime Separation | Namespace | Logically isolate application resources |
| ServiceAccount | Dedicated Backend ServiceAccount | Limit the scope of Backend Pod permissions |
| CI/CD Auth | GitHub OIDC | Eliminate long-term AWS Access Keys |
| GitOps | Argo CD | Track deployment states based on Git |

---

## 14. Cost Control Design

### 14.1 Cost Management Strategy

The EKS Control Plane, Worker Nodes, ALB, EBS volumes, and resources supporting the Monitoring Stack generate costs while they remain provisioned.

Therefore, the dev environment follows a strategy of scaling down or removing resources after validation and evidence collection are complete.

| Cost Component | Cost Management Strategy |
|---|---|
| EKS Control Plane | Destroy after validation is complete |
| Managed NodeGroup | Start with the minimum number of nodes and temporarily scale up when required |
| ALB | Remove after Ingress and API validation |
| Monitoring Stack | Remove after capturing Grafana and Prometheus evidence |
| EBS Volume | Check for remaining volumes after infrastructure destruction |
| CloudWatch Logs | Avoid unnecessary long-term log retention |
| NAT Gateway | Minimize usage or consider excluding it from the dev environment |

### 14.2 Resource Cleanup Workflow

```text
1. Perform basic Backend validation with the minimum NodeGroup capacity.
2. Temporarily scale up the NodeGroup when validating Argo CD and monitoring.
3. Scale down the NodeGroup or run terraform destroy after evidence collection and documentation.
4. Check for remaining ALBs, EBS volumes, ECR images, and CloudWatch Log Groups after destruction.
```

### 14.3 Actual AWS Operating Costs

Daily costs by AWS service were reviewed using AWS Cost Explorer for the period from June 10 to June 16, 2026.

The amounts below represent the total AWS costs observed during the EKS validation period. They include costs from other AWS services and are not exclusively attributable to EKS.

<img src="./images/eks-design/daily-cost-comparison.png" width="1000" alt="Daily AWS service costs from June 10 to June 16, 2026">

| Date | Total AWS Cost | Amazon EKS Service Cost |
|---|---:|---:|
| June 10 | $0.34 | — |
| June 11 | $3.35 | $2.89 |
| June 12 | $17.27 | $14.40 |
| June 13 | $17.90 | $14.40 |
| June 14 | $14.52 | $11.61 |
| June 15 | $0.31 | — |
| June 16 | $0.30 | — |
| Period Total (Cost Explorer) | $54.00 | $43.30 |

The displayed amounts are rounded.

EKS service costs were incurred from June 11 to June 14 and were no longer displayed from June 15.

June 13 recorded the highest total daily AWS cost during this period.

| Service | Cost on June 13 |
|---|---:|
| Amazon EKS | $14.40 |
| EC2 Instances | $1.85 |
| VPC | $0.60 |
| Elastic Load Balancing | $0.54 |
| WAF | $0.23 |
| EC2-Other | $0.21 |
| KMS | $0.07 |
| Total AWS Cost | $17.90 |

### 14.4 Extended Support Cost Analysis

To identify the reason for the high EKS costs, the costs for June 13 were filtered by Elastic Container Service for Kubernetes and analyzed by Usage Type.

<img src="./images/eks-design/eks-usage-type-cost.png" width="1000" alt="EKS base cluster and extended support costs on June 13, 2026">

| Usage Type | Actual Cost | Percentage of EKS Cost |
|---|---:|---:|
| `APN2-AmazonEKS-Hours:perCluster` | $2.40 | 16.7% |
| `APN2-AmazonEKS-Hours:extendedSupport` | $12.00 | 83.3% |
| Total | $14.40 | 100% |

The billing data identified Extended Support as the primary reason for the high EKS costs.

The additional Extended Support charge alone accounted for approximately 67.0% of the total AWS cost on June 13 ($12.00 / $17.90).

Extended Support charges apply when the EKS Kubernetes version enters its extended support period.

### 14.5 Potential Cost Optimization

For future EKS environments, the Kubernetes version support lifecycle should be reviewed before cluster creation.

A version under Standard Support should be selected, and an upgrade plan should be established before Standard Support expires.

| Item | Actual Configuration | Estimated with Standard Support |
|---|---:|---:|
| Daily EKS Base Cluster Cost | $2.40 | $2.40 |
| Daily Extended Support Charge | $12.00 | $0.00 |
| Daily EKS Service Cost | $14.40 | $2.40 |
| Total Daily AWS Cost | $17.90 | $5.90 |
| Estimated 30-Day Total Cost | $537.00 | $177.00 |

The estimated savings are $12.00 per day or $360.00 over 30 days, representing approximately 67.0% of the observed total cost.

This is a hypothetical estimate based on removing only the observed Extended Support charge while assuming all other costs remain unchanged.

These estimates were not validated through an actual Kubernetes version upgrade, and the projected monthly amounts do not represent actual AWS bills.

### 14.6 Architecture Cost Comparison

The Serverless environment was measured separately for 31 days, from June 17 to July 17, 2026.

The total cost was $10.32, including $0.94 in tax. The average daily cost excluding tax was approximately $0.303 ($9.38 / 31).

For detailed analysis and supporting evidence, refer to the [Serverless Design Document](../serverless/serverless-design.en.md#12-cost-optimization-design).

| Item | Serverless | EKS Validation Environment |
|---|---:|---:|
| Observed Daily AWS Cost | $0.303 (31-day average, excluding tax) | $17.90 (total cost on June 13) |
| Estimated 30-Day Cost | $9.08 | $537.00 |
| Environment Status | Retained | Decommissioned |

The average daily Serverless cost was approximately 98.3% lower than the total AWS cost recorded on June 13.

Calculation:

`(1 - (9.38 / 31) / 17.90) × 100`

The tax treatment of the June 13 costs and project-specific cost allocation were not independently verified.

Because the measurement periods differ, this comparison should not be interpreted as a benchmark under identical workloads or as a guaranteed cost reduction rate.

### 14.7 Infrastructure Decommissioning

After completing Kubernetes validation and documenting the results, the EKS environment was decommissioned to prevent ongoing infrastructure costs.

The Serverless environment was retained to support the low-traffic portfolio application.

AWS Cost Explorer no longer displayed EKS service costs on June 15 and June 16, and the total daily AWS cost returned to approximately $0.30.

---

## 15. Failure Handling and Runbook Design

Potential operational issues in the EKS environment are categorized by resource layer.

| Failure Scenario | Initial Check | Secondary Check |
|---|---|---|
| Pod Pending | `kubectl get pods -n koreanmate` | Check Node capacity and Events |
| CrashLoopBackOff | `kubectl logs` | Check environment variables and application ports |
| ImagePullBackOff | `kubectl describe pod` | Check ECR image tags and Node ECR permissions |
| ALB Not Created | `kubectl describe ingress` | Check ALB Controller logs and IRSA permissions |
| HTTP 503 Response | Target Group Health | Check Service endpoints and Pod readiness |
| AWS API Access Failure | Backend logs | Check ServiceAccount annotations and IAM Trust Policy |
| Argo CD OutOfSync | Argo CD UI diff | Compare Git manifests with the Cluster state |
| Prometheus Target DOWN | Prometheus Targets | Check ServiceMonitor and Pod labels |

---

## 16. Limitations and Future Improvements

The current architecture was designed to validate an EKS `dev` environment.

The following improvements would be required to extend the architecture toward a production-ready environment.

| Item | Current Status | Future Improvement |
|---|---|---|
| HTTPS | ALB HTTP-based validation | Configure HTTPS Ingress using an ACM certificate |
| Domain | Direct use of ALB DNS | Integrate a Route 53 domain |
| Scaling | Single replica | Implement HPA |
| Node Scaling | Manual NodeGroup adjustment | Evaluate Cluster Autoscaler or Karpenter |
| Secret Management | Deployment environment variables | Integrate External Secrets Operator or Secrets Manager |
| Logging | Primarily `kubectl logs` | Evaluate Loki or CloudWatch Container Insights |
| Release Strategy | Default Rolling Update | Evaluate Blue/Green or Canary deployments |
| Network Security | Default Kubernetes networking | Implement NetworkPolicy |
| Cost Cleanup | Manual destruction | Automate cleanup workflows or IaC-based resource cleanup |
| Environment | Dev-focused environment | Establish a separate production environment |