# KoreanMate EKS Design

> 목적: KoreanMate EKS 버전의 설계 의도, Kubernetes 리소스 구성, 요청 처리 흐름, GitOps 배포 흐름, IRSA 기반 AWS 권한 제어, 관측성/보안/비용 관리
>
> 기준 환경: AWS Seoul Region `ap-northeast-2`, EKS `dev` 환경, Terraform 기반 IaC

---

## 1. Project Overview

KoreanMate EKS 버전은 KoreanMate 백엔드를 컨테이너 기반으로 실행하고, Amazon EKS 위에서 Kubernetes 운영 구조를 검증하기 위한 아키텍처

이 설계의 핵심은 단순히 애플리케이션을 컨테이너로 실행하는 것이 아니라, **EKS 기반 배포**, **ALB Ingress**, **IRSA 권한 분리**, **GitOps**, **컨테이너 이미지 보안 스캔**, **Kubernetes 관측성**을 하나의 운영 흐름으로 구성

주요 기술 구성

| 영역 | 기술 |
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

설계의 목표

| 목표 | 설계 반영 |
|---|---|
| Kubernetes 기반 운영 구조 검증 | EKS Cluster, Managed NodeGroup, Deployment, Service, Ingress 구성 |
| 컨테이너 실행 환경 표준화 | Backend Dockerfile과 ECR Image 기반 배포 |
| 외부 API 접근 제공 | AWS Load Balancer Controller를 통한 ALB Ingress 구성 |
| Pod 단위 AWS 권한 제어 | Backend ServiceAccount와 IRSA Role 연결 |
| 장기 AWS Access Key 제거 | Pod 내부에 Access Key를 저장하지 않고 WebIdentity 기반 임시 자격 증명 사용 |
| 이미지 배포 자동화 | GitHub Actions에서 Docker Build, Trivy Scan, ECR Push 수행 |
| Git 기준 배포 상태 관리 | Argo CD Application으로 Kubernetes manifest 동기화 |
| Kubernetes 관측성 확보 | Prometheus와 Grafana로 Cluster, Namespace, Pod metrics 확인 |
| 비용 통제 | 검증 완료 후 NodeGroup 축소 또는 EKS 리소스 삭제 |

---

## 3. Architecture Overview

<img src="./images/eks-design/eks-architecture-overview.png" width="1000">

전체 아키텍처

| Layer | 구성 요소 | 역할 |
|---|---|---|
| Client Layer | User, React Frontend | 사용자 입력, 로그인, API 요청 전송 |
| Authentication Layer | Amazon Cognito | 로그인 처리, JWT 발급 |
| Load Balancing Layer | Application Load Balancer | 외부 HTTP 요청을 EKS Ingress로 전달 |
| Kubernetes Network Layer | Ingress, Service | ALB 요청을 Backend Pod로 라우팅 |
| Workload Layer | Deployment, Backend Pod | Express 기반 Backend API 실행 |
| AWS Managed Services Layer | DynamoDB, SSM Parameter Store, Bedrock | 데이터 저장, 설정 관리, AI 응답 생성 |
| Container Registry Layer | Amazon ECR | Backend Docker Image 저장 |
| IAM Layer | IRSA, IAM Role | Pod 단위 AWS API 접근 제어 |
| GitOps Layer | Argo CD | Git repository 기준 Kubernetes manifest 동기화 |
| Observability Layer | Prometheus, Grafana | Cluster, Namespace, Pod metrics 수집 및 시각화 |

---

## 4. User Flow

<img src="./images/eks-design/user-flow.png" width="800">

기본 사용자 흐름

1. 사용자는 Home Page에 접속
2. 사용자는 Home Page에서 Login Page로 이동
3. 기존 사용자는 Login Page에서 로그인 후 Dashboard로 이동
4. 신규 사용자는 Signup Page에서 회원가입을 진행
5. 회원가입 후 Confirm Signup Page에서 인증을 완료
6. 인증 완료 후 다시 Login Page로 돌아와 로그인
7. 비밀번호를 잊은 사용자는 Forgot Password Page와 Reset Password Page를 통해 비밀번호를 재설정한 뒤 Login Page로 이동
8. 로그인 성공 후 사용자는 Dashboard로 이동
9. Dashboard는 학습 상태, 일일 AI 사용량, 최근 학습 기록을 확인하는 메인 허브 역할
10. 사용자는 Dashboard 또는 Sidebar에서 Level Test, Correction, Conversation, History, Settings 기능으로 이동
11. 사용자는 인증된 영역에서 Logout을 선택해 세션을 종료

---

## 5. Request Flow

<img src="./images/eks-design/request-flow.png" width="800">

기본 요청 흐름

1. 사용자가 React Frontend에서 로그인 요청
2. Cognito가 JWT를 발급
3. Frontend는 API 요청 시 JWT를 Authorization Header에 포함
4. 요청은 Application Load Balancer로 전달
5. ALB는 Kubernetes Ingress 규칙에 따라 요청을 라우팅
6. Ingress는 Backend Service로 요청을 전달
7. Service는 Backend Pod로 요청을 전달
8. Backend Pod 내부의 Express API Handler가 요청을 받음
9. Handler는 Request Body와 Header를 파싱
10. Request Validation 단계에서 입력값을 검증
11. AI 기능 요청은 Usage Limit Check를 먼저 수행
12. Backend는 SSM Parameter Store에서 관리되는 모델 설정을 사용
13. Backend는 Amazon Bedrock을 호출하여 AI 응답을 생성
14. Backend는 DynamoDB에 학습 기록과 사용량을 저장
15. API Response를 생성하여 Frontend로 반환
16. 사용자는 React Result Display에서 결과를 확인

---

## 6. Kubernetes Resource Design

### 6.1 Namespace

| 항목 | 값 |
|---|---|
| Name | `koreanmate` |
| 역할 | Backend 애플리케이션 리소스 격리 |


### 6.2 ServiceAccount

| 항목 | 값 |
|---|---|
| Name | `backend` |
| Namespace | `koreanmate` |
| 연결 권한 | Backend Pod IRSA Role |
| 역할 | Backend Pod의 AWS 서비스 접근 권한 연결 |

### 6.3 Deployment

| 항목 | 값 |
|---|---|
| Name | `backend` |
| Namespace | `koreanmate` |
| Replicas | `1` |
| Image | ECR `koreanmate-dev-backend:dev` |
| Container Port | `3000` |
| Runtime | Node.js Express |
| Health Endpoint | `/health` |

### 6.4 Service

| 항목 | 값 |
|---|---|
| Name | `backend` |
| Type | `ClusterIP` |
| Port | `80` |
| Target Port | `3000` |
| 역할 | Ingress와 Backend Pod 사이 내부 트래픽 전달 |

### 6.5 Ingress

| 항목 | 값 |
|---|---|
| Controller | AWS Load Balancer Controller |
| Load Balancer | Application Load Balancer |
| Scheme | `internet-facing` |
| Target Type | `ip` |
| Health Check Path | `/health` |
| Backend Service | `backend:80` |

---

## 7. Port and Traffic Design

EKS 버전의 포트 구조

| 구분 | Port | 설명 |
|---|---:|---|
| ALB HTTP | 80 | 외부 API 요청 진입점 |
| Kubernetes Service | 80 | Ingress가 접근하는 Backend Service 포트 |
| Backend Container | 3000 | Express 서버가 Pod 내부에서 사용하는 포트 |
| Backend local port-forward | 8081 → 80 | Service health check 로컬 검증 |
| Argo CD local port-forward | 8082 → 443 | Argo CD UI 접속 |
| Prometheus local port-forward | 9090 → 9090 | Prometheus Targets 확인 |
| Grafana local port-forward | 3002 → 80 | Grafana Dashboard 확인 |

트래픽 경로

```text
ALB :80
  ↓
Kubernetes Ingress
  ↓
Kubernetes Service :80
  ↓
Backend Pod :3000
```

---

## 8. Authentication and Authorization Design

| 항목 | 설계 |
|---|---|
| 로그인 처리 | Amazon Cognito |
| Token | JWT |
| Frontend 요청 | `Authorization: Bearer <JWT>` |
| Backend 처리 | Express Middleware 또는 Handler에서 JWT 기반 사용자 정보 활용 |
| 사용자 식별 | Cognito `sub` 기반 userId |

---

## 9. IRSA and IAM Design

EKS 버전에서는 두 종류의 IRSA Role을 사용

| 대상 | ServiceAccount | IAM Role | 목적 |
|---|---|---|---|
| AWS Load Balancer Controller | `kube-system/aws-load-balancer-controller` | ALB Controller Role | Ingress 기반 ALB, Target Group, Listener 관리 |
| Backend Pod | `koreanmate/backend` | Backend Pod Role | DynamoDB, SSM Parameter Store, Bedrock 접근 |

Backend Pod에 필요한 권한

| AWS 서비스 | 목적 |
|---|---|
| DynamoDB | 학습 기록 저장, 사용량 조회 및 증가 |
| SSM Parameter Store | Bedrock Model ID 등 설정 조회 |
| Amazon Bedrock | AI 응답 생성 |

---

## 10. Container Image and ECR Design

Backend는 Docker Image로 빌드되고 Amazon ECR에 저장

| 항목 | 설계 |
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
Docker Build
  ↓
Trivy Scan
  ↓
GitHub OIDC
  ↓
IAM Deploy Role
  ↓
Amazon ECR Push
```

| 단계 | 역할 |
|---|---|
| Checkout | Source code checkout |
| Configure AWS Credentials | GitHub OIDC 기반 AWS 인증 |
| ECR Login | Amazon ECR 인증 |
| Docker Build | Backend Image 생성 |
| Trivy Scan | Image 취약점 검사 |
| Docker Push | ECR에 `dev` tag Push |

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

| 항목 | 값 |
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

EKS 관측성은 Prometheus와 Grafana를 중심으로 구성

| 도구 | 역할 |
|---|---|
| Prometheus | Kubernetes metrics 수집 |
| Grafana | Cluster, Namespace, Pod metrics 시각화 |
| kube-state-metrics | Kubernetes object 상태 metrics 제공 |
| node-exporter | Node CPU, Memory, Network metrics 제공 |
| kubectl logs | Pod 단위 로그 확인 |
| kubectl describe | Event, Scheduling, Probe, Image Pull 상태 확인 |

확인 대상

| 영역 | 확인 항목 |
|---|---|
| Node | Ready 상태, CPU/Memory 사용량 |
| Namespace | `koreanmate`, `argocd`, `monitoring`, `kube-system` 리소스 사용량 |
| Backend Pod | CPU, Memory, Network receive/transmit |
| Prometheus Targets | Target `UP` 상태 |
| Argo CD | Application `Synced`, `Healthy` 상태 |
| Ingress | ALB DNS 생성, Target Health |

---

## 13. Security Design

EKS 보안 설계는 컨테이너 이미지, AWS 권한, Kubernetes 리소스, 배포 인증으로 나누어 관리

| 계층 | 설계 | 목적 |
|---|---|---|
| Image Security | Trivy Image Scan | 이미지 취약점 확인 |
| Registry Security | ECR | IAM 기반 이미지 저장소 접근 |
| Pod AWS Access | IRSA | Pod 단위 AWS 권한 부여 |
| Controller AWS Access | ALB Controller IRSA | ALB 생성 권한 분리 |
| Runtime Separation | Namespace | 애플리케이션 리소스 격리 |
| ServiceAccount | Backend 전용 ServiceAccount | Backend Pod 권한 범위 제한 |
| CI/CD Auth | GitHub OIDC | 장기 AWS Access Key 제거 |
| GitOps | Argo CD | Git 기준 배포 상태 추적 |

---

## 14. Cost Control Design

### 14.1 Cost Management Strategy

EKS는 Cluster, Worker Node, ALB, EBS, Monitoring Stack이 존재하는 동안 비용이 발생
따라서 dev 환경에서는 검증과 증거 확보가 끝나면 리소스를 축소하거나 삭제하는 전략을 사용

| 비용 항목 | 비용 관리 전략 |
|---|---|
| EKS Control Plane | 검증 완료 후 destroy 대상 |
| Managed NodeGroup | 기본 최소 노드로 시작, 필요 시 일시 확장 |
| ALB | Ingress/API 검증 후 삭제 대상 |
| Monitoring Stack | Grafana/Prometheus 캡처 후 삭제 가능 |
| EBS Volume | destroy 후 잔여 volume 확인 |
| CloudWatch Logs | 불필요한 로그 장기 보관 방지 |
| NAT Gateway | dev 환경에서는 사용 최소화 또는 제외 검토 |

### 14.2 Resource Cleanup Workflow

운영 원칙

```text
1. Backend 기본 검증은 최소 NodeGroup으로 수행
2. Argo CD와 Monitoring 검증 시에만 NodeGroup을 일시 확장
3. Evidence 캡처와 문서화 완료 후 NodeGroup 축소 또는 terraform destroy
4. destroy 후 ALB, EBS, ECR image, CloudWatch Log Group 잔여 리소스 확인
```

### 14.3 Actual AWS Operating Costs

AWS Cost Explorer에서 2026년 6월 10일부터 6월 16일까지 Daily 기준, Service별 비용을 확인
아래 금액은 EKS 검증 기간에 관측된 AWS 전체 비용이며, EKS 단독 비용이 아니라 다른 AWS 서비스 비용도 포함

<img src="./images/eks-design/daily-cost-comparison.png" width="1000" alt="2026년 6월 10~16일 AWS 서비스별 일일 비용">

| 날짜 | AWS 전체 비용 | Amazon EKS 서비스 비용 |
|---|---:|---:|
| 6월 10일 | $0.34 | — |
| 6월 11일 | $3.35 | $2.89 |
| 6월 12일 | $17.27 | $14.40 |
| 6월 13일 | $17.90 | $14.40 |
| 6월 14일 | $14.52 | $11.61 |
| 6월 15일 | $0.31 | — |
| 6월 16일 | $0.30 | — |
| 기간 합계 (Cost Explorer) | $54.00 | $43.30 |

표시 금액은 반올림된 값    
EKS 서비스 비용은 6월 11일부터 14일까지 발생했으며, 15일부터는 표시되지 않음                 
해당 기간 중 AWS 전체 일일 비용이 가장 높았던 날은 6월 13일            

| 서비스 | 6월 13일 비용 |
|---|---:|
| Amazon EKS | $14.40 |
| EC2 Instances | $1.85 |
| VPC | $0.60 |
| Elastic Load Balancing | $0.54 |
| WAF | $0.23 |
| EC2-Other | $0.21 |
| KMS | $0.07 |
| AWS 전체 비용 | $17.90 |

### 14.4 Extended Support Cost Analysis

EKS 비용이 높았던 원인을 확인하기 위해 6월 13일 비용을 Elastic Container Service for Kubernetes로 필터링하고 Usage type별로 분석

<img src="./images/eks-design/eks-usage-type-cost.png" width="1000" alt="2026년 6월 13일 EKS 기본 클러스터 및 확장 지원 비용">

| Usage Type | 실제 비용 | EKS 비용 내 비중 |
|---|---:|---:|
| `APN2-AmazonEKS-Hours:perCluster` | $2.40 | 16.7% |
| `APN2-AmazonEKS-Hours:extendedSupport` | $12.00 | 83.3% |
| 합계 | $14.40 | 100% |

청구 내역을 통해 Extended Support가 높은 EKS 비용의 주요 원인이었음을 확인        
추가 요금만으로 6월 13일 AWS 전체 비용의 약 67.0%($12.00 / $17.90)를 차지     
Extended Support는 EKS Kubernetes 버전이 확장 지원 기간에 해당할 때 적용           

### 14.5 Potential Cost Optimization

향후 EKS 환경을 구축할 때는 Cluster 생성 전에 Kubernetes 버전의 지원 수명주기를 확인하고, Standard Support에 해당하는 버전을 선택하며, 표준 지원 종료 전에 업그레이드 계획을 수립 

| 항목 | 실제 구성 | Standard Support 적용 시 예상 |
|---|---:|---:|
| EKS 기본 클러스터 일일 비용 | $2.40 | $2.40 |
| Extended Support 일일 추가 비용 | $12.00 | $0.00 |
| EKS 서비스 일일 비용 | $14.40 | $2.40 |
| AWS 전체 일일 비용 | $17.90 | $5.90 |
| 30일 환산 전체 비용 | $537.00 | $177.00 |

예상 절감액은 하루 $12.00, 30일 기준 $360.00(관측된 전체 비용의 약 67.0%)   
이는 다른 비용이 동일하다는 가정하에 실제 관측된 추가 요금만 제거한 가상 추정치       
실제 버전 업그레이드를 수행해 검증한 결과가 아니며, 월간 환산 금액도 실제 청구액이 아님   

### 14.6 Architecture Cost Comparison

Serverless 환경은 2026년 6월 17일부터 7월 17일까지 별도로 측정(31일)
총비용은 세금 $0.94를 포함한 $10.32이며, 세금 제외 일일 평균은 $9.38 / 31 = 약 $0.303
상세 분석과 증빙은 [Serverless 설계 문서](../serverless/serverless-design.ko.md#12-cost-optimization-design)를 참고       

| 항목 | Serverless | EKS 검증 환경 |
|---|---:|---:|
| 실제 관측 일일 AWS 비용 | $0.303 (31일 평균, 세금 제외) | $17.90 (6월 13일 전체 비용) |
| 30일 환산 비용 | $9.08 | $537.00 |
| 환경 상태 | 유지 | 종료 |

Serverless 일일 평균은 6월 13일 전체 비용보다 약 98.3% 낮음: `(1 - (9.38 / 31) / 17.90) × 100`
6월 13일 비용의 세금 처리 기준 및 프로젝트별 비용 배분은 별도로 확인되지 않음
측정 기간이 서로 다르므로 동일 워크로드 벤치마크 결과 또는 보장된 절감률로 해석하지 않음     

### 14.7 Infrastructure Decommissioning

Kubernetes 검증과 결과 문서화를 완료한 후 지속적인 인프라 비용 발생을 방지하기 위해 EKS 환경을 종료하고, 트래픽이 적은 포트폴리오 애플리케이션을 위해 Serverless 환경을 유지
Cost Explorer에서는 6월 15~16일 EKS 서비스 비용이 더 이상 표시되지 않았고, AWS 전체 일일 비용은 약 $0.30 수준으로 돌아옴        

## 15. Failure Handling and Runbook Design

EKS 운영 중 발생 가능한 문제는 리소스 계층별

| 장애 상황 | 1차 확인 | 2차 확인 |
|---|---|---|
| Pod Pending | `kubectl get pods -n koreanmate` | Node capacity, Events 확인 |
| CrashLoopBackOff | `kubectl logs` | 환경변수, 앱 실행 포트 확인 |
| ImagePullBackOff | `kubectl describe pod` | ECR image tag, Node ECR 권한 확인 |
| ALB 미생성 | `kubectl describe ingress` | ALB Controller logs, IRSA 권한 확인 |
| 503 응답 | Target Group Health | Service endpoint, Pod readiness 확인 |
| AWS API 접근 실패 | Backend logs | ServiceAccount annotation, IAM Trust Policy 확인 |
| Argo CD OutOfSync | Argo CD UI diff | Git manifest와 Cluster 상태 비교 |
| Prometheus Target DOWN | Prometheus Targets | ServiceMonitor, Pod labels 확인 |

---

## 16. Limitations and Future Improvements

현재 설계는 EKS `dev` 환경 검증 기준이며, 운영 수준으로 확장하려면 다음 개선이 필요

| 항목 | 현재 상태 | 개선 방향 |
|---|---|---|
| HTTPS | ALB HTTP 기반 검증 | ACM 인증서와 Ingress HTTPS 구성 |
| Domain | ALB DNS 직접 사용 | Route 53 도메인 연결 |
| Scaling | Replica 1개 | HPA 구성 |
| Node Scaling | 수동 NodeGroup 조정 | Cluster Autoscaler 또는 Karpenter 검토 |
| Secret 관리 | Deployment env 중심 | External Secrets Operator 또는 Secrets Manager 연동 |
| Logging | `kubectl logs` 중심 | Loki 또는 CloudWatch Container Insights 검토 |
| Release Strategy | Rolling Update 기본 | Blue/Green 또는 Canary 배포 검토 |
| Network Security | 기본 Kubernetes 네트워크 | NetworkPolicy 적용 |
| Cost Cleanup | 수동 destroy | cleanup workflow 또는 IaC 기반 정리 절차 자동화 |
| Environment | dev 중심 | prod 환경 분리 |





