---
title: "AWS WEB · WAS · DB 3-Tier 인프라 구축"
kicker: "KDT 중간 프로젝트"
summary: "웹 애플리케이션 운영을 위한 인스턴스 기반 AWS 3-Tier 인프라를 구축, NAT 없는 사설 네트워크(VPC 엔드포인트 · SSM)와 WAF · NACL · 보안그룹 보안 구성"
description: "Spring PetClinic AWS 3-Tier 인프라의 네트워크·보안 설계 — 티어 예약 대역, NAT 없는 VPC 엔드포인트, 보안그룹 참조 체인, WAF"
meta:
  - { label: "기간", value: "2026.06.30 – 07.14 (2주)" }
  - { label: "과정", value: "KDT 멀티클라우드 엔지니어 부트캠프 4기 · 중간 프로젝트" }
  - { label: "담당 파트", value: "네트워크 · 보안" }
  - { label: "구축 방식", value: "AWS 콘솔" }
repos:
  - { label: "설계 문서 저장소", url: "https://github.com/swoobuntu/aws-3tier-network-security" }
---

## 프로젝트 요약

| 항목 | 내용 |
|---|---|
| 무엇을 | 동물병원 관리 웹앱(Spring PetClinic)을 운영하기 위한 AWS 3-Tier 인프라 |
| 목표 | 과제 필수 요소(Apache · Tomcat · RDS MySQL · mod_proxy)를 구축하고, AWS Well-Architected 6 Pillars 기준으로 설계 결정을 점검 |
| 팀 구성 | 네트워크/보안(본인) · WEB · WAS · DB · 모니터링 |
| 구축 결과 | VPC 1 · 서브넷 16 (2 AZ) · 커스텀 NACL 8 · **NAT Gateway 0** · VPC 엔드포인트 7 · WAF 규칙 6 |

| 담당 파트 | 핵심 결정 | 주요 서비스 |
|---|---|---|
| [네트워크](#part-network) | 티어 예약형 대역, NAT 없는 사설 네트워크, 로드밸런서 망 분리 | VPC · 서브넷 · 라우팅 테이블 · NACL · VPC 엔드포인트 |
| [보안](#part-security) | 보안그룹 참조 체인, Bastion 없는 접속, WAF 규칙 선별, 보안 관측 | 보안그룹 · SSM · IAM · AWS WAF · GuardDuty · CloudTrail · Flow Logs |

> 각 파트는 **설계 근거와 결정 기준** → **구축 — 용도별 서비스** → 문제 해결 순서로 정리했습니다.

## 전체 구조

[![최종 3-Tier 아키텍처 구성도](/images/midterm-architecture.png)](/images/midterm-architecture.png)

> 최종 3-Tier 아키텍처 구성도 (팀 작성, 클릭하면 원본 크기로 열립니다).
> 서브넷 라벨의 `/21` · `/22`는 티어 예약 대역이고, 실제 배포한 서브넷은 AZ마다 `/24`입니다.

```mermaid
flowchart TB
    U[사용자] --> CF[CloudFront<br/>단일 진입점 · TLS]
    CF -- 정적 --> S3[(S3 · OAC)]
    CF -- 동적 --> WAF{{AWS WAF · L7}}
    WAF --> PALB[Public ALB]
    subgraph VPC["VPC 10.0.0.0/16 · 2 AZ · NAT Gateway 없음"]
        PALB --> WEB[WEB · Apache]
        WEB --> IALB[내부 ALB]
        IALB --> WAS[WAS · Tomcat]
        WAS --> RDS[(RDS MySQL<br/>Multi-AZ)]
        WAS --> RED[(ElastiCache<br/>Multi-AZ)]
        EP[VPC 엔드포인트 7종]
        WEB -.-> EP
        WAS -.-> EP
    end
```

## 담당 파트 ① 네트워크 {#part-network}

### 설계 근거와 결정 기준

**풀어야 했던 질문** — 티어나 가용영역이 늘어날 때 네트워크와 방화벽 규칙을 다시 손대지 않으려면 대역을 어떻게 나눠야 하는가, 그리고 프라이빗 서버가 인터넷에 의존하지 않고도 운영(접속 · 로그 · 비밀값 조회)될 수 있는가.

**결정 기준**

| 기준 | 내용 |
|---|---|
| 확장성 | 서브넷 · 가용영역을 늘려도 NACL과 라우팅을 다시 고치지 않는가 |
| 격리 | 인터넷용 구간과 내부 구간이 네트워크 수준에서 나뉘는가 |
| 인터넷 비의존 | 프라이빗 서버가 인터넷 경로 없이 AWS 서비스를 쓸 수 있는가 |
| 일정 | 2주 동안 5명이 동시에 구축하므로, 다른 파트가 올라갈 기반을 먼저 확정할 수 있는가 |

**① 대역을 어떻게 나눌까 → 티어마다 `/21` 예약, AZ마다 `/24` 배포**

- `/16` VPC의 IP는 65,536개로 충분하지만, 서브넷은 VPC당 기본 200개가 한도입니다. 아껴야 할 자원은 IP가 아니라 **서브넷 개수와 규칙 수**라고 봤습니다.
- 그래서 "예약은 넓게, 배포는 작게" — 3번째 옥텟 기준으로 티어마다 `/21`(= `/24` 여덟 칸)을 예약하고, 실제로는 AZ마다 `/24` 하나만 배포했습니다.
- **NACL 규칙은 개별 서브넷이 아니라 티어 예약 대역 단위로 등록**해, 같은 티어에 서브넷을 추가해도 NACL 규칙이 바뀌지 않습니다.
- 처음 잡은 `192.168.0.0/16`은 "가정용 공유기 대역이니 실무 표준으로 바꾸라"는 리뷰를 받아 구축 도중 `10.0.0.0/16`으로 재설계했습니다.

| 단위 | 대역 | 의미 · 적용 |
|---|---|---|
| VPC | `10.x.0.0/16` | VPC 구분 — 다른 VPC와 연결할 때를 대비 |
| 티어 예약 | `10.0.x.0/21` | 티어별 예약 단위 = **NACL 단위** |
| 서브넷 | `10.0.x.0/24` | AZ마다 실제로 배포하는 단위 |

[![VPC 설계 요약 — CIDR, 리전, 가용영역, NAT 없음, 예약 단위](/images/midterm/vpc-summary.png)](/images/midterm/vpc-summary.png)

[![티어별 예약 CIDR, 3옥텟 범위, 현재 서브넷, NACL 대역](/images/midterm/tier-cidr.png)](/images/midterm/tier-cidr.png)

> 발표 자료의 VPC 설계 요약과 티어별 대역표. ELB-PUB · ELB-PRIV만 `/22`로 나눠 NACL을 따로 둡니다.

**② 로드밸런서는 어디에 둘까 → 공개 · 내부 ALB를 `/22` 두 개로 분리**

- 한 구역(8–15)을 `/22` 두 개로 나눠 NACL과 라우팅을 따로 두었습니다. 인터넷용 ALB와 내부 ALB를 보안그룹뿐 아니라 네트워크 수준에서도 격리하기 위해서입니다.
- WEB 서버도 프라이빗 서브넷에 두어, 인터넷에서 오는 진입은 Public ALB만 받습니다.

**③ 프라이빗 서버의 AWS 서비스 통신은 → NAT Gateway 대신 VPC 엔드포인트 7종**

- NAT Gateway를 쓰면 SSM 접속 · 로그 전송 · 비밀값 조회 트래픽이 인터넷 구간을 지나고, 프라이빗 서버에 인터넷으로 나가는 경로가 생깁니다.
- 프라이빗 라우팅 테이블에서 `0.0.0.0/0`을 없애고, 서버가 실제로 쓰는 AWS 서비스마다 엔드포인트를 두었습니다. 어떤 엔드포인트가 빠지면 무엇이 멈추는지를 먼저 분석해 목록을 정했습니다.

| 엔드포인트 | 없으면 생기는 일 |
|---|---|
| ssm · ssmmessages · ec2messages | 서버 접속(Session Manager)과 명령 전달 불가 |
| logs · monitoring | 서비스는 돌지만 로그 · 지표 · 알람이 멈춤 |
| secretsmanager | WAS 기동 시 DB 접속정보를 못 읽어 Tomcat이 뜨지 않음 → 서비스 전체 장애 |
| s3 (Gateway) | Amazon Linux 패키지 설치와 S3 업로드 불가 |

> **트레이드오프** — 실측 결과 VPC 엔드포인트가 프로젝트 비용 1위(13일간 전체의 약 38%)였습니다.
> 이 결정은 비용 절감이 아니라 **보안을 위해 비용을 지불한 선택**이고, 외부 패키지 저장소를 쓸 수 없어 WEB 파트가 Apache를 소스 빌드해 이미지에 넣는 등 패치 부담이 다른 파트로 넘어갔습니다.

### 구축 — 용도별 서비스

| 용도 | 서비스 | 구성 |
|---|---|---|
| 네트워크 경계 | VPC | `10.0.0.0/16` 1개, 2 AZ(2a · 2c) |
| 계층 배치 | 서브넷 | 8개 티어(PUBLIC · ELB-PUB · ELB-PRIV · WEB · WAS · REDIS · DB · VPC-ENDPOINT) × 2 AZ = 16개, AZ 슬롯 규칙(2a +0, 2c +2)으로 AZ를 늘려도 겹치지 않음 |
| 인터넷 진입 | Internet Gateway · PUBLIC-RT | IGW 1개, `0.0.0.0/0 → IGW`는 PUBLIC · ELB-PUB 티어에만 |
| 내부 경로 | PRIVATE-RT | 목적지는 `10.0.0.0/16 → local`과 S3 프리픽스 리스트 → 게이트웨이 엔드포인트 두 가지뿐, **NAT Gateway 0개** |
| 서브넷 경계 통제 | NACL | 티어 예약 대역 단위 커스텀 NACL 8개, Stateless라 응답 포트까지 명시 |
| AWS 서비스 사설 접속 | VPC 엔드포인트 (Interface) | ssm · ssmmessages · ec2messages · monitoring · logs · secretsmanager 6종, VPC-ENDPOINT 티어에 두고 Private DNS 활성화 |
| AWS 서비스 사설 접속 | VPC 엔드포인트 (Gateway) | S3 1종, PRIVATE-RT에 경로 추가 |
| 다른 파트 연동 | RDS · ElastiCache 서브넷 그룹, ALB | DB · REDIS 티어 서브넷으로 서브넷 그룹 구성, 두 ALB는 ELB-PUB · ELB-PRIV에 배치 |
| 검증 | AWS CLI | 구축 후 VPC · 서브넷 · NACL · 라우팅 · 엔드포인트를 조회해 설계 문서와 대조 — 모두 일치 |

[![VPC 엔드포인트 — Systems Manager · CloudWatch · Secrets Manager는 PrivateLink, S3는 Gateway](/images/midterm/vpc-endpoints.png)](/images/midterm/vpc-endpoints.png)

## 담당 파트 ② 보안 {#part-security}

### 설계 근거와 결정 기준

**결정 기준**

| 기준 | 내용 |
|---|---|
| 침해 확산 차단 | 한 계층이 뚫려도 그 다음 계층으로 바로 넘어가지 못하는가 |
| 노출 최소화 | 관리용 포트 · 장기 자격증명처럼 공격 표면이 되는 요소를 없앴는가 |
| 오탐 관리 | 차단 규칙이 정상 기능을 막을 때 근거를 보고 좁혀서 고칠 수 있는가 |
| 가시성 | 침해나 이상 징후가 생겼을 때 기록과 알림이 남는가 |

**① 트래픽이 지나는 관문을 어떻게 나눌까 → WAF · NACL · 보안그룹에 역할 분담**

![트래픽이 지나는 세 관문 — WAF → NACL → 보안그룹](/diagrams/defense-in-depth.svg)

| 관문 | 계층 · 단위 | 성격 | 맡은 역할 |
|---|---|---|---|
| AWS WAF | L7 · Public ALB | 요청 내용 검사 | SQL 인젝션 · 알려진 악성 입력 · 과도 요청 |
| NACL | L3–4 · 서브넷(티어) | Stateless | 티어 사이를 오갈 수 있는 대역과 포트만 허용 |
| 보안그룹 | L3–4 · 인스턴스 | Stateful | 앞뒤 계층 보안그룹만 참조하는 체인 |

**② 보안그룹은 무엇을 기준으로 열까 → IP가 아니라 바로 앞 계층의 보안그룹, 아웃바운드까지 제한**

- 보안그룹은 보통 아웃바운드를 전체 허용으로 둡니다. 여기서는 트래픽이 지나가는 계층(Public ALB → WEB → 내부 ALB → WAS)마다 **다음 계층 보안그룹의 지정 포트로만** 나갈 수 있게 묶었습니다.
- 그래서 WEB 서버가 침해되더라도 DB 포트로 직접 연결할 수 없고, WAS는 DB · Redis · 엔드포인트 외에는 연결을 시작할 수 없습니다.

**③ 운영 접속은 → Bastion + SSH 대신 SSM Session Manager**

| 비교 기준 | Bastion + SSH | SSM Session Manager (선택) |
|---|---|---|
| 인바운드 포트 | 22 (또는 커스텀 포트) | 없음 — EC2가 먼저 엔드포인트로 연결을 걸어 둠 |
| 자격증명 | SSH 키 배포 · 회수 | IAM, 비활성화 즉시 차단 |
| 접근 기록 | 별도 구성 필요 | CloudTrail(누가 언제 어디에) + 세션 로그(무엇을 실행) |
| 추가 공격 표면 | Bastion 호스트 | 없음 |

**④ 권한은 → 파트별 그룹(RBAC) + 태그 조건(ABAC 설계) + MFA 강제**

- 팀원 권한은 파트별 IAM 그룹으로 일괄 부여하고, 서버 접속(`ssm:StartSession`)은 인스턴스의 `Tier` 태그로 범위를 좁히도록 설계했습니다.
- MFA를 등록하기 전에는 대부분의 작업을 막아, 비밀번호만 유출된 계정으로는 리소스를 건드릴 수 없게 했습니다.

**⑤ WAF 규칙은 → 한도 안에서 앱에 맞는 것만, Count로 먼저 관찰**

- 관리형 규칙을 모두 켜면 Web ACL 기본 한도(1,500 WCU)를 넘습니다. 규칙 그룹별 WCU를 직접 조회해 앱 특성(Java · DB 연동 · Amazon Linux)에 맞는 조합만 골랐습니다.

| 규칙 그룹 | WCU | 채택 |
|---|---|---|
| Common (OWASP 공통) | 700 | ✅ |
| SQL Injection | 200 | ✅ |
| Known Bad Inputs | 200 | ✅ |
| Linux | 200 | ✅ |
| IP Reputation | 25 | — |
| Anonymous IP | 50 | — |

- 관리형 규칙은 바로 Block하지 않고 Count로 관찰한 뒤 전환하는 원칙을 세웠고, 부하테스트와 Rate 제한이 충돌하지 않도록 부하테스트 서버 IP를 예외로 관리했습니다.

**⑥ 보안 관측은 → 실시간 감시는 CloudWatch, 감사 · 장기 보관은 S3**

- 중간 점검 시점에는 Flow Logs · GuardDuty가 모두 꺼져 있었습니다. "침해돼도 모르는 상태"를 먼저 없애려고 노력이 적게 드는 순서(GuardDuty → Flow Logs → CloudTrail 점검)로 적용했습니다.

### 구축 — 용도별 서비스

**인스턴스 경계 — 보안그룹 참조 체인 · NACL**

[![티어별 NACL과 보안그룹 인 · 아웃바운드 규칙 체인](/images/midterm/nacl-sg-chain.png)](/images/midterm/nacl-sg-chain.png)

| 보안그룹 | 인바운드 | 아웃바운드 |
|---|---|---|
| ELB-Pub | 0.0.0.0/0 :80, :443 | → WEB :80 |
| WEB | ← ELB-Pub :80 | → ELB-Priv :8080, VPCE :443 |
| ELB-Priv | ← WEB :8080 | → WAS :8080 |
| WAS | ← ELB-Priv :8080 | → DB :3309, Redis :6379, VPCE :443 |
| DB · Redis · VPCE | 앞 계층 보안그룹만 | 기본값 (말단) |

**요청 검사 — AWS WAF Web ACL (사용 WCU 1,305)**

| 우선순위 | 규칙 | 동작 | 의미 |
|---|---|---|---|
| 0 | Origin 검증 | Count | CloudFront가 붙이는 비밀 헤더가 없는 요청 = ALB 직접 호출 탐지 |
| 1 | Common | Block (본문 크기 제한 하위 규칙만 Count) | OWASP 공통 공격 |
| 2 | SQL Injection | Block | SQL 인젝션 |
| 3 | Known Bad Inputs | Block | Log4Shell 등 알려진 익스플로잇 |
| 4 | Linux | Block | LFI · 경로 탐색 |
| 5 | Rate 제한 | Block | IP당 5분 1,000건 초과 차단, 부하테스트 서버 IP는 예외 |

**접속 · 권한 · 관측**

| 용도 | 서비스 | 구성 |
|---|---|---|
| 운영 접속 | SSM Session Manager | 엔드포인트 3종 경유, 관리용 인바운드 포트 0개, 세션 로그 기록. DB 담당은 SSM 포트 포워딩으로 프라이빗 RDS에 접속 |
| 비밀값 | Secrets Manager | WAS가 기동할 때 DB 접속정보를 엔드포인트로 조회 |
| 계정 권한 | IAM | 파트별 IAM 그룹, MFA 강제 정책(`Deny + NotAction`), Tier 태그 기반 접속 정책 설계 |
| 위협 탐지 | GuardDuty | 활성화 — 위협 탐지 결과 |
| API 감사 | CloudTrail | 멀티리전 + 로그 파일 무결성 검증, CloudWatch Logs와 S3에 동시 전송 |
| 네트워크 기록 | VPC Flow Logs | REJECT 트래픽만 CloudWatch Logs로 |
| 요청 기록 | WAF 로그 · ALB 접근 로그 | WAF → CloudWatch Logs(`aws-waf-logs-`), ALB 접근 로그 → S3 |
| 알림 | CloudWatch Logs · SNS | CloudWatch Logs → SNS → Slack |

[![보안 관측 — WAF · VPC Flow Logs · CloudTrail → CloudWatch Logs → SNS → Slack, CloudTrail · ALB → S3](/images/midterm/security-observability.png)](/images/midterm/security-observability.png)

### 문제 해결 — WAF가 사진 업로드를 막았을 때

- **문제** — WAF를 붙이자 반려동물 사진 업로드가 동작하지 않았습니다. 같은 로그에 실제 공격성 요청 차단도 섞여 있었습니다.
- **조사** — WAF 로그 24시간분을 차단 규칙별로 분류해 정상 기능 차단 · 부하테스트 · User-Agent 없는 요청 · SQL 인젝션 시도로 나눴습니다.
- **원인** — 약 80KB 업로드가 관리형 Common 규칙의 본문 크기 제한(8KB)에 걸린 **오탐**이었습니다.
- **조치** — 규칙 그룹 전체가 아니라 해당 **하위 규칙 하나만 Count로 전환**해 기능을 복구했습니다.
- **한 단계 더** — 이렇게 하면 모든 경로의 크기 제한이 함께 풀린다는 문제를 짚고, WAF 라벨을 활용해 **업로드 경로만 예외**로 두는 규칙을 설계했습니다.

| 그 밖의 사례 | 원인 | 조치 |
|---|---|---|
| MFA 강제 정책 때문에 팀원 로그인 불가 | `Deny + NotAction` 목록에 `iam:ChangePassword` 누락 | NotAction 목록에 추가 |
| S3 Gateway 엔드포인트 경유 시 NACL에서 멈춤 | 게이트웨이를 지나도 목적지는 S3 공인 IP, NACL은 프리픽스 리스트를 참조할 수 없음 | NACL 아웃바운드에 S3 대상 443 허용 |
| Flow Logs가 켜져 있는데 로그 0바이트 | IAM 역할 신뢰 정책의 Principal 오류(`ec2` → `vpc-flow-logs`) | 신뢰 정책 수정 |

자세한 내용은 [설계 문서 저장소의 트러블슈팅](https://github.com/swoobuntu/aws-3tier-network-security/blob/main/docs/03-troubleshooting.md)에 정리했습니다.

## 결과와 회고

- **"켜져 있다"와 "동작한다"는 다르다** — Flow Logs가 활성 상태인데도 IAM 신뢰 정책 오류로 로그가 쌓이지 않던 것을 발견했습니다. 이후로는 실제 산출물(로그 · 지표)까지 확인합니다.
- **한계** — CloudFront 우회 호출은 탐지만 하고 차단하지 않았고(다음 단계는 ALB 보안그룹을 CloudFront 관리형 프리픽스 리스트로 제한), ABAC 정책은 다른 티어 접속이 실제로 거부되는지 테스트하지 못했으며, AWS Config와 엣지 WAF는 구축하지 못했습니다.
- **다시 한다면** — 콘솔 대신 IaC로 관리하고, 대역 크기는 필요한 IP 수를 산정한 근거와 함께 제시하겠습니다. `10.0.0.0/16`은 온프레미스에서도 흔한 대역이라, 조직 단위 CIDR 배분 계획을 먼저 정하겠습니다.
