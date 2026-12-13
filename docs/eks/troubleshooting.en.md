# KoreanMate EKS - Troubleshooting Notes

> Documentation Structure: Problem → Troubleshooting Attempts → Comparison → Lessons Learned
>
> Environment: AWS Seoul Region `ap-northeast-2`, EKS `dev` environment, Terraform-based IaC.

---

# 1. Missing `BEDROCK_MODEL_ID` Environment Variable During Backend Pod Startup

## Problem

After deploying the Backend Deployment to EKS, the container failed to start, and a `ZodError` was identified in the Pod logs.

```bash
kubectl logs -n koreanmate deployment/backend
```

Representative error:

```text
ZodError: [
  {
    "expected": "string",
    "code": "invalid_type",
    "path": [
      "BEDROCK_MODEL_ID"
    ],
    "message": "Invalid input: expected string, received undefined"
  }
]
```

Since a screenshot of the error was not captured, the actual error message was documented in text format.

The root cause was that the `BEDROCK_MODEL_ID` environment variable was not defined in the Kubernetes Deployment manifest.

The local Docker environment used a `.env` file, but this file was not automatically injected into the EKS Pod.

Therefore, environment variables required by the container runtime must be explicitly defined in `deployment.yaml` or injected through a ConfigMap or Secret.

## Troubleshooting Attempts

### Attempt 1. Check Pod Logs

First, the Backend Pod logs were inspected to determine why the container failed to start.

```bash
kubectl logs -n koreanmate deployment/backend
```

The logs indicated that the issue was not related to AWS permissions or image pulling, but to environment variable validation during application startup.

### Attempt 2. Check the Deployment Manifest Environment Variables

The `env` configuration in `deploy/k8s/backend/deployment.yaml` was reviewed.

Environment variables defined in the manifest:

```text
NODE_ENV
PORT
AWS_REGION
LEARNING_RECORDS_TABLE_NAME
USAGE_LIMITS_TABLE_NAME
USER_PROFILES_TABLE_NAME
BEDROCK_MODEL_ID_PARAMETER_NAME
```

However, the required `BEDROCK_MODEL_ID` environment variable was missing.

### Attempt 3. Add the `BEDROCK_MODEL_ID` Environment Variable

The Bedrock Model ID was explicitly added to `deployment.yaml`.

```yaml
- name: BEDROCK_MODEL_ID
  value: "anthropic.claude-3-haiku-20240307-v1:0"
```

After updating the manifest, the Deployment was reapplied.

```bash
kubectl apply -f deploy/k8s/backend/deployment.yaml
kubectl rollout status deployment/backend -n koreanmate
```

### Attempt 4. Verify the Service Health Check

After the Pod started successfully, the `/health` endpoint was verified through the Kubernetes Service.

<img src="./images/troubleshooting/backend-service-health-success.png" width="800">

## Comparison

| Item | Before Resolution | After Resolution |
|---|---|---|
| Environment Variable Management | Dependent on the local `.env` file | Explicitly defined in Kubernetes Deployment env |
| Pod Status | Container startup failure | Running |
| Logs | `BEDROCK_MODEL_ID` undefined | Server running |
| Service Health Check | Unavailable | `/health` responds successfully |
| Operational Understanding | Differences between local and EKS environments were unclear | Improved understanding of container runtime environment variable management |

## Lessons Learned

Local Docker containers and Kubernetes Pods use different mechanisms for environment variable injection.

```text
Local Docker
→ Environment variables can be provided through --env-file
  or application-level .env loading

Kubernetes
→ Environment variables must be explicitly injected through
  Deployment env, ConfigMap, or Secret
```

When a `CrashLoopBackOff` or container startup failure occurs, the following investigation sequence is useful.

```text
1. kubectl get pods
2. kubectl logs
3. kubectl describe pod
4. Check Deployment env, command, and image configuration
```

This issue was not caused by Kubernetes itself, but by a missing application environment variable in the Deployment manifest.

---

# 2. GitHub Actions OIDC / ECR Permission Issues

## Problem

Two permission issues occurred while configuring a GitHub Actions workflow to build the EKS Backend Docker image and push it to Amazon ECR.

The first issue was that GitHub Actions failed to assume the AWS IAM Role through OIDC.

The following error occurred during the `Configure AWS credentials` step.

<img src="./images/troubleshooting/github-actions-oidc-assume-role-failed.png" width="800">

The second issue occurred after the OIDC Role assumption succeeded, but the workflow failed during ECR login because of insufficient permissions.

The following error occurred during the `Login to Amazon ECR` step.

<img src="./images/troubleshooting/github-actions-ecr-login-permission-denied.png" width="800">

## Root Causes

### Cause 1. GitHub OIDC Trust Policy Condition Mismatch

For GitHub Actions to assume an AWS IAM Role through OIDC, the IAM Role Trust Policy must allow the corresponding GitHub repository and branch conditions.

Since the EKS project was developed on the `eks` branch, a Trust Policy that only allowed the `main` branch resulted in the following error.

```text
Not authorized to perform sts:AssumeRoleWithWebIdentity
```

The root cause was not the GitHub Actions workflow itself, but a mismatch between the IAM Role Trust Policy conditions and the branch executing the workflow.

### Cause 2. Insufficient IAM Permissions for ECR Push

Even after the OIDC Role assumption succeeds, ECR login fails if the assumed IAM Role does not have the required ECR permissions.

In particular, `aws-actions/amazon-ecr-login` requires the following permission to obtain an ECR authorization token.

```text
ecr:GetAuthorizationToken
```

The following ECR permissions are also required to push Docker images.

```text
ecr:BatchCheckLayerAvailability
ecr:InitiateLayerUpload
ecr:UploadLayerPart
ecr:CompleteLayerUpload
ecr:PutImage
```

## Troubleshooting Attempts

### Attempt 1. Check GitHub Checks Results

Before correcting the permissions, some jobs failed in the PR checks.

<img src="./images/troubleshooting/github-pr-checks-failed.png" width="800">

The workflow was subsequently corrected to allow the EKS Backend Image Build workflow to execute successfully.

### Attempt 2. Check GitHub Actions Logs

First, the workflow logs were reviewed to identify the failed step.

```text
Configure AWS credentials
```

Since the failure occurred during this step, the issue was identified as an AWS authentication problem rather than a Docker build or ECR push problem.

### Attempt 3. Check the IAM Role Trust Policy

The Trust Policy of the IAM Role used by GitHub Actions was reviewed.

Verification criteria:

```text
1. Is the GitHub OIDC Provider configured?
2. Does the repository condition match the current repository?
3. Does the branch condition match the current working branch?
4. Is the sts:AssumeRoleWithWebIdentity action allowed?
```

Since the EKS project was developed on the `eks` branch, the Trust Policy was updated to allow the `eks` branch.

### Attempt 4. Retry OIDC Authentication

After updating the Trust Policy, the GitHub Actions workflow was executed again.

The `Configure AWS credentials` step succeeded, but a new permission error occurred during the `Login to Amazon ECR` step.

```text
not authorized to perform: ecr:GetAuthorizationToken
```

At this point, the two issues were identified separately.

The first issue was the failure to assume the IAM Role, while the second issue was insufficient ECR permissions assigned to the assumed Role.

### Attempt 5. Add ECR Permissions to the GitHub Actions Role

The required ECR permissions were added to the GitHub Actions IAM Role to allow ECR login and Docker image pushes.

Required permissions:

```text
ecr:GetAuthorizationToken
ecr:BatchCheckLayerAvailability
ecr:InitiateLayerUpload
ecr:UploadLayerPart
ecr:CompleteLayerUpload
ecr:PutImage
```

After updating the IAM permissions, the workflow was executed again.

## Comparison

| Item | Before Resolution | After Resolution |
|---|---|---|
| OIDC Role Assumption | Failed | Successful |
| AWS Authentication | Unable to assume the IAM Role | Temporary credentials issued through GitHub OIDC |
| ECR Login | Missing `ecr:GetAuthorizationToken` permission | ECR login successful |
| Docker Image Push | Unavailable | ECR push successful |
| Deployment Security | Risk of relying on long-term Access Keys as an alternative | OIDC-based temporary credentials |
| CI/CD Traceability | Failed jobs identified through PR checks | Traceable from failed job to failed step and IAM root cause |

## Lessons Learned

When using AWS OIDC with GitHub Actions, two separate permission layers must be considered.

```text
1. Trust Policy
   → Can GitHub Actions assume the IAM Role?

2. Permission Policy
   → Can the assumed Role perform the required AWS operations?
```

In this case, `sts:AssumeRoleWithWebIdentity` initially failed because of a Trust Policy issue.

After resolving the Trust Policy issue, `ecr:GetAuthorizationToken` failed because of a Permission Policy issue.

Therefore, the following investigation sequence is useful when troubleshooting GitHub Actions AWS authentication issues.

```text
1. Verify that id-token: write is included in workflow permissions.
2. Check the role-to-assume value in configure-aws-credentials.
3. Check repository and branch conditions in the IAM Role Trust Policy.
4. After successful Role assumption, verify the required AWS service permissions.
5. Identify root causes based on the failed step in GitHub Actions logs.
```

This issue demonstrated that OIDC authentication and AWS service access permissions are separate concerns and must be investigated independently.

---

# 3. Missing `argocd-redis` Secret During Argo CD Installation

## Problem

After installing Argo CD in the EKS Cluster, some Pods failed to start successfully.

```bash
kubectl get pods -n argocd -w
```

Multiple issues were identified in the initial state.

<img src="./images/troubleshooting/argocd-install-initial-error.png" width="800">

Two separate issues appeared simultaneously.

```text
1. CreateContainerConfigError in argocd-repo-server
   → Missing argocd-redis Secret

2. Pending status in some Argo CD Pods
   → Insufficient Pod capacity on the t3.small node
```

This section focuses on the missing `argocd-redis` Secret that caused the `CreateContainerConfigError` in `argocd-repo-server`.

The `Pending` issue caused by insufficient Pod capacity is documented separately in the next section.

The following error was identified when inspecting the `argocd-repo-server` Pod.

```bash
kubectl describe pod -n argocd -l app.kubernetes.io/name=argocd-repo-server
```

Error message:

```text
Error: secret "argocd-redis" not found
```

Since a screenshot of the `kubectl describe pod` output was not captured, the key error message identified in the Events section was documented in text format.

## Troubleshooting Attempts

### Attempt 1. Check Argo CD Pod Status

First, the status of all Argo CD Pods was checked.

```bash
kubectl get pods -n argocd
```

In the initial state, `argocd-repo-server` was in the `CreateContainerConfigError` state, while `argocd-dex-server` was in the `Error` or `CrashLoopBackOff` state.

Some Pods were also in the `Pending` state. However, this was identified as a separate issue related to insufficient Node Pod capacity.

Therefore, the investigation initially focused on the cause of `CreateContainerConfigError`.

### Attempt 2. Inspect the Repo Server Pod

```bash
kubectl describe pod -n argocd -l app.kubernetes.io/name=argocd-repo-server
```

The following error was identified in the Events section.

```text
Error: secret "argocd-redis" not found
```

The Repo Server was configured to retrieve Redis authentication information from the `argocd-redis` Secret, but the required Secret did not exist.

### Attempt 3. Manually Create the `argocd-redis` Secret

The missing Redis Secret was created.

```bash
kubectl -n argocd create secret generic argocd-redis \
  --from-literal=auth="$(openssl rand -base64 32)"
```

Creation result:

```text
secret/argocd-redis created
```

### Attempt 4. Restart the Related Argo CD Components

After creating the Secret, the related Argo CD components were restarted to reference the newly created Secret.

```bash
kubectl rollout restart deployment -n argocd argocd-repo-server
kubectl rollout restart deployment -n argocd argocd-dex-server
kubectl rollout restart deployment -n argocd argocd-server
kubectl rollout restart deployment -n argocd argocd-redis
kubectl rollout restart statefulset -n argocd argocd-application-controller
```

The Pod status was checked again.

```bash
kubectl get pods -n argocd
```

## Comparison

| Attempt | Result | Assessment |
|---|---|---|
| Check Pod status | Identified `CreateContainerConfigError`, `CrashLoopBackOff`, and `Pending` states | Separate root cause analysis required |
| Inspect `kubectl describe pod` | Identified the missing `argocd-redis` Secret | Root cause of the Secret issue identified |
| Manually create the Secret | Created the Redis authentication Secret | Resolution identified |
| Restart Argo CD components | Applied the newly created Secret | Missing Secret issue resolved |

## Verification Results

After creating the `argocd-redis` Secret and restarting the related Pods, the `CreateContainerConfigError` caused by the missing Secret was resolved.

After resolving the additional Pod capacity issue, all Argo CD components were confirmed to be in the `Running` state.

```bash
kubectl get pods -n argocd
```

<img src="./images/troubleshooting/argocd-pods-running.png" width="800">

The `koreanmate-backend` Application was subsequently confirmed to be in the `Synced` and `Healthy` states in the Argo CD UI.

<img src="./images/troubleshooting/argocd-application-synced-healthy.png" width="800">

## Lessons Learned

`CreateContainerConfigError` can occur before the application starts inside the container, particularly when required Kubernetes resources are missing.

If a referenced Secret or ConfigMap is missing, the container may fail to start before application logs become available.

Investigation sequence:

```text
1. kubectl get pods
2. kubectl describe pod
3. Check Events for Secret, ConfigMap, or volume mount errors.
4. Create or restore the missing resources.
5. Restart the Deployment or StatefulSet if required.
```

In this case, the Events section of `kubectl describe pod` provided more useful diagnostic information than Pod logs.

This issue also demonstrated that multiple symptoms can appear simultaneously in the same `kubectl get pods` output.

Therefore, `CreateContainerConfigError` and `Pending` should not automatically be treated as having the same root cause. Each symptom must be investigated independently.

---

# 4. Insufficient Pod Capacity on EKS t3.small Nodes

## Problem

During the installation of Argo CD and the Monitoring Stack in the EKS Cluster, some Pods remained in the `Pending` state.

Initially, insufficient CPU or memory was suspected. However, after inspecting the Node status, the root cause was identified as the maximum number of Pods that could be scheduled on a single node.

```bash
kubectl describe nodes
```

The following information was identified in the single-node environment.

```text
Capacity:
  pods: 11

Allocatable:
  pods: 11

Non-terminated Pods: 11 in total
```

The available Pod capacity of the single `t3.small` node had already been exhausted.

As a result, some Argo CD Pods remained in the `Pending` state.

Additional Pod capacity was also required for the subsequent installation of the Prometheus and Grafana Monitoring Stack.

## Troubleshooting Attempts

### Attempt 1. Check Argo CD Pending Pods

After installing Argo CD, some Pods were identified in the `Pending` state.

```bash
kubectl get pods -n argocd
```

Observed Pod status:

```text
argocd-application-controller-0   Pending
argocd-redis                     Pending
argocd-server                    Pending
```

Based on the Pod status alone, it was difficult to determine whether the issue was caused by insufficient CPU, memory, or Pod capacity.

### Attempt 2. Check Node Resources and Pod Capacity

The Node status was inspected to determine whether CPU or memory resources were insufficient.

```bash
kubectl describe nodes
```

The `MemoryPressure`, `DiskPressure`, and `PIDPressure` conditions were all `False`, and the Node was in the `Ready` state.

However, the number of Non-terminated Pods was 11, which matched the Node's Allocatable Pod capacity of 11.

Therefore, exhausted Pod capacity was identified as the limiting factor rather than CPU or memory resources.

### Attempt 3. Temporarily Increase the NodeGroup Desired Size

To validate Argo CD and the Monitoring Stack, the EKS Managed NodeGroup size was temporarily increased in `terraform.tfvars`.

Initial configuration:

```hcl
node_desired_size = 1
node_min_size     = 1
node_max_size     = 1
```

Updated configuration:

```hcl
node_desired_size = 3
node_min_size     = 1
node_max_size     = 3
```

The updated Terraform configuration was applied.

```bash
cd infra/eks/envs/dev

terraform plan
terraform apply
```

### Attempt 4. Verify Additional Worker Nodes

After scaling up the NodeGroup, the number of Worker Nodes was checked.

```bash
kubectl get nodes
```

All three Worker Nodes were confirmed to be in the `Ready` state.

<img src="./images/troubleshooting/eks-nodegroup-scaled-to-3.png" width="800">

### Attempt 5. Verify Monitoring Stack Pod Status

After configuring Argo CD, the Prometheus and Grafana Monitoring Stack was installed.

The Monitoring Stack creates multiple Pods, including Prometheus, Grafana, Alertmanager, kube-state-metrics, and node-exporter.

In particular, node-exporter runs as a DaemonSet, with a Pod running on each eligible node. As the number of Nodes and Add-ons increases, the total number of Pods also increases.

```bash
kubectl get pods -n monitoring
```

All Monitoring Stack Pods were confirmed to be in the `Running` state.

<img src="./images/troubleshooting/monitoring-pods-running.png" width="800">

## Comparison

| Item | Single Node | Three Nodes |
|---|---|---|
| Instance Type | t3.small | t3.small x 3 |
| Total Pod Capacity | 11 Pods | Approximately 33 Pods |
| Argo CD Pods | Some Pods remained Pending | Running |
| Monitoring Stack | Potentially insufficient Pod capacity during installation | Prometheus and Grafana Running |
| Infrastructure Cost | Lower | Increased |
| Purpose | Basic Backend validation | Temporary scaling for GitOps and Monitoring validation |

## Lessons Learned

When using small instance types in Amazon EKS, both CPU and memory resources and the maximum Pod capacity per node must be considered.

The total number of Pods can increase rapidly when the following components are deployed together.

```text
kube-system default Pods
AWS Load Balancer Controller
Backend Application Pod
Argo CD components
Prometheus / Grafana stack
node-exporter DaemonSet
```

A small NodeGroup may be sufficient for initial Backend deployment validation.

However, installing Argo CD and the Monitoring Stack significantly increases Pod capacity requirements.

Since cost management is important in a personal portfolio environment, the following strategy was adopted.

```text
1. Validate the basic Backend deployment using the minimum NodeGroup capacity.
2. Temporarily scale up the NodeGroup when validating Argo CD and monitoring.
3. Scale down the NodeGroup or destroy EKS resources after evidence collection and documentation.
```

This issue demonstrated that EKS operations require consideration of not only CPU and memory resources, but also Pod capacity, DaemonSet workloads, and Add-on Pod counts.

---

# Summary

During the implementation of the KoreanMate EKS version, the following issues were investigated and resolved.

- Missing Backend Pod environment variables
- GitHub Actions OIDC and ECR permission issues
- Missing Argo CD Redis Secret
- Insufficient Pod capacity on t3.small nodes

These issues were documented not simply as error resolutions, but as operational lessons related to Kubernetes environment variable management, GitHub Actions OIDC authentication, ECR permission design, Kubernetes Secret references, and EKS Node scheduling limitations.