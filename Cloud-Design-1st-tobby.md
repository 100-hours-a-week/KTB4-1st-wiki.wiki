# 1. 1차 배포 상황

> 문제 정의: 스타트업 서비스를 저렴하고 빠르게 배포해야 한다.

## 1) 회사 상황 및 제약 조건

- 회사 개발 인력 6명
- 4명은 기능 개발 담당
- 2명은 인프라 담당
- 스타트업이므로 비용과 시간이 부족하며, 비용이 절대적으로 부족함

> 현재 서비스를 배포하기 위해
>
> 1. 적은 비용
> 2. 빠르게 배포(적은 복잡성)
>
> 순으로 기준을 세웠다.

### 장애 허용 수준

1차 배포에서는 장애로 인해 서비스 제공이 잠시 중단되어도 괜찮다고 판단했다.

우리 서비스는 초기에 부트캠프 내부에서만 폐쇄적으로 배포되므로 서비스가 중단되더라도 큰 문제가 발생하지 않기 때문이다.

## 2) 초기 서비스 규모 정의


|                 | v1                            |
| --------------- | ----------------------------- |
| 타겟 유저           | 카테부 교육생 (20대 중반-30대 초반)       |
| SOM(목표 시장)      | 120명                          |
| MAU             | 30명                           |
| DAU             | 30명                           |
| 세션 요청수          | 21.23                         |
| 세션 수            | 30 (DAU와 동일)                  |
| 하루 총 요청 수       | 636.9                         |
| 트래픽 집중 시간       | 140분 = 8,400초                 |
| 평균 RPS          | 0.076                         |
| 트래픽/자원 사용량 큰 기능 | 이미지 업로드, 물품 등록 검증 시 AI API 호출 |

트래픽 집중 시간: 평일 쉬는 시간(9:00–18:00 중 매시 50분–정각, 9회×10분=90분) + 점심시간(12:00–13:00, 60분) = **140분 = 8,400초**

> v1은 사용자 수가 적고 사용 시간대가 고정되어 있어 피크 RPS보다 평균 RPS가 더 유의미하다.
> 평균 RPS = 하루 총 요청 수 ÷ 트래픽 집중 시간(초)

### 1차 핵심 User Flow

#### 신규 유저 Flow (DAU의 70%)

| 번호 | User Flow                                                             | 요청                                                                                | 요청 수 |
| ---- | --------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ------- |
| 1    | 디스코드 진입 → 카카오 로그인 → 취향 설정 → 그룹 탐색 → 그룹 가입 | 카카오 로그인 리다이렉트 1, 인증 콜백 1, 거래 취향 설정 1, 그룹 탐색 1, 그룹 참가 1 | 5       |
| 2    | 물건 등록                                                             | 이미지 업로드 1, 등록 저장 1                                                        | 2       |
| 3    | 그룹 내 물건 탐색 → 상세 확인                                        | 홈 목록 조회 1, 물건 상세 조회 5                                                    | 6       |
| 4    | 교환 요청 → 채팅 조율 → 직거래                                      | 내 물건 선택 조회 1, 교환요청 생성 1, 채팅방 생성 1, 히스토리 조회 1, 메시지 왕복 7 | 11      |
| 5    | 교환 완료 처리                                                        | 완료 처리 1, 상세 재조회 1                                                          | 2       |
|      |                                                                       | **합계**                                                                            | **26**  |

#### 재방문 유저 Flow (DAU의 30%)


| 번호 | User Flow                        | 요청 수 | 확률     | 가중 요청 수 |
| ---- | -------------------------------- | ------- | -------- | ------------ |
| 1    | 카카오 로그인 → 목록 탐색       | 3       | 100%     | 3.0          |
| 2    | 물건 등록                        | 2       | 10%      | 0.2          |
| 3    | 물건 상세 확인                   | 6       | 50%      | 3.0          |
| 4    | 교환 요청 → 채팅 조율 → 직거래 | 11      | 30%      | 3.3          |
| 5    | 교환 완료 처리                   | 2       | 30%      | 0.6          |
|      |                                  |         | **합계** | **10.1**     |

세션 평균 요청수

| 구분            | 비율 | 요청 수   |
| --------------- | ---- | --------- |
| 신규            | 70%  | 26        |
| 재방문          | 30%  | 10.1      |
| **가중 평균** | 100% | **21.23** |

### 평균 RPS 계산

```
하루 총 요청 수 = 세션 수 × 세션 평균 요청 수 = 30 × 21.23 = 636.9
평균 RPS       = 636.9 ÷ 8,400 ≈ 0.076
```

#### Peak RPS 대신 평균 RPS를 사용하는 이유

1. 사용자 규모(DAU 30명): 소규모 초기 서비스에서 30명 전원이 특정 순간에 일제히 세션 요청을 쏟아붓는 극단적인 피크 상황은 비현실적
2. 명확한 활동 시간대: 24시간 상시 접속 서비스가 아니므로, 실제 요청이 발생하는 주요 활동 시간대(쉬는 시간 + 점심시간 = 140분 / 8,400초)를 기준으로 산정해야 현실적인 초당 부하를 파악할 수 있음
3. 결론: v1 인프라 사이징의 현실적인 기준은 비현실적인 순간 피크가 아닌, 집중 시간대 평균 RPS

# 2. 배포 방식

```markdown
1차 배포의 목표: 적은 비용과 빠른 배포
```

## 1) 온프레미스 vs 클라우드

> 우리 서비스는 클라우드 서비스를 사용해 1차 배포한다.

- 배포는 크게 온 프레미스와 클라우드 서비스로 나뉜다.

1. 온 프레미스는 초기 투자 비용이 높으므로([N100 미니 PC 22만원]((https://prod.danawa.com/info/?pcode=35770394&keyword=n100), [공유기 4.5만원](https://prod.danawa.com/info/?pcode=106694339&keyword=EFM+ipTIME+AX3004R&cate=112804) , [UPS 18만원](https://prod.danawa.com/info/?pcode=16772675&keyword=UPS&cate=112777)를 합쳐 44.5만원) 현재 상황에 적합하지 않았다.
2. 클라우드는 온 프레미스 대비 적은 비용(AWS EC2 t3.medium 기준 한 달 약 [38달러](https://aws.amazon.com/ko/ec2/pricing/on-demand/))으로 서비스를 배포할 수 있어서 초기 비용을 줄여야 하는 지금 상황에 잘 맞았다.

- 따라서 1차 배포는 클라우드 서비스를 사용한다.

## 2) CSP

> 단일 인스턴스를 사용했을 때, CSP 간 비용 차이가 크지 않으므로 빠른 배포를 위해 팀원의 경험이 있는 AWS를 사용해 배포한다.

1. 우리 서비스는 하나의 인스턴스를 사용할 것이다. 그런데 하나의 인스턴스만을 사용할 때에 CSP 간의 비용 차이가 적었다.(하단 비용 표 참조) 따라서 '적은 비용'이라는 기준에서는 CSP를 고를 수 없다고 판단했다.
2. '빠른 배포' 기준에서는 점유율이 높아 레퍼런스가 많고 팀원의 사용 경험이 있는 AWS가 우수하다고 판단했다. 따라서 CSP로 AWS를 선택했다.

### 대표 클라우드 3사 t3.medium 급 인스턴스 비교

- 대상: 대표 CSP 3사(AWS, Azure, GCP)
- 기준 조건: Ubuntu, 온디맨드(Pay-As-You-Go), 한 달 730시간 가동, 순수 컴퓨팅 인스턴스 비용만 고려

| 클라우드 (CSP) | 인스턴스 유형     | CPU / RAM 사양   | 시간당 요금 (USD)                                                                                 | 한 달 요금 (USD) | 특징 및 CPU 방식                                                                        |
| ---------- | ----------- | -------------- | -------------------------------------------------------------------------------------------- | ------------ | ---------------------------------------------------------------------------------- |
| **AWS**    | `t3.medium` | 2 vCPU / 4 GiB | [$0.052](https://aws.amazon.com/ko/ec2/pricing/on-demand/)                                   | $37.96       | • 버스터블(Burstable) 인스턴스<br>• 기본 성능 기준 초과 시 크레딧 소모                                   |
| **Azure**  | `B2als v2`  | 2 vCPU / 4 GiB | [$0.0468](https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/#pricing) | $34.16       | • 크레딧 기반 버스트 지원<br>• AMD가 더 저렴(인텔은 t3.medium과 동일)                                  |
| **GCP**    | `e2-medium` | 1 vCPU / 4 GB  | [$0.04298286](https://cloud.google.com/products/compute/pricing/general-purpose)             | $31.38       | • E2 공유 코어 방식<br>• 기본 부하가 적은 웹/API 서버에 최적화<br>• 월정액을 가입하지 않아도 자동으로 사용 기간에 대해 할인 적용 |

버스터블 클래스의 크레딧 개념
- t3.medium, Standard_B2s는 크레딧 기반이라 크레딧이 없으면 baseline 성능으로 돌아가거나 크레딧을 사야 한다.(aws t3 unlimited의 경우)
- e2-medium은 공유 코어 방식이라 물리 서버에 여유가 있는 한, 계속해서 버스트할 수 있다.
- 우리 서비스는 특정 시간대에 사용되는 구조를 가지므로 크레딧은 중요한 요소가 아니라고 판단했다.

## 3) 인스턴스 개수

> 초기 배포에서는 단일 EC2 인스턴스를 사용하는 것이 가장 경제적이고 단순하다.

- 우리 서비스는 적은 수의 사용자가 사용(평균 RPS 0.076)하므로 적은 비용으로 배포해야 하고, 빠르게 배포해야 하므로 하나의 인스턴스에 모든 애플리케이션을 배포하는 것이 좋다고 판단했다.

### 메모리 실측

"EC2 1대에 다 넣으면 메모리가 부족하지 않은가?"를 검증하기 위해, 우리 서비스에서 배포할 애플리케이션 의 기본 컨테이너 이미지를 사용해 기본 메모리(Idle) 점유율을 실측했다.


| 컴포넌트        | 기본값(Default) Idle 실측치 |
| --------------- | --------------------------- |
| **PostgreSQL**  | `28.89 MB`                  |
| **Redis 7.0**   | `9.168 MB`                  |
| **Spring Boot** | `81.35 MB`                  |
| **FastAPI+AI**  | `10.89 MB`                  |
| **Nginx**       | `15.06 MB`                  |
| **전체 합계**   | **`145.358 MB`**            |

- 모든 컨테이너가 가동된 상태의 IDLE 메모리는 143MB이므로 t3.medium 메모리 4GiB의 약 3.5%에 불과하다.
- 단, 단일 EC2가 다운되면 서비스가 중단되는 단일 장애점이 발생한다. 그러나 v1은 내부 폐쇄적 서비스이며 일시적 장애를 용인하기로 합의했으므로, 비용을 아끼고 빠르게 배포하기 위해 이 가용성 리스크를 감수한다.

# 3. 단일 인스턴스 배포

## 1) 컨테이너화

> 1대의 EC2 안에 여러 애플리케이션을 구동하면서 발생하는 환경 충돌과 장애 전파를 방지하기 위해 컨테이너 가상화 기술로 Docker를 사용한다.

- 단일 EC2 인스턴스 위에 백엔드(Java/Spring), AI(Python/FastAPI), 프론트엔드(React), 데이터베이스(PostgreSQL), 캐시(Redis) 등 다양한 애플리케이션을 동시에 배포하고 운영해야 한다.
- 여러 애플리케이션을 직접 설치하여 배포하는 경우 환경 충돌이나 한 애플리케이션의 장애가 다른 애플리케이션에 영향을 미칠 수 있다.
- 따라서 이를 방지하기 위해 컨테이너 기술 Docker를 도입한다.

## 2) 컴포넌트별 배포 방식

- 프론트엔드
  - 프론트엔드는 정적 파일을 빌드하여 CSR 방식으로 배포한다. 따라서 React를 위해 Node.js 서버를 상시 구동할 필요가 없다.
  - [결론] 
    - vercel은 팀 프로젝트는 유로이고, Github Pages는 SPA 접근 시 문제 해결이 필요하므로 선택하지 않았다.
    - S3 + CloudFront는 
> 	Nginx는 관리 포인트 아닌가? -> 차라리 확장도 좋고 무료로 빠른 Cloudfront가 나을 수 있다.
- 백엔드 & AI 서버
  - Java와 Python의 서로 다른 런타임 의존성 충돌을 방지하며, 외부 LLM을 호출하는 AI 서버의 병목이 백엔드로 전파되지 않아야 한다.
  - [결론] 따라서 백엔드와 AI 서버는 각각 독립된 Docker 컨테이너로 배포한다.
- DB(PostgreSQL, Redis)
  - 컨테이너는 종료 시 내부 데이터가 소멸된다. 관리형 서비스를 사용하면 추가 비용이 발생된다.(RDS 월 $21)
  - [결론] 비용 절감을 위해 PostgreSQL과 Redis를 각각 컨테이너로 직접 띄우되, 인스턴스의 디스크(EBS)와 볼륨을 연결해 데이터 영속성을 보장한다.

## 2) 다중 컨테이너 관리

> 여러 컨테이너를 선언적으로 일괄 제어하고 환경 설정 실수를 방지하기 위해 Docker Compose를 사용한다.

# 4. AWS 환경 배포 및 운영

```markdown
서비스 요약
- 스타트업이 최초로 배포하는 서비스, DAU 30, 평균 RPS 0.07, 부트캠프 내부 인원을 타겟으로 배포 시작
- AWS EC2 한 대에 각 서비스 컴포넌트를 컨테이너화하여 Docker Compose로 배포
```

## 1) 네트워크 및 보안

### (1) VPC와 서브넷

> 우리 서비스는 하나의 인스턴스로 배포하므로 AWS의 기본 VPC와 서브넷을 사용한다.

### (2) 접근 경로 제어: 보안 그룹 인바운드 최소화

```markdown
Inbound
- 80 TCP (HTTP) 0.0.0.0/0(전역): 사용자의 HTTP 요청, HTTPS로 리다이렉션한다.
- 443 TCP (HTTPS) 0.0.0.0/0(전역): 사용자의 HTTPS 요청, 트래픽을 Caddy 컨테이너로 전달해 요청 라우팅 처리한다.
- 22 TCP (SSH) 개발IP: 회사 인프라 팀의 IP에서만 접근하도록 설정한다.
```

### (3) 인프라 접근 권한 통제

우리 팀의 인프라 담당은 tobby와 janna 2인이다.

aws root 계정이 탈취되는 경우, 비싼 EC2 등을 생성/사용하여 인프라 비용이 과도하게 지출될 수 있다.

따라서 root 계정이 탈취되지 않도록 하고, root 계정에 인프라 담당자가 접근하지 않도록 인프라 담당자 각자의 개별 IAM User를 생성하고 'Infra-Admin' IAM 그룹으로 묶어 제한된 권한만을 부여해 사용하도록 한다.

```
AWS Account
│
├─ Root
│   └─ 일반적으로 작업에 사용하지 않는다
│
├─ IAM Group: Infra-Admin
│   ├─ tobby
│   └─ janna
│
└─ IAM Users
    ├─ tobby
    └─ janna
```

아래는 'Infra-Admin' IAM 그룹 설정에 필요한 내용이다.

- MFA가 없으면 모든 요청을 거부[(MFA 등록 제외)](https://docs.aws.amazon.com/ko_kr/IAM/latest/UserGuide/reference_policies_examples_iam_mfa-selfmanage.html)
- 권한 상승(IAM 수정) 불가
- 허용된 서비스에만 접근 가능하고, 허용된 리소스만 생성할 수 있음
	- ec2(t3), S3, CloudFront, CloudWatch, Billing(현재 비용 읽기만 허용)

위의 설정을 적용한 JSON 정책

```JSON
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowListActions",
      "Effect": "Allow",
      "Action": [
        "iam:ListUsers",
        "iam:ListVirtualMFADevices"
      ],
      "Resource": "*"
    },
    {
      "Sid": "AllowUserToCreateVirtualMFADevice",
      "Effect": "Allow",
      "Action": "iam:CreateVirtualMFADevice",
      "Resource": "arn:aws:iam::*:mfa/${aws:username}"
    },
    {
      "Sid": "AllowUserToManageTheirOwnMFA",
      "Effect": "Allow",
      "Action": [
        "iam:EnableMFADevice",
        "iam:GetMFADevice",
        "iam:ListMFADevices",
        "iam:ResyncMFADevice"
      ],
      "Resource": "arn:aws:iam::*:user/${aws:username}"
    },
    {
      "Sid": "AllowUserToDeactivateTheirOwnMFAOnlyWhenUsingMFA",
      "Effect": "Allow",
      "Action": "iam:DeactivateMFADevice",
      "Resource": "arn:aws:iam::*:user/${aws:username}",
      "Condition": {
        "Bool": { "aws:MultiFactorAuthPresent": "true" }
      }
    },
    {
      "Sid": "BlockMostAccessUnlessSignedInWithMFA",
      "Effect": "Deny",
      "NotAction": [
        "iam:CreateVirtualMFADevice",
        "iam:EnableMFADevice",
        "iam:ListMFADevices",
        "iam:ListUsers",
        "iam:ListVirtualMFADevices",
        "iam:ResyncMFADevice",
        "iam:ChangePassword",
		"iam:GetUser"
      ],
      "Resource": "*",
      "Condition": {
        "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" }
      }
    },
    {
      "Sid": "DenyIAMPrivilegeEscalation",
      "Effect": "Deny",
      "Action": [
        "iam:CreateUser",
        "iam:CreateRole",
        "iam:CreateAccessKey",
        "iam:CreateLoginProfile",
        "iam:UpdateLoginProfile",
        "iam:UpdateAssumeRolePolicy",
        "iam:AttachUserPolicy",
        "iam:AttachGroupPolicy",
        "iam:AttachRolePolicy",
        "iam:PutUserPolicy",
        "iam:PutGroupPolicy",
        "iam:PutRolePolicy",
        "iam:CreatePolicy",
        "iam:CreatePolicyVersion",
        "iam:SetDefaultPolicyVersion",
        "iam:AddUserToGroup",
        "iam:PassRole"
      ],
      "Resource": "*"
    },

    {
      "Sid": "DenyExpensiveEC2Instances",
      "Effect": "Deny",
      "Action": [
		"ec2:RunInstances",
		"ec2:ModifyInstanceAttribute"
	  ],
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "StringNotLike": { "ec2:InstanceType": "t3.*" }
      }
    },
    {
      "Sid": "AllowEC2",
      "Effect": "Allow",
      "Action": "ec2:*",
      "Resource": "*"
    },
    {
      "Sid": "AllowS3",
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": "*"
    },
    {
      "Sid": "AllowCloudFront",
      "Effect": "Allow",
      "Action": "cloudfront:*",
      "Resource": "*"
    },
    {
      "Sid": "AllowCloudWatch",
      "Effect": "Allow",
      "Action": "cloudwatch:*",
      "Resource": "*"
    },
    {
      "Sid": "AllowBillingReadOnly",
      "Effect": "Allow",
      "Action": [
        "ce:Get*",
        "ce:Describe*",
        "billing:Get*",
        "billing:List*",
        "budgets:ViewBudget",
        "budgets:DescribeBudget"
      ],
      "Resource": "*"
    }
  ]
}
```

## 2) 웹 접속(HTTPS)과 트래픽 라우팅

### (1) 접속 주소 고정

> 사용자가 우리 서비스를 기억하기 쉬운 고정된 주소로 들어와야 하므로, 도메인을 구매하여 고정 IP(Elastic IP)에 연결한다.

- 사용자는 IP주소가 아닌 기억하기 쉬운 도메인 주소로 접근할 수 있어야 한다.
- 도메인 주소를 EC2 IP 주소에 연결할 때, EC2 재시작 시 IP 변경 문제를 해결하기 위해 고정 IP(Elastic IP)를 사용한다.

### (2) HTTPS

### (3) 단일 진입점 트래픽 흐름



## 3) EC2에서 애플리케이션을 어떻게 안정적으로 운영할 것인가?

### (1) DB 데이터 영속성 보존: EBS

### (2) 사용자 물품 사진 저장: S3

### (3) 컨테이너 이미지 저장: Docker Hub, ECR, GHCR

### (4) 메트릭 기반 장애 인지: CloudWatch

## 4) 배포 절차

### (1) 배포 시나리오

# 5. 1차 배포 구조의 한계

## 1) 현재 상황에서 고려한 기준과 의도적으로 배제한 것
