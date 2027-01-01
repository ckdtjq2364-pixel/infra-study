# Cloud & Game Infrastructure Study Notes

게임 서비스 인프라 엔지니어를 목표로 공부한 내용을 매일 조금씩 쌓아 두는 저장소입니다.
네트워크 이론에서 시작해 리눅스 운영, 클라우드(AWS), 컨테이너, 자동화, 모니터링까지
"왜 이렇게 설계하는가"를 직접 설명할 수 있는 상태를 목표로 합니다.

## 목표

- 게임 업계 **인프라 · 보안 엔지니어**로 성장하기
- 단순히 명령어를 외우는 것이 아니라, **구조와 선택의 이유**를 설명할 수 있게 되기
- 장애를 직접 만들고, 관측하고, 복구한 기록을 남기기

## 학습 트랙

| 순서 | 주제 | 핵심 |
|:---:|---|---|
| 1 | 네트워크 | IP · 포트 · 서브넷 · 라우팅 · NAT · 방화벽 · 인바운드/아웃바운드 · TCP/UDP · DNS · HTTP/HTTPS |
| 2 | 리눅스 | 파일 시스템 · 권한 · 프로세스 · 로그 · 네트워크 진단 |
| 3 | 서버 · 보안 | 최소 권한 · 키 인증 · 방화벽 · 포트 관리 |
| 4 | AWS | VPC · EC2 · 보안 그룹 · 로드밸런서(ALB/NLB) |
| 5 | Docker | 이미지 · 컨테이너 · 네트워크 · 배포 |
| 6 | Python / Bash | 반복 작업 자동화 · 로그 처리 |
| 7 | CI/CD | 빌드 · 테스트 · 배포 파이프라인 |
| 8 | 모니터링 | 지표 수집 · 임계치 알림 · 장애 대응 |
| 9 | 게임 인프라 | 실시간 세션 · 로그인/결제 분리 · 무중단 배포 |

## 폴더 안내

```
infra-study/
├── 01-network/     네트워크 이론 (Day 별 학습 요약)
├── 02-linux/       리눅스 기초 치트시트 · 강의별 실습 일지 · 에러 사전
├── 03-python/      파이썬 기초 · 자동화 스크립트 치트시트
└── (예정) 04-aws/ · 05-docker/ · 06-cicd/ · 07-monitoring/
```

- `01-network/day01-04.md` — Day 1~4 학습 요약
- `01-network/day05.md` — Day 5 학습 요약 (방화벽 · 인바운드/아웃바운드 · 최소 권한)
- `01-network/day06.md` — Day 6 학습 요약 (DNS · 도메인 이름 해석 · TTL)
- `01-network/day07.md` — Day 7 학습 요약 (HTTP vs HTTPS · TLS 핸드셰이크 · 게임 API 보안)
- `01-network/day08.md` — Day 8 학습 요약 (로드밸런서 · ALB vs NLB · 게임 서버 트래픽 분산)
- `01-network/day09.md` — Day 9 학습 요약 (MAC 주소 · ARP · L2 스위치 vs L3 라우터)
- `01-network/day10.md` — Day 10 학습 요약 (VLAN · VPC · 퍼블릭/프라이빗 서브넷 · IGW vs NAT Gateway)
- `01-network/day11.md` — Day 11 학습 요약 (배스천 호스트 vs VPN · 프라이빗 서버 안전 접속 · SSM Session Manager)
- `01-network/day12.md` — Day 12 학습 요약 (CDN · 엣지 캐싱 · TTL/무효화 · 게임 패치 배포와 Origin 보호)
- `01-network/day13.md` — Day 13 학습 요약 (리버스 프록시 vs 포워드 프록시 · TLS 종료 · Rate Limiting)
- `01-network/day14.md` — Day 14 학습 요약 (DDoS · L4 vs L7 공격 · WAF · 게임 서버 가용성 방어)
- `01-network/day15.md` — Day 15 학습 요약 (OSI 7계층 · TCP/IP 4계층 · 캡슐화/디캡슐화 · 계층별 장애 분리)
- `01-network/day16.md` — Day 16 학습 요약 (TCP 3-Way Handshake · 4-Way Handshake · TIME_WAIT)
- `01-network/day17.md` — Day 17 학습 요약 (ICMP · ping · traceroute · IP TTL(홉 카운트) · 게임 핑 튐 구간 추적)
- `01-network/day18.md` — Day 18 학습 요약 (MTU · 단편화(Fragmentation) · PMTUD 블랙홀 · MSS Clamping)
- `01-network/day19.md` — Day 19 학습 요약 (DHCP · DORA 4단계 · 임대 시간(Lease)과 고정 IP)
- `01-network/day20.md` — Day 20 학습 요약 (대칭키 vs 비대칭키(공개키·개인키) · 해시(Hash))
- `01-network/day21.md` — Day 21 학습 요약 (SSL/TLS 인증서 · CA(인증기관) · 체인과 Let's Encrypt 자동 갱신 · PKI · 만료 장애)
- `01-network/day22.md` — Day 22 학습 요약 (SSH 원리 · 공개키 인증 · 로컬 포트포워딩(`ssh -L`) 터널링 · sshd 하드닝 · SSM Session Manager)
- `01-network/day23.md` — Day 23 학습 요약 (HTTP 폴링(Polling) vs WebSocket · 실시간 양방향 통신과 게임 로비·채팅)
- `01-network/day24.md` — Day 24 학습 요약 (쿠키(Cookie) vs 세션(Session) vs JWT · 게임 로그인 인증과 서버 확장성)
- `01-network/day25.md` — Day 25 학습 요약 (BGP와 애니캐스트(Anycast) · 글로벌 게임 접속과 DDoS 분산)
- `01-network/day26.md` — Day 26 학습 요약 (HTTP Keep-Alive와 커넥션 풀링(Connection Pooling) · 게임 서버 부하와 지연 줄이기)
- `01-network/day27.md` — Day 27 학습 요약 (HTTP/2 vs HTTP/3(QUIC) · HOL 블로킹과 모바일 게임 네트워크 전환)
- `01-network/day28.md` — Day 28 학습 요약 (SOP(동일 출처 정책)와 CORS(교차 출처 리소스 공유) · 게임 웹 상점·API 보안)
- `02-linux/README.md` — 리눅스 기초 치트시트 · 누적 명령어 표 · 1~8강 핵심 통합표 · 강의별 일지 목차
- `02-linux/error-guide.md` — 터미널 영어 에러 메시지 읽는 3초 요령 · 자주 만나는 에러 사전 · 실제 예시
- `02-linux/01-basic.md` — 유랑인 2강 파일과 디렉터리 (2026-12-08 ~ 12-12)
- `02-linux/02-cp-sudo-apt.md` — 유랑인 3·4강 `cp`·`sudo`·패키지 관리 `apt` (2026-12-12 ~ 12-16)
- `02-linux/03-vi-vim.md` — 유랑인 5강 `vi`/`vim` 편집기 (2026-12-16 ~ 12-17)
- `02-linux/04-permission.md` — 유랑인 6강 소유권과 허가권 (2026-12-17 ~ 12-20)
- `02-linux/05-io-pipe.md` — 유랑인 7강 표준 입출력·파이프·리다이렉션 (2026-12-22)
- `02-linux/06-systemctl.md` — 유랑인 8강 서비스·`systemctl` (2026-12-23 ~ 12-24)
- `03-python/README.md` — 파이썬 치트시트 템플릿

## 기록 규칙

1. **하루 한 주제**, 짧게라도 매일 남깁니다.
2. **네트워크 이론**은 개념을 내 말로 정리하고, **실무(게임 인프라)에서 어디에 쓰는지** 연결한 뒤 **확인 문제**로 스스로 점검합니다. (`01-network`)
3. **리눅스 · 파이썬 실습**은 직접 쳐 본 것만 아래 순서로 남깁니다. (`02-linux`, `03-python`)
   - **강의 출처 · 실습 환경** — 무엇을 보고, 어디서(Killercoda · Google Colab) 직접 해 봤는지
   - **1. 핵심 개념 요약** — 오늘 이해한 것을 내 말로
   - **2. 명령어 / 문법 표** — 실제로 쓴 명령어·코드만 표로 정리 (의미 없는 나열식 암기 메모는 남기지 않습니다)
   - **3. 트러블슈팅** — 막힌 것을 **상황 · 원인 · 해결** 3단으로
4. 막힌 것은 다음 날 반드시 다시 확인하고, 해결 과정을 함께 적습니다.

## 진행 현황

### 네트워크 (01-network)

| Day | 날짜 | 주제 | 정리 |
|:---:|:---:|---|:---:|
| 1 | 2026-12-04 | 서버 · 클라이언트 · IP · 포트 | ✅ |
| 2 | 2026-12-06 | 공인 IP vs 사설 IP · 서브넷/CIDR | ✅ |
| 3 | 2026-12-07 | 라우팅 · NAT | ✅ |
| 4 | 2026-12-08 | TCP vs UDP · ALB/NLB | ✅ |
| 5 | 2026-12-09 | 방화벽 · 인바운드/아웃바운드 · 최소 권한 | ✅ |
| 6 | 2026-12-10 | DNS · 도메인 해석 · TTL | ✅ |
| 7 | 2026-12-11 | HTTP vs HTTPS · TLS 핸드셰이크 · 게임 API 보안 | ✅ |
| 8 | 2026-12-12 | 로드밸런서 · ALB(L7) vs NLB(L4) · 게임 서버 트래픽 분산 | ✅ |
| 9 | 2026-12-13 | MAC 주소 · ARP · L2 스위치 vs L3 라우터 | ✅ |
| 10 | 2026-12-14 | VLAN · VPC · 퍼블릭/프라이빗 서브넷 · IGW vs NAT Gateway | ✅ |
| 11 | 2026-12-15 | 배스천 호스트 vs VPN · 프라이빗 서버 안전 접속 · SSM Session Manager | ✅ |
| 12 | 2026-12-16 | CDN · 엣지 캐싱 · TTL/무효화 · 게임 패치 배포와 Origin 보호 | ✅ |
| 13 | 2026-12-17 | 리버스 프록시 vs 포워드 프록시 · 게임 API 앞단 보호와 TLS 종료 | ✅ |
| 14 | 2026-12-18 | DDoS(L4 vs L7) · WAF(웹 방화벽) · 게임 서버 가용성 방어 | ✅ |
| 15 | 2026-12-19 | OSI 7계층 · TCP/IP 4계층 · 캡슐화/디캡슐화 — 지금까지 배운 개념 한 장에 모으기 | ✅ |
| 16 | 2026-12-20 | TCP 3-Way Handshake · 4-Way Handshake와 TIME_WAIT (SYN Flooding · 포트 고갈) | ✅ |
| 17 | 2026-12-21 | ICMP · ping · traceroute와 IP TTL(홉 카운트) · 게임 핑 튐 구간 추적 | ✅ |
| 18 | 2026-12-22 | MTU(최대 전송 단위) · 단편화(Fragmentation)와 MSS Clamping | ✅ |
| 19 | 2026-12-23 | DHCP(IP 자동 할당) · DORA 4단계 · 임대 시간(Lease)과 고정 IP | ✅ |
| 20 | 2026-12-24 | 대칭키 vs 비대칭키(공개키·개인키) · 해시(Hash) | ✅ |
| 21 | 2026-12-25 | SSL/TLS 인증서 · CA(인증기관) · 체인과 Let's Encrypt 자동 갱신 (PKI · 만료 장애) | ✅ |
| 22 | 2026-12-26 | SSH 원리 · 공개키 인증 · 로컬 포트포워딩(`ssh -L`) 터널링 · sshd 하드닝과 SSM Session Manager | ✅ |
| 23 | 2026-12-27 | HTTP 폴링(Polling) vs WebSocket · 실시간 양방향 통신과 게임 로비·채팅 | ✅ |
| 24 | 2026-12-28 | 쿠키(Cookie) vs 세션(Session) vs JWT · 게임 로그인 인증과 서버 확장성 | ✅ |
| 25 | 2026-12-29 | BGP와 애니캐스트(Anycast) · 글로벌 게임 접속과 DDoS 분산 | ✅ |
| 26 | 2026-12-30 | HTTP Keep-Alive · 커넥션 풀링(Connection Pooling) · 게임 서버 부하와 지연 줄이기 | ✅ |
| 27 | 2026-12-31 | HTTP/2 vs HTTP/3(QUIC) · HOL 블로킹과 모바일 게임 네트워크 전환 | ✅ |
| 28 | 2027-01-01 | SOP(동일 출처 정책)와 CORS(교차 출처 리소스 공유) · 게임 웹 상점·API 보안 | ✅ |

### 리눅스 실습 (02-linux)

**진행 현황:** 유랑인 리눅스 기초 **1~8강 완료** · 2026-12-24 `svc8_lab`(7강 마무리 숙제 + 8강 복습) 완료

| 날짜 | 강의 | 내용 | 정리 |
|:---:|:---:|---|:---:|
| 2026-12-08 | [2강](02-linux/01-basic.md) | 유랑인 리눅스 기초 2강 시청 정리 | ✅ |
| 2026-12-09 | [2강](02-linux/01-basic.md) | 유랑인 리눅스 기초 2강 실습 (Killercoda 파일·디렉터리 · 트러블슈팅 4건) | ✅ |
| 2026-12-11 (점심) | [2강](02-linux/01-basic.md) | 02 복습 실습 (미션 1~4 완주) | ✅ |
| 2026-12-11 (저녁) | [2강](02-linux/01-basic.md) | 12-09 복습 변형 실습 (미션 1~4) | ✅ |
| 2026-12-12 | [2강](02-linux/01-basic.md) | 12-09 복습 변형 실습2 (`>`·`>>` 리다이렉션 · `?` 와일드카드) | ✅ |
| 2026-12-12 (연등) | [3·4강](02-linux/02-cp-sudo-apt.md) | 유랑인 리눅스 기초 3강 (`cp`, `sudo`) | ✅ |
| 2026-12-12 (연등) | [3·4강](02-linux/02-cp-sudo-apt.md) | 유랑인 리눅스 기초 4강 (패키지 관리 `dnf` vs `apt`) | ✅ |
| 2026-12-13 | [3·4강](02-linux/02-cp-sudo-apt.md) | 3·4강 복습 실습 (`cp`, `sudo`, `apt` · `tree`) | ✅ |
| 2026-12-14 | [3·4강](02-linux/02-cp-sudo-apt.md) | 3·4강 복습 (다중 원본 `cp`, `*` 패턴 범위, `apt` 설치·삭제 흐름) | ✅ |
| 2026-12-16 | [3·4강](02-linux/02-cp-sudo-apt.md) | 3·4강 통합 복습 2회차 (`apt autoremove`, `?`, `cp -P`) | ✅ |
| 2026-12-16 (저녁) | [5강](02-linux/03-vi-vim.md) | 유랑인 리눅스 기초 5강 (`vi` / `vim` 편집기) | ✅ |
| 2026-12-17 | [5강](02-linux/03-vi-vim.md) | 5강 복습 실습 (vi 1회차) | ✅ |
| 2026-12-17 | [6강](02-linux/04-permission.md) | 6강 실습 (소유권과 허가권 1회차 · 미션 1~2) | ✅ |
| 2026-12-18 | [6강](02-linux/04-permission.md) | 6강 실습 이어서 완료 (미션 3~4 · `chmod -R`, `chown`, `chgrp`) | ✅ |
| 2026-12-18 | [6강](02-linux/04-permission.md) | 6강 2회차 복습 · 소유권과 허가권 통합 미션 (`sec_lab` · 미션 1~4) | ✅ |
| 2026-12-20 | [6강](02-linux/04-permission.md) | 6강 심화 실습 (권한 연산자 · `root` 우회 · `su -` 전환 · 상위 폴더 차단) | ✅ |
| 2026-12-22 | [7강](02-linux/05-io-pipe.md) | 7강 표준 입출력·파이프·자주 쓰는 명령어 (미션 1~4) | ✅ |
| 2026-12-22 (연등) | [7강](02-linux/05-io-pipe.md) | 7강 복습 2회차 + 스트림 확장 (`tar zcvf`, `2>`, `2>&1`, `/dev/null`, `wc`) | ✅ |
| 2026-12-23 | [8강](02-linux/06-systemctl.md) | 8강 서비스 다루기 · `systemctl` (시청 + 영상 속 실습) | ✅ |
| 2026-12-24 | [8강](02-linux/06-systemctl.md) | 7강 마무리 숙제 + 8강 복습 실습 (`svc8_lab` · `systemctl` · 미션 1~7) | ✅ |
