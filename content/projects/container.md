---
title: "EKS 기반 컨테이너 3-Tier 구축 · 운영"
kicker: "KDT 개인 프로젝트"
summary: "Spring Petclinic을 Web(nginx) · App(Spring) · Data(MySQL) 3계층으로 나눠 EKS에 배포하고, DB를 StatefulSet으로 직접 운영하며 백업 · 복구 · 수동 Failover를 수행한 뒤 관리형 DB와 비교"
description: "Spring Petclinic EKS 3-Tier — Private 관리 경로, ALB target-type ip, NetworkPolicy 계층 설계, StatefulSet MySQL 운영 실습과 관리형 DB 비교"
meta:
  - { label: "과정", value: "KDT 멀티클라우드 엔지니어 부트캠프 4기 · 컨테이너 프로젝트" }
  - { label: "담당", value: "설계 · 구축 전체 (1인)" }
  - { label: "환경", value: "Kubernetes 1.34 · MySQL 8.4 · ap-northeast-2" }
---

## 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 개요 | 동물병원 관리 웹앱(Spring Petclinic)을 컨테이너화해 EKS 위 3계층으로 운영 |
| 목표 | 계층별 독립 확장<br>계층 간 통신은 명시적으로 허용한 경로로만 제한<br>클러스터 관리 경로는 인터넷에 노출하지 않음 |
| 담당 역할 | 설계 · 구축 전체 (1인) |
| 구축 결과 | EKS 클러스터 (API 엔드포인트 **Private 전용**) · 애드온 5종<br>ALB (`target-type: ip`) · Route 53 도메인 연결<br>DB 운영 테스트 4종 (스냅샷 복원 · 자가치유 · Retain 복구 · 수동 Failover / Failback) |

| 구성 | 개요 | 주요 서비스 |
|---|---|---|
| [관리 경로](#access) | 인터넷에 열지 않는 클러스터 관리 | SSM · EKS Private 엔드포인트 · ECR · S3 |
| [Web · App 계층](#tiers) | Pod IP 직접 연결 · 자동 확장 · 계층 통제 설계 | ALB (LBC) · nginx · HPA · NetworkPolicy |
| [DB 계층](#db) | StatefulSet 운영 실습 → 관리형 DB 결론 | StatefulSet · EBS CSI · Secrets Manager · IRSA |

## 전체 구조

[![petclinic EKS 3-Tier 전체 아키텍처](/images/container/architecture.png)](/images/container/architecture.png)

> 노드그룹 하나(3 AZ)를 공용 컴퓨트 풀로 두고 Web · App · DB Pod를 Private 서브넷에 함께 배치. 계층 경계는 서브넷이 아니라 **Pod 라벨(tier)**과 Service로 나눔

```mermaid
flowchart TB
    U[사용자] --> ALB[ALB · target-type ip]
    subgraph EKS["EKS · Private 서브넷 · 공용 노드그룹 (3 AZ)"]
        ALB --> WEB[Web · nginx-unprivileged<br/>replicas 2]
        WEB --> APP[App · Spring Petclinic<br/>HPA 2 ~ 6]
        APP --> DB[(Data · MySQL 8.4<br/>StatefulSet)]
    end
    SM[Secrets Manager] -. CSI 마운트 .-> DB
    ECR[ECR] -. image pull .-> EKS
    ADM[관리서버 · SSM] -- kubectl --> CP[EKS API · Private]
```

## 관리 경로 {#access}

**목표** : 클러스터를 제어하는 경로를 인터넷에 열지 않기

- 관리서버(kubectl · eksctl · helm)를 Private 서브넷에 두고 **SSM Session Manager로만 접속** — 인바운드 규칙 0, 공인 IP 없음
- EKS API 서버 엔드포인트를 **Private 전용**으로 전환(`endpointPublicAccess=false`)해 VPC 안에서만 클러스터 제어
- SSM에는 파일 전송 기능이 없어 이미지는 **ECR**, 매니페스트는 **S3 버킷**으로 전달. 관리서버 역할에는 그 버킷의 List · Get · Put만 허용
- 클러스터는 `eksctl create cluster -f`로 생성, 애드온 5종 설치 (vpc-cni · coredns · kube-proxy · metrics-server · EBS CSI)

## Web · App 계층 {#tiers}

### 구성

| 계층 | 구성 | 확장 | 핵심 결정 |
|---|---|---|---|
| Web | nginx-unprivileged 리버스 프록시 | replicas 2 | non-root라 `8080` listen<br>`proxy_pass`를 변수 + resolver로 두어 요청마다 DNS 재해석(App Pod 교체 시 502 고착 방지)<br>ALB 헬스체크는 nginx 자체 `/healthz` — App 장애가 Web 타깃까지 번지지 않게 함 |
| App | Spring Petclinic (멀티스테이지 빌드 · non-root · ECR) | HPA 2 ~ 6 | `requests.cpu` 지정(없으면 HPA 미동작)<br>initContainer로 DB 기동 대기<br>DB 주소는 ConfigMap의 `MYSQL_URL`만 참조 → **DB 구성을 바꿔도 App 매니페스트는 그대로** |

### 설계 포인트

- **노출 방식** : AWS Load Balancer Controller(IRSA · Helm)가 Ingress로 ALB를 만들고 `target-type: ip`로 **Pod IP를 대상그룹에 직접 등록** — NodePort · kube-proxy 홉 제거
- **계층 통제 설계** : Internet → ALB는 ALB 보안그룹, ALB → nginx · nginx → App · App → DB는 NetworkPolicy(ipBlock · podSelector)로 2차 통제. vpc-cni `enableNetworkPolicy` 활성화가 전제

### 서브넷 설계 비교 : Private 통합 vs 용도별 분리

| 축 | A · Private 통합 (채택) | B · 용도별 서브넷 + 티어별 노드그룹 |
|---|---|---|
| 노드 효율 | 높음 — Web 유휴 CPU를 App이 사용 (bin-packing) | 낮음 — 노드그룹마다 min 유지 → 유휴 자원 |
| 노드 수 | 3대 (공용 풀) | 티어별 min 합산 → 더 많음 |
| IP 소진 격리 | 공용 (한쪽 고갈이 전체 영향) | 격리됨 (VPC CNI IP 선점이 티어별 분리) |
| 계층 격리 수단 | NetworkPolicy | NetworkPolicy (동일 — 서브넷은 경계가 아님) |
| 복잡도 · 비용 | 낮음 | 높음 (노드그룹 2배, taint / toleration, 유휴 노드) |

> **결론 — 구성 A 채택** : EKS에서 계층 격리는 서브넷이 아니라 NetworkPolicy가 담당하므로, 서브넷을 나눠도 격리 효과는 늘지 않고 유휴 노드 비용과 복잡도만 늘어남. B의 실익(IP 소진 격리 · 서브넷 단위 감사)은 대규모 Pod 밀도에서 의미가 있음

## DB 계층 — StatefulSet 운영 실습 {#db}

**목표** : K8s 안에서 상태 계층을 직접 운영할 때의 운영 부담을 확인하기 위해, MySQL을 StatefulSet으로 배포하고 백업 · 장애조치 · 복구를 직접 수행

### 구성

- **Secrets Manager 연동** : Secrets Store CSI Driver + AWS Provider. IRSA로 **해당 시크릿 ARN 하나에만** `GetSecretValue` 허용, 값은 tmpfs에 읽기 전용 마운트(`syncSecret` 끔 → etcd에 남기지 않음)
- **EBS CSI Driver (IRSA)** + StorageClass(gp3 · 암호화) : `WaitForFirstConsumer`로 Pod가 스케줄된 AZ에 볼륨을 만들어 `volume node affinity conflict` 방지
- 헤드리스 Service로 Pod별 DNS(`mysql-0.mysql`) 부여, DB 비밀번호는 ConfigMap에 값이 아닌 **파일 경로**만 둠

### 운영 테스트

| 시나리오 | 수행 | 결과 |
|---|---|---|
| 스냅샷 백업 · 복원 | EBS 스냅샷 생성 후 데이터 추가 → 스냅샷으로 새 볼륨(AZ 지정) → 정적 PV · PVC → 복원용 Pod 기동 | 복원 Pod에서 **스냅샷 시점 데이터**만 조회되는 것 확인 |
| 자가치유 | mysql-0 Pod 강제 삭제 | StatefulSet이 Pod를 재생성하고 같은 EBS를 다시 붙여 데이터 유지 |
| Retain 복구 | Pod가 살아 있을 때 PVC 삭제 후 Pod 삭제 → 빈 볼륨으로 재생성되는 상황 재현 | replicas 0 → 빈 PVC · PV 정리 → 기존 PV의 claimRef 제거 후 **재바인딩해 데이터 복구** |
| 수동 Failover · Failback | 다른 AZ(2c)에 replica StatefulSet, binlog 위치 기반 비동기 복제 → primary EBS 강제 분리 · 삭제 | 읽기 전용 replica를 **수동 승격**해 쓰기 재개, 구 primary는 새 볼륨으로 재구축해 역방향 복제(Failback) |

### 운영 결과 → 대안 비교

| 항목 | ① StatefulSet (직접 구축) | ② Operator (개념 비교) | ③ RDS Multi-AZ (개념 비교) |
|---|---|---|---|
| Failover | 사람 개입 (STOP / RESET · read_only 해제) | 자동 (정족수 기반) | 자동 (약 60 ~ 120초) |
| RPO | > 0 (비동기 복제 지연분) | ≈ 0 (반동기) | ≈ 0 (동기 standby) |
| 최소 노드 | 1 (복제 시 2, 자동 정족수 없음) | 3 (과반수) | 1 (+ standby) |
| 백업 | 수동 (EBS 스냅샷 · mysqldump) | 추가 구성 필요 | 자동 · PITR |
| AZ 장애 | 스냅샷을 다른 AZ에 수동 복원 | AZ 분산 배치로 생존 | 자동 대응 |

> **결론** : 직접 운영해 보니 EBS의 AZ 종속, 사람이 개입하는 승격, 비동기 복제의 RPO > 0, 2노드의 split-brain 위험이 남음 → 상태 계층은 **관리형(RDS Multi-AZ)으로 넘기는 것이 합리적**이라고 판단

## 문제 해결

### 관리서버에서 kubectl 타임아웃

- **문제** : 클러스터 생성 후 관리서버에서 `kubectl get nodes` 타임아웃
- **원인** : EKS가 만든 클러스터 보안그룹에 관리서버 접근이 허용되어 있지 않음 (API 엔드포인트는 VPC 내부 전용)
- **조치** : 클러스터 보안그룹 인바운드에 관리서버 보안그룹을 **참조로 추가(SG 체인)** 후 정상 조회

| 그 밖의 사례 | 원인 | 조치 |
|---|---|---|
| App Pod 재생성 후 502 지속 | nginx가 기동 시 DNS를 한 번만 조회해 캐시 | `proxy_pass`를 변수 + resolver로 요청마다 재해석 |
| ALB 대상그룹 전부 unhealthy | security-group 어노테이션 때문에 LBC의 backend SG 자동 생성이 꺼짐 | 어노테이션 제거 → LBC가 ALB → Pod:8080 SG 자동 관리 |
| `exec format error` | ARM에서 빌드한 이미지를 x86 노드에서 실행 | `docker build --platform linux/amd64` |
| `bind() to 0.0.0.0:80 failed` | 비특권 컨테이너의 1024 미만 포트 바인딩 | nginx-unprivileged + listen 8080 |

## 결과와 회고

- **검증** : DB 운영 테스트 4종을 직접 수행해 StatefulSet의 한계(AZ 종속 · 수동 승격 · RPO > 0)를 결과로 확인하고, 이를 근거로 관리형 DB를 결론으로 도출
- **한계** : NetworkPolicy 적용 후 비인가 Pod 차단 확인과 DB 구성별 페일오버 측정(통합 · 검증 단계)은 결과를 남기지 못함. Operator · RDS는 개념 비교만 수행
- **개선 방향** : NetworkPolicy를 마지막 단계에 적용해 계층 격리를 증명하고, 같은 측정 방식(1초 간격 조회 · 100ms 간격 쓰기)으로 세 DB 구성의 RTO · RPO 비교
