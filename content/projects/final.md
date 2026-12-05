---
title: "AWS 기반 재해복구(DR) 아키텍처 구축"
kicker: "KDT 최종 프로젝트"
summary: "AWS 주 사이트와 보조 CSP(GCP) 대기 사이트로 구성한 재해복구 아키텍처 — DMS CDC 복제 · HA VPN · 앱 무수정 관측 · 감사 체인으로 클라우드 단위 장애 대비"
description: "AWS 주 사이트와 보조 CSP(GCP) 대기 사이트로 구성한 재해복구(DR) 아키텍처 — EKS · GKE, GitOps CI/CD, DMS CDC, HA VPN, Terraform, OpenTelemetry, 감사 체인"
meta:
  - { label: "기간", value: "2026.08.31 – 10.02 (5주)" }
  - { label: "과정", value: "KDT 멀티클라우드 엔지니어 부트캠프 4기 · 최종 프로젝트" }
  - { label: "팀 구성", value: "5인 팀 프로젝트" }
  - { label: "핵심 기술", value: "Terraform · EKS · GKE · Argo CD · DMS · Cloud SQL · OpenTelemetry" }
repos:
  - { label: "프로젝트 문서 저장소", url: "https://github.com/swoobuntu/multicloud-dr-bank-of-anthos" }
---

## 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 목적 | AWS 주 사이트에서 운영하는 금융 서비스를 보조 CSP(GCP) 대기 사이트로 전환할 수 있는 재해복구 아키텍처 구축 · 시연 |
| 과제 요구사항 | Terraform 기반 IaC<br>관리형 쿠버네티스(EKS · ECR) 운영 및 RDS 연동<br>CI/CD 구성<br>DR 구성 : 보조 CSP 활용, DR 시나리오별 RTO · RPO 목표 문서화<br>OpsNow 기반 멀티클라우드 자원 · 비용 통합관리 |
| 구조 | 주 사이트 : AWS 서울 (EKS · RDS)<br>복제 경로 : AWS DMS CDC → HA VPN<br>대기 사이트 : GCP 오사카 (GKE · Cloud SQL) |
| 담당 역할 | **Database(DR) · Observability · Governance** 설계 · 구축 |

**설계 기준**

1. 클라우드 단위 장애 시 대기 사이트 전환 및 주 사이트 복귀(페일백) 가능
2. 두 클라우드에 동일한 앱 정의 · 배포 방식 적용
3. 애플리케이션 코드 무수정
4. 민감정보 처리 (외부 전송 · 내부 보관 데이터 모두 마스킹)

| 구성 | 개요 | 주요 서비스 |
|---|---|---|
| [대상 애플리케이션](#app) | 기능별 컨테이너 마이크로서비스 6종 (Python 3 · Java 3)<br>쿠버네티스(EKS · GKE)에서 서비스 단위로 배포 · 확장 | Bank of Anthos · PostgreSQL · Valkey |
| [전체 인프라 · DR](#infra) | 전환 : Pilot Light, 승인 후 전환<br>복제 : 비동기 CDC, 페일백 가능한 AWS DMS | Terraform · RDS · Cloud SQL · DMS · HA VPN · Route 53 |
| [클러스터](#cluster) | 두 클라우드에서 같은 앱 정의 실행<br>기반 노드와 탄력 노드 분리 | EKS · Karpenter · GKE · HPA · Pod Identity |
| [CI/CD](#cicd) | 한 번 빌드해 두 레지스트리로 배포<br>배포 기준은 Git (GitOps) | GitHub Actions · ECR · Artifact Registry · Argo CD · Kustomize |
| [Observability](#observability) | 앱 무수정 자동계측<br>단일 출구에서 마스킹 | OpenTelemetry · WhaTap · CloudWatch · Cloud Monitoring |
| [거버넌스](#governance) | 두 감사 기록을 IAM ARN으로 연결<br>배포 경로 권한 축소 | CloudTrail · S3 객체 잠금 · EKS audit · Argo CD AppProject · ESO |
| [비용 관리](#cost) | 멀티클라우드 비용 통합 조회<br>구성 항목별 월 운영 비용 산정 | OpsNow |

## 대상 애플리케이션 {#app}

구글 샘플 뱅킹 앱 **Bank of Anthos** — 로그인 · 입금 · 송금 · 잔액 · 거래내역 기능의 마이크로서비스 6종(Python 3 · Java 3)

### 서비스 구조

[![서비스 구조도 — 사용자 → 서비스 도메인(Route 53) → Frontend → Userservice · Contacts · Balance Reader · Ledger Writer · Transaction History, Valkey 세션 · 캐시, RDS Accounts · Ledger DB](/images/final/app-service-structure.png)](/images/final/app-service-structure.png)

| 영역 | 구성 | 역할 |
|---|---|---|
| 진입 | 서비스 도메인(Route 53) → Frontend (Python) | 웹 UI · 로그인 · 회원가입 화면<br>백엔드 API 호출 |
| 계정 영역 | Userservice · Contacts (Python) → Accounts DB | 사용자 계정 · 로그인 인증 · JWT 발급<br>송금 대상 연락처 관리 |
| 거래 영역 | Balance Reader · Ledger Writer · Transaction History (Java) → Ledger DB | 잔액 계산<br>송금 · 입금 요청 검증과 거래 기록<br>거래내역 조회 |
| 캐시 · 세션 | ElastiCache Valkey (주 사이트)<br>Valkey (GCP 대기 사이트) | 로그인 세션 중앙 관리 (여러 파드가 로그인 상태 공유)<br>비민감 데이터 캐시 (연락처 · 잔액 · 거래내역) |
| 영구 데이터 | RDS PostgreSQL (Accounts · Ledger) | Accounts : 사용자 · 연락처 데이터<br>Ledger : 모든 거래 원장<br>Multi-AZ 자동 장애조치 |

**DR 관점의 설계 포인트**

- **데이터 위치** : 원본 데이터(계정 · 연락처 · 거래 원장)는 PostgreSQL 2개 DB(accounts · ledger)에 저장, 서비스 파드는 무상태 → DR 복제 대상을 DB로 한정하고 앱은 대기 사이트에서 재기동
- **Valkey 데이터** : 로그인 세션과 조회 캐시(연락처 · 잔액 · 거래내역) 보관. 사이트 간 복제 없이 사이트별 Valkey 운영 — 전환 시 앱이 대기 사이트 Valkey에 연결, 캐시는 Cloud SQL 원본으로 재생성, 세션은 재로그인으로 새로 생성
- **데이터 정합성** : 거래 기록(ledger)은 유실 · 중복이 곧 금액 오류 → 복제 지연(RPO) 감시와 전환 시 시퀀스 보정 필요
- **민감정보** : 계좌 · 라우팅번호, JWT, 가입 정보가 요청 · 로그에 포함 → 관측 데이터 외부 전송 전 마스킹 필요

## 전체 인프라 구성 (DR 구성) {#infra}

### 구성

두 가지 구성 구축 — ①로 서비스 완성 후, **서버의 인터넷 아웃바운드를 제한하는 환경**에서도 운영할 수 있도록 CI/CD와 관측을 재설계한 ② PoC 진행

| 구분 | ① NAT-GW 기반 구성 | ② 아웃바운드 제한 구성 (PoC) |
|---|---|---|
| 목적 | 멀티클라우드 DR 서비스 구축 | 인터넷 아웃바운드 없이 배포 · 운영 |
| 배포 방식 | **Pull** — Argo CD가 GitHub을 조회 | **Push** — GitHub Actions가 ECR · SQS에 전달 |
| 인터넷 출구 | 프라이빗 서브넷 → AZ별 NAT-GW | 없음 — AWS 서비스는 VPC 엔드포인트로 |
| 관측 | OpenTelemetry → WhaTap (외부 SaaS) | Prometheus · Grafana · Tempo · Loki (VPC 내부) |

[![아키텍처 ① — NAT-GW 기반, Argo CD GitOps, OpenTelemetry · WhaTap 관측](/images/final-architecture-1.png)](/images/final-architecture-1.png)

> 아키텍처 ① NAT-GW 기반 구성 — 그림의 파란 · 빨간 상자는 ②와 다른 부분

[![아키텍처 ② — 아웃바운드 제한 구성, Argo Events · Workflows, Prometheus · Grafana · Tempo · Loki 관측](/images/final-architecture-2.png)](/images/final-architecture-2.png)

> 아키텍처 ② 아웃바운드 제한 구성 (PoC) — 금융권처럼 서버 아웃바운드를 차단하는 환경 대응, 직접 운영할 구성 요소(SQS, Argo Events · Workflows, VPC 엔드포인트, 자체 관측 스택) 증가

| 구분 | PRIMARY · AWS 서울 | PILOT LIGHT · GCP 오사카 |
|---|---|---|
| 클러스터 | EKS<br>서비스 파드 운영 · 정상 트래픽 처리 | GKE<br>최소 노드 풀만 상시 운영<br>앱 replicas 평상시 0 |
| DB | RDS PostgreSQL 16 (Multi-AZ)<br>읽기 · 쓰기, DMS 원본 | Cloud SQL PostgreSQL 16 (단일 영역)<br>DMS 복제 대상, 앱 쓰기 차단 |
| 캐시 · 세션 | ElastiCache Valkey<br>로그인 세션 · 조회 캐시 | Valkey<br>복제 없음, 전환 후 세션 · 캐시 새로 생성 |
| 전환 절차 | 감지 · 알림 · 전환 요청 (자동)<br>→ 담당자 승인<br>→ DMS 중지 · 시퀀스 보정<br>→ GitOps로 GKE 앱 기동<br>→ DNS 전환 | |

| 지표 | 목표 · 기준 | 산정 근거 |
|---|---|---|
| RTO | 30분 | 장애 탐지 · DR 선언 최대 10분<br>+ 대기 클러스터 구동 최대 15분<br>+ DNS 전환 최대 5분 (TTL 60초) |
| RPO | 장애 시점의 CDC 복제 지연<br>(수치 미확정) | 비동기 복제의 유실 범위 = 전환 시점까지 미복제 구간<br>부하 상태의 평상시 복제 지연 미측정으로 목표 수치 미제시<br>DMS CDC 지연 지표 · 알람으로 감시 |

### IaC 구조

[![Terraform State와 모듈 분리 — Core에서 EKS · RDS · Cache State로 분기, 재사용 모듈(aws-load-balancer-controller · ecr · eks · elasticache · network · rds)](/images/final/iac-terraform-state-module.png)](/images/final/iac-terraform-state-module.png)

| 구분 | 관리 도구 | 관리 대상 |
|---|---|---|
| 인프라 | Terraform | VPC · EKS · RDS · Valkey<br>EKS 운영 애드온 (Karpenter · ALB Controller)<br>IAM · Pod Identity · 보안그룹 |
| 애플리케이션 | GitOps YAML(Kustomize) | Deployment · Service<br>Ingress · NetworkPolicy<br>ConfigMap · Secret · 환경변수<br>SecretProviderClass · HPA |

- **관리 영역 분리** : 인프라는 Terraform, 애플리케이션은 GitOps 저장소로 나누어 수명주기에 따라 관리, 서비스 변경이 인프라에 미치는 영향 최소화
- **State 분리** : Core · EKS · RDS · Cache를 영역별 State로 분리해 개별 관리, 동시 작업 시 Lock 충돌 감소
- **모듈 분리** : network · eks · rds · elasticache · ecr · aws-load-balancer-controller를 모듈화해 동일 구성을 여러 환경에서 재사용, 변경 범위를 모듈 단위로 제한

### 설계 포인트

**① 전환 방식 : Pilot Light, 승인 후 전환**

- 장애 판정 지점이 AWS · GCP 두 곳뿐이라 주 DB 장애와 네트워크 단절의 자동 구분 불가. 오판에 의한 자동 전환은 양쪽 동시 쓰기(split-brain)로 이어지므로 감지 · 알림 · 전환 요청까지만 자동화, 실행은 담당자 승인 후 진행
- 대기 비용 절감을 위해 GCP에는 DB 복제본과 최소 클러스터만 상시 운영, 애플리케이션은 전환 시 기동
- **트레이드오프** : 전환 시간(RTO) 증가

**② 데이터 복제 : 비동기 복제(CDC), AWS DMS**

- 클라우드 간 동기 복제는 거래마다 VPN 왕복 대기, VPN 단절 시 주 사이트 쓰기까지 중단 → 비동기 CDC 적용. AZ 장애는 RDS Multi-AZ 동기 복제로 대응
- 복제 도구는 페일백 경로 기준으로 선정 — GCP DMS는 대상 승격 후 원복 불가, Cloud SQL을 소스로도 지원하는 AWS DMS 사용
- **트레이드오프** : RPO가 장애 시점의 복제 지연에 따라 결정(알람으로 감시), 전환 시 시퀀스 보정 필요

**③ 사이트 간 네트워크 : HA VPN 사설 경로**

- AWS → GCP 단방향 복제, DB 인터넷 비노출을 위해 HA VPN(터널 4개, BGP) 사설 경로 사용
- Cloud SQL이 구글 관리 VPC에 위치 → PSA 피어링에서 커스텀 경로 내보내기를 활성화해 AWS 대역 응답 경로 확보

**④ 트래픽 전환 : DNS 이중 위임, 수동 전환**

- AWS 장애가 전환 수단에 영향을 주지 않도록 Route 53 · Cloud DNS 이중 위임. DB 승격 순서와 맞추기 위해 DNS 자동 장애조치 미사용
- AWS 장애 공지는 서울 · 오리건 두 리전에서 수신 — 리전 장애 시 해당 리전의 알림 경로도 끊기는 문제 대비

**⑤ 인프라 코드 : 컴포넌트 루트 분리**

- 영역별 State 분리를 DR 사이트까지 확장해 컴포넌트 루트로 구성하고, 각 루트는 core만 참조해 의존을 1단으로 제한
- RDS 인바운드를 EKS 보안그룹 대신 프라이빗 서브넷 대역으로 허용해 DB 루트의 클러스터 루트 의존 제거
- 사이트 간 연결(`net-link`)은 한 루트에서 AWS · GCP 프로바이더를 함께 사용, 양쪽 주소 · 공유키를 한 번의 plan/apply로 일치

| 용도 | 서비스 | 구성 |
|---|---|---|
| 인프라 코드 | Terraform | 컴포넌트 루트<br>AWS 8 (core · eks · rds · cache · ops · db-bootstrap · observability · dms)<br>GCP 4 (core · cloudsql · gke · ops)<br>연결 1 (net-link)<br>state : S3 key 분리 + `use_lockfile` |
| 사이트 간 네트워크 | AWS VGW · Site-to-Site VPN ↔ GCP HA VPN · Cloud Router | 터널 4개 · BGP 세션 4개<br>GCP PSA 피어링 커스텀 경로 내보내기 |
| 주 DB | RDS PostgreSQL 16 | Multi-AZ<br>논리 복제 활성화 (`rds.logical_replication=1`)<br>프라이빗 서브넷 |
| 대기 DB | Cloud SQL PostgreSQL 16 | 사설 IP만 사용, 단일 영역<br>복제 대상 · 앱 쓰기 차단 |
| 복제 | AWS DMS | Full Load + CDC<br>태스크 2개 (accounts · ledger), DB별 복제 슬롯 2개<br>대상 스키마 사전 생성 후 적재<br>하트비트 5분 |
| 복제 감시 | CloudWatch 알람 · DMS 이벤트 구독 | 복제 지연 120초 × 2회 · 60초 × 1회<br>복제 슬롯 WAL 적체 1GB |
| 장애 공지 수신 | AWS Health · EventBridge · SNS | 서울 · 오리건 두 리전 수신 |
| 트래픽 전환 | Route 53 · Cloud DNS | 두 제공자에 이중 위임, TTL 60초<br>승인 후 수동 전환 |
| 운영 화면 | CloudWatch 대시보드 | DR DB · DMS · 감사 3종<br>클러스터 장애 시에도 유지되는 화면 |

[![DR 절차 — CloudWatch 경보 → EventBridge → Lambda → Slack · PR → 승인 후 GitHub Actions로 GCP 기동](/images/final/dr-procedure.png)](/images/final/dr-procedure.png)

> DR 절차 — 하위 경보(ALB · RDS · DMS) 모두 발생 시 복합 경보가 알림 · PR 생성, 승인 후 GCP 기동

[![CloudWatch DR 운영 대시보드 — RDS 용량 · 부하, DMS CDC 지연, 알람](/images/final/obs-cloudwatch-dr.png)](/images/final/obs-cloudwatch-dr.png)

> CloudWatch DR 운영 대시보드 — DMS CDC 지연을 RPO의 대리 지표로 사용

### 문제 해결

**복제 슬롯 WAL 적체**

- **문제** : 복제 지연은 0초였으나 소스 DB 복제 슬롯의 WAL 적체가 **최대 9GB**까지 증가
- **원인** : RDS는 유휴 상태에서도 5분마다 WAL 세그먼트 생성, DMS 하트비트 비활성화로 무트래픽 시 복제 슬롯 위치 미갱신
- **조치 · 결과** : DMS 하트비트 5분 주기 활성화로 적체 **5.25GB → 0.06GB** 해소, 재발 감지용 1GB 알람 추가

**복제 지연 알람의 감지 지연**

- **문제** : 기존 복제 지연 알람(180초 × 3회)이 복제 중단 후 약 6분 뒤 발생, 유실 범위 확대를 늦게 인지
- **조치** : DMS 지표의 1분 단위 수집 확인 후 120초 × 2회 · 60초 × 1회 알람으로 재설정, 감지 시간 단축

**장애 주입 시연 분석**

시연 후 CloudTrail · CloudWatch · Cloud Monitoring 기록을 시간순으로 정리해 사건 재구성

| 시각 | 사건 |
|---|---|
| 21:05 | RDS 중지 요청(`StopDBInstance`) |
| 21:10 | 기본 NACL 규칙 삭제로 네트워크 차단 주입 |
| 21:14 | ALB 정상 대상 없음 알람 |
| 21:20 | 복제 지연 알람 — 이론상 약 2분, 실측 약 15분 (원인 미확정) |
| 22:30 ~ 35 | Cloud SQL 첫 쓰기 관측 |

- RTO : 경보 수신 → 담당자 점검 · 전환 PR 승인 → GKE 기동 → 로드밸런서 · DNS 전환까지 30분 이내로 서비스 정상화 (목표 30분 충족)
- RPO : 시연 중 CDC 복제 지연 미발생, 부하 상태 지연은 미측정 → 복제 지연 알람으로 감시
- 페일백 중 DMS · 파드의 DB 연결 실패 원인을 시연 시 삭제한 기본 NACL 규칙으로 확인, 환경 철거 일정으로 페일백 미완료

### 남은 한계

| 구분 | 한계 | 개선안 |
|---|---|---|
| 단일 장애점 | DMS 복제 인스턴스 단일 AZ<br>Cloud SQL 단일 영역<br>서브넷 전체에 걸린 기본 NACL 하나 | DMS · 대기 DB 고가용성<br>서브넷 계층별 NACL |
| DB 접근 범위 | RDS 인바운드를 서브넷 대역으로 허용해 접근 경계 확대 | NACL 또는 보안그룹 참조로 축소 |
| state 위치 | GCP 인프라의 Terraform state가 AWS S3에 위치<br>→ AWS 장애 시 GCP의 Terraform 관리 곤란 | DR 사이트 state를 다른 클라우드에 분리 |
| 코드 불일치 | DMS 콘솔 재구축으로 코드와 실제 구성 불일치 | DMS를 코드로 일원화 |

## 클러스터 구성 {#cluster}

### 구성

| 용도 | EKS · AWS 서울 (주 사이트) | GKE · GCP 오사카 (대기 사이트) |
|---|---|---|
| 제어부 | EKS 1.36, 프라이빗 서브넷<br>API 엔드포인트 public + private (public은 허용 IP만)<br>제어부 로그 5종 | GKE 리전 클러스터, 프라이빗 노드<br>승인 네트워크로 API 접근 제한<br>릴리스 채널 자동 업그레이드 |
| 기반 노드 | 관리형 노드 그룹 `t3.large` On-Demand 2대 고정<br>AL2023, 디스크 30GB | 리전 노드 풀 `e2-standard-2`<br>3개 영역 분산<br>자동 복구 · 자동 업그레이드 |
| 탄력 노드 | Karpenter 1.14 NodePool<br>On-Demand `t3.medium` · `t3.large`<br>상한 CPU 8 · 메모리 16Gi<br>빈 노드 10분 뒤 회수, 한 번에 1대씩 축소 | 노드 풀 자동 확장<br>운영 중 최소 1대에서 최소 6대(영역당 2대) · 최대 9대로 조정 |
| 앱 스케일링 | HPA 최소 2 · 최대 15 · CPU 70%<br>metrics-server, podAntiAffinity | 같은 매니페스트<br>평상시 앱 replicas 0 |
| 파드 네트워크 | VPC CNI — 파드에 VPC IP 할당 | VPC-native 별칭 IP — 파드 · 서비스 보조 대역 |
| 인그레스 | AWS Load Balancer Controller → ALB<br>IP 대상, ACM 인증서, HTTPS 리다이렉트 | GKE 내장 인그레스 → Cloud Load Balancing<br>Google 관리 인증서 |
| 파드 권한 | EKS Pod Identity (Pod Identity Agent 애드온) | Workload Identity<br>노드 전용 서비스 계정 (로그 · 지표 쓰기, 이미지 읽기만) |
| 클러스터 접근 | Access Entry<br>관리자 `ClusterAdmin`<br>콘솔 사용자 `AdminView` (읽기) | 승인 네트워크 + Google Cloud IAM |
| 앱 시크릿 | Secrets Manager → Secrets Store CSI (Secret 생성용 동기화 파드) | Secret Manager → GKE SecretSync (클러스터 기능) |
| 스토리지 | EBS CSI 드라이버 애드온 | 내장 CSI, `pd-balanced` 디스크 |
| 트래픽 통제 | NetworkPolicy `default-deny-all` + 서비스별 허용 정책 | 같은 정책 |

### 설계 포인트

| 기준 | 내용 |
|---|---|
| 이식성 | 동일한 앱 정의를 AWS · GCP에서 그대로 실행 |
| 운영 부담 | 5주 일정 내 제어부(API 서버 · etcd) 직접 운영 배제 |
| 비용 | 대기 사이트는 최소 규모로 유지하고 전환 시 확장 |
| 최소 권한 | 파드별 필요 권한만 부여, 장기 키 미사용 |

**① 실행 환경 : 관리형 쿠버네티스 (EKS · GKE)**

- EKS · GKE의 쿠버네티스 API 동일 → **같은 매니페스트로 양쪽에 같은 앱 배포 가능**
- 서비스 주소가 쿠버네티스 DNS 이름이므로 클라우드 전환 시에도 앱 설정 유지, OpenTelemetry 오퍼레이터 · Argo CD도 양쪽 동일 방식 적용

| 대안 | 제외 사유 |
|---|---|
| EC2 + Auto Scaling | 서비스 6종을 두 클라우드에 올리면 서비스마다 스케일링 · 로드밸런서 · 배포 절차를 클라우드별로 별도 구성 필요 |
| ECS · Fargate | AWS 전용, GCP에 동일 정의 적용 불가 |
| Cloud Run | GCP 전용 |
| 직접 구축(kubeadm) | 제어부 고가용성 · 업그레이드 · 백업 부담 → 관리형 선택 |

**② 노드 용량 : EKS는 고정 노드 그룹 + Karpenter, GKE는 노드 풀 자동 확장**

- EKS는 관리형 노드 그룹 2대 고정 운영, 추가 용량은 Karpenter로 확보. Karpenter 컨트롤러가 자신이 관리하는 노드에서 실행될 경우 노드 정리 중 자기 삭제 위험 → **기반 파드용 노드와 탄력 노드 분리**
- 노드 그룹 대수만 조절하는 Cluster Autoscaler 대신, 대기 파드에 맞는 인스턴스를 직접 생성하는 Karpenter 선정. 축소는 빈 노드만 회수(`WhenEmpty`)하도록 설정해 안정성 우선 (트레이드오프 : 비용 최적화 효과 감소)
- GKE는 대기 사이트로 평상시 앱 replicas 0 유지, 전환 시 replicas 증가에 따라 노드 풀 자동 확장으로 노드 추가

**③ 파드 가용성 : HPA 최소 2개 + 파드 분산**

- 노드 1대 장애 시 서비스 유지를 위해 HPA 최소 2개 설정, podAntiAffinity로 같은 서비스의 파드를 서로 다른 노드에 분산
- Argo CD selfHeal이 HPA가 변경한 replicas를 Git 값으로 되돌리지 않도록, 앱 Application의 비교 대상에서 `/spec/replicas` 제외

**④ 권한 · 접근 : Pod Identity · Workload Identity, Access Entry**

- 노드 IAM 역할 방식은 노드의 모든 파드가 같은 권한을 가지므로 파드(서비스 계정) 단위 역할 부여
- EKS는 IRSA 대신 Pod Identity 적용 — 역할 신뢰 정책이 클러스터별 OIDC 공급자에 종속되지 않아 클러스터 재생성 시 연결만 재생성
- 클러스터 접근은 `aws-auth` ConfigMap 대신 EKS API의 Access Entry로 관리, 관리자와 콘솔 읽기 사용자를 정책으로 구분

**⑤ 네트워크 노출 : 프라이빗 노드, API 엔드포인트 허용 IP 제한**

- 노드는 프라이빗 서브넷 배치, 콘솔 · CI 접근용 공개 API 엔드포인트는 허용 IP 대역으로 제한
- 파드 간 통신은 NetworkPolicy로 전체 차단(`default-deny-all`) 후 서비스별 필요한 통신만 허용

### 운영 이슈

| 구분 | 내용 |
|---|---|
| 삭제 순서 | 인그레스가 생성한 ALB는 Terraform state 밖에 있어, 선삭제하지 않으면 네트워크 루트 삭제가 `DependencyViolation`으로 실패<br>→ ALB 선삭제 후 루트 삭제 |
| 노드 풀 변경 | 리전 노드 풀은 초기 노드 수가 영역마다 적용되고, 값 변경 시 노드 풀 교체 발생<br>→ 전체 최소 · 최대 대수로만 조절, 초기값 변경은 무시하도록 고정 |
| 작은 대기 클러스터 | 노드가 적은 대기 클러스터에서 DaemonSet 파드가 CPU 부족으로 Pending 발생<br>→ 상주 파드(관측 에이전트 등)를 포함해 최소 노드 산정 |

## CI/CD 구성 {#cicd}

### 구성

**① Pull 배포 (운영 구성)**

[![CI + Argo CD — Developer → GitHub Actions(Test · Build) → ECR · GAR → GitOps Repo(이미지 태그 갱신) → Argo CD(Diff · Sync) → EKS · GKE](/images/final/cicd-pull-flow.png)](/images/final/cicd-pull-flow.png)

> Git을 기준 상태(desired state)로 두고, Argo CD가 변경을 감지해 클러스터 상태를 비교 · 동기화하며 drift 복구

| 단계 | 주체 | 동작 |
|---|---|---|
| 1 | GitHub Actions | 변경된 서비스만 골라 테스트 · 빌드 · 취약점 스캔<br>`sha-<커밋>` 태그로 ECR · Artifact Registry에 push |
| 2 | GitHub Actions | gitops 저장소의 오버레이 이미지 태그를 커밋 |
| 3 | Argo CD (EKS · GKE) | 같은 gitops 저장소를 조회해 두 클러스터에 동기화 |

| 용도 | 서비스 | 구성 |
|---|---|---|
| 소스 관리 | GitHub (private) | 저장소 5개<br>CODEOWNERS · PR 템플릿<br>브랜치 승격 정책 검사 |
| 빌드 · 테스트 | GitHub Actions | PR (dev · release · main 대상)과 dev push에서 실행<br>변경 서비스만 감지해 테스트(pytest 등) · 이미지 빌드 · 스모크 테스트 |
| 이미지 보안 | Trivy | HIGH · CRITICAL 취약점이 있으면 빌드 실패<br>서드파티 Action은 커밋 SHA로 고정 |
| 이미지 저장 | ECR · Artifact Registry | `sha-<커밋>` 불변 태그를 양쪽에 push<br>기존 태그는 재빌드 없이 재사용 |
| 클라우드 인증 | OIDC · Workload Identity Federation | AWS : OIDC로 역할 위임<br>GCP : Workload Identity Federation<br>장기 액세스 키 없음 |
| 배포 기준 갱신 | GitHub Actions 봇 | gitops 저장소의 `overlays/{eks,gke}` 이미지 태그를 커밋 |
| 매니페스트 | Kustomize · Helm | 앱 : base + 오버레이 (Kustomize)<br>관측 플랫폼 : Helm 차트 버전 고정 |
| 매니페스트 검증 | GitHub Actions | gitops PR마다 YAML 파싱<br>오버레이별 kustomize 렌더링<br>이미지 태그 정책 검사 |
| 배포 | Argo CD (클러스터마다 1개) | App-of-Apps (`root-application-eks` · `gke`)<br>`dev` 브랜치 추적<br>`automated` · `prune` · `selfHeal`<br>실패 시 재시도 5회 |
| 배포 순서 · 권한 | Argo CD sync-wave · AppProject | 플랫폼 → 앱 순서로 배포<br>앱 AppProject 권한 축소 (→ [거버넌스](#governance)) |
| 인프라 적용 | GitHub Actions (수동 실행) | Terraform plan → apply<br>OIDC · WIF 인증 |

**② Push 배포 (아웃바운드 제한 PoC)**

[![아웃바운드 없는 폐쇄망 CD — GitHub Actions → OCI Registry(이미지 · 차트) · Message Queue(버전 · digest) → Argo Events → Argo Workflow(검증 · 배포) → EKS · GKE](/images/final/cicd-push-flow.png)](/images/final/cicd-push-flow.png)

> 클러스터 외부 접근을 제한한 환경에서 이벤트 기반 Push 배포 — 클러스터 내부 컴포넌트가 큐의 배포 이벤트를 조회해 실행

[![폐쇄망 CD PoC — AWS·GCP 확장 구조: GitHub Actions가 AWS에는 SQS · ECR, GCP에는 Pub/Sub · GAR로 배포 이벤트와 차트 전달, 각 클러스터의 Argo Events · Workflow가 Helm 배포](/images/final/cicd-push-multicloud.png)](/images/final/cicd-push-multicloud.png)

> AWS·GCP 확장 구조 — 공통 CI가 클라우드별 Registry(ECR · GAR)와 Queue(SQS · Pub/Sub)로 배포 이벤트 전달

| 단계 | 주체 | 동작 |
|---|---|---|
| 1 | GitHub Actions | OIDC로 AWS 권한을 받아 매니페스트 렌더링<br>자체 ECR 외 이미지가 있으면 중단 |
| 2 | GitHub Actions | Helm 차트로 묶어 ECR에 push (OCI)<br>배포 메시지(커밋 · 차트 버전 · digest)를 SQS로 전송 |
| 3 | Argo Events (EKS) | VPC 엔드포인트로 SQS 메시지를 받아 Argo Workflows 실행 |
| 4 | Argo Workflows (EKS) | ECR의 차트 digest와 메시지 일치 검증<br>→ 차트 pull → `helm upgrade --atomic` 배포<br>실패 시 자동 롤백, 동시 배포는 잠금으로 차단 |

### 설계 포인트

| 기준 | 내용 |
|---|---|
| 일관성 | 한 번 빌드한 동일 이미지를 두 클라우드에 배포 |
| 장애 독립 | 코드 · 빌드 · 배포 기준을 두 클라우드 외부에 두어 한쪽 장애 시에도 유지 |
| 자격증명 | CI와 클러스터 모두 장기 액세스 키 없이 인증 |
| 드리프트 | 수동 변경된 설정의 복구 · 탐지 |

**① CI 도구 : GitHub Actions**

- 코드가 GitHub에 있어 별도 CI 서버 불필요, 코드 저장소와 CI가 클라우드 외부에 있어 한쪽 클라우드 장애 시에도 빌드 경로 유지
- Jenkins(서버 직접 운영 필요), AWS CodeBuild · GCP Cloud Build(단일 클라우드 종속)는 제외

**② 배포 방식 : GitOps Pull (Argo CD)**

- CI의 `kubectl apply` 배포 방식은 CI에 클러스터 관리자 자격증명이 필요하고, 수동 변경 시 Git과 실제 상태 불일치 발생
- Argo CD가 Git을 기준 상태로 조회해 동기화. EKS · GKE가 **동일한 Git 기준으로 동기화** → 전환 시 GCP 앱 배포를 위한 별도 작업 불필요
- Flux 대신 Argo CD 선정 — 동기화 상태 화면 확인, AppProject로 Application별 저장소 · 대상 · 리소스 제한, sync-wave로 배포 순서 지정 가능

**③ 이미지 식별 : 커밋 SHA 불변 태그, 두 레지스트리에 동일 태그**

- `latest` 같은 가변 태그는 두 클러스터의 실행 코드 일치 보장 불가 → `sha-<커밋>` 태그를 ECR · Artifact Registry에 함께 push, 같은 태그가 다른 이미지를 가리키면 오류로 차단
- 각 클러스터는 같은 클라우드 내 레지스트리에서 이미지 수신, 클라우드 간 이미지 전송 의존 제거

**④ 매니페스트 관리 : 앱은 Kustomize, 외부 플랫폼은 Helm**

- 두 클라우드 간 차이(이미지 경로 · DB 목적지 · 시크릿 공급자)가 작고 원본 YAML 가독성 유지를 위해, 앱은 base 하나에 `overlays/{eks,gke}` 패치 적용
- OpenTelemetry 오퍼레이터 · cert-manager 등 외부 소프트웨어는 업스트림 Helm 차트를 버전 고정으로 사용

**⑤ 저장소 · 브랜치 : 저장소 5개, `feature → dev → release → main`**

- DB 소유권 · 빌드 도구 · 매니페스트 묶음의 경계가 일치하는 지점을 기준으로 frontend · accounts · ledger · Infra · gitops 5개 저장소로 분리
- GitHub Free 플랜의 보호 브랜치 미지원 → 브랜치 승격 규칙을 CI 검사로 대체

**⑥ 아웃바운드 제한 환경 : Push 배포 (PoC)**

- 클러스터 인터넷 아웃바운드 차단 시 Argo CD의 GitHub 조회 불가 → 외부에서 AWS 내부(ECR · SQS)로 전달하고 클러스터가 VPC 엔드포인트로 수신하는 방식으로 전환
- 배포물 무결성은 ECR 차트 digest와 SQS 메시지 digest 대조로 확인

## Observability 구성 {#observability}

### 구성

[![관측 스택 구성도 — 앱 파드 자동계측 → otel-agent · otel-cluster → otel-gateway(마스킹 → 배치) → WhaTap · S3 · CloudWatch](/images/final/obs-stack.png)](/images/final/obs-stack.png)

| 계층 | 수집 대상 | 대시보드 |
|---|---|---|
| 애플리케이션 | 트레이스 · 앱 로그 · 런타임 지표 | WhaTap |
| 노드 · 컨테이너 | 노드 자원 지표 · 컨테이너 로그 | WhaTap |
| 클러스터 | 클러스터 상태 지표 · 경고 이벤트 | WhaTap |
| AWS 관리형 | ALB · RDS · Valkey · DMS · VPN | CloudWatch |
| GCP 관리형 | Cloud NAT · Cloud Load Balancing · Cloud SQL · VPN | Cloud Monitoring |

| 용도 | 서비스 | 구성 |
|---|---|---|
| 계측 | OpenTelemetry Operator | Instrumentation 리소스 + 파드 어노테이션 (`inject-java` · `inject-python`)<br>**앱 코드 수정 · 이미지 재빌드 없이** 6종 계측 |
| 노드 · 컨테이너 수집 | `otel-agent` (DaemonSet) | 노드마다 1개<br>노드 자원 지표 · 컨테이너 로그 |
| 클러스터 상태 수집 | `otel-cluster` (Deployment 1개) | 클러스터 상태 지표 · 경고 이벤트<br>1개만 두어 중복 수집 방지 |
| 처리 · 출구 | `otel-gateway` (Deployment 2개) | 클러스터의 유일한 출구<br>메모리 제한(과부하 시 먼저 거절) → 쿠버네티스 속성 부착 → **마스킹** → 배치 |
| APM · 쿠버네티스 화면 | WhaTap | gateway 옆 `whatap-otel` 사이드카로 수신 (베타 기능이라 지표 · 로그 수신 명시적 활성화)<br>쿠버네티스 화면은 WhaTap 오퍼레이터 에이전트 병행 |
| 원본 보관 | S3 | 마스킹을 거친 트레이스 · 로그를 자체 계정에도 보관 |
| AWS 관리형 지표 | CloudWatch | ALB · RDS · Valkey · DMS · VPN<br>DR 대시보드 |
| GCP 관리형 지표 | Cloud Monitoring | Cloud SQL · VPN 터널 · 로드밸런서<br>인프라 대시보드 |
| 배포 순서 | Argo CD sync-wave | 권한 경계 → 시크릿 동기화 → 인증서 → OTel 오퍼레이터 → WhaTap 오퍼레이터 → 앱 |
| 통신 허용 | NetworkPolicy | 수집기로 나가는 OTLP 4317 · 4318 허용<br>`monitoring` 네임스페이스의 스크레이프 허용 |

### 설계 포인트

**목표** : 애플리케이션 코드 수정 없이 두 클라우드에 동일한 관측 체계 구성, 외부 전송 민감정보 통제

**① 계측 방식 : OpenTelemetry 자동계측**

- 파드 어노테이션으로 계측 에이전트 주입, 애플리케이션 코드 · 이미지 무수정
- 벤더 중립 표준으로 EKS · GKE에 동일 구성 적용, 전송 대상은 수집기 설정만으로 변경

**② 민감정보 마스킹 : gateway 수집기 단일 지점**

- 관측 데이터가 외부 SaaS(WhaTap)로 전송되므로, 클러스터의 유일한 출구인 gateway 수집기에서 마스킹, 모든 전송 대상에 동일 규칙 적용

**③ 수집 구조 : 계층별 분리 수집**

- 노드 단위(DaemonSet) · 클러스터 단위(단일 Deployment) · 출구(gateway)로 역할을 분리해 중복 수집 방지와 처리 지점 단일화
- 관리형 서비스 지표는 각 클라우드의 기본 모니터링 사용 — 클러스터 장애 시에도 DB · 복제 · VPN 상태 확인 가능
- WhaTap 쿠버네티스 화면은 제품 구조상 자체 에이전트 필요 → OpenTelemetry와 병행 운영

**④ 배포 순서 : sync-wave로 계측 선행 보장**

- 주입 웹훅보다 앱이 먼저 기동되면 계측 미적용 → 오퍼레이터를 앱보다 먼저 배포하도록 순서 고정

[![WhaTap 애플리케이션 대시보드](/images/final/obs-whatap-apm.png)](/images/final/obs-whatap-apm.png)

> WhaTap 애플리케이션 대시보드 — 수집기를 거친 트레이스로 TPS · 응답시간 · Apdex 확인

[![EKS Primary와 GKE DR의 노드 · 파드 상태](/images/final/obs-whatap-k8s.png)](/images/final/obs-whatap-k8s.png)

> 쿠버네티스 대시보드 — EKS 주 사이트와 GKE 대기 사이트를 함께 표시, 대기 사이트의 최소 구성 유지 여부 확인

[![GCP Cloud Monitoring — Cloud SQL 디스크 · 메모리 · CPU, VPN 터널 4개 송수신](/images/final/obs-gcp-monitoring.png)](/images/final/obs-gcp-monitoring.png)

> GCP 대기 사이트 대시보드 — Cloud SQL 쓰기 연산과 VPN 터널 4개의 트래픽으로 복제 상태 확인

### 문제 해결

**수집기 마스킹 규칙 보완**

- **문제** : 애플리케이션 마스킹 로직 부재, 회원가입 요청 전체가 debug 로그에 기록
- **원인** : 수집기 규칙에서 라우팅번호 누락, 트레이스 내 JWT 미치환, 로그 본문 미검사, 처리 순서 오류(값 삭제가 부분 마스킹보다 먼저 실행)
- **조치** : 속성 전체 · 로그 본문 대상으로 규칙 수정 및 처리 순서 정정. 계좌 · 라우팅번호는 끝 6자리 마스킹, JWT는 치환, 가입 정보는 제거
- **검증** : 실제 로그 형태 4종 재현으로 **잔여 민감값 0개** 확인, 애플리케이션 debug 로깅 제거는 후속 과제로 인계

[![민감 데이터 처리 — 로그 원문 → redaction · transform → WhaTap에 남는 값](/images/final/masking-flow.png)](/images/final/masking-flow.png)

> 수집기 마스킹 흐름 (예시 값) — 원문의 비밀번호 · 주민번호 · 계좌번호를 대시보드에는 마스킹 상태로 기록

**관측 스택 배포 실패 (OutOfSync/Missing)**

첫 동기화 시 관측 Application이 OutOfSync/Missing 상태로 중단 → 차트 스키마와 CRD 대조로 원인 3가지 확인 및 조치

| 구분 | 원인 | 조치 |
|---|---|---|
| 차트 스키마 | OTel 오퍼레이터 차트 values가 스키마 검증 대상<br>→ 없는 키 하나로 렌더링 실패 | 지원되는 키로 교체 |
| 차트 버전 | WhaTap Helm 저장소 주소 404<br>구버전 차트의 CRD 미지원 필드 무시 | 저장소 주소 수정<br>차트 버전 고정 |
| 권한 경계 | WhaTap 에이전트 리소스가 클러스터 범위라 AppProject 허용 목록에서 차단<br>→ 하나가 막혀 15개 리소스 전체 미적용 | AppProject 클러스터 리소스 허용 목록에 명시 |

## 거버넌스 구성 {#governance}

### 구성

[![감사 체인 — AWS 관리 영역 → CloudTrail → S3, EKS 제어부 audit · authenticator → CloudWatch Logs → 변경 내역 분석](/images/final/audit-flow.png)](/images/final/audit-flow.png)

> 감사 체인 구성도(발표 자료) — 그림의 보존 기간(730일 · 2년)과 달리 실제 적용 값은 아래 표 기준

| 용도 | 서비스 | 구성 |
|---|---|---|
| AWS API 기록 | CloudTrail | 멀티 리전 · 글로벌 서비스 이벤트 포함<br>로그 파일 무결성 검증<br>이벤트 선택기<br>① 관리 이벤트 전체<br>② 감사 버킷 자체의 객체 접근 전부<br>③ 텔레메트리 보관 버킷의 삭제만 |
| 기록 보관 | S3 객체 잠금 · KMS | KMS 암호화<br>객체 잠금(Governance) 1일<br>90일 뒤 Glacier, 365일 뒤 삭제 |
| 클러스터 API 기록 | EKS 제어부 로그 → CloudWatch Logs | audit · authenticator 등 5종, 보존 30일<br>Secret · ConfigMap : 본문 없이 기록<br>HPA · Pod · Role : 변경 본문까지 기록 |
| 조회 | CloudWatch Logs Insights | 저장 질의 7개<br>클러스터 변경 행위자, 권한 거부, IAM ↔ 쿠버네티스 사용자 매핑, 송금 앱 변경 이력 등 |
| 감사 화면 | CloudWatch 대시보드 | EKS 감사 대시보드<br>변경 행위자, RBAC 거부, IAM 인증 주체별 활동량 |
| 배포 경로 권한 | Argo CD AppProject | 관측 Application을 별도 AppProject로 분리<br>앱 프로젝트 범위 축소 : 저장소 5 → 1 · 배포 대상 7 → 1 · 클러스터 리소스 8종 → 1종 |
| 시크릿 | Secrets Manager · ESO · Pod Identity | ESO가 액세스 키 없이 Pod Identity로 조회<br>IAM은 관측 경로만 허용<br>사용 가능한 네임스페이스는 2곳으로 제한 |

### 설계 포인트

**배경** : 5인 팀이 클러스터 관리자 권한의 코드 서버 한 대를 계정까지 공유, 변경 발생 시 행위자 추적 불가

**① 감사 기록 : CloudTrail + EKS audit 로그, IAM ARN 기준 연결**

- AWS API 변경은 CloudTrail, 클러스터 내부 변경은 EKS audit · authenticator 로그로 기록
- kubectl 관련 CloudTrail 기록의 IP는 작업자가 아닌 EKS 제어부 IP → 두 기록을 IAM ARN(세션 이름 = 인스턴스 ID) 기준으로 연결해 변경 서버 특정
- 감사 기록은 S3 객체 잠금으로 삭제 · 변조 방지, 감사 버킷 접근도 기록. 데이터 이벤트는 건수 과금이므로 기록 범위를 필요 대상으로 한정

**② 배포 경로 권한 : AppProject 분리 · 축소**

- Argo CD 배포 경로를 통한 클러스터 권한 획득 차단을 위해 앱 프로젝트의 저장소 · 배포 대상 · 클러스터 리소스 범위 축소

**③ 시크릿 관리 : External Secrets Operator**

- 시크릿 값은 Git 대신 Secrets Manager에서 조회. 환경변수 방식 수집기와 다른 네임스페이스에도 전달할 수 있도록 Secrets Store CSI 대신 ESO 사용

[![EKS 감사 대시보드 — 클러스터 변경 행위자, RBAC 거부, IAM 인증 주체별 활동량](/images/final/audit-eks-dashboard.png)](/images/final/audit-eks-dashboard.png)

> EKS 감사 대시보드 — 행위자 ARN · 인증 메시지는 계정 식별값 포함으로 마스킹 처리

### 결과 — GitOps 우회 변경 탐지

[![송금 앱 변경 이력 — Argo CD 컨트롤러의 HPA 변경 사이에 관리 서버 역할의 직접 변경이 섞여 있음](/images/final/audit-eks-changes.png)](/images/final/audit-eks-changes.png)

- 송금 앱 HPA 변경 이력에서 Argo CD 컨트롤러 외 공용 코드 서버 역할의 **직접 변경 3건** 확인(행위자 마스킹), 해당 변경으로 Argo CD 추적 어노테이션 삭제
- 이를 근거로 Argo CD 권한 축소 적용, 시연 후 같은 방식으로 장애 타임라인과 페일백 실패 원인 분석

### 남은 한계

| 구분 | 한계 | 개선안 |
|---|---|---|
| 추적 단위 | 사람이 아니라 서버 단위까지만 특정 | 사람별 SSO 세션 · Access Entry 전환으로 audit에 개인 단위 기록 |
| 서버 권한 | 코드 서버 역할의 클러스터 관리자 권한 유지 | 클러스터 변경은 GitOps로 일원화, 사람 권한은 읽기 위주 |
| 기록 시점 | 트레일 로깅 시작이 시연 다음 날 | 시연 구간은 CloudTrail 기본 이벤트 기록(90일)으로 재구성 |

## 비용 관리 {#cost}

### 구성

| 구분 | 내용 |
|---|---|
| 통합 조회 | OpsNow 멀티클라우드 대시보드로 AWS · GCP 비용과 자산 통합 관리 |
| 실사용 비용 (2026.09) | 멀티클라우드 합계 **$857.21**<br>AWS $651.74 (76%) · GCP $205.47 (24%) |
| 운영 비용 산정 | AWS 월 **$988~1,299**<br>기준 : DB 신규 적재 100GB/월, 평균 20 TPS · 피크 200 TPS, On-Demand, NAT 없는 폐쇄망 |

[![OpsNow 카테고리별 통합 비용 분석 — Virtual Machine · Network · Database · Storage · Others, AWS · GCP 구분](/images/final/cost-category.png)](/images/final/cost-category.png)

> OpsNow 카테고리별 통합 비용 (2026.09) — Virtual Machine 비중이 가장 큼

[![예상 월 운영 비용(AWS) — 리소스 소계 $606~815, 네트워크 소계 $382~484, 월 총비용 $988~1,299](/images/final/cost-monthly-estimate.png)](/images/final/cost-monthly-estimate.png)

> 예상 월 운영 비용 (AWS) — 폐쇄망 구성 시 NAT 대신 PrivateLink(Interface Endpoint 14종 × 2AZ)가 네트워크 비용의 최대 항목

### 설계 포인트

- **비용 가시화** : 두 클라우드 비용을 한 화면에서 카테고리 · 프로젝트별로 조회, 대기 사이트(GCP) 비용 비중 확인
- **산정 기준 명시** : 데이터 적재량 · TPS · 과금 방식 · 네트워크 구성을 전제로 항목별 월 비용 범위 산정
- **구성 변경의 비용 영향** : 아웃바운드 제한 구성(②)은 NAT 비용이 없어지는 대신 PrivateLink · 모니터링 EC2 · WAF 등 신규 항목 발생

## 결과와 검증

| 구분 | 내용 |
|---|---|
| 구현 | 인프라 · DR : AWS · GCP 양 사이트, HA VPN, DMS CDC<br>클러스터 · 배포 : EKS · GKE, GitOps CI/CD<br>관측 : OpenTelemetry, 수집기 마스킹, 복제 · 장애 알림<br>거버넌스 : 감사 체인 |
| 시연에서 확인 | 실제 데이터의 GCP 복제<br>장애 주입 후 GCP에서 쓰기 처리 |
| 측정 | 복제 슬롯 적체 최대 9GB → 0.06GB<br>마스킹 재현 로그 잔여 민감값 0개<br>RTO : 경보 수신 → 서비스 정상화 30분 이내 |
| 미검증 | RPO 수치 (부하 상태의 평상시 CDC 복제 지연 미측정)<br>페일백 완료 |

> 교육 과정 시연 환경 — 실제 사용자 트래픽 없음

## 회고

- **RPO는 설정값이 아닌 측정값** : 비동기 복제의 RPO는 장애 시점의 복제 지연 → 목표 설정 전 감지 가능한 최소 시간과 평상시 지연 측정 선행 필요
- **활성화와 동작은 별개** : 마스킹 · 알람이 정상 동작한다고 판단한 지점을 실제 데이터로 재검증, 누락 발견
- **GitOps는 우회 경로 차단까지 포함** : selfHeal이 있어도 클러스터 관리자 권한의 직접 변경은 추적 곤란 → 배포 경로 권한 축소와 감사 로그 기반 변경 확인 병행 필요
- **유지할 선택** : 페일백 가능한 복제 도구, 동일 Git 기준의 두 클러스터, 마스킹 지점 단일화, 컴포넌트 루트, Argo CD 권한 경계
- **개선할 선택** : DMS 코드 일원화, DMS · 대기 DB 고가용성 확보, 시연 전 측정점(DNS 전환 · 앱 준비 시각) 정의

> 코드 작성 일부에 AI 도구(Claude Code) 활용, 문제 정의 · 설계 판단 · 검증은 직접 수행
