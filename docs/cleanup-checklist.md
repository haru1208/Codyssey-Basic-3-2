# 리소스 정리 체크리스트

2026-12-21에 실습에서 만든 자원을 모두 삭제하고, 남은 것이 없는지 다시 조회했습니다.

## 정리한 자원

삭제한 순서대로 적었습니다.

| 완료 | 자원 | 이름 또는 번호 | 확인한 결과 |
|---|---|---|---|
| [x] | EC2 인스턴스 | `practice-web-server` (`i-093f9c1154d869924`) | `terminated` |
| [x] | EBS 볼륨 | `vol-0a4de9d66967427dd` (8GiB) | 서버와 함께 삭제됨, 볼륨 목록 0개 |
| [x] | 보안 그룹 | `practice-web-sg` (`sg-000bf8320fad61cbf`) | 삭제함 |
| [x] | 키 페어 | `practice-3-2-key` | 목록 0개 |
| [x] | 인터넷 게이트웨이 | `practice-igw` (`igw-0f62a7180a9b925ab`) | VPC에서 분리한 뒤 삭제, 목록에 없음 |
| [x] | 서브넷 | `practice-public-subnet` (`subnet-030a7be8e770e62fd`) | 삭제함 |
| [x] | 라우팅 테이블 | `practice-public-rt` (`rtb-08806df5dbbf8b9e5`) | 삭제함 |
| [x] | VPC | `practice-vpc` (`vpc-075cf90efff5c6943`) | 목록에 없음 |

## 만들지 않은 자원

| 자원 | 확인한 결과 |
|---|---|
| Elastic IP | 만들지 않음, 목록 0개 |
| NAT Gateway | 만들지 않음, 목록 0개 |
| ELB/ALB | 만들지 않음, 목록 0개 |
| RDS | 만들지 않음 (따로 조회하지 않음) |

## 삭제한 뒤 조회한 결과

서울 리전(`ap-northeast-2`)의 CloudShell에서 조회했습니다. 시각은 세계 표준시이며, 한국 시간으로는 23시 26분입니다.

```txt
Mon Dec 21 02:26:11 PM UTC 2026
== EC2
i-093f9c1154d869924     terminated
== EBS
== Elastic IP
== NAT Gateway
== Load Balancer
== Key Pair
== Internet Gateway
igw-02b0af583f7fb5a12   vpc-0a16371f975ace4cf
== VPC (ID, IsDefault)
vpc-0a16371f975ace4cf   True
== END
```

![삭제한 뒤 자원을 조회한 화면](08-cleanup.png)

- EC2의 `terminated`는 삭제된 상태입니다. 삭제한 뒤에도 목록에 잠시 표시됩니다.
- 남아 있는 VPC는 `True`로 표시된 기본 VPC입니다. 인터넷 게이트웨이도 이 VPC에 연결된 것입니다. 실습에서 만든 것이 아니어서 삭제하지 않았습니다.

## 이 순서로 정리한 이유

다른 자원이 사용하고 있는 것은 먼저 지울 수 없습니다. 그래서 네트워크 안에서 돌아가는 서버를 먼저 종료하고, 바깥을 감싼 VPC를 마지막에 지웠습니다.

```text
EC2와 EBS → 보안 그룹, 키 페어 → 인터넷 게이트웨이 → 서브넷 → 라우팅 테이블 → VPC
```

서버는 `중지`가 아니라 `종료(삭제)`했습니다. 중지만 하면 저장 공간인 EBS가 남아 요금이 계속 나올 수 있기 때문입니다.

## AWS 밖에서 정리한 것

- [x] DuckDNS에서 `haru-codyssey.duckdns.org`를 삭제하고, 이름이 더는 조회되지 않는 것을 확인했습니다.
- [x] 내 컴퓨터의 키 파일 `practice-3-2-key.pem`을 삭제했습니다.

## 남은 확인

- [ ] (권장) Billing Dashboard에서 요금 확인: 사용량이 늦게 표시될 수 있어 며칠 뒤에 확인할 예정입니다.
