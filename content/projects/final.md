---
title: "AWS · GCP 멀티클라우드 재해복구(DR) 인프라 구축"
kicker: "KDT 최종 프로젝트"
summary: "구글 샘플 뱅킹 앱 Bank of Anthos(마이크로서비스 6종)를 AWS 주 사이트와 GCP 대기 사이트에 걸쳐 운영하고, DMS CDC 복제 · HA VPN · 앱 무수정 관측 · 감사 체인으로 클라우드 단위 장애에 대비했습니다."
description: "AWS EKS 주 사이트와 GCP 대기 사이트를 잇는 크로스클라우드 재해복구 — EKS · GKE, GitOps CI/CD, DMS CDC, HA VPN, Terraform, OpenTelemetry, 감사 체인"
meta:
  - { label: "기간", value: "2026.08.31 – 10.02 (5주)" }
  - { label: "과정", value: "KDT 멀티클라우드 엔지니어 부트캠프 4기 · 최종 프로젝트" }
  - { label: "담당 파트", value: "Database(DR) · Observability · Governance" }
  - { label: "핵심 기술", value: "Terraform · EKS · GKE · Argo CD · DMS · Cloud SQL · OpenTelemetry" }
repos:
  - { label: "프로젝트 문서 저장소", url: "https://github.com/swoobuntu/multicloud-dr-bank-of-anthos" }
---

## 프로젝트 요약

| 항목 | 내용 |
|---|---|
| 목적 | 샘플 뱅킹 앱을 AWS 주 사이트와 GCP 대기 사이트에 걸쳐 운영하고, 클라우드 단위 장애에 대비한 재해복구를 구축 · 시연 |
| 대상 | 구글 샘플 뱅킹 앱 Bank of Anthos — 마이크로서비스 6종(Java 3 · Python 3), 로그인 · 입금 · 송금 · 잔액 · 거래내역 기능, PostgreSQL 2개 DB (accounts · ledger) |
| 구조 | AWS 서울(EKS · RDS) 주 사이트 → AWS DMS CDC → HA VPN → GCP 오사카(GKE · Cloud SQL) 대기 사이트 |
| 담당 파트 | **Database(DR)** · **Observability** · **Governance** |

| 구분 | 항목 | 핵심 결정 | 주요 서비스 |
|---|---|---|---|
| 공통 플랫폼 | [클러스터 구성](#platform-cluster) | 두 클라우드에서 같은 앱 정의 실행, 기반 노드와 탄력 노드 분리 | EKS · Karpenter · GKE · HPA · Pod Identity |
| 공통 플랫폼 | [CI/CD 구성](#platform-cicd) | 한 번 빌드해 두 레지스트리로, 배포는 Git을 당기는 GitOps | GitHub Actions · ECR · Artifact Registry · Argo CD · Kustomize |
| 담당 파트 | [Database(DR)](#part-dr) | 자동 전환 대신 승인 후 전환, Pilot Light, 비동기 CDC, AWS DMS | Terraform · HA VPN · RDS · Cloud SQL · DMS · CloudWatch |
| 담당 파트 | [Observability](#part-obs) | 앱 무수정 자동계측, 출구 하나에서 마스킹 | OpenTelemetry · WhaTap · CloudWatch · Cloud Monitoring |
| 담당 파트 | [Governance](#part-gov) | 두 감사 기록을 IAM ARN으로 연결, 배포 경로 권한 축소 | CloudTrail · S3 객체 잠금 · EKS audit · Argo CD AppProject · ESO |

**프로젝트 전체의 설계 기준**

1. 클라우드 하나가 통째로 사라져도 건너갔다가 돌아올 수 있는가
2. 같은 앱 정의 · 같은 배포 방식이 두 클라우드에서 그대로 동작하는가
3. 앱 코드를 고치지 않는가
4. 민감정보가 나가는 출구가 하나인가

> 각 항목은 **설계 근거와 결정 기준** → **구축 — 용도별 서비스** → 문제 해결 순서로 정리했습니다.

## 전체 구조

두 구성을 모두 구축했습니다. ①로 서비스를 먼저 완성한 뒤, 은행권 결제 서비스처럼 **서버의 인터넷 아웃바운드를 제한하는 환경**에서도 운영할 수 있도록 CI/CD와 관측을 다시 설계한 것이 ②이며, PoC 단계까지 진행했습니다.

| 구분 | ① NAT-GW 기반 구성 | ② 아웃바운드 제한 구성 (PoC) |
|---|---|---|
| 목적 | 멀티클라우드 DR 서비스 구축 | 인터넷 아웃바운드 없이 배포 · 운영 |
| 배포 방식 | **Pull** — Argo CD가 GitHub을 조회 | **Push** — GitHub Actions가 ECR · SQS에 전달 |
| 인터넷 출구 | 프라이빗 서브넷 → AZ별 NAT-GW | 없음 — AWS 서비스는 VPC 엔드포인트로 |
| 관측 | OpenTelemetry → WhaTap (외부 SaaS) | Prometheus · Grafana · Tempo · Loki (VPC 내부) |

> 그림의 파란 상자와 빨간 상자는 두 구성이 서로 다른 부분입니다. 그림을 누르면 원본 크기로 열립니다.

### ① NAT-GW 기반 구성

[![아키텍처 ① — NAT-GW 기반, Argo CD GitOps, OpenTelemetry · WhaTap 관측](/images/final-architecture-1.png)](/images/final-architecture-1.png)

- **같은 Git, 두 클러스터** — EKS와 GKE의 Argo CD가 같은 gitops 저장소를 당겨 같은 앱을 올립니다. 배포 흐름은 [CI/CD 구성](#platform-cicd)에 정리했습니다.
- **한계** — 클러스터에서 인터넷으로 나가는 경로가 항상 열려 있어, 아웃바운드를 제한하는 환경에는 맞지 않습니다.

### ② 아웃바운드 제한 구성 (PoC)

[![아키텍처 ② — 아웃바운드 제한 구성, Argo Events · Workflows, Prometheus · Grafana · Tempo · Loki 관측](/images/final-architecture-2.png)](/images/final-architecture-2.png)

- **배경** — 금융권처럼 서버가 인터넷으로 나가는 경로를 막는 환경에서는 ①의 두 가지가 동작하지 않습니다. 클러스터의 Argo CD가 GitHub을 조회하는 것과, 관측 데이터를 외부 SaaS로 보내는 것입니다.
- **아웃바운드 0 · Pull → Push** — NAT-GW를 없애고, 외부(GitHub)가 AWS 안의 ECR · SQS에 넣어 두면 클러스터는 VPC 엔드포인트로 꺼내기만 합니다.
- **관측 내재화** — 외부 SaaS 대신 VPC 안의 Prometheus · Grafana · Tempo · Loki로 지표 · 트레이스 · 로그를 모읍니다.
- **대가** — SQS, Argo Events · Workflows, VPC 엔드포인트, 자체 관측 스택까지 직접 운영할 구성 요소가 늘어납니다.

## 공통 플랫폼 ① 클러스터 구성 {#platform-cluster}

> 팀 공통 구성입니다. 본인은 EKS 모듈 리팩터와 IAM 모듈 분리, GKE Terraform 루트 작성을 맡았고, Karpenter · HPA · 애드온 운영은 팀원이 구현했습니다.

### 설계 근거와 결정 기준

**결정 기준**

| 기준 | 내용 |
|---|---|
| 이식성 | 같은 앱 정의를 AWS와 GCP에서 그대로 실행할 수 있는가 |
| 운영 부담 | 5주 동안 제어부(API 서버 · etcd) 운영을 따로 떠안지 않는가 |
| 비용 | 대기 사이트는 최소 규모로 두고, 전환할 때 늘어날 수 있는가 |
| 최소 권한 | 파드마다 필요한 권한만 받고, 장기 키를 두지 않는가 |

**① 실행 환경 → 쿠버네티스 (EKS · GKE)**

- EKS는 과제 요구사항이기도 했지만, DR 관점의 이유는 따로 있었습니다. 쿠버네티스 API는 EKS와 GKE에서 같아서, **같은 매니페스트로 양쪽에 같은 앱을 올릴 수 있다**는 점이 DR 설계의 전제였습니다.
- 서비스 주소가 쿠버네티스 DNS 이름이라 클라우드가 바뀌어도 앱 설정이 그대로이고, OpenTelemetry 오퍼레이터 · Argo CD 같은 오퍼레이터도 양쪽에서 같은 방식으로 씁니다.

| 대안 | 제외한 이유 |
|---|---|
| EC2 + Auto Scaling | 서비스 6종을 두 클라우드에 올리면 서비스마다 스케일링 · 로드밸런서 · 배포 절차를 클라우드별로 따로 만들어야 함 |
| ECS · Fargate | AWS 전용이라 GCP에 같은 정의를 쓸 수 없음 |
| Cloud Run | GCP 전용 |
| 직접 구축(kubeadm) | 제어부의 고가용성 · 업그레이드 · 백업이 별도 과제가 됨 → 관리형 선택 |

**② 노드 용량 → EKS는 고정 노드 그룹 + Karpenter, GKE는 노드 풀 자동 확장**

- EKS는 관리형 노드 그룹 2대를 고정으로 두고, 늘어나는 용량은 Karpenter가 맡습니다. Karpenter 컨트롤러가 자기가 관리하는 노드 위에서 돌면 노드를 정리하다 자기 자신을 지울 수 있어, **기반 파드용 노드와 탄력 노드를 나눴습니다**.
- Cluster Autoscaler는 노드 그룹의 대수만 조절하지만, Karpenter는 대기 중인 파드를 보고 맞는 인스턴스를 직접 띄웁니다. 축소는 빈 노드만 회수(`WhenEmpty`)하게 해 안정성을 우선했고, 그만큼 비용 최적화는 덜 됩니다.
- GKE는 대기 사이트라 앱 replicas를 평상시 0으로 두고, 전환할 때 replicas를 올리면 노드 풀 자동 확장이 노드를 붙입니다.

**③ 파드 가용성 → HPA 최소 2개 + 파드 분산**

- HPA 최소 2개는 노드 1대가 죽어도 서비스를 유지하기 위한 값이고, podAntiAffinity로 같은 서비스의 파드를 다른 노드에 나눕니다.
- Argo CD의 selfHeal이 HPA가 바꾼 replicas를 Git 값으로 되돌리지 않도록, 앱 Application에서 `/spec/replicas`를 비교 대상에서 뺐습니다.

**④ 권한과 접근 → Pod Identity · Workload Identity, Access Entry**

- 노드 IAM 역할에 권한을 주면 그 노드의 모든 파드가 같은 권한을 갖습니다. 파드(서비스 계정) 단위로 역할을 줬습니다.
- EKS는 IRSA 대신 Pod Identity를 썼습니다. 역할 신뢰 정책이 클러스터별 OIDC 공급자에 묶이지 않아, 클러스터를 다시 만들어도 연결만 다시 만들면 됩니다.
- 클러스터 접근은 `aws-auth` ConfigMap 대신 EKS API의 Access Entry로 관리해, 관리자와 콘솔 읽기 사용자를 정책으로 나눴습니다.

**⑤ 네트워크 노출 → 프라이빗 노드, API 엔드포인트는 허용 IP만**

- 노드는 프라이빗 서브넷에 두고, 콘솔 · CI 접근을 위해 남긴 공개 API 엔드포인트는 허용 IP 대역으로 좁혔습니다.
- 파드 사이 통신은 NetworkPolicy로 전부 막은 뒤(`default-deny-all`) 서비스별로 필요한 통신만 열었습니다.

### 구축 — 용도별 서비스

| 용도 | EKS · AWS 서울 (주 사이트) | GKE · GCP 오사카 (대기 사이트) |
|---|---|---|
| 제어부 | EKS 1.36, 프라이빗 서브넷, API 엔드포인트 public + private(public은 허용 IP만), 제어부 로그 5종 | GKE 리전 클러스터, 프라이빗 노드, 승인 네트워크로 API 접근 제한, 릴리스 채널 자동 업그레이드 |
| 기반 노드 | 관리형 노드 그룹 `t3.large` On-Demand 2대 고정, AL2023, 디스크 30GB | 리전 노드 풀 `e2-standard-2`, 3개 영역 분산, 자동 복구 · 자동 업그레이드 |
| 탄력 노드 | Karpenter 1.14 NodePool — On-Demand `t3.medium` · `t3.large`, 상한 CPU 8 · 메모리 16Gi, 빈 노드 10분 뒤 회수, 한 번에 1대씩 축소 | 노드 풀 자동 확장 — 운영 중 최소 1대에서 최소 6대(영역당 2대) · 최대 9대로 조정 |
| 앱 스케일링 | HPA 최소 2 · 최대 15 · CPU 70%, metrics-server, podAntiAffinity | 같은 매니페스트, 평상시 앱 replicas 0 |
| 파드 네트워크 | VPC CNI — 파드에 VPC IP 할당 | VPC-native 별칭 IP — 파드 · 서비스 보조 대역 |
| 인그레스 | AWS Load Balancer Controller → ALB (IP 대상, ACM 인증서, HTTPS 리다이렉트) | GKE 내장 인그레스 → Cloud Load Balancing, Google 관리 인증서 |
| 파드 권한 | EKS Pod Identity (Pod Identity Agent 애드온) | Workload Identity, 노드 전용 서비스 계정(로그 · 지표 쓰기, 이미지 읽기만) |
| 클러스터 접근 | Access Entry — 관리자 `ClusterAdmin`, 콘솔 사용자 `AdminView`(읽기) | 승인 네트워크 + Google Cloud IAM |
| 앱 시크릿 | Secrets Manager → Secrets Store CSI (Secret 생성용 동기화 파드) | Secret Manager → GKE SecretSync (클러스터 기능) |
| 스토리지 | EBS CSI 드라이버 애드온 | 내장 CSI, `pd-balanced` 디스크 |
| 트래픽 통제 | NetworkPolicy `default-deny-all` + 서비스별 허용 정책 | 같은 정책 |

### 운영 중 확인한 점

| 구분 | 내용 |
|---|---|
| 삭제 순서 | 인그레스가 만든 ALB는 Terraform state에 없어서, 먼저 지우지 않으면 네트워크 루트 삭제가 `DependencyViolation`으로 막힘 |
| 노드 풀 변경 | 리전 노드 풀은 초기 노드 수가 영역마다 적용되고 이 값을 바꾸면 노드 풀이 교체됨 → 전체 최소 · 최대 대수로만 조절하고 초기값 변경은 무시하도록 고정 |
| 작은 대기 클러스터 | 노드가 적은 대기 클러스터에서 DaemonSet 파드가 CPU 부족으로 Pending이 되는 일이 있었음 → 상주 파드(관측 에이전트 등)까지 고려해 최소 노드를 잡아야 함 |

## 공통 플랫폼 ② CI/CD 구성 {#platform-cicd}

> 팀 공통 구성입니다. CI 파이프라인과 GitOps 설치 · 스크립트는 팀원이 구현했고, 본인은 저장소 경계 설계와 Argo CD 권한 경계(AppProject 분리 · 축소)를 맡았습니다.

### 설계 근거와 결정 기준

**결정 기준**

| 기준 | 내용 |
|---|---|
| 일관성 | 한 번 빌드한 같은 이미지가 두 클라우드에 똑같이 배포되는가 |
| 장애 독립 | 코드 · 빌드 · 배포 기준이 두 클라우드 밖에 있어 한쪽 장애에도 남는가 |
| 자격증명 | CI와 클러스터가 장기 액세스 키 없이 인증하는가 |
| 드리프트 | 손으로 바꾼 설정을 되돌리거나 찾아낼 수 있는가 |

**① CI 도구 → GitHub Actions**

- 코드가 GitHub에 있어 별도 CI 서버가 필요 없고, 코드 저장소와 CI가 클라우드 밖에 있어 한쪽 클라우드가 장애여도 빌드 경로가 남습니다.
- Jenkins는 서버를 직접 운영해야 하고, AWS CodeBuild · GCP Cloud Build는 각자 한 클라우드에 묶입니다.

**② 배포 방식 → GitOps Pull (Argo CD)**

- CI가 `kubectl apply`로 밀어 넣는 방식은 CI가 클러스터 관리자 자격증명을 가져야 하고, 누가 손으로 바꾸면 Git과 실제가 어긋난 채 남습니다.
- GitOps는 클러스터 안의 Argo CD가 Git을 원하는 상태로 보고 당겨서 맞춥니다. EKS와 GKE가 **같은 Git을 당기므로** 전환 때 GCP에 같은 앱을 올리는 데 따로 할 일이 없습니다.
- Flux 대신 Argo CD를 고른 이유는 동기화 상태를 화면으로 볼 수 있고, AppProject로 Application마다 저장소 · 대상 · 리소스를 제한하며, sync-wave로 배포 순서를 정할 수 있어서입니다.

**③ 이미지 식별 → 커밋 SHA 불변 태그, 두 레지스트리에 같은 태그**

- `latest`처럼 움직이는 태그는 두 클러스터가 같은 코드를 돌리는지 보장하지 못합니다. `sha-<커밋>` 태그를 ECR과 Artifact Registry에 함께 올리고, 같은 태그가 다른 이미지를 가리키면 오류로 막았습니다.
- 각 클러스터는 같은 클라우드 안의 레지스트리에서 이미지를 받아, 클라우드 간 이미지 전송에 의존하지 않습니다.

**④ 매니페스트 관리 → 앱은 Kustomize, 외부 플랫폼은 Helm**

- 두 클라우드의 차이(이미지 경로 · DB 목적지 · 시크릿 공급자)는 작고 원본 YAML은 읽기 쉽게 두고 싶어서, 앱은 base 하나에 `overlays/{eks,gke}` 패치를 덧씌웠습니다.
- OpenTelemetry 오퍼레이터 · cert-manager 같은 외부 소프트웨어는 업스트림 Helm 차트를 버전 고정으로 받았습니다.

**⑤ 저장소 · 브랜치 → 저장소 5개, `feature → dev → release → main`**

- DB 소유권, 빌드 도구, 매니페스트 묶음의 경계가 같은 자리에서 갈라져 frontend · accounts · ledger · Infra · gitops 5개로 나눴습니다.
- GitHub Free 플랜이라 보호 브랜치를 쓸 수 없어서, 브랜치 승격 규칙을 CI 검사로 대신했습니다.

**⑥ 아웃바운드 제한 환경 → Push 배포 (PoC)**

- 클러스터가 인터넷으로 나갈 수 없으면 Argo CD가 GitHub을 당길 수 없습니다. 그래서 외부가 AWS 안(ECR · SQS)에 넣고, 클러스터는 VPC 엔드포인트로 꺼내는 방식으로 뒤집었습니다.

### 구축 — 용도별 서비스

**① Pull 배포 (운영 구성)**

| 단계 | 주체 | 동작 |
|---|---|---|
| 1 | GitHub Actions | 변경된 서비스만 골라 테스트 · 빌드 · 취약점 스캔 후 `sha-<커밋>` 태그로 ECR · Artifact Registry에 push |
| 2 | GitHub Actions | gitops 저장소의 오버레이 이미지 태그를 커밋 |
| 3 | Argo CD (EKS · GKE) | 같은 gitops 저장소를 조회해 두 클러스터에 동기화 |

| 용도 | 서비스 | 구성 |
|---|---|---|
| 소스 관리 | GitHub (private) | 저장소 5개, CODEOWNERS · PR 템플릿, 브랜치 승격 정책 검사 |
| 빌드 · 테스트 | GitHub Actions | PR(dev · release · main 대상)과 dev push에서 실행, 변경 서비스만 감지해 테스트(pytest 등) · 이미지 빌드 · 스모크 테스트 |
| 이미지 보안 | Trivy | HIGH · CRITICAL 취약점이 있으면 빌드 실패, 서드파티 Action은 커밋 SHA로 고정 |
| 이미지 저장 | ECR · Artifact Registry | `sha-<커밋>` 불변 태그를 양쪽에 push, 이미 있는 태그는 재빌드 없이 재사용 |
| 클라우드 인증 | OIDC · Workload Identity Federation | AWS는 OIDC로 역할 위임, GCP는 WIF — 장기 액세스 키 없음 |
| 배포 기준 갱신 | GitHub Actions 봇 | gitops 저장소의 `overlays/{eks,gke}` 이미지 태그를 커밋 |
| 매니페스트 | Kustomize · Helm | 앱 base + 오버레이, 관측 플랫폼은 Helm 차트 버전 고정 |
| 매니페스트 검증 | GitHub Actions | gitops PR마다 YAML 파싱, 오버레이별 kustomize 렌더링, 이미지 태그 정책 검사 |
| 배포 | Argo CD (클러스터마다 1개) | App-of-Apps(`root-application-eks` · `gke`), `dev` 브랜치 추적, `automated` · `prune` · `selfHeal`, 실패 시 재시도 5회 |
| 배포 순서 · 권한 | Argo CD sync-wave · AppProject | 플랫폼 → 앱 순서로 배포, 앱 AppProject 권한 축소(→ [Governance](#part-gov)) |
| 인프라 적용 | GitHub Actions (수동 실행) | Terraform plan → apply, OIDC · WIF 인증 |

**② Push 배포 (아웃바운드 제한 PoC)**

| 단계 | 주체 | 동작 |
|---|---|---|
| 1 | GitHub Actions | OIDC로 AWS 권한을 받아 매니페스트 렌더링 · 우리 ECR 외 이미지가 있으면 중단 |
| 2 | GitHub Actions | Helm 차트로 묶어 ECR에 push(OCI) · 배포 메시지(커밋 · 차트 버전 · digest)를 SQS로 전송 |
| 3 | Argo Events (EKS) | VPC 엔드포인트로 SQS 메시지를 받아 Argo Workflows 실행 |
| 4 | Argo Workflows (EKS) | ECR의 차트 digest가 메시지와 같은지 검증 → 차트 pull → `helm upgrade --atomic` 배포 |

| 용도 | 서비스 | 구성 |
|---|---|---|
| 배포물 저장 | ECR (OCI 차트) | 이미지와 Helm 차트를 함께 보관, 우리 ECR 이미지만 허용 |
| 배포 신호 | SQS | 커밋 · 차트 버전 · digest를 담은 배포 메시지 |
| 사설 경로 | VPC 엔드포인트 | 클러스터가 인터넷 없이 ECR · SQS에 접근 |
| 수신 · 실행 | Argo Events · Argo Workflows | digest 검증 후 배포, 실패 시 자동 롤백(`--atomic`), 동시 배포는 잠금으로 차단 |

## 담당 파트 ① Database(DR) {#part-dr}

### 설계 근거와 결정 기준

**목표** — 클라우드 하나가 통째로 장애를 일으켜도 서비스를 이어 가고, 그때 잃는 데이터가 얼마인지 설명할 수 있어야 합니다.

**결정 기준**

| 기준 | 내용 |
|---|---|
| 복귀 가능성 | 건너간 뒤 다시 돌아오는 경로(페일백)가 도구 안에 있는가 |
| 정합성 | 양쪽이 동시에 쓰기를 받는 split-brain이 생기지 않는가 |
| 주 사이트 보호 | DR 때문에 평상시 주 사이트의 가용성이 떨어지지 않는가 |
| 비용 · 일정 | 5주 · 5인 · 교육용 예산 안에서 대기 비용을 줄일 수 있는가 |

**① RPO 0과 자동 전환, 둘 중 무엇을 포기할까 → 자동 전환을 포기하고 승인 후 전환**

- 실패 도메인이 AWS · GCP 두 곳뿐입니다. 연결이 끊기면 대기 사이트는 주 DB가 죽었는지 네트워크만 끊겼는지 구분할 수 없고, 다수결(쿼럼)로 판정하려면 독립된 장애 단위가 세 곳 이상 필요합니다.
- 잘못 자동 전환하면 양쪽이 동시에 쓰기를 받는 split-brain이 생기고, 계좌 잔액은 나중에 합칠 수 없습니다. **오판의 비용이 전환 지연보다 크다**고 판단했습니다.
- 대신 감지 · 알림 · 전환 요청까지는 자동화하고, 실행만 사람이 승인하게 했습니다.

**② 대기 사이트를 얼마나 켜 둘까 → Pilot Light**

- Active-Active는 클라우드 간 양방향 쓰기 충돌이 핵심 난제였고, 대기 비용도 줄여야 했습니다.
- GCP에는 DB 복제본과 최소 클러스터만 상시 두고, 앱은 전환할 때 띄웁니다.
- 대가는 전환 시간(RTO)입니다.

**③ 복제는 동기로 할까 → 클라우드 사이는 비동기 CDC, 동기는 리전 안에서만**

- 클라우드 간 동기 복제는 송금마다 VPN 왕복을 기다리고, VPN만 끊겨도 멀쩡한 AWS의 쓰기까지 멈춥니다. **DR 때문에 주 사이트의 가용성이 떨어지는 셈**입니다.
- AZ 장애는 RDS Multi-AZ(동기 복제)로 리전 안에서 처리했습니다.
- 대가로 RPO는 0이 아니라 **장애 순간의 복제 지연**이 되고, 이를 알람으로 감시했습니다.

**④ 복제 도구는 무엇으로 할까 → AWS DMS**

- 기준은 "건너갔다가 돌아올 수 있는가"였습니다. GCP DMS는 대상 승격이 비가역이라 돌아오는 경로가 없고, AWS DMS는 Cloud SQL을 소스로도 받습니다.
- 대가로 GCP DMS의 무과금과 스키마 충실도를 포기했고, DMS가 시퀀스를 복제하지 않아 전환 때 시퀀스 보정이 필요합니다.

**⑤ 복제 방향과 경로는 → AWS → GCP 단방향, HA VPN + BGP**

- 쓰기 지점이 하나라 split-brain이 생기지 않습니다.
- DB를 인터넷에 열지 않고 사설 경로로만 복제합니다. 전용선은 비용과 개통 기간 때문에 제외했고, 터널 4개와 BGP로 한 터널이 끊겨도 자동으로 우회합니다.
- 대가로 페일백 때 GCP에만 쓰인 데이터를 따로 처리해야 하고, 경로 문제를 디버깅할 지점이 늘어납니다.

**⑥ 트래픽은 어떻게 넘길까 → DNS 이중 위임, 승인 후 전환**

- DNS를 Route 53에만 두면 AWS 장애 때 전환 수단까지 영향을 받을 수 있어, Route 53과 Cloud DNS에 함께 위임했습니다.
- 헬스체크 자동 장애조치는 쓰지 않았습니다. DB 승격이 수동인데 DNS만 자동으로 넘어가면 GCP 앱이 쓸 DB가 없기 때문입니다.

**결정 결과**

| 구분 | PRIMARY · AWS 서울 | PILOT LIGHT · GCP 오사카 |
|---|---|---|
| 클러스터 | EKS — 서비스 파드 운영, 정상 트래픽 처리 | GKE — 최소 노드 풀만 상시, 앱 replicas 평상시 0 |
| DB | RDS PostgreSQL 16 (Multi-AZ) — 읽기 · 쓰기, DMS 원본 | Cloud SQL PostgreSQL 16 (단일 영역) — DMS 복제 대상, 앱 쓰기 차단 |
| 전환 | 감지 · 알림 · 전환 요청(자동) → 사람 승인 → DMS 중지 · 시퀀스 보정 → GitOps로 GKE 앱 기동 → DNS 전환 | |

| 지표 | 목표 | 산정 근거 |
|---|---|---|
| RTO | 30분 | 장애 탐지 · DR 선언 최대 10분 + 대기 클러스터 구동 최대 15분 + DNS 전환 최대 5분(TTL 60초) |
| RPO | 5분 | "DMS CDC면 수 분"이라는 범주에서 정한 값. 실측 뒤 알람 기준을 다시 세움 |

### 구축 — 용도별 서비스

| 용도 | 서비스 | 구성 |
|---|---|---|
| 인프라 코드 | Terraform | 단일 루트를 컴포넌트 루트로 분리 — AWS 8(core · eks · rds · cache · ops · db-bootstrap · observability · dms), GCP 4(core · cloudsql · gke · ops), 연결 1(net-link) |
| 인프라 코드 | Terraform remote state · S3 | 각 루트는 core만 읽어 의존 1단. RDS 인바운드를 EKS 보안그룹 대신 프라이빗 서브넷 대역으로 허용해 DB 루트가 클러스터 루트를 몰라도 되게 함. state는 S3 key 분리 + `use_lockfile` |
| 사이트 간 네트워크 | AWS VGW · Site-to-Site VPN ↔ GCP HA VPN · Cloud Router | 터널 4개 · BGP 세션 4개. `net-link` 한 루트가 AWS · GCP 프로바이더를 함께 써서 양쪽 주소 · 공유키를 한 번의 plan/apply로 맞춤 |
| 사이트 간 네트워크 | GCP PSA 피어링 | Cloud SQL이 구글 관리 VPC에 있어, 커스텀 경로 내보내기를 켜야 AWS 대역으로 응답이 돌아옴 |
| 주 DB | RDS PostgreSQL 16 | Multi-AZ, 논리 복제 활성화(`rds.logical_replication=1`), 프라이빗 서브넷 |
| 대기 DB | Cloud SQL PostgreSQL 16 | 사설 IP만 사용, 단일 영역, 복제 대상 · 앱 쓰기 차단 |
| 복제 | AWS DMS | Full Load + CDC, 태스크 2개(accounts · ledger), DB별 복제 슬롯 2개, 대상 스키마를 미리 만들고 적재, 하트비트 5분 |
| 복제 감시 | CloudWatch 알람 · DMS 이벤트 구독 | 복제 지연 120초 × 2회(5분 목표) · 60초 × 1회(3분 목표), 복제 슬롯 WAL 적체 1GB |
| 장애 공지 수신 | AWS Health · EventBridge · SNS | 서울 · 오리건 두 리전에서 수신 (리전 장애 때 그 리전의 알림도 끊기는 문제 대비) |
| 트래픽 전환 | Route 53 · Cloud DNS | 두 제공자에 이중 위임, TTL 60초, 승인 후 수동 전환 |
| 운영 화면 | CloudWatch 대시보드 | DR DB · DMS · 감사 3종 — 클러스터가 죽어도 남는 화면 |

[![CloudWatch DR 운영 대시보드 — RDS 용량 · 부하, DMS CDC 지연, 알람](/images/final/obs-cloudwatch-dr.png)](/images/final/obs-cloudwatch-dr.png)

> CloudWatch DR 운영 대시보드. DMS CDC 지연을 RPO의 대리 지표로 봅니다.

[![DR 절차 — CloudWatch 경보 → EventBridge → Lambda → Slack · PR → 승인 후 GitHub Actions로 GCP 기동](/images/final/dr-procedure.png)](/images/final/dr-procedure.png)

> DR 절차. 하위 경보(ALB · RDS · DMS)가 모두 울려야 복합 경보가 울리고, 알림 · PR 생성 → 승인 후 GCP 기동으로 이어집니다. 감지 · 승인 자동화는 팀원이 구현했습니다.

### 문제 해결

**복제는 멀쩡한데 소스 디스크가 차오른다**

- **문제** — 복제 지연은 0초인데, 소스 DB의 복제 슬롯이 붙잡은 변경 로그(WAL)가 **최대 9GB**까지 불어났습니다.
- **원인** — 지표를 10분 단위로 쪼개 보니 5분마다 64MB씩 일정하게 늘고 있었습니다. RDS는 유휴 상태에서도 5분마다 WAL 세그먼트를 넘기는데, DMS 하트비트가 꺼져 있어 트래픽이 없으면 슬롯이 앞으로 나아가지 못한 것입니다.
- **조치 · 결과** — DMS 하트비트를 5분 주기로 켜자 약 5분 뒤 **5.25GB → 0.06GB**로 떨어졌고, 재발 감지용 1GB 알람을 추가했습니다.

**RPO 알람이 목표보다 늦게 울린다**

- **문제** — 기존 복제 지연 알람(180초 × 3회)은 복제가 완전히 멈추면 약 6분 뒤에야 울려 5분 목표를 넘었습니다.
- **조치** — DMS 지표가 1분 단위로 나오는 것을 확인하고, 5분 목표용 120초 × 2회와 3분 목표용 60초 × 1회를 함께 두었습니다.

**장애 주입 시연을 기록으로 다시 읽다**

시연 뒤 CloudTrail · CloudWatch · GCP Cloud Monitoring 기록을 시각순으로 맞춰 사건을 재구성했습니다.

| 시각 | 사건 |
|---|---|
| 21:05 | RDS 중지 요청(`StopDBInstance`) |
| 21:10 | 기본 NACL 규칙 삭제로 네트워크 차단 주입 |
| 21:14 | ALB 정상 대상 없음 알람 |
| 21:20 | 복제 지연 알람 — 이론상 약 2분인데 실측 약 15분 (원인 미확정) |
| 22:30 ~ 35 | Cloud SQL 첫 쓰기 관측 → **RTO 상한 약 85~90분** |

- DNS 전환 · GKE 앱 준비 시각을 남기지 않아 정확한 RTO는 낼 수 없었고, RPO는 측정점이 없어 미측정입니다.
- 페일백 중 DMS와 파드가 DB에 닿지 않은 원인을 **시연 때 지운 기본 NACL 규칙**(서브넷 전체에 걸린 단일 규칙)으로 특정했고, 철거 일정 때문에 페일백은 완주하지 못했습니다.

### 남은 한계

| 구분 | 한계 | 개선안 |
|---|---|---|
| 단일 장애점 | DMS 복제 인스턴스 단일 AZ, Cloud SQL 단일 영역, 서브넷 전체에 걸린 기본 NACL 하나 | DMS · 대기 DB 고가용성, 서브넷 계층별 NACL |
| DB 접근 범위 | RDS 인바운드를 서브넷 대역으로 허용해 경계가 넓어짐 | NACL 또는 보안그룹 참조로 좁히기 |
| state 위치 | GCP 인프라의 Terraform state가 AWS S3에 있어, AWS 장애 때 GCP를 Terraform으로 다루기 어려움 | DR 사이트 state를 다른 클라우드에 분리 |
| 코드 불일치 | DMS를 콘솔로 재구축해 코드와 실물이 다름 | DMS를 코드로 일원화 |

## 담당 파트 ② Observability {#part-obs}

### 설계 근거와 결정 기준

**목표** — 앱 코드에 관측 설정이 없는 상태에서, 앱을 고치지 않고 두 클라우드를 같은 방식으로 봅니다. 서비스 6개를 거치는 요청은 트레이스가 없으면 어디서 느려졌는지 알 수 없습니다.

**결정 기준**

| 기준 | 내용 |
|---|---|
| 앱 무수정 | 앱 코드와 이미지를 고치지 않고 계측할 수 있는가 |
| 클라우드 중립 | EKS · GKE에 같은 구성을 쓰고, 목적지를 바꿔도 계측을 다시 하지 않는가 |
| 단일 출구 | 민감정보를 가리는 지점이 하나여서 모든 목적지에 같은 규칙이 걸리는가 |
| 장애 시 가시성 | 클러스터가 죽어도 DB · 복제 상태를 볼 화면이 남는가 |

**① 어떻게 계측할까 → OpenTelemetry 자동계측**

- 파드 어노테이션만으로 계측 에이전트를 주입해 앱 코드와 이미지를 건드리지 않습니다.
- 벤더 중립 표준이라 EKS · GKE가 같은 구성이고, 보낼 곳은 수집기의 exporter만 바꾸면 됩니다.

| 대안 | 제외한 이유 |
|---|---|
| WhaTap 자체 APM 에이전트 | 수집기를 거치지 않는 경로가 생기고, 자바 에이전트끼리 `JAVA_TOOL_OPTIONS`가 충돌 |
| AWS X-Ray | GCP에서 쓸 수 없음 |
| Prometheus + Grafana | 지표 중심이라 트레이스 · 로그를 따로 받아야 하고, 세 신호를 한 곳에서 가릴 수 없음 |

**② 민감정보는 어디서 가릴까 → 클러스터의 유일한 출구인 gateway 수집기 한 곳**

- 금융 데이터가 외부 SaaS(WhaTap)로 나가고, 한 번 보낸 데이터는 회수할 수 없습니다.
- 클러스터 밖으로 나가는 관측 데이터는 전부 gateway를 지나므로, 여기서 가리면 모든 목적지에 같은 규칙이 걸립니다.

**③ 무엇을 어디서 볼까 → 계층별로 나눠 수집**

| 계층 | 수집 대상 | 대시보드 |
|---|---|---|
| 애플리케이션 | 트레이스 · 앱 로그 · 런타임 지표 | WhaTap |
| 노드 · 컨테이너 | 노드 자원 지표 · 컨테이너 로그 | WhaTap |
| 클러스터 | 클러스터 상태 지표 · 경고 이벤트 | WhaTap |
| AWS 관리형 | ALB · RDS · Valkey · DMS · VPN | CloudWatch |
| GCP 관리형 | Cloud NAT · Cloud Load Balancing · Cloud SQL · VPN | Cloud Monitoring |

**④ WhaTap 쿠버네티스 화면은 어떻게 채울까 → 자체 에이전트 병행**

- OTLP만으로 채우는 실험을 했지만, 제품이 자기 에이전트 연결을 추적해야 화면을 그려서 실패했습니다. 클러스터 지표 중복 수집은 제품 구조상 감수했습니다.

[![관측 스택 구성도 — 앱 파드 자동계측 → otel-agent · otel-cluster → otel-gateway(마스킹 → 배치) → WhaTap · S3 · CloudWatch](/images/final/obs-stack.png)](/images/final/obs-stack.png)

### 구축 — 용도별 서비스

| 용도 | 서비스 | 구성 |
|---|---|---|
| 계측 | OpenTelemetry Operator | Instrumentation 리소스 + 파드 어노테이션(`inject-java` · `inject-python`). **앱 코드 수정 · 이미지 재빌드 없이** 6종 계측 |
| 노드 · 컨테이너 수집 | `otel-agent` (DaemonSet) | 노드마다 1개 — 노드 자원 지표 · 컨테이너 로그 |
| 클러스터 상태 수집 | `otel-cluster` (Deployment 1개) | 클러스터 상태 지표 · 경고 이벤트, 1개만 두어 중복 수집 방지 |
| 처리 · 출구 | `otel-gateway` (Deployment 2개) | 유일한 출구. 메모리 제한(과부하 시 먼저 거절) → 쿠버네티스 속성 부착 → **마스킹** → 배치 |
| APM · 쿠버네티스 화면 | WhaTap | gateway 옆 `whatap-otel` 사이드카로 수신(베타라 지표 · 로그 수신을 명시적으로 켬), 쿠버네티스 화면은 WhaTap 오퍼레이터 에이전트 병행 |
| 원본 보관 | S3 | 마스킹을 거친 트레이스 · 로그를 자체 계정에도 보관 |
| AWS 관리형 지표 | CloudWatch | ALB · RDS · Valkey · DMS · VPN, DR 대시보드 |
| GCP 관리형 지표 | Cloud Monitoring | Cloud SQL · VPN 터널 · 로드밸런서 인프라 대시보드 |
| 배포 순서 | Argo CD sync-wave | 권한 경계 → 시크릿 동기화 → 인증서 → OTel 오퍼레이터 → WhaTap 오퍼레이터 → 앱. 주입 웹훅보다 앱이 먼저 뜨면 계측이 붙지 않음 |
| 통신 허용 | NetworkPolicy | 수집기로 나가는 OTLP 4317 · 4318과 `monitoring` 네임스페이스의 스크레이프만 허용 |

[![WhaTap 애플리케이션 대시보드](/images/final/obs-whatap-apm.png)](/images/final/obs-whatap-apm.png)

> WhaTap 애플리케이션 대시보드. 수집기를 거친 트레이스로 TPS · 응답시간 · Apdex를 봅니다.

[![EKS Primary와 GKE DR의 노드 · 파드 상태](/images/final/obs-whatap-k8s.png)](/images/final/obs-whatap-k8s.png)

> 쿠버네티스 대시보드. EKS 주 사이트와 GKE 대기 사이트를 나란히 놓아, 평상시 대기 사이트가 최소 구성으로 유지되는지 봅니다.

[![GCP Cloud Monitoring — Cloud SQL 디스크 · 메모리 · CPU, VPN 터널 4개 송수신](/images/final/obs-gcp-monitoring.png)](/images/final/obs-gcp-monitoring.png)

> GCP 대기 사이트 대시보드. Cloud SQL의 쓰기 연산과 VPN 터널 4개의 트래픽으로 복제가 흐르는지 봅니다.

### 문제 해결

**마스킹이 있다고 생각했던 곳에 없었다**

- **문제** — 발표 자료에는 "앱 필드 기반 마스킹"이 적혀 있었지만, 앱 코드에는 마스킹 로직이 없었고 오히려 회원가입 요청을 통째로 debug 로그에 남기고 있었습니다.
- **원인** — 수집기 규칙에도 구멍이 있었습니다. 라우팅번호 규칙 누락, JWT 치환이 로그에만 있고 트레이스에는 없음, 값 치환이 URL 경로 하나만 봄, 키 필터가 로그 본문 문자열에는 닿지 않음. 값을 통째로 지우는 단계가 부분 마스킹보다 먼저 실행되는 **순서 문제**도 있었습니다.
- **조치** — 속성 전체와 본문 문자열을 훑도록 규칙을 고치고 처리 순서를 바로잡았습니다. 계좌 · 라우팅번호는 끝 6자리만 가려 조사용 단서를 남기고, JWT는 치환, 가입 정보(이름 · 생일 · 주소 · SSN)는 제거합니다.
- **검증** — 실제 로그 형태 4종을 재현해 **남은 민감값 0개**를 확인했습니다. 근본 해결(앱이 요청을 로그에 찍지 않게)은 앱 담당에 인계했습니다.

[![민감 데이터 처리 — 로그 원문 → redaction · transform → WhaTap에 남는 값](/images/final/masking-flow.png)](/images/final/masking-flow.png)

> 수집기 마스킹 흐름 (예시 값). 원문에 있던 비밀번호 · 주민번호 · 계좌번호가 대시보드에는 가려진 상태로 남습니다.

**관측 스택 첫 배포가 통째로 Missing**

첫 동기화에서 관측 Application이 OutOfSync/Missing으로 멈췄고, 차트 원본의 스키마와 CRD를 대조해 원인 세 개를 찾았습니다.

| 구분 | 원인 | 조치 |
|---|---|---|
| 차트 스키마 | OTel 오퍼레이터 차트 values가 스키마 검증 대상이라, 없는 키 하나로 렌더링 자체가 실패 | 지원되는 키로 교체 |
| 차트 버전 | WhaTap Helm 저장소 주소 404, 구버전 차트는 CRD에 없는 필드를 조용히 버림 | 저장소 주소 수정, 차트 버전 고정 |
| 권한 경계 | WhaTap 에이전트 리소스가 클러스터 범위라 AppProject 허용 목록에 걸림. Argo CD는 하나가 막히면 전부 적용하지 않아 15개 리소스가 모두 Missing | AppProject 클러스터 리소스 허용 목록에 명시 |

## 담당 파트 ③ Governance {#part-gov}

### 설계 근거와 결정 기준

**목표** — 팀원 5명이 코드 서버 한 대를 리눅스 계정까지 공유해 썼고, 그 서버의 IAM 역할에 클러스터 관리자 권한이 붙어 있었습니다. 사고가 나면 **누가, 어디서, 무엇을 바꿨는지** 답할 수 없는 상태였습니다.

**결정 기준**

| 기준 | 내용 |
|---|---|
| 추적성 | AWS API와 클러스터 안의 변경 모두에서 행위자를 특정할 수 있는가 |
| 무결성 | 감사 기록을 지우거나 고칠 수 없고, 감사 기록에 대한 접근도 남는가 |
| 비용 | 건수만큼 과금되는 데이터 이벤트를 꼭 필요한 범위로 좁혔는가 |
| 최소 권한 | 배포 경로로 클러스터 권한을 얻을 수 없고, 시크릿 값이 Git에 없는가 |

**① 무엇을 기록할까 → CloudTrail과 EKS audit 로그 둘 다**

- CloudTrail은 AWS API 호출만 기록합니다. kubectl로 HPA를 고쳐도 CloudTrail에는 신원 확인 한 줄만 남습니다.
- 클러스터 안의 변경은 EKS audit 로그에 남고, IAM 역할과 쿠버네티스 사용자의 매핑은 authenticator 로그에 남아 세 기록을 함께 켰습니다.

**② 두 기록을 무엇으로 엮을까 → IP가 아니라 IAM ARN**

- kubectl 토큰은 EKS 안의 인증 모듈이 STS에 대신 제출하므로, CloudTrail에 찍힌 IP는 작업자가 아니라 **EKS 제어부 IP**입니다. 처음에 이 IP를 작업자 위치로 잘못 해석했다가 실제 로그를 열어 보고 바로잡았습니다.
- audit 로그의 요청자 ARN(세션 이름 = 인스턴스 ID)으로 CloudTrail과 연결해 "어느 서버에서 무엇을 바꿨나"를 특정합니다.

**③ 기록은 어떻게 지킬까 → 객체 잠금 버킷 + 감사 버킷 접근 기록**

- 감사 기록은 지우거나 고칠 수 없게 보관하고, 감사 버킷 자체를 누가 읽고 지우려 했는지도 기록합니다.
- 데이터 이벤트는 건수만큼 과금되므로 기록 범위를 꼭 필요한 곳으로 좁혔습니다.

**④ 우회 경로와 시크릿은 → 배포 경로 권한 축소, 시크릿 값은 Git 밖에**

- 앱 배포 경로(Argo CD)로는 클러스터 권한을 얻을 수 없게 합니다.
- Git에는 "무엇을 어디로"만 두고, 값은 Secrets Manager에서 읽습니다. Secrets Store CSI는 볼륨을 마운트하는 파드가 있어야 Secret이 생겨, 환경변수로 읽는 수집기와 다른 네임스페이스의 에이전트에 값을 줄 수 없었습니다. 그래서 컨트롤러가 미리 Secret을 만드는 External Secrets Operator(ESO)를 골랐습니다.

[![감사 체인 — AWS 관리 영역 → CloudTrail → S3, EKS 제어부 audit · authenticator → CloudWatch Logs → 변경 내역 분석](/images/final/audit-flow.png)](/images/final/audit-flow.png)

> 발표 자료의 감사 체인 그림. 그림에 적힌 보존 기간(730일 · 2년)과 달리, 실제로 적용한 값은 아래 구축 표와 같습니다.

### 구축 — 용도별 서비스

| 용도 | 서비스 | 구성 |
|---|---|---|
| AWS API 기록 | CloudTrail | 멀티 리전 · 글로벌 서비스 이벤트 포함, 로그 파일 무결성 검증. 이벤트 선택기 ① 관리 이벤트 전체 ② 감사 버킷 자체의 객체 접근 전부 ③ 텔레메트리 보관 버킷의 삭제만 |
| 기록 보관 | S3 객체 잠금 · KMS | KMS 암호화, 객체 잠금(Governance) 1일, 90일 뒤 Glacier, 365일 뒤 삭제 |
| 클러스터 API 기록 | EKS 제어부 로그 → CloudWatch Logs | audit · authenticator 등 5종, 보존 30일. Secret · ConfigMap은 본문 없이, HPA · Pod · Role은 변경 본문까지 기록 |
| 조회 | CloudWatch Logs Insights | 저장 질의 7개 — 클러스터 변경 행위자, 권한 거부, IAM ↔ 쿠버네티스 사용자 매핑, 송금 앱 변경 이력 등 |
| 감사 화면 | CloudWatch 대시보드 | EKS 감사 대시보드 — 변경 행위자, RBAC 거부, IAM 인증 주체별 활동량 |
| 배포 경로 권한 | Argo CD AppProject | 관측 Application을 별도 AppProject로 분리, 앱 프로젝트의 저장소 5 → 1, 배포 대상 7 → 1, 클러스터 리소스 8종 → 1종으로 축소 |
| 시크릿 | Secrets Manager · ESO · Pod Identity | ESO가 액세스 키 없이 Pod Identity로 읽고, IAM은 관측 경로만, 사용 가능한 네임스페이스는 2곳으로 제한 |

[![EKS 감사 대시보드 — 클러스터 변경 행위자, RBAC 거부, IAM 인증 주체별 활동량](/images/final/audit-eks-dashboard.png)](/images/final/audit-eks-dashboard.png)

> EKS 감사 대시보드. 행위자 ARN과 인증 메시지는 계정 식별값이 있어 가렸습니다.

### 결과 — GitOps를 우회한 변경을 감사로 잡아내다

[![송금 앱 변경 이력 — Argo CD 컨트롤러의 HPA 변경 사이에 관리 서버 역할의 직접 변경이 섞여 있음](/images/final/audit-eks-changes.png)](/images/final/audit-eks-changes.png)

송금 앱 변경 이력에서 대부분의 HPA 변경은 Argo CD 컨트롤러가 했지만, 공용 코드 서버 역할이 **HPA를 직접 패치한 기록 3건**이 섞여 있었습니다(행위자는 가림). 이 변경으로 Argo CD 추적 어노테이션까지 지워졌습니다.
이를 계기로 위의 Argo CD 권한 축소를 적용했습니다. 시연 뒤에는 같은 방식으로 CloudTrail 기록을 읽어 장애 타임라인과 페일백 실패 원인을 재구성했습니다.

### 남은 한계

| 구분 | 한계 | 개선안 |
|---|---|---|
| 추적 단위 | 사람이 아니라 서버 단위까지만 특정 | 사람별 SSO 세션과 Access Entry로 바꾸면 audit에 개인이 남음 |
| 서버 권한 | 코드 서버 역할의 클러스터 관리자 권한은 그대로 | 클러스터 변경은 GitOps로만, 사람 권한은 읽기 위주로 |
| 기록 시점 | 트레일 로깅은 시연 다음 날부터 | 시연 구간은 CloudTrail 기본 이벤트 기록(90일)으로 재구성 |

## 결과와 검증

| 구분 | 내용 |
|---|---|
| 구현 | AWS · GCP 양 사이트, EKS · GKE 클러스터, GitOps CI/CD, HA VPN, DMS CDC, OpenTelemetry 관측, 수집기 마스킹, 복제 · 장애 알림, 감사 체인 |
| 시연에서 확인 | 실제 데이터의 GCP 복제, 장애 주입 후 GCP에서 쓰기 처리 |
| 측정 | 슬롯 적체 최대 9GB → 0.06GB, 마스킹 재현 로그 잔여 민감값 0개, RTO 상한 약 85~90분 |
| 미검증 | RTO · RPO 목표 달성, 부하 상태의 평상시 복제 지연, 페일백 완료 |

> 교육 과정의 시연 환경이며 실제 사용자 트래픽은 없었습니다.

## 회고

- **RPO는 설정이 아니라 측정이다.** 처음에는 "CDC라 사실상 유실이 없다"고 생각했지만, 비동기 복제의 RPO는 장애 순간의 지연입니다. 목표를 정하기 전에 감지 가능한 최소 시간과 평상시 지연부터 재야 한다고 판단을 바꿨습니다.
- **"켜져 있다"와 "동작한다"는 다르다.** 마스킹이 된다고 생각한 곳, 알람이 제때 울린다고 생각한 곳을 실제 데이터로 다시 확인해 구멍을 찾았습니다.
- **GitOps도 우회 경로를 막아야 완성된다.** selfHeal이 있어도 클러스터 관리자 권한을 가진 사람이 직접 바꾸면 기록이 흐려집니다. 배포 경로의 권한을 줄이고 변경을 감사 로그로 확인하는 것까지가 한 묶음이었습니다.
- **유지할 선택** — 되돌아올 수 있는 복제 도구, 같은 Git을 당기는 두 클러스터, 마스킹 지점의 단일화, 컴포넌트 루트, Argo CD 권한 경계
- **바꿀 선택** — DMS를 코드로 일원화, DMS와 대기 DB에 고가용성 확보, 시연 전에 측정점(DNS 전환 · 앱 준비 시각) 정하기

> 팀 프로젝트이며, CI 파이프라인 · GitOps 설치와 스크립트 · Karpenter · HPA · DR 감지와 승인 자동화는 팀원이 구현했습니다.
> 코드 작성 일부에 AI 도구(Claude Code)를 활용했고, 문제 정의 · 설계 판단 · 검증은 직접 했습니다.
