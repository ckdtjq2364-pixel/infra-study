# 리눅스 기초 치트시트

리눅스 명령어와 개념을 **직접 쳐 보면서** 남기는 실습 기록입니다.
외우려고 하지 않고, 하루에 배운 것을 **핵심 개념 → 명령어 표 → 트러블슈팅** 순서로, 직접 쳐 본 것만 남깁니다.

## 학습 소스

| 소스 | 내용 |
|---|---|
| 유랑인의 리눅스 기초 (2강~) | 파일·디렉터리, 권한, 프로세스, 패키지 |
| IT기초탄탄 | 서버 운영 기초 개념 정리 |
| Killercoda Ubuntu 24.04 Playground (`root` 계정) | 브라우저에서 바로 명령어 연습 |

## 강의별 일지 목차

상단의 요약·치트시트·통합표만 이 README에 두고, 날짜별 실습 일지 원문은 강의별 파일로 나눴습니다.
각 파일 맨 위에 이전/다음 강의 링크가 있고, 맨 아래에서 다시 이 목차로 돌아올 수 있습니다.

| 강의 | 파일 | 핵심 주제 | 수록 일지 |
|:---:|---|---|---|
| 2강 | [01-basic.md](01-basic.md) | 파일과 디렉터리 (`pwd`·`ls`·`cd`·`cp`·`mv`·`rm`, 와일드카드 `*`·`?`, `>`·`>>`) | 2026-12-08 ~ 2026-12-12 · 5편 |
| 3·4강 | [02-cp-sudo-apt.md](02-cp-sudo-apt.md) | `cp` 다중 인자 · `sudo` · 패키지 관리 `apt` · `cp -P` | 2026-12-12 ~ 2026-12-16 · 5편 |
| 5강 | [03-vi-vim.md](03-vi-vim.md) | `vi`/`vim` 편집기 (모드 전환·검색·저장) | 2026-12-16 ~ 2026-12-17 · 2편 |
| 6강 | [04-permission.md](04-permission.md) | 소유권과 허가권 (`chmod`·`chown`·`chgrp`·`root` 권한 우회) | 2026-12-17 ~ 2026-12-20 · 4편 |
| 7강 | [05-io-pipe.md](05-io-pipe.md) | 표준 입출력·파이프·리다이렉션 (`grep`·`tar`·`wc`) | 2026-12-22 · 2편 |
| 8강 | [06-systemctl.md](06-systemctl.md) | 서비스 다루기 (`systemctl`·`curl`·`ufw`) | 2026-12-23 ~ 2026-12-24 · 2편 |

> 🧯 터미널 영어 에러가 안 읽힐 때는 **[에러 메시지 사전 (error-guide.md)](error-guide.md)** — 에러 구조 3초 요령 · 자주 만나는 에러 사전 · 실제 예시.

## 기록 형식

하루에 한 번, 아래 틀에 맞춰 적습니다. 실제로 쳐 본 것만 남깁니다. (2026-12-24 확정 기준)

```markdown
### YYYY-MM-DD — 🐧 제목

- **강의 출처:** (영상·강의 링크)
- **실습 환경:** Killercoda Ubuntu 24.04 Playground (`root` 계정)

#### 1. 핵심 개념 요약

- 오늘 이해한 개념을 내 말로 2~3줄

#### 2. 새로운 명령어

| 분류 | 명령어 | 설명 및 주요 옵션 | 사용 예시 |
| :--- | :--- | :--- | :--- |
| 이동 | `cd [경로]` | 지정한 디렉터리로 이동 | `cd ..`, `cd ~` |

#### 3. 미션별 문제 & 진행 결과

| 미션 | 문제 요약 | 체감 | 결과 · 핵심 확인 내용 |
| :--- | :--- | :---: | :--- |
| **미션 1** | 미션을 한 줄로 요약 | ✅ 막힘없음 | 결과와 확인한 내용 |
| **미션 2** | 미션을 한 줄로 요약 | 🔧 트러블슈팅 ① | 결과와 확인한 내용 |

#### 4. 트러블슈팅

##### ① [미션 2] 상황 제목
- **상황:** 무엇을 했을 때 어떤 에러가 났는지
- **원인:** 왜 났는지
- **해결:** 어떻게 풀었는지
```

- **체감 표시:** 문제없이 끝낸 미션은 `✅ 막힘없음`, 막힌 미션은 `🔧 트러블슈팅 ①`처럼 번호로 적고, 트러블슈팅 제목 앞에는 `[미션 N]`을 붙여 서로 이어 줍니다.
- **용량 숫자:** `11B`, `60B` 같은 자잘한 용량 숫자는 요약 표에 적지 않고, 원인 파악에 꼭 필요한 경우에만 본문에 적습니다.

## 명령어 메모 (누적)

| 명령 | 하는 일 | 자주 쓰는 형태 |
|---|---|---|
| `pwd` | 현재 경로 | `pwd` |
| `ls` | 목록 보기 | `ls -al`, `ls -lh` |
| `tree` | 디렉터리 구조 계층 출력 | `tree conf_bak` |
| `cd` | 이동 | `cd /var/log` |
| `cp` / `mv` / `rm` | 복사 / 이동 / 삭제 | `cp -r dir1 dir2` |
| `cat` / `less` | 파일 내용 보기 | `less /var/log/syslog` |
| `vi` / `vim` | 텍스트 편집기 (모드 전환·명령어 기반) | `vi ~/etc-backup/sudo.conf` |
| `chmod` / `chown` | 권한 / 소유자 변경 | `chmod 644 f`, `chown ubuntu:ubuntu f` |
| `ps` / `top` | 프로세스 확인 | `ps aux \| grep java` |
| `ss` | 열려 있는 포트 확인 | `ss -tulnp` |
| `df` / `du` | 디스크 / 폴더 용량 | `df -h`, `du -sh *` |
| `journalctl` | 시스템 로그 조회 | `journalctl -u nginx -f` |
| `tail` | 로그 실시간 추적 | `tail -f access.log` |
| `systemctl` | 서비스 관리 (지금 시작/정지 · 부팅 자동 실행) | `systemctl status nginx`, `systemctl start nginx`, `systemctl enable nginx` |
| `apt` | 패키지 관리 (갱신·조회·설치·삭제) | `apt update`, `apt install -y pkg`, `apt autoremove -y` |
| `ip addr` | 서버의 네트워크 인터페이스·IP 주소 확인 | `ip addr` |
| `curl` | 터미널에서 웹서버에 HTTP 요청 보내 응답 확인 | `curl localhost` |
| `grep` | 패턴(글자)으로 줄 거르기 (`^` 시작, `-v` 제외) | `grep root /etc/passwd`, `grep -v '^$' file` |
| `tar` | 여러 파일 묶기·압축(`c`·`z`) / 풀기(`x`) | `tar zcvf bundle.tar.gz a b`, `tar zxvf bundle.tar.gz` |
| `wc` | 입력 줄 수 세기 (`-l`) | `cat /etc/passwd \| wc -l` |
| `ufw` | 우분투 방화벽 상태·규칙 확인 | `ufw status`, `ufw allow 80` |

> ⚠️ `rm -rf` 는 되돌릴 수 없습니다. 경로를 두 번 확인하는 습관부터.

## 🔗 1~8강 겹치는 개념 · 명령어 한눈에 정리

> 1~8강 일지에서 **여러 강의에 나뉘어 등장한 큰 개념**만 묶은 요약입니다. 세부 옵션·예시·트러블슈팅은 각 강의별 일지 파일에 그대로 둡니다. [강의별 일지 목차](#강의별-일지-목차)

| 큰 축 | 한눈에 잡는 기준 | 겹친 강의 |
| :--- | :--- | :--- |
| **관리자 권한 (`root` vs 일반 계정 · `sudo`)** | Killercoda는 `root`라 `Permission denied`·비밀번호 요구가 거의 없다. 일반 계정은 `sudo`로 권한을 올리고, `su - ubuntu`로 계정 자체를 바꿔 볼 수 있다. `root`도 r/w는 우회하지만 `x`(실행)는 우회하지 못한다. | 2·3·6·8강 |
| **배포판 차이 (Rocky vs Ubuntu 24.04)** | 패키지 관리자 `dnf` vs `apt`, SSH 서비스 이름 `sshd` vs `ssh`(Ubuntu는 `ssh.socket`이 깨우는 구조), 방화벽 `firewalld` vs `ufw`, `nginx` 설치 직후 상태(Rocky `dead`/`disabled` vs Ubuntu 자동 `enabled`+`active`). 강의(Rocky)와 실습(Ubuntu)이 다른 곳에서 차이가 난다. | 4·5·7·8강 |
| **패키지 관리 (`apt`)** | `apt update`(목록 갱신) → `apt install`(설치) → `apt remove`(삭제) → `apt autoremove`(안 쓰는 자동 설치 패키지 정리). 목록을 먼저 갱신하지 않으면 `404 Not Found`, `-y`는 `[Y/n]` 확인 생략. | 4·8강 |
| **필터·파이프·리다이렉션** | `grep`은 글자 거르는 체(일치하는 줄이 없으면 빈 결과 — 오타여도 에러 없음), `\|`는 왼쪽 `stdout`을 오른쪽 `stdin`으로 넘김, `>`/`>>`/`2>`는 결과를 파일로 보냄. `stderr`는 파이프를 타지 않는다. | 7·8강 |
| **프로세스 vs 서비스 vs 로그** | `ps`/`top`은 **지금 떠 있는** 프로세스 보기, `systemctl`은 서비스를 켜고 끄고(`start`/`stop` = 지금, `enable`/`disable` = 부팅 시 자동) 상태·최근 로그를 본다(`status`). 그 밖의 로그는 `/var/log/syslog`·`journalctl`·`tail`로 직접 본다. | 7·8강 |
| **네트워크 주소·방화벽·웹 응답** | `ip addr`로 내 서버 IP 확인(`172.30.1.2`는 내부용 사설 IP = 내선 번호), `curl localhost`로 서버 내부에서 HTTP 응답 확인. `ufw`/`firewalld`는 포트를 여닫는 방화벽(전체를 끄지 않고 `ufw allow 80`처럼 필요한 포트만 개방). | 8강 · 네트워크 [Day 1·3](../01-network/day01-04.md)·[Day 5](../01-network/day05.md)·[Day 19](../01-network/day19.md) |
| **파일 권한 기본기** | `ls -al` 9칸 권한 읽기 → `chmod`(숫자 `644`/`750`/`600`, 기호 `u+rw`·`o-r`) → `-R`로 하위 일괄 → `chown`/`chgrp` 분리 변경. `Permission denied`는 계정 → 소유자/그룹 → 권한 칸 → 상위 폴더 순으로 점검. | 2·3·6강 |

**같은 일, 어떤 도구를 쓰나**

| 하고 싶은 일 | 도구 |
| :--- | :--- |
| 서비스 상태 확인 / 켜고 끄기 / 부팅 자동 실행 | `systemctl status` / `start`·`stop` / `enable`·`disable` |
| 지금 실행 중인 프로세스 보기 | `ps -ef`, `ps aux`, `top` |
| 로그 보기 | `systemctl status`의 최근 로그, `/var/log/syslog`, `journalctl`, `tail` |
| 패키지 설치 전 목록 갱신 | `apt update` |
| 서버 IP 확인 / 웹 응답 확인 | `ip addr` / `curl localhost` |
| 포트 열기 | `ufw allow 80` (Rocky는 `firewalld`) |
| 글자 거르기 / 출력 연결 | `grep`, `\|` |
| 권한 변경 / 소유권 변경 | `chmod`, `chown`, `chgrp` |
