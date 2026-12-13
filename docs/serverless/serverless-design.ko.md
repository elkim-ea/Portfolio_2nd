# KoreanMate Serverless Design

> 목적: KoreanMate Serverless 버전의 설계 의도, AWS 리소스 구성, 요청 처리 흐름, 보안/관측성/비용 최적화 
>
> 기준 환경: AWS Seoul Region `ap-northeast-2`, `dev` 환경, Terraform 기반 IaC

---

## 1. Project Overview

KoreanMate는 한국어 학습자를 위한 AI 기반 학습 보조 서비스
사용자는 글쓰기 교정, 상황별 회화 생성, 레벨 테스트 기능을 사용할 수 있고, 결과는 학습 기록으로 저장

이 프로젝트는 단순 기능 구현보다 **Serverless 기반 운영 설계**, **비용 제어**, **인증/보안**, **관측성**, **CI/CD 자동화**를 보여주는 것을 목표

주요 기술 구성

| 영역 | 기술 |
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
| Cost | AWS Budgets, Usage Limit |
| IaC / CI/CD | Terraform, GitHub Actions |
| Alerting | SNS Email Notification |

---

## 2. Design Goals

프로젝트의 설계 목표

| 목표 | 설계 반영 |
|---|---|
| 낮은 운영 부담 | 서버 관리가 필요 없는 Serverless 구조 선택 |
| 비용 최적화 | S3/CloudFront, Lambda, DynamoDB On-demand, 사용량 제한, Budgets 적용 |
| 인증 기반 사용자 분리 | Cognito JWT의 `sub` 값을 userId로 사용 |
| AI 호출 비용 제어 | Bedrock 호출 전 사용량 제한 확인 |
| 보안 강화 | WAF, JWT Authorizer, IAM, KMS, S3 OAC 적용 |
| 운영 가시성 확보 | CloudWatch Alarm, X-Ray, Grafana Cloud 구성 |
| 장애 알림 | CloudWatch Alarm과 SNS Email Notification 연동 |
| 감사 추적 | CloudTrail로 AWS API 호출 이력 저장 |
| 안전한 배포 | GitHub Actions에서 CI와 Deploy Pipeline 분리 |
| 배포 인증 보안 | GitHub OIDC와 IAM Deploy Role로 장기 AWS Access Key 제거 |

---

## 3. Architecture Overview

<img src="./images/serverless-design/architecture-overview.png" width="1000">

전체 아키텍처

| Layer | 구성 요소 | 역할 |
|---|---|---|
| Frontend Layer | S3, CloudFront | React/Vite 정적 파일 배포 |
| Authentication Layer | Cognito | 회원가입, 로그인, JWT 발급 |
| API Layer | API Gateway HTTP API | API 진입점, JWT 검증 |
| Compute Layer | Lambda | 기능별 백엔드 로직 실행 |
| AI Layer | Bedrock | 교정, 회화, 레벨 테스트 응답 생성 |
| Data Layer | DynamoDB | 학습 기록, 사용량, 프로필 저장 |
| Observability / Alerting / Audit Layer | CloudWatch, X-Ray, Grafana, CloudTrail, SNS Email | 로그, 지표, 추적, 알림, 감사 |
| Security / Config / Cost Layer | IAM, KMS, SSM, Budgets, WAF | 권한, 암호화, 설정, 비용 제어 |

---

## 4. User Flow

<img src="./images/serverless-design/user flow.png" width="800">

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

<img src="./images/serverless-design/api flow.png" width="800">

기본 요청 흐름

1. 사용자가 React Frontend에서 로그인
2. Cognito가 JWT를 발급
3. Frontend는 API 요청 시 JWT를 Authorization Header에 포함
4. API Gateway JWT Authorizer가 토큰을 검증
5. 검증된 요청만 Lambda로 전달
6. Lambda Handler는 요청 Body를 파싱하고 입력값을 검증
7. Lambda는 Cognito `sub` 값을 userId로 사용
8. AI 기능 요청은 Bedrock 호출 전 사용량 제한을 확인
9. 한도 내 요청만 Bedrock을 호출
10. 결과와 사용량 데이터는 DynamoDB에 저장
11. API 응답이 Frontend로 반환
12. 사용자는 결과 화면에서 AI 응답을 확인

---

## 6. Authentication Design

사용자 인증은 Amazon Cognito User Pool을 사용

| 항목 | 설계 |
|---|---|
| 로그인 식별자 | Email |
| Token | Access Token, ID Token, Refresh Token |
| API 인증 | API Gateway JWT Authorizer |
| 사용자 식별 | Cognito JWT claims의 `sub` |
| User Pool Client | SPA 사용을 위해 Client Secret 미사용 |

---

## 7. API Processing Flow

백엔드는 기능 단위 Lambda로 분리

| API | Method | Lambda | 역할 |
|---|---|---|---|
| `/correction` | POST | correction | 한국어 글쓰기 교정 |
| `/conversation` | POST | conversation | 상황별 회화 생성 |
| `/level-test` | POST | level-test | 한국어 레벨 테스트 |
| `/profile` | GET / PUT | profile | 사용자 프로필 조회/수정 |
| `/history` | GET | history | 학습 기록 조회 |
| `/usage` | GET | usage | 오늘 사용량 조회 |

Lambda 내부 흐름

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

DynamoDB는 세 개의 테이블로 분리

| 테이블 | PK | SK | 역할 |
|---|---|---|---|
| LearningRecords | userId | recordId | 학습 기록 저장 |
| UsageLimits | userId | usageDate | 일일 사용량 제한 |
| UserProfiles | userId | 없음 | 사용자 프로필 저장 |

LearningRecords의 `recordId`는 생성 시각, 기능 타입, UUID를 조합하여 생성

```text
{createdAt}#{type}#{uuid}
```

---

## 9. CI/CD Design

<img src="./images/serverless-design/cicd flow.png" width="800">

GitHub Actions는 CI Pipeline과 Deploy Pipeline으로 분리

| Pipeline | Trigger | 주요 작업 |
|---|---|---|
| CI Pipeline | Pull Request, workflow_dispatch | Backend Typecheck & Build, Frontend Build, Terraform fmt/validate, Trivy FS & IaC Scan |
| Deploy Pipeline | workflow_dispatch | Backend Package, Frontend Build, Configure AWS Credentials with OIDC, Terraform Plan/Apply, S3 Sync, CloudFront Invalidation |

Deploy Pipeline의 인증 흐름

```text
GitHub Actions Deploy Pipeline
  ↓ OIDC Token 요청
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

| 계층 | 구성 | 목적 |
|---|---|---|
| Edge Security | WAF | 일반 웹 공격 패턴, 과도한 요청 필터링 |
| Auth | Cognito | 사용자 인증 |
| API Authorization | JWT Authorizer | 인증된 요청만 Lambda 호출 |
| IAM | Lambda Execution Role | DynamoDB, Bedrock, X-Ray 접근 제어 |
| Encryption | KMS | Lambda 환경변수 암호화 |
| Storage Security | S3 Public Access Block, OAC | S3 직접 공개 차단 |
| CI/CD Security | GitHub OIDC, IAM Deploy Role | GitHub Actions 배포 시 임시 자격 증명 사용 |
| Audit | CloudTrail | AWS API 호출 이력 기록 |

| KMS Key | 사용 대상 | 목적 |
|---|---|---|
| Lambda Environment KMS Key | Lambda 환경변수 | 애플리케이션 실행 시 필요한 환경변수 암호화 |
| CloudTrail KMS Key | CloudTrail 로그 파일 | AWS API 감사 로그 암호화 및 무결성 보호 |

---

## 11. Observability and Audit Design

CloudWatch, X-Ray, Grafana Cloud, CloudTrail은 역할을 분리하여 사용

| 도구 | 역할 |
|---|---|
| CloudWatch Logs | Lambda, API Gateway 로그 저장 |
| CloudWatch Alarms | Lambda Error, Duration, API Gateway 5XX 감지 |
| Amazon SNS | CloudWatch Alarm 발생 시 이메일 알림 전송 |
| X-Ray | Lambda 호출 흐름 추적 |
| Grafana Cloud | CloudWatch 메트릭과 로그 시각화 |
| CloudTrail | AWS API 호출 이력 감사 |

---

## 12. Cost Optimization Design

### 12.1 Cost Optimization Strategy

비용 최적화는 인프라 선택과 애플리케이션 로직 양쪽에서 반영

| 영역 | 비용 최적화 방식 |
|---|---|
| Frontend | S3 + CloudFront로 정적 호스팅 |
| Compute | Lambda로 요청 시에만 실행 |
| Data | DynamoDB PAY_PER_REQUEST |
| Usage Data | UsageLimits TTL 적용 |
| AI Cost | Bedrock 호출 전 사용량 제한 |
| Logs | CloudWatch Log Retention 14일 |
| Trail Logs | CloudTrail S3 Lifecycle 180일 |
| Budget | 월 $10 기준 Budgets 알림 |

### 12.2 Actual AWS Operating Costs

AWS Cost Explorer를 활용하여 Serverless 단독 운영 기간인 2026년 6월 17일부터 7월 17일까지(31일)의 실제 관측 비용을 분석

<img src="./images/serverless-design/serverless-monthly-cost.png" width="1000" alt="AWS Cost Explorer 일일 비용 및 서비스별 비용 내역">

| 항목 | 관측값 |
|---|---:|
| 측정 기간 | 31일 |
| 총비용 (세금 포함) | $10.32 |
| 세금 | $0.94 |
| 총비용 (세금 제외) | $9.38 |
| 일일 평균 비용 (세금 포함) | $0.333 |
| 일일 평균 비용 (세금 제외) | $0.303 |

세금 제외 일일 평균 비용은 $9.38 / 31로 계산했으며, **하루 약 $0.30**이다. 7월 1일의 높은 일일 비용($1.23)에는 세금 $0.94가 포함

### 12.3 Service-Level Cost Breakdown

| AWS 서비스 | 관측 비용 |
|---|---:|
| AWS WAF | $7.11 |
| AWS KMS | $2.03 |
| CloudWatch | $0.14 |
| Amazon S3 | $0.11 |

---

## 13. Limitations and Future Improvements

현재 설계는 포트폴리오 `dev` 환경 기준으로 적절하지만, 운영 수준으로 확장하려면 다음 개선이 필요

| 항목 | 현재 상태 | 개선 방향 |
|---|---|---|
| Bedrock IAM | `Resource = "*"` | Foundation Model ARN으로 제한 |
| CI/CD 인증 | GitHub OIDC 기반 AssumeRole 적용 | Deploy Role 권한을 Resource ARN 단위로 최소화 |
| Deploy 변수 | 일부 하드코딩 | GitHub Variables 또는 Terraform Output 기반 자동화 |
| Alarm 알림 | SNS Email Notification 적용 | Slack, AWS Chatbot, EventBridge 연동 검토 |
| AI 응답 검증 | TypeScript 타입 단언 | Zod 기반 런타임 검증 |
| 데이터 정합성 | usage 증가와 record 저장 분리 | DynamoDB TransactWriteItems 검토 |
| History 조회 | 최근 20개 고정 | Pagination 추가 |
| 사용자 시간대 | KST 기준 사용량 | 사용자 timezone 기반 확장 |
| 환경 분리 | dev 중심 | prod 환경 분리 |

