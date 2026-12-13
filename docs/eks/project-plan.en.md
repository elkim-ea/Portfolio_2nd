# KoreanMate EKS Project Plan

> Related Documents: `docs/overview.md`, `docs/eks/eks-design.en.md`, `docs/eks/runbook.en.md`, `docs/eks/troubleshooting.en.md`, `docs/eks/evidence.en.md`

---

## 1. Project Overview

The KoreanMate EKS version extends the existing KoreanMate Backend to operate in a Kubernetes environment.

KoreanMate is an AI-powered Korean language learning web application designed for non-native Korean learners.

Users can access Korean sentence correction, situational conversation generation, and level tests. Learning results and usage data are stored individually for each user.

The purpose of the EKS version is not to introduce new application features, but to containerize the existing Backend APIs, deploy them to Amazon EKS, and validate a Kubernetes-based operational environment.

### 1.1 Infrastructure Goals

| Goal | Description |
|---|---|
| Containerization | Containerize the Backend application using Docker |
| Image Management | Store and manage Docker images using Amazon ECR |
| IaC | Provision the EKS Cluster and NodeGroup using Terraform |
| Kubernetes Operations | Deploy and manage the application using Deployment, Service, and Ingress |
| Load Balancing | Integrate ALB Ingress using AWS Load Balancer Controller |
| Access Control | Manage Pod-level AWS resource access using IRSA |
| CI/CD | Automate Docker image build, scan, and push using GitHub Actions |
| CI/CD Security | Scan container images for security vulnerabilities using Trivy |
| GitOps | Manage Kubernetes deployment states using Argo CD |
| Observability | Monitor the Kubernetes environment using Prometheus and Grafana |
| Cost Management | Analyze EKS operating costs and clean up resources after validation |

---

## 2. Problem Definition

Simply running an application in a container is insufficient to demonstrate Kubernetes operational capabilities in a technical portfolio.

The following challenges were addressed in the EKS environment.

| Problem | Description |
|---|---|
| Container Runtime Separation | Unlike the Lambda-based Backend, the EKS Backend operates as a long-running HTTP server |
| Image Deployment Automation | Manually building and pushing Docker images makes deployment history difficult to track |
| AWS Access Management | IAM Roles must be securely associated with Pods to access DynamoDB, SSM, and Bedrock |
| External Traffic Access | ALB Ingress is required to provide external access to internal Kubernetes Services |
| GitOps Validation | Kubernetes manifest changes must be deployed based on the Git repository |
| Container Security Validation | Container image vulnerabilities must be identified to evaluate image security |
| Kubernetes Observability | Pod, Namespace, and Node status must be monitored using metrics |
| Cost Increase Risk | EKS Cluster, NodeGroup, ALB, and resources supporting the Monitoring Stack generate ongoing costs |

---

## 3. Project Goals

### 3.1 Service Goals

| Goal | Description |
|---|---|
| Backend API Containerization | Configure the existing Backend APIs to run as an Express-based HTTP server |
| EKS Deployment Validation | Deploy the Backend Pod to the EKS Cluster and connect it through a Kubernetes Service |
| External API Access Validation | Access `/health`, `/correction`, `/conversation`, and `/level-test` through ALB Ingress |
| AWS Service Integration | Maintain Backend Pod access to DynamoDB, SSM Parameter Store, and Bedrock |
| GitOps Deployment Validation | Configure Argo CD to monitor and synchronize Kubernetes manifests from the GitHub repository |
| Observability Validation | Monitor EKS Cluster, Namespace, and Backend Pod metrics using Prometheus and Grafana |

### 3.2 Infrastructure Goals

| Goal | Description |
|---|---|
| EKS Cluster Configuration | Provision the EKS Cluster and Managed NodeGroup using Terraform |
| ECR Repository Configuration | Create an ECR Repository to store Backend Docker images |
| ALB Ingress Configuration | Provision an ALB from Kubernetes Ingress resources using AWS Load Balancer Controller |
| IRSA Configuration | Associate dedicated IAM Roles with the Backend Pod and AWS Load Balancer Controller |
| Kubernetes Manifest Configuration | Manage Namespace, ServiceAccount, Deployment, Service, and Ingress as code |
| GitHub Actions Configuration | Automate Docker build, Trivy scan, and ECR push |
| Argo CD Configuration | Manage EKS deployment states based on manifests stored in the GitHub repository |
| Monitoring Stack Configuration | Install Prometheus, Grafana, kube-state-metrics, and node-exporter |
| Cost Management | Scale down the NodeGroup or destroy EKS resources after validation |

### 3.3 Portfolio Goals

* Demonstrate Kubernetes-based application deployment capabilities
* Gain hands-on experience configuring EKS Clusters and NodeGroups
* Gain experience automating Docker image builds and ECR pushes
* Understand Kubernetes Service and Ingress traffic flows
* Gain experience integrating AWS Load Balancer Controller with ALB
* Understand IRSA-based Pod-level AWS access control
* Gain experience with Argo CD-based GitOps operations
* Monitor Kubernetes metrics using Prometheus and Grafana
* Gain experience with Trivy-based container image security scanning
* Understand EKS cost structures and make infrastructure cleanup decisions after validation
* Develop technical documentation skills through Troubleshooting, Runbook, and Evidence documents

---

## 4. Target Users and Use Cases

### 4.1 Target Users

The primary audience for the KoreanMate EKS version is technical interviewers and Cloud/DevOps reviewers evaluating the portfolio, rather than actual end users.

### 4.2 Basic Validation Scenario

1. The developer modifies the Backend source code.
2. GitHub Actions builds the Backend Docker image.
3. Trivy scans the Docker image for vulnerabilities.
4. The image is pushed to Amazon ECR.
5. Kubernetes Deployment runs the Backend Pod using the ECR image.
6. AWS Load Balancer Controller provisions an ALB based on the Ingress configuration.
7. The `/health` endpoint and main APIs are accessed through the ALB address.
8. The Application status is verified as `Synced` and `Healthy` in Argo CD.
9. Prometheus Targets are verified to be in the `UP` state.
10. Metrics for the `koreanmate` namespace and Backend Pod are reviewed in Grafana.
11. After validation, the NodeGroup is scaled down or EKS resources are removed to reduce costs.

---

## 5. Project Scope

### 5.1 Implementation Scope

| Category | Feature |
|---|---|
| Backend | Express-based HTTP server entrypoint |
| Backend | `/health` endpoint |
| Backend | `/correction` API |
| Backend | `/conversation` API |
| Backend | `/level-test` API |
| Container | Backend Dockerfile |
| Container | Local Docker runtime validation |
| Registry | Amazon ECR Repository |
| CI/CD | GitHub Actions Docker image build |
| CI/CD | GitHub Actions ECR push |
| Security | Trivy image scan |
| Infrastructure | Terraform EKS Cluster |
| Infrastructure | Terraform Managed NodeGroup |
| Infrastructure | Terraform ECR |
| Infrastructure | Terraform IRSA |
| Kubernetes | Namespace |
| Kubernetes | ServiceAccount |
| Kubernetes | Deployment |
| Kubernetes | Service |
| Kubernetes | Ingress |
| Ingress | AWS Load Balancer Controller |
| GitOps | Argo CD installation |
| GitOps | Argo CD Application |
| Monitoring | Prometheus |
| Monitoring | Grafana |

### 5.2 Future Expansion Scope

| Category | Feature | Description |
|---|---|---|
| Scaling | HPA | Automatically scale Backend Pods based on CPU and memory usage |
| Scaling | Cluster Autoscaler or Karpenter | Automatically scale worker node capacity |
| Security | NetworkPolicy | Restrict network access between Pods |
| Security | External Secrets Operator | Integrate AWS Secrets Manager with Kubernetes Secrets |
| Security | cert-manager | Automate HTTPS certificate issuance |
| Observability | Loki | Collect Kubernetes logs |
| Observability | Custom Dashboard | Create dashboards focused on API latency, errors, and request counts |
| Release | Blue/Green or Canary | Implement progressive deployment strategies |
| Domain | Route 53 | Provide domain-based access instead of direct ALB DNS access |
| Environment | Production Environment | Separate dev and prod EKS environments |

### 5.3 Out of Scope

| Excluded Item | Reason |
|---|---|
| Frontend Pod Deployment | The primary focus is Backend operations, while the Frontend can remain separately hosted as a static application |
| HTTPS Certificate | API functionality can be validated through ALB HTTP access in the dev environment |
| Route 53 Domain Integration | External access can be validated using the ALB DNS address |
| HPA / Autoscaler | Reserved for future improvements after basic operational validation |
| Loki Log Collection | Prometheus and Grafana metrics validation is prioritized |
| Long-term Operation | EKS generates ongoing costs and should be removed or scaled down after validation |
| Multi-cluster Configuration | Unnecessary complexity for a portfolio dev environment |

---

## 6. Requirements Specification

### 6.1 Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | The Backend must be built as a Docker image |
| FR-02 | The Backend must run as an HTTP server in a containerized environment |
| FR-03 | The `/health` API must respond successfully in the EKS environment |
| FR-04 | The `/correction` API must be accessible through ALB Ingress |
| FR-05 | The `/conversation` API must be accessible through ALB Ingress |
| FR-06 | The `/level-test` API must be accessible through ALB Ingress |
| FR-07 | The Backend Pod must be able to access DynamoDB, SSM, and Bedrock |
| FR-08 | Kubernetes manifests must be managed in the Git repository |
| FR-09 | Argo CD must manage the Backend Application in the `Synced` and `Healthy` states |
| FR-10 | Backend Pod metrics must be accessible through Prometheus and Grafana |

### 6.2 Non-Functional Requirements

| Category | Requirement |
|---|---|
| Availability | The Backend Pod and ALB Ingress must respond successfully in the dev validation environment |
| Security | Pods must access AWS services through IRSA without directly using long-term AWS Access Keys |
| Deployment | Docker image build, scan, and push must be automated through GitHub Actions |
| Deployment Traceability | Kubernetes manifests must be tracked through the Git repository and Argo CD |
| Observability | Pod, Namespace, and Node metrics must be accessible through Prometheus and Grafana |
| Maintainability | Kubernetes manifests must be managed under the `deploy/k8s` directory |
| Cost Management | The NodeGroup must be scaled down or EKS resources removed after validation |

---

## 7. Traffic and Operational Assumptions

| Item | Expected Criteria |
|---|---|
| Initial Users | A small number of users for portfolio validation |
| Daily Requests | Approximately 10–100 test requests |
| Main API Requests | health, correction, conversation, level-test |
| Backend Pod Count | 1 replica by default |
| Worker Node Count | 1–3 nodes depending on the validation stage |
| Traffic Characteristics | Primarily short API requests |
| Operating Period | Until infrastructure provisioning, validation, evidence collection, and documentation are complete |
| Cost Policy | Scale down the NodeGroup or destroy resources after validation |

---

## 8. Technology Stack

| Category | Technology |
|---|---|
| Backend | Node.js, TypeScript, Express |
| Container | Docker |
| Image Registry | Amazon ECR |
| Orchestration | Amazon EKS |
| Kubernetes | Deployment, Service, Ingress, ServiceAccount, Namespace |
| Load Balancing | AWS Load Balancer Controller, Application Load Balancer |
| IAM | IRSA, IAM Role, IAM Policy |
| IaC | Terraform |
| CI/CD | GitHub Actions |
| Security Scan | Trivy |
| GitOps | Argo CD |
| Monitoring | Prometheus, Grafana, kube-state-metrics, node-exporter |
| AWS Services | DynamoDB, SSM Parameter Store, Amazon Bedrock |
| Region | ap-northeast-2 |

---

## 9. Technology Selection Rationale

### 9.1 Amazon EKS

Amazon EKS was selected to configure and validate a Kubernetes operational environment.

Since AWS manages the Kubernetes Control Plane, the project can focus on Worker Nodes, Pod deployment, Ingress, IAM integration, and observability.

### 9.2 Docker

The Backend application is packaged as a Docker image to run in the EKS environment.

The Dockerfile provides a consistent runtime environment and reduces differences between local and EKS environments.

### 9.3 Amazon ECR

Amazon ECR is used to store Backend Docker images.

Images built through GitHub Actions are pushed to ECR, and Kubernetes Deployment pulls the images to run Backend Pods.

### 9.4 GitHub Actions

GitHub Actions automates Docker image builds, Trivy scans, and ECR pushes.

Automating image builds and security scans reduces manual deployment errors and provides traceable workflow execution history through GitHub Actions logs.

### 9.5 Trivy

Trivy is used to scan Backend Docker images for security vulnerabilities.

This integrates container image security validation into the CI/CD workflow.

### 9.6 AWS Load Balancer Controller

AWS Load Balancer Controller is used to provision AWS Application Load Balancers based on Kubernetes Ingress resources.

This allows external traffic entry points to be managed through Kubernetes manifests.

### 9.7 IRSA

IRSA is used to allow Pods to access AWS services without relying on long-term AWS Access Keys.

The Backend Pod accesses DynamoDB, SSM Parameter Store, and Bedrock through an IAM Role associated with its ServiceAccount.

### 9.8 Argo CD

Argo CD is used to synchronize Kubernetes manifests based on the Git repository.

This enables GitOps-based deployment management and verification of the Application's `Synced` and `Healthy` states.

### 9.9 Prometheus / Grafana

Prometheus and Grafana are used to monitor EKS Cluster and Backend Pod metrics.

Prometheus collects Kubernetes metrics, while Grafana visualizes metrics at the Cluster, Namespace, and Pod levels.

---

## 10. Architecture Overview

The detailed architecture is maintained in `docs/eks/eks-design.en.md`.

### Architecture Summary

```text
User / API Client
  ↓
Application Load Balancer
  ↓
Kubernetes Ingress
  ↓
Kubernetes Service
  ↓
Backend Pod
  ↓
IRSA
  ↓
DynamoDB / SSM Parameter Store / Bedrock

CI/CD
  ↓
GitHub Actions
  ↓
Docker Build
  ↓
Trivy Image Scan
  ↓
Amazon ECR Push

GitOps
  ↓
GitHub Repository
  ↓
Argo CD
  ↓
EKS Backend Deployment

Observability
  ↓
Prometheus
  ↓
Grafana
  ↓
Cluster / Namespace / Backend Pod Metrics
```

---

## 11. Kubernetes Resource Design Overview

### 11.1 Namespace

| Item | Value |
|---|---|
| Namespace | koreanmate |
| Purpose | Logically separate Backend application resources |

### 11.2 ServiceAccount

| Item | Value |
|---|---|
| Name | backend |
| Namespace | koreanmate |
| Purpose | Associate the Backend Pod with its IRSA Role |

### 11.3 Deployment

| Item | Value |
|---|---|
| Name | backend |
| Replicas | 1 |
| Container Port | 3000 |
| Image | ECR `koreanmate-dev-backend:dev` |
| Runtime | Node.js Express |
| Health Endpoint | `/health` |

### 11.4 Service

| Item | Value |
|---|---|
| Name | backend |
| Type | ClusterIP |
| Port | 80 |
| Target Port | 3000 |
| Purpose | Provide a stable internal endpoint for Backend Pods and identify targets for Ingress routing |

### 11.5 Ingress

| Item | Value |
|---|---|
| Controller | AWS Load Balancer Controller |
| Load Balancer | Application Load Balancer |
| Scheme | internet-facing |
| Target Type | ip |
| Health Check Path | `/health` |
| Purpose | Provide external API access |

---

## 12. Port Configuration Plan

The EKS version separates port usage into Kubernetes internal communication, external ALB access, and local validation through port-forwarding.

### 12.1 Application and Kubernetes Ports

| Component | Port | Description |
|---|---:|---|
| Backend Container | 3000 | Port used by the Express-based Backend HTTP server inside the container |
| Kubernetes Service | 80 | Backend Service port referenced by Ingress or port-forwarding |
| Service Target Port | 3000 | Backend Pod container port targeted by the Kubernetes Service |
| ALB HTTP | 80 | Port used by external API clients to access the Backend API through ALB |

The Backend Pod runs on port `3000` inside the container.

The Kubernetes Service exposes port `80` and targets port `3000` on the Backend Pod.

Logical routing configuration:

```text
ALB :80
  ↓
Ingress
  ↓
Service :80
  ↓
Backend Pod :3000
```

With the ALB target type configured as `ip`, the actual external traffic is forwarded directly from the ALB to the registered Backend Pod IP addresses.

```text
ALB :80
  ↓
Target Group (Pod IP)
  ↓
Backend Pod :3000
```

### 12.2 Local Validation Ports

The following port-forwarding configurations are used to validate internal EKS resources through a local browser or terminal.

| Component | Local Port | Cluster Port | Purpose |
|---|---:|---:|---|
| Backend Service | 8081 | 80 | Local `/health` API validation |
| Argo CD Server | 8082 | 443 | Access the Argo CD Web UI |
| Prometheus | 9090 | 9090 | Review Prometheus Targets and metrics |
| Grafana | 3002 | 80 | Access Grafana Dashboards |

Usage Examples:

```bash
kubectl port-forward -n koreanmate service/backend 8081:80
kubectl port-forward svc/argocd-server -n argocd 8082:443
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
kubectl port-forward -n monitoring svc/monitoring-grafana 3002:80
```

Local validation ports are not intended for production traffic.

They are temporary access points used to inspect internal EKS resources through a local browser or terminal.

### 12.3 Port Usage Principles

| Principle | Description |
|---|---|
| External Access | External API access uses the ALB DNS address and HTTP port 80 |
| Internal Communication | Kubernetes internal communication uses Service port 80 and Pod port 3000 |
| Local Validation | Backend, Argo CD, Prometheus, and Grafana use separate local ports to avoid conflicts |
| Documentation | Port-forwarding configurations used in Evidence and Troubleshooting are documented alongside supporting screenshots |

During EKS validation, separate port-forwarding configurations were used because multiple tools needed to be accessed simultaneously.

This allowed the Backend API, Argo CD UI, Prometheus, and Grafana to be validated at the same time.

---

## 13. Security Requirements

| Item | Design |
|---|---|
| Image Security | Perform Trivy image scans through GitHub Actions |
| Registry Access | Store Backend images in Amazon ECR |
| Pod AWS Access | Use a dedicated Backend Pod IRSA Role |
| ALB Permissions | Use a dedicated AWS Load Balancer Controller IRSA Role |
| Permission Scope | Grant the Backend Pod only the required DynamoDB, SSM, and Bedrock permissions |
| Access Key Management | Do not store long-term AWS Access Keys inside Pods |
| ServiceAccount Separation | Use a dedicated Backend ServiceAccount |
| GitOps Management | Manage Kubernetes manifests based on the Git repository |
| Secret Management | Plan to manage sensitive values through Kubernetes Secrets or External Secrets in future improvements |

---

## 14. Cost Optimization Strategy

Amazon EKS generates costs while the Cluster and NodeGroup remain provisioned, even when application traffic is low.

Therefore, the project focuses on infrastructure validation and evidence collection rather than continuous operation.

| Item | Strategy |
|---|---|
| EKS Control Plane | Destroy after validation is complete |
| Worker Nodes | Temporarily scale between 1 and 3 nodes depending on the validation stage |
| ALB | Remove after Ingress validation |
| Monitoring Stack | Remove after evidence collection is complete |
| EBS Volumes | Check for remaining volumes after infrastructure destruction |
| CloudWatch Logs | Minimize unnecessary log generation |
| NAT Gateway | Exclude or minimize usage in the default configuration to reduce costs |

Cost Management Principles:

```text
1. Perform basic Backend validation with the minimum NodeGroup capacity.
2. Temporarily scale up the NodeGroup when validating Argo CD and monitoring.
3. Scale down the NodeGroup or run terraform destroy after evidence collection and documentation.
```

---

## 15. Operations and Monitoring Strategy

| Tool | Purpose |
|---|---|
| kubectl | Inspect Pods, Services, Ingress, and Events |
| Argo CD | Verify Application Synced and Healthy status |
| Prometheus | Collect Kubernetes metrics |
| Grafana | Visualize Cluster, Namespace, and Backend Pod metrics |
| AWS Console | Inspect ALB, Target Groups, ECR, and IAM Roles |
| Terraform | Modify and destroy EKS infrastructure resources |
| GitHub Actions | Review image build, scan, and push history |

### Key Monitoring Items

| Category | Monitoring Items |
|---|---|
| Node | Ready status, Pod capacity, CPU and memory usage |
| Pod | Running status, Restart count, logs |
| Service | Endpoint availability |
| Ingress | ALB DNS creation and Target Health |
| Argo CD | Synced and Healthy status |
| Prometheus | Targets UP status |
| Grafana | Backend Pod CPU, memory, and network metrics |

---

## 16. CI/CD and GitOps Strategy

### 16.1 Image Build Pipeline

GitHub Actions builds the Backend Docker image, performs a Trivy scan, and pushes the image to Amazon ECR.

| Stage | Responsibility |
|---|---|
| Checkout | Check out the source code from GitHub |
| AWS Auth | Configure AWS authentication using GitHub OIDC or other AWS authentication settings |
| ECR Login | Authenticate with Amazon ECR |
| Docker Build | Build the Backend Docker image |
| Trivy Scan | Scan the image for security vulnerabilities |
| Docker Push | Push the image to Amazon ECR |

### 16.2 Kubernetes Deployment Strategy

Kubernetes manifests are managed under the `deploy/k8s/backend` directory in the Git repository.

The Argo CD Application synchronizes manifests based on the following configuration.

| Item | Value |
|---|---|
| Repository | GitHub Repository |
| Target Revision | eks |
| Path | deploy/k8s/backend |
| Destination | in-cluster |
| Namespace | koreanmate |
| Sync Policy | Automated, Prune, SelfHeal |

---

## 17. WBS and Project Schedule

| Phase | Period | Category | Main Task | Deliverable |
|---:|---|---|---|---|
| 1 | Week 3 | Preparation | Create an EKS validation branch and define separation from the Serverless version | eks branch |
| 2 | Week 3 | Planning | Define EKS project goals, validation scope, and cost management criteria | project-plan.en.md |
| 3 | Week 3 | Backend | Add an Express HTTP server entrypoint separately from the Lambda-based Backend | `src/server` |
| 4 | Week 3 | Backend | Run the local HTTP server and verify the health check | `/health` response |
| 5 | Week 3 | Container | Create a Dockerfile for the Backend container image | backend.Dockerfile |
| 6 | Week 3 | Container | Validate the Backend container in the local Docker environment | Docker container |
| 7 | Week 3 | Registry | Configure a container image repository for EKS deployment | ECR Repository |
| 8 | Week 3 | CI/CD | Configure a GitHub Actions image build and push workflow | eks-image-build.yml |
| 9 | Week 3 | Security | Add a container image vulnerability scanning stage | Trivy scan log |
| 10 | Week 3 | Infrastructure | Create the EKS Terraform directory and module structure | EKS env/module |
| 11 | Week 3 | Infrastructure | Provision and validate the VPC, EKS Cluster, and NodeGroup | EKS Cluster |
| 12 | Week 3 | Ingress | Install and validate AWS Load Balancer Controller | Controller Pod |
| 13 | Week 3 | IAM | Configure IRSA for the ALB Controller and validate permission separation | IAM Role / ServiceAccount |
| 14 | Week 3 | IAM | Configure IRSA for the Backend Pod and separate AWS service access permissions | Backend IAM Role |
| 15 | Week 3 | Kubernetes | Create Namespace, ServiceAccount, and Deployment manifests | Kubernetes manifests |
| 16 | Week 3 | Kubernetes | Create Service and Ingress manifests and configure ALB integration | ALB Ingress |
| 17 | Week 3 | Validation | Deploy the Backend Pod and verify Kubernetes internal health checks | `/health` success |
| 18 | Week 3 | Validation | Validate external API requests through ALB Ingress | API success |
| 19 | Week 3 | GitOps | Install Argo CD and configure the GitOps validation environment | Argo CD Pods |
| 20 | Week 3 | GitOps | Configure the Argo CD Application and verify manifest synchronization | Synced / Healthy |
| 21 | Week 3 | Observability | Configure the Prometheus and Grafana monitoring stack | Monitoring Stack |
| 22 | Week 3 | Observability | Verify Prometheus Targets and basic Grafana metrics | Dashboard capture |
| 23 | Week 3 | Documentation | Organize EKS provisioning and validation evidence | `evidence.en.md` |
| 24 | Week 3 | Documentation | Document encountered issues and resolution processes | `troubleshooting.en.md` |
| 25 | Week 3 | Documentation | Document incident response and operational verification procedures | `runbook.en.md` |
| 26 | Week 3 | Documentation | Document EKS architecture design objectives and components | `eks-design.en.md` |
| 27 | Week 3 | Cost Management | Scale down the NodeGroup or run Terraform destroy after validation | Cost control |

---

## 18. Key Risks and Mitigation Strategies

| Risk | Impact | Mitigation Strategy |
|---|---|---|
| Increased EKS Costs | Higher infrastructure costs than expected | Scale down the NodeGroup or run terraform destroy after validation |
| Insufficient Node Pod Capacity | Argo CD or Monitoring Pods remain Pending | Temporarily scale up the NodeGroup |
| Missing Environment Variables | Backend Pod enters CrashLoopBackOff | Validate Deployment environment variables |
| Incorrect ECR Image Tag | Previous image deployment or ImagePullBackOff | Verify GitHub Actions execution and ECR image digest |
| IRSA Permission Errors | Failure to access DynamoDB, Bedrock, or SSM | Check ServiceAccount annotations and IAM Trust Policy |
| ALB Provisioning Failure | External API access becomes unavailable | Check AWS Load Balancer Controller logs and Ingress Events |
| Argo CD OutOfSync | Inconsistency between Git and Cluster states | Review the Application diff and perform synchronization |
| Prometheus Pending | Monitoring validation becomes unavailable | Temporarily scale up the NodeGroup or adjust resource requests |
| Local Port-forward Conflicts | Unable to access Grafana or Prometheus | Use separate terminals for each port and verify access URLs |
| Remaining AWS Resources | Ongoing costs after infrastructure destruction | Verify remaining ALBs, EBS volumes, and EKS Clusters |

---

## 19. Limitations and Future Improvements

The current EKS version is designed as a `dev` environment for portfolio validation.

The following improvements would be required to extend the architecture toward a production-ready environment.

| Item | Current Status | Future Improvement |
|---|---|---|
| HTTPS | ALB HTTP-based validation | Configure HTTPS Ingress using an ACM certificate |
| Domain | Direct use of ALB DNS | Integrate a Route 53 domain |
| Scaling | Single replica | Implement HPA |
| Node Scaling | Manual NodeGroup adjustment | Evaluate Cluster Autoscaler or Karpenter |
| Secret Management | Primarily Deployment environment variables | Implement External Secrets Operator |
| Logging | Primarily `kubectl logs` | Evaluate Loki or CloudWatch Container Insights |
| Release Strategy | Default Rolling Update | Evaluate Blue/Green or Canary deployments |
| Network Security | Default Kubernetes networking | Implement NetworkPolicy |
| Cost Management | Manual destruction | Implement TTL-based automated cleanup or a dedicated cleanup workflow |
| Environment Separation | Dev-focused environment | Establish a separate production environment |

---

## 20. Final Deliverables

| Document | Purpose |
|---|---|
| `docs/overview.md` | Describe the relationship, objectives, and comparison between the Serverless and EKS versions |
| `docs/eks/project-plan.en.md` | Define the EKS project objectives, scope, requirements, schedule, and risks |
| `docs/eks/eks-design.en.md` | Document EKS architecture, request flow, GitOps, IRSA, and monitoring design |
| `docs/eks/runbook.en.md` | Document operational verification and recovery procedures for common failure scenarios |
| `docs/eks/troubleshooting.en.md` | Document actual issues, root causes, resolution processes, and lessons learned |
| `docs/eks/evidence.en.md` | Organize evidence of EKS infrastructure provisioning and validation |

---

## 21. Key Project Differentiators

The key differentiators of the KoreanMate EKS version are:

* Extended the existing Backend into an Express-based HTTP server to operate in a containerized environment
* Created a Dockerfile and validated the Backend container locally before EKS deployment
* Automated Docker image builds, Trivy scans, and ECR pushes using GitHub Actions
* Provisioned ECR, EKS Cluster, NodeGroup, and IRSA using Terraform
* Used AWS Load Balancer Controller to provision an ALB from Kubernetes Ingress resources
* Configured the Backend Pod to access DynamoDB, SSM, and Bedrock through IRSA without storing long-term AWS Access Keys
* Validated GitOps-based Kubernetes deployment using Argo CD
* Monitored the `koreanmate` namespace and Backend Pod metrics using Prometheus and Grafana
* Integrated container image security validation through Trivy image scanning
* Considered EKS cost structures and documented strategies for scaling down or destroying infrastructure after validation
* Documented infrastructure provisioning and operational procedures through Evidence, Troubleshooting, and Runbook documents