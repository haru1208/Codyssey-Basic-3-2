# 내가 만든 웹사이트를 인터넷에 올려 누구나 쓰게 하기

AWS에 네트워크를 직접 만들고, 그 안의 서버에 올린 웹페이지를 누구나 볼 수 있게 한 실습 기록입니다. 보너스로 Docker와 HTTPS도 적용했습니다.

실습이 끝난 뒤 자원을 모두 삭제해서, 아래 주소는 지금 열리지 않습니다. 접속 결과는 삭제하기 전에 찍은 화면으로 남겼습니다.

## 1. 외부 접속 결과

| 항목 | 내용 |
|---|---|
| 선택한 방식 | **(A) 브라우저로 `http://퍼블릭IP` 접속** |
| 접속 주소 | `http://13.125.228.134` |
| 접속한 날 | 2026-12-21 |
| 결과 | Nginx 기본 페이지가 정상으로 표시됨 |

| 📷 브라우저에서 `http://13.125.228.134`로 접속한 화면 |
|:---:|
| ![브라우저에서 퍼블릭 IP로 접속한 화면](docs/04-web-access.png) |

## 2. 요청이 웹페이지까지 가는 길

```text
브라우저 → 인터넷 게이트웨이 → 라우팅 테이블 → 퍼블릭 서브넷 → 보안 그룹(80번) → EC2의 Nginx
```

| 구성 요소 | 설정 | 하는 일 |
|---|---|---|
| VPC | `practice-vpc`, `10.0.0.0/16` | AWS 안에 만든 나만의 네트워크 |
| 퍼블릭 서브넷 | `practice-public-subnet`, `10.0.1.0/24` | 서버를 놓은 구역 |
| 인터넷 게이트웨이 | `practice-igw` | VPC와 인터넷을 잇는 문 |
| 라우팅 테이블 | `0.0.0.0/0 → practice-igw` | 바깥으로 가는 길 안내 |
| 보안 그룹 | `practice-web-sg` | 들어올 수 있는 문과 사람을 제한 |
| EC2 | `t3.micro`, Ubuntu Server 26.04 LTS, 8GiB | 웹 서버를 실행한 컴퓨터 |

아래는 만든 네트워크가 서로 연결된 모습입니다.

| 📷 VPC 리소스 맵 |
|:---:|
| ![VPC 리소스 맵](docs/01-vpc-resource-map.png) |

라우팅 규칙은 [02-route-table.png](docs/02-route-table.png)에서 볼 수 있습니다.

## 3. 접근 제한

| 포트 | 허용한 대상 | 이유 |
|---|---|---|
| 80 (HTTP) | 모두 (`0.0.0.0/0`) | 누구나 웹페이지를 볼 수 있어야 해서 |
| 22 (SSH) | 내 IP 하나 (`/32`) | 서버 관리는 나만 해야 해서 |
| 443 (HTTPS) | 모두 (`0.0.0.0/0`) | 보너스에서 HTTPS를 적용하면서 추가 |

443번을 추가하기 전의 규칙은 [03-security-group.png](docs/03-security-group.png)에 있습니다. 내 IP는 가렸습니다.

콘솔 작업은 루트 계정이 아닌 IAM 사용자 `practice-user`로 했습니다. 관리자 권한(`AdministratorAccess`)은 주지 않았고, EC2와 네트워크 작업에는 `AmazonEC2FullAccess` 정책을 사용했습니다.

## 4. 통신 확인

| 확인한 곳 | 명령어 | 결과 |
|---|---|---|
| 서버 안 | `curl -I http://localhost` | `HTTP/1.1 200 OK` |
| 서버에서 인터넷으로 | `curl -I https://example.com` | `HTTP/2 200` |
| 내 컴퓨터에서 서버로 | `curl.exe -I --connect-timeout 10 http://13.125.228.134` | `HTTP/1.1 200 OK` |

## 5. 보너스 과제

### 5-1. HTTPS 적용 (보너스 1)

DuckDNS의 무료 서브도메인 `haru-codyssey.duckdns.org`를 서버에 연결하고, Certbot으로 Let's Encrypt 인증서를 받아 Nginx에 적용했습니다.

| 접속 주소 | 결과 |
|---|---|
| `https://haru-codyssey.duckdns.org` | `200`, 페이지 정상 표시 |
| `http://haru-codyssey.duckdns.org` | `301`, HTTPS 주소로 자동 이동 |

| 📷 `https://haru-codyssey.duckdns.org`로 접속한 화면 |
|:---:|
| ![HTTPS로 접속한 화면](docs/07-https.png) |

### 5-2. Docker 컨테이너로 배포 (보너스 2)

| 항목 | 내용 |
|---|---|
| 이미지 | `nginx:alpine` (공개 이미지) |
| 컨테이너 이름 | `practice-web` |
| 포트 매핑 | `127.0.0.1:8080 → 80/tcp` |
| 웹페이지 | 서버의 `/home/ubuntu/site` 폴더를 읽기 전용으로 연결 |

```bash
sudo docker run -d --name practice-web -p 127.0.0.1:8080:80 -v /home/ubuntu/site:/usr/share/nginx/html:ro nginx:alpine
```

서버의 80번 포트는 먼저 설치한 Nginx가 쓰고 있어서, 컨테이너는 8080번에 연결했습니다. 바깥에서 온 요청은 Nginx가 받아 컨테이너로 넘겨줍니다. 8080번은 서버 안에서만 접속할 수 있습니다.

```text
브라우저 → 서버의 Nginx (80, 443) → Docker 컨테이너 (8080 → 80)
```

서버 안에서 `curl -i http://localhost`를 실행해 `200 OK`와 컨테이너 페이지의 `Hello from Docker!`를 확인했습니다.

| 📷 컨테이너 실행 상태 (`docker ps`) | 📷 외부 접속 결과 |
|:---:|:---:|
| ![docker ps 실행 결과](docs/05-docker-ps.png) | ![퍼블릭 IP로 컨테이너 페이지에 접속한 화면](docs/06-docker-web.png) |

## 6. 자원 정리

실습에서 만든 서버, 저장 공간, 보안 그룹, 키 페어와 네트워크를 모두 삭제하고 CloudShell에서 다시 조회했습니다. 남아 있는 VPC와 인터넷 게이트웨이는 AWS가 처음부터 만들어 둔 기본 네트워크입니다.

| 📷 삭제한 뒤 자원을 조회한 결과 |
|:---:|
| ![삭제한 뒤 자원을 조회한 결과](docs/08-cleanup.png) |

## 7. 문서

| 문서 | 내용 |
|---|---|
| [architecture.png](docs/architecture.png) | 네트워크 구성도 |
| [troubleshooting.md](docs/troubleshooting.md) | 외부 접속 오류를 재현하고 해결한 기록 |
| [cleanup-checklist.md](docs/cleanup-checklist.md) | 삭제한 자원과 확인 결과 |

키 파일과 비밀번호는 저장소에 넣지 않았습니다.

## 8. 미션 요구사항 확인

### 8-1. 기본 과제

| 완료 | 요구사항 | 확인할 곳 |
|:---:|---|---|
| ✅ | VPC 1개와 퍼블릭 서브넷 1개 생성 | [리소스 맵](docs/01-vpc-resource-map.png) |
| ✅ | 인터넷 게이트웨이를 VPC에 연결 | [리소스 맵](docs/01-vpc-resource-map.png) |
| ✅ | 라우팅 테이블에 `0.0.0.0/0 → 인터넷 게이트웨이` 추가 | [라우팅 테이블](docs/02-route-table.png) |
| ✅ | 서버에서 바깥 인터넷으로 통신 | 4. 통신 확인 |
| ✅ | 퍼블릭 서브넷에 EC2 1대 생성, SSH 접속 | 2. 요청이 웹페이지까지 가는 길, [트러블슈팅](docs/troubleshooting.md)의 서버 터미널 기록 |
| ✅ | Nginx 설치, 서버 안에서 `curl` 200 응답 | 4. 통신 확인 |
| ✅ | HTTP 80번은 모두에게, SSH 22번은 내 IP에만 허용 | [보안 그룹](docs/03-security-group.png) |
| ✅ | 전체 포트를 모두에게 여는 규칙을 만들지 않음 | [보안 그룹](docs/03-security-group.png) |
| ✅ | 루트 계정 대신 IAM 사용자 사용, 관리자 권한 없음 | 3. 접근 제한 |
| ✅ | 외부 접속 확인 (A 방식)과 스크린샷 | 1. 외부 접속 결과 |
| ✅ | 아키텍처 구성도 | [architecture.png](docs/architecture.png) |
| ✅ | 트러블슈팅 보고서 1건 | [troubleshooting.md](docs/troubleshooting.md) |
| ✅ | 자원 정리와 삭제 근거 | [cleanup-checklist.md](docs/cleanup-checklist.md) |

### 8-2. 보너스 과제

| 완료 | 요구사항 | 확인할 곳 |
|:---:|---|---|
| ✅ | 무료 서브도메인 연결 | 5-1. HTTPS 적용 |
| ✅ | Let's Encrypt 인증서로 HTTPS 적용 | [HTTPS 접속 화면](docs/07-https.png) |
| ✅ | EC2에 Docker 설치, 컨테이너로 웹 서비스 실행 | [`docker ps` 화면](docs/05-docker-ps.png) |
| ✅ | 서버 안에서 `http://localhost` 정상 응답 | 5-2. Docker 컨테이너로 배포 |
| ✅ | 외부에서 컨테이너 페이지 접속 | [외부 접속 화면](docs/06-docker-web.png) |
| ✅ | README에 이미지명, 실행 방식, 포트 매핑, 스크린샷 2장 | 5-2. Docker 컨테이너로 배포 |

## 9. 과제를 마치며

이번 실습에서는 AWS에 네트워크를 직접 만들고, 그 안의 서버에 올린 웹페이지를 인터넷에서 열어 보았습니다.

지난 미션에서는 AWS가 미리 만들어 둔 네트워크를 썼지만, 이번에는 하나씩 직접 만들었습니다. VPC는 울타리를 친 내 땅, 서브넷은 그 안의 구역, 인터넷 게이트웨이는 정문, 라우팅 테이블은 길 안내 표지판, 보안 그룹은 문 앞의 경비원과 같았습니다. 서버만 켠다고 누구나 들어올 수 있는 것이 아니라, 이 길이 모두 이어져야 웹페이지가 열린다는 것을 알게 되었습니다.

80번 규칙을 일부러 지워 보니 서버 안에서는 페이지가 열리는데 바깥에서는 열리지 않았습니다. 문제가 생기면 바로 고치기보다, 안과 밖을 나누어 확인하면서 원인을 좁히는 방법을 배웠습니다.

보너스에서는 웹페이지를 Docker 컨테이너로 실행하고, 도메인과 인증서를 연결해 HTTPS로 접속했습니다. 숫자 주소 대신 이름으로 열리고, 브라우저의 `주의 요함` 표시도 사라졌습니다.

마지막에는 서버부터 VPC까지 순서대로 지우고, 남은 것이 없는지 다시 조회했습니다. 클라우드에서는 만드는 것만큼 끝까지 정리하고 확인하는 일도 중요하다는 것을 배웠습니다.
