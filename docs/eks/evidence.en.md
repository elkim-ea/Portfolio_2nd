# KoreanMate EKS Evidence

> Purpose: Provide evidence that Kubernetes-based deployment, GitHub Actions image builds, ECR Push, ALB Ingress, IRSA, Argo CD GitOps, and Prometheus/Grafana observability were successfully implemented and validated in the KoreanMate EKS version.
>
> Environment: AWS Seoul Region `ap-northeast-2`, EKS `dev` environment, Terraform-based IaC.

---

## 1. EKS Cluster / NodeGroup Creation Verification

After provisioning the EKS Cluster and Managed NodeGroup using Terraform, the `kubectl get nodes` command was used to verify that the Worker Nodes successfully joined the EKS cluster.

```bash
kubectl get nodes
```

The Worker Nodes were confirmed to be in the `Ready` state.

<img src="./images/evidence/eks-nodegroup-scaled-to-3.png" width="800">

---

## 2. ECR Backend Image Push Verification

The Backend container image was built using Docker and pushed to the Amazon ECR Repository with the `dev` tag.

```bash
aws ecr describe-images \
  --repository-name koreanmate-dev-backend \
  --region ap-northeast-2 \
  --image-ids imageTag=dev
```

The `koreanmate-dev-backend:dev` image was successfully uploaded to ECR, and an image digest was generated.

<img src="./images/evidence/02-ecr-image-push-success.png" width="800">

---

## 3. GitHub Actions EKS Image Build Verification

GitHub Actions was configured to automate the Backend Docker image build, Trivy scan, and ECR Push.

Workflow:

```text
EKS Backend Image Build
```

All checks passed, and the Backend image build and push job completed successfully.

<img src="./images/evidence/03-github-actions-eks-image-build-success.png" width="800">

---

## 4. Trivy Image Scan Verification

Trivy was used within the GitHub Actions workflow to scan the Backend Docker image for security vulnerabilities.

Scan Target:

```text
koreanmate-dev-backend:dev
```

The scan results were recorded in GitHub Actions logs and used as evidence for identifying HIGH and CRITICAL vulnerabilities and validating container image security.

<img src="./images/evidence/04-trivy-scan-result.png" width="800">

---

## 5. AWS Load Balancer Controller Verification

The AWS Load Balancer Controller was installed in the EKS cluster, and its Pods were checked to verify that they were running correctly in the `kube-system` namespace.

```bash
kubectl get pods -n kube-system | grep aws-load-balancer-controller
```

Both AWS Load Balancer Controller Pods were confirmed to be in the `Running` state.

<img src="./images/evidence/05-alb-controller-running.png" width="800">

---

## 6. AWS Load Balancer Controller IRSA Verification

An IAM Role was associated with the ServiceAccount to allow the AWS Load Balancer Controller to manage AWS resources.

```bash
kubectl describe serviceaccount aws-load-balancer-controller -n kube-system
```

The IAM Role ARN annotation was successfully associated with the ServiceAccount.

```text
eks.amazonaws.com/role-arn: arn:aws:iam::127696278675:role/koreanmate-dev-eks-cluster-aws-load-balancer-controller-role
```

<img src="./images/evidence/06-alb-controller-irsa.png" width="800">

---

## 7. Backend Pod IRSA Role Verification

A dedicated IAM Role was configured to allow the Backend Pod to access DynamoDB, SSM Parameter Store, and Amazon Bedrock.

```bash
aws iam get-role \
  --role-name koreanmate-dev-eks-cluster-backend-pod-role
```

The IAM Role trust policy was verified to restrict `AssumeRoleWithWebIdentity` access to the designated Kubernetes ServiceAccount.

```text
system:serviceaccount:koreanmate:backend
```

<img src="./images/evidence/07-backend-pod-irsa-role.png" width="800">

---

## 8. Backend Pod Deployment Verification

The Backend Pod was deployed to EKS through a Kubernetes Deployment.

```bash
kubectl get pods -n koreanmate
```

The Backend Pod was confirmed to be in the `Running` state.

<img src="./images/evidence/08-backend-pod-running.png" width="800">

---

## 9. Backend Service Internal Connectivity Verification

To verify Backend Service connectivity, the `/health` endpoint was accessed using Kubernetes port-forwarding.

```bash
kubectl port-forward -n koreanmate service/backend 8081:80
```

```bash
curl http://localhost:8081/health
```

Response:

<img src="./images/evidence/backend-service-health-success.png" width="800">

---

## 10. ALB Ingress External Access Verification

The AWS Load Balancer Controller provisioned an Application Load Balancer based on the Kubernetes Ingress resource.

External access to the Backend `/health` endpoint was verified using the ALB DNS address.

```bash
kubectl get ingress -n koreanmate
```

```bash
curl http://<ALB_DNS_NAME>/health
```

Response:

<img src="./images/evidence/10-alb-ingress-success.png" width="800">

<img src="./images/evidence/10-alb-health-success.png" width="800">

---

## 11. Backend API Verification

Backend APIs were accessed through the ALB address to verify that the main application features operated correctly in the EKS environment.

Verified APIs:

```text
POST /correction
POST /conversation
POST /level-test
```

All three APIs returned successful responses through the ALB Ingress.

<img src="./images/evidence/11-api-correction-success.png" width="800">

<img src="./images/evidence/11-api-conversation-success.png" width="800">

<img src="./images/evidence/11-api-level-test-success.png" width="800">

---

## 12. Argo CD Installation Verification

Argo CD was installed in the EKS cluster, and its components were checked to verify that they were in the `Running` state.

```bash
kubectl get pods -n argocd
```

The Argo CD Application Controller, Repo Server, Redis, Dex Server, and Argo CD Server were confirmed to be running successfully.

<img src="./images/evidence/12-argocd-pods-running.png" width="800">

---

## 13. Argo CD Application Synced / Healthy Verification

An Argo CD Application was created and configured to monitor Kubernetes manifests stored in the GitHub Repository.

Application Configuration:

```text
Application: koreanmate-backend
Repository: https://github.com/elkim-ea/Portfolio_2nd.git
Target Revision: eks
Path: deploy/k8s/backend
Destination: in-cluster
Namespace: koreanmate
```

The `koreanmate-backend` Application was confirmed to be in the `Synced` and `Healthy` states in the Argo CD UI.

<img src="./images/evidence/argocd-application-synced-healthy.png" width="800">

---

## 14. Monitoring Stack Pod Verification

Prometheus, Grafana, Alertmanager, kube-state-metrics, and node-exporter were installed, and the Pod status in the `monitoring` namespace was verified.

```bash
kubectl get pods -n monitoring
```

All monitoring components were confirmed to be in the `Running` state.

<img src="./images/evidence/monitoring-pods-running.png" width="800">

---

## 15. Prometheus Targets UP Verification

The Prometheus Targets page was used to verify that metrics were successfully collected from the monitored targets.

Access Method:

```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```

```text
http://localhost:9090/targets
```

The Grafana and Alertmanager targets were confirmed to be in the `UP` state.

<img src="./images/evidence/15-prometheus-targets-up.png" width="800">

---

## 16. Grafana Cluster Dashboard Verification

The Grafana Kubernetes Dashboard was used to monitor CPU usage, memory usage, and resource utilization across namespaces in the EKS cluster.

Access Method:

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3002:80
```

```text
http://localhost:3002
```

CPU and memory usage for the `argocd`, `monitoring`, `kube-system`, and `koreanmate` namespaces were successfully displayed in the Grafana Dashboard.

<img src="./images/evidence/16-grafana-cluster-dashboard1.png" width="800">

<img src="./images/evidence/16-grafana-cluster-dashboard2.png" width="800">

---

## 17. Grafana KoreanMate Backend Pod Metrics Verification

The `koreanmate` namespace was selected in the Grafana Kubernetes Namespace (Pods) Dashboard to monitor CPU, memory, and network metrics for the Backend Pod.

Monitoring Targets:

```text
Namespace: koreanmate
Pod: backend-*
```

CPU usage, memory usage, and network receive/transmit metrics for the KoreanMate Backend Pod were successfully displayed.

<img src="./images/evidence/17-grafana-backend-pod-metrics1.png" width="800">

<img src="./images/evidence/17-grafana-backend-pod-metrics2.png" width="800">

<img src="./images/evidence/17-grafana-backend-pod-metrics3.png" width="800">

---

## 18. EKS Cost Cleanup Verification

After completing EKS validation and documentation, EKS-related resources were removed to prevent ongoing infrastructure costs.

Amazon EKS incurs Control Plane costs while the cluster remains provisioned. Additional costs may also arise from Worker Nodes, ALBs, EBS volumes, NAT Gateways, ECR image storage, and CloudWatch Logs.

Therefore, the EKS version was not intended for continuous operation. Instead, it was designed to validate Kubernetes operational capabilities, collect supporting evidence, and remove resources after validation.

Before destroying the infrastructure, the Kubernetes Ingress was deleted to allow the AWS Load Balancer Controller to clean up the associated ALB.

The Backend namespace, Argo CD, and Monitoring Stack were then removed, followed by `terraform destroy`.

After resource cleanup, the following items were verified using the AWS CLI.

---

### 18.1 EKS Cluster Deletion Verification

```bash
aws eks list-clusters --region ap-northeast-2
```

No remaining EKS clusters were found.

```json
{
  "clusters": []
}
```

---

### 18.2 Application Load Balancer Deletion Verification

```bash
aws elbv2 describe-load-balancers \
  --region ap-northeast-2
```

No remaining Application Load Balancers associated with the EKS Ingress were found.

```json
{
  "LoadBalancers": []
}
```

---

### 18.3 Remaining EBS Volume Verification

```bash
aws ec2 describe-volumes \
  --region ap-northeast-2 \
  --filters Name=status,Values=available
```

No remaining EBS volumes in the `available` state were found after resource cleanup.

```json
{
  "Volumes": []
}
```

---

### 18.4 Remaining NAT Gateway Verification

```bash
aws ec2 describe-nat-gateways \
  --region ap-northeast-2 \
  --filter Name=state,Values=available,pending
```

No NAT Gateways in the `available` or `pending` states were found.

```json
{
  "NatGateways": []
}
```

<img src="./images/evidence/20-all-cleanup.png" width="800">

---

### 18.5 ECR Repository Deletion Verification

```bash
aws ecr describe-repositories \
  --region ap-northeast-2
```

The ECR Repository used to store the EKS Backend container image was confirmed to have been deleted.

```json
{
  "repositories": []
}
```

<img src="./images/evidence/20-ecr-repository-deleted.png" width="800">

---

### 18.6 CloudWatch EKS Log Group Deletion Verification

In the Git Bash environment, the `/aws/eks` path may be automatically converted into a Windows file path.

The `MSYS_NO_PATHCONV=1` environment variable was used to prevent automatic path conversion.

```bash
MSYS_NO_PATHCONV=1 aws logs describe-log-groups \
  --region ap-northeast-2 \
  --log-group-name-prefix /aws/eks
```

No remaining EKS-related CloudWatch Log Groups were found.

```json
{
  "logGroups": []
}
```

<img src="./images/evidence/20-cloudwatch-eks-loggroup-cleanup.png" width="800">

---

## 19. Evidence Summary

The following components and operational capabilities were validated in the EKS version.

| Category | Verification |
|---|---|
| EKS Cluster | Worker Node Ready status verified |
| ECR | Backend Docker image push verified |
| CI/CD | GitHub Actions image build and push verified |
| Security | Trivy container image scan verified |
| IAM | AWS Load Balancer Controller IRSA verified |
| IAM | Backend Pod IRSA verified |
| Kubernetes | Backend Deployment and Service verified |
| Ingress | External access through ALB Ingress verified |
| API | Successful requests to `/correction`, `/conversation`, and `/level-test` verified |
| GitOps | Argo CD Application Synced and Healthy status verified |
| Monitoring | Prometheus Targets UP status verified |
| Monitoring | Grafana Backend Pod metrics verified |
| Cost Control | EKS Cluster, ALB, EBS, NAT Gateway, ECR, and CloudWatch Logs cleanup verified |

This validation confirmed that the KoreanMate Backend could operate as a containerized application in the EKS environment, handle external requests through ALB Ingress, and access AWS managed services through IRSA.

In addition, GitHub Actions, Amazon ECR, Trivy, Argo CD, Prometheus, and Grafana were used to validate container image builds, security scanning, GitOps deployment, and Kubernetes observability.

After completing validation and documentation, EKS-related resources were removed to reduce infrastructure costs. The AWS CLI was used to verify that no remaining resources were found within the scope of the cleanup checks.