# KoreanMate EKS Runbook

> Purpose: Document diagnostic procedures, root cause analysis, temporary mitigation, and recovery procedures for major incidents that may occur during KoreanMate EKS operations.
>
> Environment: AWS Seoul Region `ap-northeast-2`, EKS `dev` environment, Terraform-based Kubernetes infrastructure.

---

## 1. Runbook Overview

The KoreanMate EKS version is not a replacement for the Serverless version, but an extension designed to validate Kubernetes operational capabilities.

The Backend application is built as a Docker image, stored in Amazon ECR, and deployed as a Backend Pod within the EKS Cluster.

External requests are handled by the ALB provisioned by AWS Load Balancer Controller, based on Kubernetes Ingress and Service configurations.

When an operational issue occurs, investigate the following components in order.

```text
User / API Client
  ↓
ALB Ingress
  ↓
Kubernetes Service
  ↓
Backend Pod
  ↓
IRSA
  ↓
DynamoDB / SSM Parameter Store / Bedrock
  ↓
Prometheus / Grafana / Argo CD
```

### Incident Response Principles

| Principle | Description |
|---|---|
| Impact Assessment | Identify whether the issue originates from the ALB, Kubernetes Service, or Backend Pod |
| Recent Changes | Review recent GitHub Actions executions, Docker image pushes, Argo CD synchronization, and Terraform apply history |
| Kubernetes Status First | Check Kubernetes resources using `kubectl get`, `kubectl describe`, and `kubectl logs` |
| Evidence-Based Analysis | Investigate issues using Pod logs, Events, Argo CD status, and Prometheus/Grafana metrics rather than assumptions |
| Cost Management | Scale down the NodeGroup or destroy EKS resources after validation to prevent ongoing costs |
| Recurrence Prevention | Document root causes, resolution processes, and lessons learned in `troubleshooting.en.md` |

---

## 2. Operational Tools

| Tool | Purpose |
|---|---|
| kubectl | Inspect EKS Cluster, Pod, Service, and Ingress status |
| Terraform | Manage EKS, VPC, NodeGroup, IAM, and IRSA resources |
| GitHub Actions | Automate Backend Docker image builds, Trivy scans, and ECR pushes |
| Amazon ECR | Store Backend Docker images |
| AWS Load Balancer Controller | Provision ALBs based on Kubernetes Ingress resources |
| Argo CD | Synchronize Kubernetes manifests using GitOps |
| Prometheus | Collect Kubernetes metrics |
| Grafana | Visualize Cluster, Namespace, and Pod metrics |
| AWS IAM / IRSA | Control Pod-level AWS permissions |
| AWS CLI | Inspect AWS resources such as EKS, IAM, ECR, and ALB |

---

## 3. Common Incident Investigation Procedures

When an incident occurs, follow the procedures below.

### 3.1 Identify User-Reported Symptoms

| Symptom | Possible Cause |
|---|---|
| ALB address inaccessible | Ingress, ALB, or Controller issue |
| `/health` failure | Backend Pod, Service, or Ingress issue |
| API HTTP 500 | Backend code, environment variables, AWS permissions, or Bedrock invocation issue |
| Pod Pending | Insufficient Node resources or Pod capacity |
| Pod CrashLoopBackOff | Missing environment variables or application startup failure |
| Argo CD OutOfSync | Inconsistency between Git manifests and Cluster state |
| Grafana metrics unavailable | Prometheus targets, ServiceMonitor, or Pod metrics issue |

### 3.2 Review Recent Changes

Check recent Git changes:

```bash
git log --oneline -5
```

Review GitHub Actions:

```text
GitHub Repository
→ Actions
→ EKS Backend Image Build
→ Review recently failed jobs
```

Check Argo CD synchronization status:

```text
Argo CD UI
→ koreanmate-backend
→ Review Sync Status / Health Status
```

Check Terraform changes:

```bash
cd infra/eks/envs/dev
terraform plan
```

### 3.3 Check Basic EKS Status

```bash
aws eks update-kubeconfig \
  --region ap-northeast-2 \
  --name koreanmate-dev-eks-cluster
```

```bash
kubectl get nodes
kubectl get pods -A
```

---

## 4. EKS Cluster / Node Issues

### Symptoms

| Symptom | Possible Cause |
|---|---|
| Node is not Ready | NodeGroup or kubelet issue |
| Pod remains Pending | Insufficient CPU, memory, or Pod capacity |
| Argo CD / Monitoring Pods fail to start | Pod capacity limitations of t3.small instances |
| Unexpected Node count | Terraform NodeGroup configuration mismatch |

### Investigation Procedure

Check Node status:

```bash
kubectl get nodes
```

Inspect Node details:

```bash
kubectl describe nodes
```

Key items to inspect:

```text
Ready
MemoryPressure
DiskPressure
PIDPressure
Allocatable pods
Non-terminated Pods
```

Check Terraform NodeGroup configuration:

```bash
cd infra/eks/envs/dev
terraform plan
```

### Mitigation

If Pod capacity is insufficient, temporarily scale up the NodeGroup.

Example: Argo CD validation

```hcl
node_desired_size = 2
node_min_size     = 1
node_max_size     = 2
```

Example: Prometheus / Grafana validation

```hcl
node_desired_size = 3
node_min_size     = 1
node_max_size     = 3
```

Apply the configuration:

```bash
cd infra/eks/envs/dev
terraform plan
terraform apply
```

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| Nodes Ready | `kubectl get nodes` |
| Pending Pods reduced | `kubectl get pods -A` |
| Argo CD operational | `kubectl get pods -n argocd` |
| Monitoring Stack operational | `kubectl get pods -n monitoring` |

---

## 5. Backend Pod Issues

### Symptoms

| Symptom | Possible Cause |
|---|---|
| Pod CrashLoopBackOff | Missing environment variables or application startup failure |
| Pod ImagePullBackOff | Incorrect ECR image tag or ECR permission issue |
| Pod Pending | Insufficient Node resources or Pod capacity |
| ZodError in logs | Missing required environment variables |
| AWS API invocation failure | IRSA permission issue |

### Investigation Procedure

Check Backend Pod status:

```bash
kubectl get pods -n koreanmate
```

Inspect Pod details:

```bash
kubectl describe pod -n koreanmate <backend-pod-name>
```

Check Backend logs:

```bash
kubectl logs -n koreanmate deployment/backend
```

Check recent logs:

```bash
kubectl logs -n koreanmate deployment/backend --tail=100
```

Check Deployment environment variables:

```bash
kubectl describe deployment backend -n koreanmate
```

### Mitigation

If environment variables are missing, inspect the `env` configuration in `deploy/k8s/backend/deployment.yaml`.

Examples of required environment variables:

```text
NODE_ENV
PORT
AWS_REGION
BEDROCK_MODEL_ID
LEARNING_RECORDS_TABLE_NAME
USAGE_LIMITS_TABLE_NAME
USER_PROFILES_TABLE_NAME
BEDROCK_MODEL_ID_PARAMETER_NAME
```

Reapply the corrected manifests:

```bash
kubectl apply -f deploy/k8s/backend/
kubectl rollout status deployment/backend -n koreanmate
```

Restart the Deployment if required:

```bash
kubectl rollout restart deployment/backend -n koreanmate
```

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| Backend Pod Running | `kubectl get pods -n koreanmate` |
| Server startup confirmed in logs | `kubectl logs` |
| Service health check successful | `curl http://localhost:8081/health` |
| ALB health check successful | `curl http://<ALB_DNS_NAME>/health` |

---

## 6. Backend Service / Internal Connectivity Issues

### Symptoms

| Symptom | Possible Cause |
|---|---|
| Pod is Running but `/health` fails | Service selector issue |
| Port-forwarding fails | Service or Pod endpoint issue |
| Service endpoints unavailable | Pod labels and Service selectors do not match |
| ALB exists but targets are unhealthy | Service targetPort configuration issue |

### Investigation Procedure

Check Service status:

```bash
kubectl get service -n koreanmate
```

Inspect Service details:

```bash
kubectl describe service backend -n koreanmate
```

Check endpoints:

```bash
kubectl get endpoints -n koreanmate
```

Perform an internal health check:

```bash
kubectl port-forward -n koreanmate service/backend 8081:80
```

Run the following command in another terminal:

```bash
curl http://localhost:8081/health
```

### Mitigation

1. Verify that the Service selector matches the Pod labels defined in the Deployment.
2. Verify that the Service `targetPort` matches the Backend container port.
3. Verify that the Backend Pod is in the `Running` state.
4. If endpoints are unavailable due to a selector mismatch, correct the Service selector.

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| Service exists | `kubectl get svc -n koreanmate` |
| Endpoints available | `kubectl get endpoints -n koreanmate` |
| Internal health check successful | `curl http://localhost:8081/health` |

---

## 7. ALB Ingress Issues

### Symptoms

| Symptom | Possible Cause |
|---|---|
| Ingress ADDRESS unavailable | AWS Load Balancer Controller issue |
| ALB DNS inaccessible | ALB provisioning failure or Security Group issue |
| `/health` returns HTTP 503 | Target Group has no available healthy targets |
| Ingress Event errors | Annotation, Subnet, or IAM permission issue |

### Investigation Procedure

Check Ingress status:

```bash
kubectl get ingress -n koreanmate
```

Inspect Ingress details:

```bash
kubectl describe ingress backend -n koreanmate
```

Check AWS Load Balancer Controller status:

```bash
kubectl get pods -n kube-system | grep aws-load-balancer-controller
```

Check Controller logs:

```bash
kubectl logs -n kube-system deployment/aws-load-balancer-controller
```

Perform an ALB health check:

```bash
curl http://<ALB_DNS_NAME>/health
```

### Mitigation

1. Verify that the AWS Load Balancer Controller Pods are in the `Running` state.
2. Check the IRSA annotation on the Controller ServiceAccount.
3. Review Ingress annotations.
4. Verify that Service endpoints are available.
5. Check Target Group health in the AWS Console.

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| Ingress ADDRESS provisioned | `kubectl get ingress -n koreanmate` |
| ALB Controller Running | `kubectl get pods -n kube-system` |
| ALB health check successful | `curl http://<ALB_DNS_NAME>/health` |

---

## 8. IRSA / AWS Permission Issues

### Symptoms

| Symptom | Possible Cause |
|---|---|
| Backend fails to access DynamoDB | Insufficient Backend Pod IRSA permissions |
| Bedrock invocation fails | Missing `bedrock:InvokeModel` permission |
| SSM Parameter retrieval fails | Missing `ssm:GetParameter` permission |
| ALB is not provisioned | AWS Load Balancer Controller IRSA issue |
| AccessDenied error | IAM Policy or Trust Policy issue |

### Investigation Procedure

Check the Backend ServiceAccount:

```bash
kubectl describe serviceaccount backend -n koreanmate
```

Check the AWS Load Balancer Controller ServiceAccount:

```bash
kubectl describe serviceaccount aws-load-balancer-controller -n kube-system
```

Check the Backend Pod IAM Role:

```bash
aws iam get-role \
  --role-name koreanmate-dev-eks-cluster-backend-pod-role
```

Check the ALB Controller IAM Role:

```bash
aws iam get-role \
  --role-name koreanmate-dev-eks-cluster-aws-load-balancer-controller-role
```

### Mitigation

1. Verify that the ServiceAccount contains the `eks.amazonaws.com/role-arn` annotation.
2. Verify that the IAM Role Trust Policy references the correct OIDC provider.
3. Verify that the Trust Policy subject matches the intended Kubernetes ServiceAccount.
4. Verify that the IAM Policy includes the required AWS API permissions.

Expected Backend Pod Trust Policy subject:

```text
system:serviceaccount:koreanmate:backend
```

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| ServiceAccount annotation exists | `kubectl describe serviceaccount` |
| Trust Policy subject matches | `aws iam get-role` |
| Backend API responds successfully | API request through ALB |
| ALB successfully provisioned | `kubectl get ingress` |

---

## 9. Backend API HTTP 500 Issues

### Symptoms

An HTTP 500 response is returned when accessing a Backend API through the ALB address.

APIs to validate:

```text
POST /correction
POST /conversation
POST /level-test
```

### Common Causes

| Cause | Description |
|---|---|
| Missing Environment Variables | Missing table names, Model ID, or other required configuration values |
| Insufficient IRSA Permissions | Failure to access DynamoDB, SSM, or Bedrock |
| Bedrock Invocation Failure | Incorrect Model ID, Region, or IAM permissions |
| DynamoDB Write Failure | Table name, Key Schema, or IAM permission issue |
| Backend Code Error | Exception occurring in the container runtime |

### Investigation Procedure

Check Backend logs:

```bash
kubectl logs -n koreanmate deployment/backend --tail=100
```

Check Pod status:

```bash
kubectl get pods -n koreanmate
```

Check environment variables:

```bash
kubectl describe deployment backend -n koreanmate
```

Test the API through ALB:

```bash
curl -X POST http://<ALB_DNS_NAME>/correction \
  -H "Content-Type: application/json" \
  -d '{
    "text": "나는 어제 학교에 가요.",
    "level": "a2"
  }'
```

### Mitigation

1. Identify the actual error message in the Backend logs.
2. If environment variables are missing, correct the Deployment manifest.
3. If an AccessDenied error occurs, inspect the Backend Pod IRSA Role permissions.
4. If a Bedrock error occurs, verify the Model ID and AWS Region.
5. If a DynamoDB error occurs, verify the table name and Key Schema.

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| API returns HTTP 200 | curl test |
| No relevant errors in Backend logs | `kubectl logs` |
| DynamoDB write successful | Inspect the DynamoDB table |
| Bedrock response returned | Inspect the API response body |

---

## 10. Argo CD Issues

### Symptoms

| Symptom | Possible Cause |
|---|---|
| Argo CD Pod Pending | Insufficient Node Pod capacity |
| Repo Server Error | Missing Secret or ConfigMap |
| Application OutOfSync | Inconsistency between Git manifests and Cluster state |
| Application Degraded | Pod, Service, or Ingress issue |
| UI inaccessible | Interrupted port-forwarding or argocd-server issue |

### Investigation Procedure

Check Argo CD Pod status:

```bash
kubectl get pods -n argocd
```

Check Applications:

```bash
kubectl get applications -n argocd
```

Inspect Application details:

```bash
kubectl describe application koreanmate-backend -n argocd
```

Access the Argo CD UI:

```bash
kubectl port-forward svc/argocd-server -n argocd 8082:443
```

Open the following URL in a browser:

```text
https://localhost:8082
```

### Mitigation

1. Verify that the Argo CD Pods are in the `Running` state.
2. If `CreateContainerConfigError` occurs, check for missing Secrets or ConfigMaps.
3. If Pods remain `Pending`, inspect Node capacity.
4. If the Application is `OutOfSync`, review the GitHub branch, path, and manifest changes.
5. If required, manually synchronize the Application through the Argo CD UI.

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| Argo CD Pods Running | `kubectl get pods -n argocd` |
| Application Synced | Argo CD UI |
| Application Healthy | Argo CD UI |
| Backend Pod operational | `kubectl get pods -n koreanmate` |

---

## 11. Prometheus / Grafana Issues

### Symptoms

| Symptom | Possible Cause |
|---|---|
| Prometheus Pending | Insufficient Node resources or Pod capacity |
| Grafana inaccessible | Interrupted port-forwarding |
| Targets DOWN | Prometheus scrape failure |
| Backend metrics unavailable | Incorrect Namespace/Pod selection or metrics collection issue |
| Dashboard data unavailable | Prometheus datasource issue |

### Investigation Procedure

Check Monitoring Pod status:

```bash
kubectl get pods -n monitoring
```

Access Prometheus Targets:

```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```

Open the following URL in a browser:

```text
http://localhost:9090/targets
```

Access Grafana:

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3002:80
```

Open the following URL in a browser:

```text
http://localhost:3002
```

Retrieve the Grafana administrator password:

```bash
kubectl get secret -n monitoring monitoring-grafana \
  -o jsonpath="{.data.admin-password}" | base64 -d
```

### Mitigation

1. Verify that all Monitoring Pods are in the `Running` state.
2. If the Prometheus Server remains `Pending`, inspect Events using `kubectl describe pod`.
3. If Node resources or Pod capacity are insufficient, temporarily scale up the NodeGroup.
4. If Grafana is inaccessible, verify that port-forwarding is active.
5. Verify that the scrape targets are in the `UP` state on the Prometheus Targets page.

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| Monitoring Pods Running | `kubectl get pods -n monitoring` |
| Prometheus Targets UP | `/targets` page |
| Grafana accessible | `http://localhost:3002` |
| Backend metrics available | Kubernetes Namespace (Pods) Dashboard |

---

## 12. GitHub Actions / ECR Issues

### Symptoms

| Symptom | Possible Cause |
|---|---|
| Image build failure | Dockerfile or TypeScript build issue |
| Trivy scan failure | Image vulnerabilities or scan configuration issue |
| ECR push failure | GitHub OIDC, IAM permissions, or ECR authentication issue |
| EKS uses an outdated image | Unchanged image tag or image pull policy issue |

### Investigation Procedure

Review GitHub Actions:

```text
GitHub Repository
→ Actions
→ EKS Backend Image Build
→ Review failed step logs
```

Check the ECR image:

```bash
aws ecr describe-images \
  --repository-name koreanmate-dev-backend \
  --region ap-northeast-2 \
  --image-ids imageTag=dev
```

Check the image referenced by the current Deployment:

```bash
kubectl get deployment backend -n koreanmate \
  -o jsonpath="{.spec.template.spec.containers[0].image}"
```

### Mitigation

1. Identify the failed GitHub Actions step.
2. If Docker build fails, reproduce the issue in the local Docker environment.
3. If ECR push fails, inspect the ECR permissions assigned to the GitHub OIDC Role.
4. If the image has been updated but the Pod still uses an outdated image, verify the image pull policy and restart the Deployment.

```bash
kubectl rollout restart deployment/backend -n koreanmate
```

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| GitHub Actions successful | GitHub Actions page |
| ECR image digest available | `aws ecr describe-images` |
| Backend Pod Running | `kubectl get pods -n koreanmate` |
| API responds successfully | curl test |

---

## 13. Cost Increase Management

### Symptoms

AWS costs increase more rapidly than expected during or after EKS resource validation.

| Cost Component | Possible Cause |
|---|---|
| EKS Control Plane | Ongoing charges while the cluster remains provisioned |
| Worker Nodes | EC2 NodeGroup costs |
| ALB | Charges for the ALB provisioned through Ingress |
| EBS Volumes | Storage costs associated with Nodes or Monitoring resources |
| CloudWatch Logs | Log storage costs |
| Prometheus / Grafana | Additional Worker Node capacity required for Monitoring Pods |
| NAT Gateway | Ongoing charges when provisioned |

### Investigation Procedure

Check current Nodes:

```bash
kubectl get nodes
```

Check all Pods:

```bash
kubectl get pods -A
```

Inspect Terraform-managed resources:

```bash
cd infra/eks/envs/dev
terraform state list
```

Review AWS Cost Explorer:

```text
AWS Console
→ Billing and Cost Management
→ Cost Explorer
→ Review costs by AWS service
```

### Mitigation

After validation is complete, remove the Helm-managed Monitoring Stack.

```bash
helm uninstall monitoring -n monitoring
```

Remove Argo CD:

```bash
kubectl delete namespace argocd
```

Remove the Monitoring Namespace:

```bash
kubectl delete namespace monitoring
```

Remove the Backend Application:

```bash
kubectl delete -f deploy/k8s/backend/
```

Destroy the EKS infrastructure:

```bash
cd infra/eks/envs/dev
terraform destroy
```

### Recovery Criteria

| Criteria | Verification Method |
|---|---|
| EKS Cluster deleted | `aws eks list-clusters` |
| ALB deleted | `aws elbv2 describe-load-balancers` |
| No unnecessary EBS volumes | `aws ec2 describe-volumes` |
| Ongoing infrastructure charges reduced | AWS Cost Explorer |

---

## 14. Emergency Recovery Checklist

When an operational incident occurs, quickly verify the following items.

- [ ] Verify that the kubectl context points to `koreanmate-dev-eks-cluster`
- [ ] Verify that EKS Nodes are in the `Ready` state
- [ ] Verify that the Backend Pod is in the `Running` state
- [ ] Check Backend Pod logs for errors
- [ ] Verify that Service endpoints are available
- [ ] Verify that the ALB DNS address has been provisioned for the Ingress
- [ ] Verify the ALB `/health` response
- [ ] Check the AWS Load Balancer Controller status
- [ ] Verify the Backend ServiceAccount IRSA annotation
- [ ] Verify that the Argo CD Application is `Synced` and `Healthy`
- [ ] Verify that Prometheus Targets are `UP`
- [ ] Verify Backend Pod metrics in Grafana
- [ ] Check for recent GitHub Actions image build failures