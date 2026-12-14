---
title: "AWS WEB · WAS · DB 3-Tier 인프라 구축"
kicker: "KDT 중간 프로젝트"
summary: "웹 애플리케이션 운영을 위한 인스턴스 기반 AWS 3-Tier 인프라를 구축, NAT 없는 사설 네트워크(VPC 엔드포인트 · SSM)와 WAF · NACL · 보안그룹 보안 구성"
description: "Spring PetClinic AWS 3-Tier 인프라의 네트워크·보안 설계 — 티어 예약 대역, NAT 없는 VPC 엔드포인트, 보안그룹 참조 체인, WAF"
meta:
  - { label: "기간", value: "2026.06.30 – 07.14 (2주)" }
  - { label: "과정", value: "KDT 멀티클라우드 엔지니어 부트캠프 4기 · 중간 프로젝트" }
  - { label: "팀 구성", value: "5인 팀 프로젝트" }
  - { label: "구축 방식", value: "AWS 콘솔" }
repos:
  - { label: "설계 문서 저장소", url: "https://github.com/swoobuntu/aws-3tier-network-security" }
---

## 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 무엇을 | 동물병원 관리 웹앱(Spring PetClinic)을 운영하기 위한 AWS 3-Tier 인프라 |
| 목표 | 과제 필수 요소(Apache · Tomcat · RDS MySQL · mod_proxy) 구축<br>AWS Well-Architected 6 Pillars 기준 설계 결정 점검 |
| 담당 역할 | **네트워크 · 보안** 설계 · 구축<br>(팀 파트 : 네트워크/보안 · WEB · WAS · DB · 모니터링) |
| 구축 결과 | VPC 1 · 서브넷 16 (2 AZ)<br>커스텀 NACL 8 · **NAT Gateway 0**<br>VPC 엔드포인트 7 · WAF 규칙 6 |

| 구성 | 개요 | 주요 서비스 |
|---|---|---|
| [네트워크](#network) | 티어 예약형 대역<br>NAT 없는 사설 네트워크<br>로드밸런서 망 분리 | VPC · 서브넷 · 라우팅 테이블 · NACL · VPC 엔드포인트 |
| [보안](#security) | 보안그룹 참조 체인<br>Bastion 없는 접속<br>WAF 규칙 선별<br>보안 관측 | 보안그룹 · SSM · IAM · AWS WAF · GuardDuty · CloudTrail · Flow Logs |

## 전체 구조

[![최종 3-Tier 아키텍처 구성도](/images/midterm-architecture.png)](/images/midterm-architecture.png)

> 최종 3-Tier 아키텍처 구성도(팀 작성). 서브넷 라벨의 `/21` · `/22`는 티어 예약 대역, 실제 배포 서브넷은 AZ별 `/24`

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

## 네트워크 구성 {#network}

### 구성

| 용도 | 서비스 | 구성 |
|---|---|---|
| 네트워크 경계 | VPC | `10.0.0.0/16` 1개, 2 AZ(2a · 2c) |
| 계층 배치 | 서브넷 | 8개 티어 (PUBLIC · ELB-PUB · ELB-PRIV · WEB · WAS · REDIS · DB · VPC-ENDPOINT) × 2 AZ = 16개<br>AZ 슬롯 규칙(2a +0, 2c +2)으로 AZ 추가 시 대역 중복 방지 |
| 인터넷 진입 | Internet Gateway · PUBLIC-RT | IGW 1개<br>`0.0.0.0/0 → IGW`는 PUBLIC · ELB-PUB 티어에만 |
| 내부 경로 | PRIVATE-RT | `10.0.0.0/16 → local`<br>S3 프리픽스 리스트 → 게이트웨이 엔드포인트<br>두 경로 외 없음 — **NAT Gateway 0개** |
| 서브넷 경계 통제 | NACL | 티어 예약 대역 단위 커스텀 NACL 8개<br>Stateless라 응답 포트까지 명시 |
| AWS 서비스 사설 접속 | VPC 엔드포인트 (Interface) | ssm · ssmmessages · ec2messages · monitoring · logs · secretsmanager 6종<br>VPC-ENDPOINT 티어에 두고 Private DNS 활성화 |
| AWS 서비스 사설 접속 | VPC 엔드포인트 (Gateway) | S3 1종<br>PRIVATE-RT에 경로 추가 |
| DB · 캐시 · LB 연동 | RDS · ElastiCache 서브넷 그룹, ALB | DB · REDIS 티어 서브넷으로 서브넷 그룹 구성<br>두 ALB는 ELB-PUB · ELB-PRIV에 배치 |
| 검증 | AWS CLI | 구축 후 VPC · 서브넷 · NACL · 라우팅 · 엔드포인트를 조회해 설계 문서와 대조<br>→ 모두 일치 |

[![VPC 엔드포인트 — Systems Manager · CloudWatch · Secrets Manager는 PrivateLink, S3는 Gateway](/images/midterm/vpc-endpoints.png)](/images/midterm/vpc-endpoints.png)

### 설계 포인트

**목표** : 티어 · 가용영역 확장 시 네트워크 규칙 수정이 필요 없는 대역 구조와, 인터넷에 의존하지 않는 프라이빗 서버 운영 환경 구성

**① 대역 설계 : 티어별 `/21` 예약, AZ별 `/24` 배포, 로드밸런서 망 분리**

- 서브넷 수(VPC당 기본 200개)와 규칙 수를 관리 대상으로 설정, 티어별 `/21` 예약 후 AZ별 `/24` 배포
- NACL 규칙을 티어 예약 대역 단위로 등록, 동일 티어 서브넷 추가 시 NACL 수정 불필요
- 공개 · 내부 ALB를 `/22` 두 개로 분리해 네트워크 수준 격리, WEB 서버 포함 전 서버 프라이빗 서브넷 배치
- 리뷰 반영, 초기 `192.168.0.0/16` 대역을 `10.0.0.0/16`으로 재설계

| 단위 | 대역 | 의미 · 적용 |
|---|---|---|
| VPC | `10.x.0.0/16` | VPC 구분 — 다른 VPC와의 연결 대비 |
| 티어 예약 | `10.0.x.0/21` | 티어별 예약 단위 = **NACL 단위** |
| 서브넷 | `10.0.x.0/24` | AZ별 실제 배포 단위 |

[![VPC 설계 요약 — CIDR, 리전, 가용영역, NAT 없음, 예약 단위](/images/midterm/vpc-summary.png)](/images/midterm/vpc-summary.png)

[![티어별 예약 CIDR, 3옥텟 범위, 현재 서브넷, NACL 대역](/images/midterm/tier-cidr.png)](/images/midterm/tier-cidr.png)

> VPC 설계 요약과 티어별 대역표(발표 자료). ELB-PUB · ELB-PRIV만 `/22`로 분리해 NACL 별도 구성

**② AWS 서비스 통신 : NAT Gateway 대신 VPC 엔드포인트 7종**

- 프라이빗 라우팅 테이블의 `0.0.0.0/0` 경로 제거, 서버가 사용하는 AWS 서비스별 엔드포인트 구성. 엔드포인트별 장애 영향 분석 후 목록 확정

| 엔드포인트 | 미구성 시 영향 |
|---|---|
| ssm · ssmmessages · ec2messages | 서버 접속(Session Manager)과 명령 전달 불가 |
| logs · monitoring | 서비스는 동작하나 로그 · 지표 · 알람 중단 |
| secretsmanager | WAS 기동 시 DB 접속정보 조회 실패로 Tomcat 미기동<br>→ 서비스 전체 장애 |
| s3 (Gateway) | Amazon Linux 패키지 설치와 S3 업로드 불가 |

> **트레이드오프** : VPC 엔드포인트 비용이 프로젝트 비용의 약 38%(13일 기준) 차지. 외부 패키지 저장소 사용 불가로 WEB 서버 Apache 소스 빌드

## 보안 구성 {#security}

### 구성

**인스턴스 경계 — 보안그룹 참조 체인 · NACL**

[![티어별 NACL과 보안그룹 인 · 아웃바운드 규칙 체인](/images/midterm/nacl-sg-chain.png)](/images/midterm/nacl-sg-chain.png)

| 보안그룹 | 인바운드 | 아웃바운드 |
|---|---|---|
| ELB-Pub | 0.0.0.0/0 :80, :443 | → WEB :80 |
| WEB | ← ELB-Pub :80 | → ELB-Priv :8080<br>→ VPCE :443 |
| ELB-Priv | ← WEB :8080 | → WAS :8080 |
| WAS | ← ELB-Priv :8080 | → DB :3309<br>→ Redis :6379<br>→ VPCE :443 |
| DB · Redis · VPCE | 앞 계층 보안그룹만 | 기본값 (말단) |

**요청 검사 — AWS WAF Web ACL (사용 WCU 1,305)**

| 우선순위 | 규칙 | 동작 | 의미 |
|---|---|---|---|
| 0 | Origin 검증 | Count | CloudFront가 붙이는 비밀 헤더가 없는 요청 = ALB 직접 호출 탐지 |
| 1 | Common | Block (본문 크기 제한 하위 규칙만 Count) | OWASP 공통 공격 |
| 2 | SQL Injection | Block | SQL 인젝션 |
| 3 | Known Bad Inputs | Block | Log4Shell 등 알려진 익스플로잇 |
| 4 | Linux | Block | LFI · 경로 탐색 |
| 5 | Rate 제한 | Block | IP당 5분 1,000건 초과 차단<br>부하테스트 서버 IP는 예외 |

**접속 · 권한 · 관측**

| 용도 | 서비스 | 구성 |
|---|---|---|
| 운영 접속 | SSM Session Manager | 엔드포인트 3종 경유, 관리용 인바운드 포트 0개<br>세션 로그 기록<br>DB 담당은 SSM 포트 포워딩으로 프라이빗 RDS에 접속 |
| 비밀값 | Secrets Manager | WAS가 기동할 때 DB 접속정보를 엔드포인트로 조회 |
| 계정 권한 | IAM | 파트별 IAM 그룹<br>MFA 강제 정책 (`Deny + NotAction`)<br>Tier 태그 기반 접속 정책 설계 |
| 위협 탐지 | GuardDuty | 활성화 — 위협 탐지 결과 |
| API 감사 | CloudTrail | 멀티리전 + 로그 파일 무결성 검증<br>CloudWatch Logs와 S3에 동시 전송 |
| 네트워크 기록 | VPC Flow Logs | REJECT 트래픽만 CloudWatch Logs로 |
| 요청 기록 | WAF 로그 · ALB 접근 로그 | WAF → CloudWatch Logs (`aws-waf-logs-`)<br>ALB 접근 로그 → S3 |
| 알림 | CloudWatch Logs · SNS | CloudWatch Logs → SNS → Slack |

[![보안 관측 — WAF · VPC Flow Logs · CloudTrail → CloudWatch Logs → SNS → Slack, CloudTrail · ALB → S3](/images/midterm/security-observability.png)](/images/midterm/security-observability.png)

### 설계 포인트

**목표** : 계층 간 침해 확산 차단, 관리용 포트와 장기 자격증명 제거, 보안 이벤트 기록 확보

**① 계층별 방어 : WAF · NACL · 보안그룹 역할 분담, 보안그룹 참조 체인**

![트래픽이 지나는 세 관문 — WAF → NACL → 보안그룹](/diagrams/defense-in-depth.svg)

| 관문 | 계층 · 단위 | 성격 | 역할 |
|---|---|---|---|
| AWS WAF | L7 · Public ALB | 요청 내용 검사 | SQL 인젝션 · 알려진 악성 입력 · 과도 요청 차단 |
| NACL | L3–4 · 서브넷(티어) | Stateless | 티어 간 허용 대역 · 포트 제한 |
| 보안그룹 | L3–4 · 인스턴스 | Stateful | 앞뒤 계층 보안그룹만 참조하는 체인 |

- 보안그룹은 IP 대신 앞 계층 보안그룹 참조, 아웃바운드도 다음 계층 보안그룹의 지정 포트로만 허용 → WEB 서버 침해 시에도 DB 직접 접근 차단

**② 접속 · 권한 : SSM Session Manager, IAM 그룹 · MFA 강제**

- Bastion · SSH 대신 SSM Session Manager 사용으로 관리용 인바운드 포트 제거, 접속 이력은 CloudTrail · 세션 로그로 기록
- 팀원 권한은 파트별 IAM 그룹으로 부여, MFA 미등록 계정의 작업 차단. 서버 접속은 인스턴스 `Tier` 태그 기준 범위 제한으로 설계

**③ WAF · 보안 관측 : 관리형 규칙 선별, GuardDuty · Flow Logs · CloudTrail**

- 관리형 규칙 전체 적용 시 Web ACL 한도(1,500 WCU) 초과 → 애플리케이션 특성(Java · DB 연동 · Amazon Linux)에 맞는 규칙 4종 선별, Count 관찰 후 Block 전환

| 규칙 그룹 | WCU | 채택 |
|---|---|---|
| Common (OWASP 공통) | 700 | ✅ |
| SQL Injection | 200 | ✅ |
| Known Bad Inputs | 200 | ✅ |
| Linux | 200 | ✅ |
| IP Reputation | 25 | — |
| Anonymous IP | 50 | — |

- 중간 점검 시 비활성 상태였던 GuardDuty · Flow Logs 활성화 및 CloudTrail 설정 점검. 실시간 감시는 CloudWatch, 감사 · 장기 보관은 S3로 구성

### 문제 해결 — WAF 오탐으로 인한 사진 업로드 차단

- **문제** : WAF 적용 후 반려동물 사진 업로드 실패, 같은 로그에 실제 공격성 요청 차단도 함께 기록
- **조사** : WAF 로그 24시간분을 차단 규칙별로 분류 (정상 기능 · 부하테스트 · User-Agent 없는 요청 · SQL 인젝션 시도)
- **원인** : 약 80KB 업로드가 Common 규칙의 본문 크기 제한(8KB)에 걸린 **오탐**
- **조치** : 규칙 그룹 전체가 아닌 해당 **하위 규칙만 Count로 전환**하여 기능 복구
- **보완** : 전 경로 크기 제한 해제 방지를 위해 WAF 라벨 기반 **업로드 경로만 예외** 처리 규칙 설계

| 그 밖의 사례 | 원인 | 조치 |
|---|---|---|
| MFA 강제 정책 때문에 팀원 로그인 불가 | `Deny + NotAction` 목록에 `iam:ChangePassword` 누락 | NotAction 목록에 추가 |
| S3 Gateway 엔드포인트 경유 시 NACL에서 차단 | 게이트웨이를 지나도 목적지는 S3 공인 IP<br>NACL은 프리픽스 리스트 참조 불가 | NACL 아웃바운드에 S3 대상 443 허용 |
| Flow Logs가 켜져 있는데 로그 0바이트 | IAM 역할 신뢰 정책의 Principal 오류(`ec2` → `vpc-flow-logs`) | 신뢰 정책 수정 |

상세 내용 : [설계 문서 저장소의 트러블슈팅](https://github.com/swoobuntu/aws-3tier-network-security/blob/main/docs/03-troubleshooting.md)

## 결과와 회고

- **검증** : Flow Logs 활성 상태에서도 IAM 신뢰 정책 오류로 로그 미적재 사례 발견, 이후 실제 로그 · 지표 생성까지 확인
- **한계** : CloudFront 단계(엣지)에는 WAF를 두지 않아 우회 호출은 탐지만 하고 차단 미적용(WAF는 Public ALB 앞에만 적용). ABAC 정책의 타 티어 접속 거부 검증, AWS Config 미구현
- **개선 방향** : 콘솔 대신 IaC 관리, 필요 IP 산정 근거 기반 대역 크기 정의, 조직 단위 CIDR 배분 계획 우선 수립
