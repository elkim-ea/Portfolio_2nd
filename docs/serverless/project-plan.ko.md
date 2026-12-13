# KoreanMate Serverless Project Plan
 
> 관련 문서: `docs/overview.md`, `docs/serverless/serverless-design.ko.md`, `docs/serverless/runbook.ko.md`, `docs/serverless/troubleshooting.ko.md`, `docs/serverless/evidence.ko.md`

---

## 1. 프로젝트 개요

KoreanMate는 한국어를 학습하는 외국인 사용자를 대상으로 하는 AI 기반 한국어 학습 웹 애플리케이션
사용자는 한국어 문장 교정, 상황별 회화 생성, 레벨 테스트 기능을 사용할 수 있으며, 학습 결과와 사용량은 사용자별로 저장

이 프로젝트의 목적은 단순한 AI 웹앱 구현이 아니라, AWS Serverless 기반의 실제 운영 구조를 포트폴리오 수준으로 설계하고 구현

---

## 2. 문제 정의

한국어 학습자는 다음과 같은 문제를 겪음

| 문제 |
|---|
| 작성한 한국어 문장이 실제로 자연스러운지 바로 확인하기 어려움 |
| 음식 주문, 여행, 비즈니스 등 실제 상황에 맞는 회화 예문을 직접 만들기 어려움 |
| 자신의 한국어 수준에 맞는 설명과 교정 기준을 받기 어려움 |
| 일반 AI 서비스는 이전 학습 기록, 사용량, 개인화 설정을 체계적으로 관리하기 어려움 |
| AI API는 호출량에 따라 비용이 증가하므로 사용량 제한이 필요 |

KoreanMate는 AI 교정, 회화 생성, 레벨 테스트, 학습 기록 저장, 사용량 제한을 통해 위 문제를 해결

---

## 3. 프로젝트 목표

### 3.1 서비스 목표

| 목표 | 설명 |
|---|---|
| 글쓰기 교정 | 사용자가 입력한 한국어 문장을 AI가 교정 |
| 회화 생성 | 사용자가 입력한 상황을 기반으로 한국어 회화 예문을 생성 |
| 레벨 테스트 | 사용자의 한국어 입력을 기반으로 예상 학습 수준을 제공 |
| 학습 기록 저장 | 사용자별 AI 학습 결과를 저장하고 조회 |
| 사용량 제한 | 사용자별 일일 사용량을 제한하여 비용을 제어 |
| 로그인 기반 사용자 분리 | Cognito 인증 정보를 기준으로 사용자 데이터를 분리 |

### 3.2 인프라 목표

| 목표 | 설명 |
|---|---|
| Serverless 구조 | API Gateway, Lambda, DynamoDB, S3, CloudFront 중심으로 구성 |
| IaC | Terraform으로 주요 AWS 리소스를 관리 |
| 인증/인가 | Cognito와 API Gateway JWT Authorizer를 사용 |
| 비용 관리 | 사용량 제한, DynamoDB On-demand, AWS Budgets를 적용 |
| 보안 | IAM, KMS, WAF, S3 OAC를 사용 |
| 관측성 | CloudWatch, X-Ray, Grafana Cloud를 사용 |
| 알림 | CloudWatch Alarm과 SNS Email Notification으로 장애 알림을 수신 |
| 감사 | CloudTrail로 AWS API 호출 이력을 남 |
| CI/CD | GitHub Actions에서 CI와 Deploy를 분리 |
| CI/CD 보안 | GitHub OIDC와 IAM Deploy Role로 장기 AWS Access Key 사용을 제거 |

### 3.3 포트폴리오 목표

* AWS Serverless 아키텍처 설계
* Terraform 기반 IaC 구성
* Cognito 기반 인증/인가 설계
* Lambda 기반 백엔드 API 구성
* DynamoDB 데이터 모델링
* AI API 사용량 제한 설계
* CloudWatch / CloudTrail / Grafana 기반 운영 설계
* SNS Email 기반 장애 알림 구성
* GitHub Actions 기반 CI/CD 자동화
* GitHub OIDC 기반 안전한 AWS 배포 인증 구성
* Troubleshooting / Runbook / Evidence 문서화 역량

---

## 4. 주요 사용자와 사용 시나리오

### 4.1 주요 사용자

한국어를 공부하는 외국인 학습자

### 4.2 기본 사용 시나리오

1. 사용자가 회원가입 또는 로그인
2. 사용자가 한국어 문장 또는 회화 주제를 입력
3. Frontend가 Cognito JWT를 포함하여 API를 호출
4. API Gateway가 JWT를 검증
5. Lambda가 사용량 제한을 확인
6. 한도 내 요청이면 Bedrock을 호출
7. AI 결과와 사용량 정보가 DynamoDB에 저장
8. 사용자는 결과와 최근 학습 기록을 확인

---

## 5. 기능 범위

### 5.1 구현 범위

| 구분 | 기능 | 
|---|---|---|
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
| Infra | API Gateway HTTP API | 
| Infra | Lambda | 
| Infra | DynamoDB | 
| Infra | Cognito | 
| Infra | S3 + CloudFront | 
| Infra | SSM Parameter Store | 
| Infra | KMS | 
| Infra | CloudFront WAF | 
| Infra | CloudTrail | 
| Infra | AWS Budgets | 
| CI/CD | GitHub Actions CI | 
| CI/CD | GitHub Actions Deploy | 
| Security | Trivy Scan | 
| Security | GitHub OIDC | 
| Alerting | SNS Email Notification | 
| Observability | CloudWatch Log / Alarm | 
| Observability | Grafana Cloud IAM Role | 

### 5.2 향후 확장 범위

| 구분 | 기능 | 설명 |
|---|---|---|
| Observability | Grafana Dashboard 고도화 | API, Lambda, Bedrock 관련 지표 시각화 |
| Observability | CloudWatch Synthetics | 주요 API 상태 주기적 확인 |
| Alerting | Slack 알림 | AWS Chatbot 또는 Slack Webhook 기반 알림 확장 |
| Security | Bedrock IAM Resource 제한 | 사용하는 Foundation Model ARN으로 권한 제한 |
| Security | AI 응답 Schema 검증 | Bedrock 응답을 Zod로 런타임 검증 |
| Data | History Pagination | 학습 기록 조회 페이지네이션 |

### 5.3 현재 범위에서 제외하는 것

| 제외 항목 | 이유 |
|---|---|
| 결제 기능 | 포트폴리오 핵심 범위가 아님 |
| 관리자 페이지 | 현재는 사용자 학습 기능과 인프라 운영 설계가 우선 |
| 모바일 앱 | 웹 기반 Serverless 포트폴리오가 목적 |
| 대규모 상용 트래픽 대응 | 초기 개인 포트폴리오 서비스 기준 |

---

## 6. 요구사항 명세

### 6.1 기능 요구사항

| ID | 요구사항 |
|---|---|
| FR-01 | 사용자는 회원가입 및 로그인 |
| FR-02 | 사용자는 한국어 문장을 입력하고 AI 교정 결과 받기 |
| FR-03 | 사용자는 회화 주제를 입력하고 상황별 한국어 회화를 생성 |
| FR-04 | 사용자는 레벨 테스트를 통해 자신의 한국어 수준을 확인 |
| FR-05 | 사용자의 학습 기록은 사용자별로 저장 |
| FR-06 | 사용자는 자신의 최근 학습 기록을 조회 |
| FR-07 | 사용자는 오늘 사용한 AI 기능 횟수 확인 |
| FR-08 | 일일 사용량 제한을 초과하면 추가 AI 요청이 차단 |
| FR-09 | 사용자는 프로필 설정을 조회하고 수정 |

### 6.2 비기능 요구사항

| 구분 | 요구사항 |
|---|---|
| 가용성 | 개인 포트폴리오 수준에서 주요 기능이 안정적으로 접근 가능 |
| 확장성 | Lambda와 DynamoDB가 요청 증가에 따라 자동 확장 가능한 구조 |
| 보안 | 인증된 사용자만 주요 API에 접근 |
| 비용 | 사용량이 적을 때 고정비를 최소화 |
| 운영성 | 로그, 메트릭, 알람, 트러블슈팅 기록으로 장애 분석이 가능 |
| 배포 | GitHub Actions에서 CI와 Deploy를 분리 |
| 배포 보안 | GitHub Actions는 OIDC를 통해 IAM Deploy Role을 Assume |
| 유지보수성 | Terraform module 기반으로 인프라 리소스를 관리 |
| 알림 | 주요 장애 지표는 CloudWatch Alarm과 SNS Email로 알림 |
| 감사 | CloudTrail로 AWS API 호출 이력 |

---

## 7. 트래픽 및 운영 가정

이 프로젝트는 초기 포트폴리오 서비스이며 대규모 상용 트래픽을 전제로 하지 않음

| 항목 | 예상 기준 |
|---|---|
| 초기 사용자 | 1~20명 |
| 일일 요청 수 | 50~300회 |
| 주요 API 요청 | correction, conversation, level-test |
| AI 호출 제한 | 사용자별 일일 제한 적용 |
| 데이터 저장량 | 사용자별 학습 기록 중심의 소규모 데이터 |
| 트래픽 특성 | 짧은 요청 후 유휴 시간이 긴 형태 |

---

## 8. 기술 스택

| 영역 | 기술 |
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
| Cost | AWS Budgets, Usage Limit |
| IaC | Terraform |
| CI/CD | GitHub Actions |

---

## 9. 기술 선택 이유

### 9.1 Serverless

초기 사용량이 작고 요청이 항상 발생하지 않기 때문에 상시 서버를 운영하는 EC2나 EKS보다 Serverless 구조가 적합 
Lambda, API Gateway, DynamoDB, S3, CloudFront를 사용하면 유휴 비용을 줄이고 서버 운영 부담을 낮출 수 있음

### 9.2 S3 + CloudFront

React/Vite는 정적 파일로 빌드되므로 S3와 CloudFront 조합이 적합
S3는 파일 저장을 담당하고, CloudFront는 CDN, HTTPS, 캐싱을 담당한다. S3는 직접 공개하지 않고 CloudFront OAC를 통해서만 접근하도록 구성

### 9.3 API Gateway + Lambda

API Gateway는 인증, CORS, 라우팅을 담당하고 Lambda는 기능별 비즈니스 로직을 실행
기능별 Lambda 분리를 통해 장애 범위와 배포 단위를 줄임

### 9.4 DynamoDB

주요 조회 패턴이 사용자 기준
따라서 Cognito `sub`를 userId로 사용하고, userId 기반 Partition Key로 학습 기록, 사용량, 프로필 데이터를 저장
UsageLimits에는 TTL을 적용하여 오래된 사용량 데이터를 자동 삭제

### 9.5 Cognito JWT Authorizer

회원가입과 로그인을 직접 구현하지 않고 Cognito를 사용
API Gateway JWT Authorizer가 토큰을 검증하고, Lambda는 Cognito `sub` 값을 userId로 사용

### 9.6 SSM Parameter Store

Bedrock Model ID를 코드에 직접 하드코딩하지 않고 SSM Parameter Store로 관리
현재 구조에서는 Terraform이 SSM Parameter 값을 Lambda 환경변수로 전달

### 9.7 GitHub Actions CI/CD

CI와 Deploy를 분리
CI는 빌드, 타입 체크, Terraform validate, Trivy scan을 담당하고, Deploy는 수동 실행으로 Terraform Plan/Apply, S3 업로드, CloudFront Invalidation을 수행

Deploy Pipeline은 GitHub OIDC를 통해 AWS IAM Deploy Role을 Assume
이를 통해 GitHub Repository Secrets에 장기 `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`를 저장하지 않고, 실행 시점에만 임시 AWS 자격 증명을 사용해 배포

### 9.8 SNS Email Notification

CloudWatch Alarm에서 Lambda Error와 API Gateway 5XX 같은 장애 지표를 감지하면 SNS Topic으로 알림을 전송하고, SNS Email Subscription을 통해 운영자 이메일로 알림
Slack 알림은 AWS Chatbot 또는 Webhook 구성이 추가로 필요하므로 현재 범위에서는 제외하고 향후 개선 사항임

---

## 10. 아키텍처 개요

상세 아키텍처는 `docs/serverless-design.ko.md`에서 관리

요약 구조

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

## 11. 데이터 설계 개요

### 11.1 LearningRecords

| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| userId | string | PK | Cognito sub |
| recordId | string | SK | createdAt#type#uuid |
| type | string | - | correction / conversation / level-test |
| inputText | string | - | 사용자 입력 |
| outputText | string | - | AI 응답 |
| createdAt | string | - | ISO datetime |

### 11.2 UsageLimits

| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| userId | string | PK | Cognito sub |
| usageDate | string | SK | YYYY-MM-DD |
| correctionCount | number | - | 글쓰기 교정 사용 횟수 |
| conversationCount | number | - | 회화 생성 사용 횟수 |
| levelTestCount | number | - | 레벨 테스트 사용 횟수 |
| totalCount | number | - | 전체 사용 횟수 |
| ttl | number | - | 자동 삭제 시간 |

### 11.3 UserProfiles

| 컬럼 | 타입 | 키 | 설명 |
|---|---|---|---|
| userId | string | PK | Cognito sub |
| currentLevel | string | - | 사용자 학습 레벨 |
| explanationLanguage | string | - | 설명 언어 |
| conversationTone | string | - | 회화 말투 |
| learningGoal | string | - | 학습 목적 |

---

## 12. 보안 요구사항

| 항목 | 설계 |
|---|---|
| 사용자 인증 | Cognito User Pool |
| API 보호 | API Gateway JWT Authorizer |
| 사용자 식별 | Cognito sub 기반 userId |
| 프론트엔드 접근 | S3 Public Access Block + CloudFront OAC |
| Edge 보안 | CloudFront WAF |
| 권한 관리 | Lambda IAM Role |
| 환경변수 암호화 | Lambda 전용 KMS Key |
| 감사 로그 암호화 | CloudTrail 전용 KMS Key |
| 설정 관리 | SSM Parameter Store |
| 감사 로그 | CloudTrail |
| 보안 스캔 | Trivy |
| CI/CD 인증 | GitHub OIDC + IAM Deploy Role |

---

## 13. 비용 최적화 전략

| 항목 | 전략 |
|---|---|
| Compute | Lambda 사용으로 요청 시에만 비용 발생 |
| Frontend | S3 + CloudFront 기반 정적 배포 |
| Database | DynamoDB PAY_PER_REQUEST |
| Usage Data | UsageLimits TTL 적용 |
| AI 비용 | 사용자별 일일 사용량 제한 적용 |
| Logs | CloudWatch Logs Retention 설정 |
| Audit Logs | CloudTrail S3 Lifecycle 설정 |
| Budget | AWS Budgets로 비용 알림 구성 |
| 장애 알림 | CloudWatch Alarm과 SNS Email Notification으로 주요 장애 알림 수신 |

---

## 14. 운영 및 모니터링 전략

| 도구 | 목적 |
|---|---|
| CloudWatch Logs | Lambda / API Gateway 로그 확인 |
| CloudWatch Alarm | Lambda Error, Duration, API Gateway 5XX 감지 |
| Amazon SNS | CloudWatch Alarm 발생 시 이메일 알림 전송 |
| X-Ray | Lambda 호출 추적 |
| Grafana Cloud | CloudWatch 지표 및 로그 시각화 |
| CloudTrail | AWS API 호출 이력 감사 |
| AWS Budgets | 비용 초과 감지 |

---

## 15. CI/CD 전략

### 15.1 CI Pipeline

| Job | 역할 |
|---|---|
| Backend | Typecheck, Build, Lambda Packaging |
| Frontend | React/Vite Build |
| Terraform | fmt, init -backend=false, validate |
| Trivy | Filesystem Scan, IaC Scan |

### 15.2 Deploy Pipeline

Deploy Pipeline은 수동 실행으로만 동작
GitHub Actions는 GitHub OIDC Token을 발급받고, AWS IAM Deploy Role을 `AssumeRoleWithWebIdentity` 방식으로 Assume하여 임시 자격 증명을 사용
따라서 장기 AWS Access Key를 GitHub Secrets에 저장하지 않음

| 옵션 | 동작 |
|---|---|
| plan-only | Terraform Plan까지만 수행 |
| apply | Terraform Apply, S3 Upload, CloudFront Invalidation 수행 |

---

## 16. WBS 및 일정 계획

| 단계 | 기간  | 구분       | 주요 작업                                        | 산출물                          |
| -: | --- | -------- | -------------------------------------------- | ---------------------------- |
|  1 | 1주차 | 기획       | 프로젝트 주제 선정 및 서비스 방향 정의                       | Project Overview             |
|  2 | 1주차 | 기획       | 문제 정의, 목표, 기능 범위 정의                          | project-plan.ko.md              |
|  3 | 1주차 | 설계       | 주요 화면 흐름 및 사용자 이동 구조 설계                      | User Flow / Wireframe        |
|  4 | 1주차 | 설계       | 사용자 학습 기록 및 사용량 제한을 위한 데이터 모델링               | DynamoDB Table Design        |
|  5 | 1주차 | 로컬 개발    | 백엔드 로컬 API 구조 구현                             | Lambda Handler / Service     |
|  6 | 1주차 | 로컬 개발    | Bedrock 호출 구조를 분리하고 Mock 응답으로 기능 검증          | bedrockClient mock           |
|  7 | 2주차 | 로컬 개발    | DynamoDB 접근을 위한 Repository Layer 구현          | Repository Layer             |
|  8 | 2주차 | AWS 연동   | 실제 Bedrock API 연동 및 응답 구조 검증                 | Bedrock API 호출               |
|  9 | 2주차 | AWS 연동   | AI 기능별 일일 사용량 제한 로직 구현                       | UsageLimits                  |
| 10 | 2주차 | IaC      | Terraform 기반 DynamoDB module 구성              | DynamoDB Module              |
| 11 | 2주차 | IaC      | Terraform 기반 Lambda module 구성                | Lambda Module                |
| 12 | 2주차 | IaC      | API Gateway HTTP API 및 route 구성              | API Module                   |
| 13 | 2주차 | 인증/보안    | Cognito User Pool 및 App Client 구성            | User Pool / App Client       |
| 14 | 3주차 | 인증/보안    | API Gateway JWT Authorizer 연결 및 인증 요청 검증     | API 인증 구조                    |
| 15 | 3주차 | 배포       | S3 + CloudFront 기반 정적 프론트엔드 호스팅 구성           | Frontend Hosting             |
| 16 | 3주차 | 인증/보안    | Lambda 실행 권한과 배포 권한을 분리한 IAM Role 구성         | IAM Module                   |
| 17 | 3주차 | 설정 관리    | Bedrock Model ID를 SSM Parameter Store로 분리 관리 | Bedrock Model ID 관리          |
| 18 | 3주차 | 보안       | CloudFront 대상 WAF 구성 및 기본 보호 정책 적용           | CloudFront WAF               |
| 19 | 3주차 | 감사       | CloudTrail 기반 AWS API 호출 감사 로그 구성            | Audit Trail                  |
| 20 | 3주차 | 비용 관리    | AWS Budgets 기반 월 비용 알림 구성                    | 비용 알림                        |
| 21 | 3주차 | 운영       | CloudWatch Alarm 기반 API / Lambda 장애 감지 구성    | 운영 알람                        |
| 22 | 3주차 | 운영       | Grafana Cloud 연동 및 CloudWatch metric 시각화 확인  | CloudWatch Metrics Dashboard |
| 23 | 3주차 | 자동화      | GitHub Actions 기반 CI workflow 구성             | serverless-ci.yml            |
| 24 | 3주차 | 자동화      | GitHub Actions 기반 Terraform 배포 workflow 구성   | serverless-deploy.yml        |
| 25 | 3주차 | 보안 자동화   | Trivy 기반 의존성 및 컨테이너 보안 스캔 단계 추가              | Security Scan                |
| 26 | 3주차 | CI/CD 보안 | GitHub OIDC 기반 AWS 배포 인증 구조 적용               | OIDC Deploy Role             |
| 27 | 4주차 | 운영 알림    | SNS Email 기반 CloudWatch Alarm 알림 구성          | SNS Email Notification       |
| 28 | 4주차 | 문서화      | Serverless 구축 및 검증 결과 캡처 정리                  | `evidence.ko.md`                |
| 29 | 4주차 | 문서화      | 진행 중 발생한 오류와 해결 과정을 문서화                      | `troubleshooting.ko.md`         |
| 30 | 4주차 | 문서화      | 장애 대응 및 운영 확인 절차 정리                          | `runbook.ko.md`                 |
| 31 | 4주차 | 문서화      | Serverless 아키텍처 설계 의도와 구성 요소 정리              | `serverless-design.ko.md`       |

---

## 17. 주요 리스크와 대응 방안

| 리스크                      | 영향                   | 대응 방안                                                  |
| ------------------------ | -------------------- | ------------------------------------------------------ |
| Bedrock 호출 비용 증가         | 예상보다 높은 비용 발생        | 사용자별 일일 사용량 제한, AWS Budgets 적용                         |
| Cognito 인증 오류            | 보호 API 접근 불가         | JWT 만료, 토큰 갱신, Authorizer 설정을 분리하여 확인                  |
| Lambda 환경변수 누락           | 런타임 오류 발생            | Terraform output, Lambda 환경변수, env schema 검증           |
| API 401 / 429 혼동         | 원인 파악 지연             | 인증 오류와 사용량 제한 오류 메시지 분리                                |
| CloudFront 캐시 문제         | 최신 프론트엔드 반영 지연       | 배포 후 CloudFront Invalidation 수행                        |
| DynamoDB 데이터 정합성         | 사용량 증가와 기록 저장 불일치 가능 | 향후 TransactWriteItems 적용 검토                            |
| GitHub Actions 인증 관리 | OIDC Role 권한 과다 가능성 | Repository / Branch 조건 제한 적용, 향후 Resource 단위 최소권한 적용 |
| Bedrock IAM 권한 과다        | 권한 범위가 넓음            | 향후 Foundation Model ARN 단위로 권한 제한                      |
| CORS 설정 중복               | API 호출 정책 혼선         | API Gateway CORS 설정을 기준으로 관리                           |
| 로그 비용 증가                 | 운영 비용 증가             | CloudWatch Logs Retention 및 CloudTrail S3 Lifecycle 적용 |

---

## 18. 현재 한계와 개선 방향

현재 프로젝트는 포트폴리오용 `dev` 환경 기준으로 설계되어 운영 수준으로 확장하려면 다음 개선이 필요

| 항목          | 현재 상태                               | 개선 방향                                                              |
| ----------- | ----------------------------------- | ------------------------------------------------------------------ |
| 배포 롤백       | 자동 롤백 미구현                           | Lambda Version/Alias, 이전 frontend artifact 백업, smoke test 기반 롤백 추가 |
| GitHub Actions 인증 관리 | OIDC Role 권한 과다 가능성 | Repository / Branch 조건 제한 적용, 향후 Resource 단위 최소권한 적용 |전환                                       |
| Bedrock IAM | Bedrock 호출 권한 범위가 넓음                | 사용하는 Foundation Model ARN 단위로 제한                                   |
| AI 응답 검증    | TypeScript 타입 중심 검증                 | Zod 기반 런타임 Schema 검증 추가                                            |
| 데이터 정합성     | 사용량 증가와 학습 기록 저장이 분리됨               | DynamoDB TransactWriteItems 검토                                     |
| History 조회  | 기본 조회 중심                            | Pagination 추가                                                      |
| 알림          | SNS Email 알림 적용                   | Slack 또는 AWS Chatbot 연동 검토                                         |
| 환경 분리       | dev 환경 중심                           | prod 환경 분리 검토                                                      |
| Grafana     | 기본 메트릭 시각화 확인                       | Bedrock 실패율, 429 응답, Lambda Duration 중심 대시보드 고도화                   |

---

## 19. 최종 산출물

| 문서                          | 목적                                     |
| --------------------------- | -------------------------------------- |
| `README.md`                 | 프로젝트 소개, 기술 스택, 아키텍처 요약, 실행/배포 흐름 정리   |
| `docs/serverless/project-plan.ko.md`      | 프로젝트 목적, 문제 정의, 요구사항, 일정, 리스크 정리       |
| `docs/serverless/serverless-design.ko.md` | Serverless 아키텍처, 요청 흐름, 보안, 비용, 관측성 설계 |
| `docs/serverless/runbook.ko.md`           | 운영 중 장애 상황별 확인 절차와 복구 방법 정리            |
| `docs/serverless/troubleshooting.ko.md`   | 실제 문제, 원인, 해결 과정, 배운 점 정리              |
| `docs/serverless/evidence.ko.md`        | EKS 구축 및 검증 캡처 정리                            |

---

## 20. 프로젝트의 핵심 차별점

KoreanMate serverless 버전의 핵심 차별점

* AI 기능에 사용자별 일일 사용량 제한을 직접 구현
* Cognito JWT `sub` 기반으로 사용자 데이터를 분리
* DynamoDB를 학습 기록, 사용량, 프로필 테이블로 분리
* Terraform으로 주요 AWS 리소스를 코드화
* S3 + CloudFront + OAC로 프론트엔드를 배포
* API Gateway JWT Authorizer로 보호 API를 구성
* CloudWatch, X-Ray, CloudTrail, Grafana, Budgets를 운영 설계에 포함
* GitHub Actions에서 CI와 Deploy를 분리
* GitHub OIDC와 IAM Deploy Role로 장기 AWS Access Key 없는 배포 구조를 구성
* CloudWatch Alarm과 SNS Email Notification으로 장애 알림을 받을 수 있도록 구성
* Trivy 보안 스캔을 CI에 포함
* Evidence, Runbook, Troubleshooting 문서를 통해 운영 대응 과정을 문서화
