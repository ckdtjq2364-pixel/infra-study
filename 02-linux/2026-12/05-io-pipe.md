# 리눅스 기초 · 표준 입출력·파이프 (유랑인 7강)

> 🏠 [리눅스 README](../README.md) · ← 이전: [6강 소유권과 허가권](04-permission.md) · 다음 → [8강 서비스·`systemctl`](06-systemctl.md)

- **핵심 주제:** 표준 입출력(`stdin`·`stdout`·`stderr`), 리다이렉션(`>`, `>>`, `2>`, `2>&1`, `/dev/null`), 파이프(`|`), `grep`·`head`/`tail`·`ps`·`df`/`du`·`tar`·`wc`
- **수록 일지:** 2026-12-22 · 2편 (7강 시청·실습 → 7강 복습 2회차 + 스트림 확장)
- **이어서 보기:** 7강 마무리 숙제(미션 1~3)는 [8강 파일의 2026-12-24 일지](06-systemctl.md) 앞부분에 함께 기록되어 있습니다.

---

### 2026-12-22 — 🐧 유랑인 리눅스 기초 7강 (표준 입출력·파이프·자주 쓰는 명령어)

- **강의 출처:** [유랑인 - 리눅스 기초 강의 07 | 자주 쓰는 명령어 | 표준 입출력 스트림에 대한 이해](https://youtu.be/pYc-mEh65EM)
- **실습 환경:** Killercoda Ubuntu 24.04 Playground (`root` 계정, 홈 `/root` = `~`)
- **진행 범위:** 07강 시청 정리 + 필수 미션 1~4 완료 (당직 익일 연등 실습)

#### 1. 핵심 개념 요약

- **표준 입출력 스트림:** 셸과 프로그램 사이에는 `stdin`(입력), `stdout`(정상 출력), `stderr`(에러 출력) 통로가 있다. 그동안 쓴 `echo`·`cat` 출력이 바로 `stdout`이었다.
- **리다이렉션과 파이프:** `>`(덮어쓰기)·`>>`(덧붙이기)는 `stdout`을 파일로 보내고, 파이프(`|`)는 앞 명령어의 `stdout`을 뒷 명령어의 `stdin`으로 넘긴다. **에러(`stderr`)는 파이프를 통과하지 않고 화면에 바로 출력된다.**
- **환경 변수 `$PATH`:** `/etc/PATH` 같은 파일이 아니라 메모리에 저장된 환경 변수다. `echo $PATH`로 확인하며(`$` = 변수 값 꺼내기), 명령어 이름만 쳤을 때 리눅스가 실행 파일을 찾아 뒤지는 폴더 목록을 콜론(`:`)으로 구분해 담고 있다.
- **패턴 필터링 (`grep`):** 지정한 패턴이 포함된 **줄 전체**를 출력. `^`는 패턴으로 시작하는 줄, `-v`는 해당 패턴이 없는 줄만 거른다.
- **디스크·프로세스 조회:**
  - `ps -ef` / `ps aux`: 실행 중인 프로세스 확인 (`a`: 모든 사용자, `u`: 사용자 정보, `x`: 현재 터미널과 연결되지 않은 백그라운드 프로세스 포함). `top`은 실시간 작업 관리자.
  - `df -h`: 디스크 전체의 남은 여유 공간 (`-h`: human-readable 단위 `K`/`M`/`G`). `du -h`: 특정 폴더의 실제 사용 용량.
- **`tar` 묶기 vs `gzip` 압축:** `tar`는 여러 파일·폴더를 하나로 **묶기만** 해 용량이 거의 그대로고, 리눅스에서 용량을 줄이는 **압축**은 `gzip`이 담당한다. 그래서 보통 `.tar.gz` 확장자를 쓴다.

#### 2. 새로운 명령어

| 분류 | 명령어 | 설명 및 주요 옵션 | 사용 예시 |
| :--- | :--- | :--- | :--- |
| **변수/출력** | `echo $PATH` | 환경 변수 `PATH` 값(`stdout`) 출력 | `echo $PATH` |
| **리다이렉션** | `>` / `>>` | `stdout` 덮어쓰기 / 파일 끝에 덧붙이기 | `echo "hi" > a.txt`, `echo "bye" >> a.txt` |
| **합치기/보기** | `cat [파일...]` | 파일 여러 개를 합쳐 출력하거나 단일 파일 보기 | `cat a.txt b.txt > c.txt` |
| **필터링** | `grep [^패턴/-v]` | 시작 줄(`^`) 또는 제외(`-v`) 조건으로 줄 필터링 | `grep ^hi c.txt`, `grep -v ^hi c.txt` |
| **앞/끝 줄** | `head -n N` / `tail -n N` | 위/아래에서 지정한 N줄 출력 (기본 10줄) | `ps -ef \| head -n 5`, `tail -n 20 /etc/passwd` |
| **프로세스** | `ps -ef` / `ps aux` / `top` | 프로세스 목록 및 실시간 상태 (`top`: `Shift+P/M/T`, 종료 `q`) | `ps -ef \| grep ssh`, `top` |
| **디스크** | `df -h` / `du -h` | 디스크 여유 공간 / 폴더 실제 사용 용량 (`-h`: 읽기 쉬운 단위) | `df -h .`, `du -h /no_such_dir \| tail -n 1` |
| **다운로드/풀기** | `wget [URL]` / `tar zxvf` | 웹 파일 내려받기 / `.tar.gz` 압축 해제 (`z`: gzip, `x`: 추출, `v`: 상세, `f`: 파일명) | `tar zxvf nginx-1.30.9.tar.gz` |

#### 3. 트러블슈팅

##### ① [7강 실습] `grep ^Plugin`·`grep -v ^#` 결과가 영상과 다름 (`/etc/sudo.conf`)
- **문제:** 7강 영상 실습 — `/etc/sudo.conf`에서 `grep ^Plugin`으로 `Plugin` 줄을 뽑고 `grep -v ^#`로 주석 줄을 빼기
- **상황:** `sudo cat /etc/sudo.conf | grep ^Plugin`과 `> aaa.txt` 결과가 비어 있고, `grep -v ^#`에는 빈 줄만 남음.
- **원인:** 영상(Rocky Linux)과 달리 Ubuntu 24.04의 `/etc/sudo.conf`는 `Plugin` 관련 줄 앞에 모두 `#` 주석이 붙어 있음.
- **해결:** 실제 `Plugin` 줄(`#Plugin ...`)이 주석 처리돼 있음을 확인해 배포판 차이임을 파악.

##### ② [7강 실습] `/var/log/messages` → `No such file or directory`
- **문제:** 7강 영상 실습 — `tail`로 시스템 로그의 끝부분 보기 (영상의 `/var/log/messages`)
- **상황:** `sudo cat /var/log/messages | tail` 실행 시 파일 없음 에러 발생.
- **원인:** RHEL/Rocky 계열과 Ubuntu 계열의 로그 파일명 차이.
- **해결:** `ls -l /var/log`로 Ubuntu는 **`/var/log/syslog`**(커널 로그는 **`kern.log`**)를 사용함을 확인.
- **팁:** `sudo cat /var/log/syslog | tail` 대신 `tail /var/log/syslog`만 써도 되고, Ubuntu 24.04 최소 환경에 `syslog`가 없을 땐 `journalctl`을 사용한다.

##### ③ [미션 4] `mv` 오타 및 부분 성공 시 `&&` 건너뜀
- **문제:** 미션 4 — 내려받고 푼 파일을 `io_lab/`로 옮긴 뒤 `pwd`·`ls` 확인 후 정리하기 (`mv a.txt b.txt c.txt io_lab/)`
- **상황:** `mv a.txt. b.txt. c.txt && io_lab`, `mv a.txt. b.txt. c.txt io_lab/ && cd io_lab`에서 `a.txt.`/`b.txt.` 확장자 뒤 점 오타로 에러가 났으나 나중에 보니 `a.txt`·`b.txt`·`c.txt`가 모두 `io_lab/`로 옮겨져 있었음. (`is -l`, `ls _l` 오타도 발생)
- **원인:** `mv`는 여러 인자 중 하나가 실패해도 성공한 나머지 파일은 그대로 이동시키고, 전체 결과만 실패로 보고해 뒤의 `&& cd io_lab`만 실행하지 않음.
- **해결:** `ls -l io_lab`으로 3개 파일 모두 이동된 것을 확인한 뒤 `cd io_lab`으로 진입.

##### ④ [미션 2] `tail -v -n 5 ps` 파일 없음 & 12-18 `grep` 파이프 차이 확인
- **문제:** 미션 2 — `ps` 프로세스 목록을 위에서 5줄만 파이프로 보기 (`ps -ef | head -n 5`)
- **상황:** `tail -v -n 5 ps` 입력 시 `No such file or directory` 발생.
- **원인:** `ps`는 파일이 아니라 명령어이므로 `tail`의 파일 인자로 넘길 수 없음 (`ps -ef | head -n 5`처럼 파이프로 연결해야 함).
- **참고:** `tail`의 `-v`는 `grep -v`와 달리 제외가 아니라 파일명 헤더를 함께 보여 주는 `--verbose` 옵션.
- **해결:** 12-18의 `apt install | grep root /etc/passwd`(파일 직접 지정으로 파이프 무시)와 오늘 `ps -ef | grep ssh`(파이프로 `stdout` 수신)의 차이를 정리.

##### ⑤ [미션 3] `df -h io_lab` 혼동 & `stderr` 파이프 분리 확인
- **문제:** 미션 3 — 디스크 여유 공간(`df -h`)과 폴더 사용량(`du`) 확인하기, 없는 경로로 `stderr`가 파이프를 타지 않는지 보기
- **상황:** `io_lab` 용량을 보려다 `df -h io_lab`을 입력했고, `du -h /no_such_dir | tail -n 1` 실행 시 에러가 그대로 출력됨. 또한 영상과 달리 `du -h /etc | tail -n 1`은 권한 에러 없이 마지막 줄만 나옴.
- **원인:** `df`는 디스크 여유 공간, `du`는 폴더 사용량. `root` 계정은 `r`/`w` 권한 에러가 나지 않아 없는 경로로 `stderr`를 재현했으며, `stderr`는 파이프를 타지 않고 화면에 바로 출력됨.
- **해결:** `stderr` 분리 원리와 `root` vs `sudo`(12-18 실험)를 연결해 정리 완료.
- **팁:** 폴더 총 용량 한 줄만 볼 때는 `du -sh /etc`가 더 간결하다.

##### ⑥ [미션 4] 안전 삭제 정리
- **문제:** 미션 4 — `pwd`·`ls`로 확인한 뒤 `io_lab`을 삭제하고 숨김 파일까지 보이는 목록으로 정리 확인하기
- **확인:** `pwd`(`/root`) → `ls -l io_lab` → `rm -rf io_lab` → `ls -al`로 `io_lab` 삭제 확인. (연습용 `nginx-1.30.9` 및 `.tar.gz` 파일은 Killercoda 임시 환경 종료 시 자동 제거)

---

### 2026-12-22 (연등) — 🐧 유랑인 7강 복습 2회차 + 스트림 확장 (`tar zcvf`, `2>`, `2>&1`, `/dev/null`, `wc`)

- **실습 환경:** Killercoda Ubuntu 24.04 Playground (`root` 계정, 홈 `/root` = `~`)
- **진행 범위:** 07강 통합 미션 ver.2 (미션 1-4 완료) + 확장(심화) A-D 완료

#### 1. 핵심 개념 요약

- **파이프(`|`) 순서:** 왼쪽(출력을 만드는 쪽) → 오른쪽(자르거나 거르는 쪽) 순서로 흐른다. (`du -h /etc | tail -n 1` → `6.5M /etc`)
- **`tar` 만들기(`c`) vs 풀기(`x`):** `x`(extract: 꺼내기)를 **`c`(create: 새 묶음 파일 만들기)**로만 바꾸면 묶고 압축까지 한 번에 할 수 있다.
  - **용량 확인:** `index.html`(577바이트) + `memo.txt`(10바이트) = 587바이트 → `bundle.tar.gz` **548바이트**로 압축됨.
- **통로 번호표 (`0`/`1`/`2`):** `0`=`stdin`(입력), `1`=`stdout`(정상 출력, 기본 `>`는 `1>`의 줄임말), `2`=`stderr`(에러 출력).
- **에러 분리·합치기·버리기 (요리사 비유):**
  - `ls` 같은 명령어가 음식 만드는 요리사라면, 리다이렉션은 그 옆의 통/파쇄기다.
  - **`> out.txt 2> err.txt`:** 정상 결과와 에러를 각자 다른 통에 분리 저장.
  - **`> all.txt 2>&1`:** 2번(에러) 관도 1번(`&1`)이 꽂힌 같은 통에 합쳐 로그로 수집 (`err.txt` 60 + `out.txt` 11 = `all.txt` 71바이트 확인).
  - **`2> /dev/null`:** 리눅스에 원래 있는 파쇄기(`/dev/null`, 용량 0)에 에러만 버려 화면을 깨끗하게 유지 (`all.txt` 같은 내 파일이 사라지는 게 아니라 `ls`가 띄운 에러 글자만 사라짐!).
- **`/etc/hosts`와 `wc -l`:** `/etc/hosts`는 도메인 이름과 IP(`127.0.0.1 localhost`)를 잇는 로컬 네트워크 설정 파일. `wc -l`은 파이프로 넘어온 줄 수를 센다 (`/etc/passwd` = 34줄).
- **`dnf` vs `apt`:** 패키지 관리 도구(스마트폰 앱스토어 같은 역할)로, RHEL/Rocky 계열은 `dnf`, Debian/Ubuntu 계열은 `apt`를 쓴다.

#### 2. 새로운 명령어

| 분류 | 명령어 | 설명 및 주요 옵션 | 사용 예시 |
| :--- | :--- | :--- | :--- |
| **아카이브 생성** | `tar zcvf [묶음명] [대상...]` | `c`(create)로 `.tar.gz` 묶기+압축 생성 | `tar zcvf bundle.tar.gz index.html memo.txt` |
| **에러 분리** | `> out.txt 2> err.txt` | `1`(정상)과 `2`(에러)를 각각 다른 파일에 저장 | `ls /etc/hosts /no_such_dir > out.txt 2> err.txt` |
| **스트림 합치기** | `> all.txt 2>&1` | `2`(에러)를 `1`(정상)과 같은 파일로 합침 | `ls /etc/hosts /no_such_dir > all.txt 2>&1` |
| **에러 버리기** | `2> /dev/null` | 에러 메시지(`stderr`)만 파쇄기 파일로 버림 | `ls /etc/hosts /no_such_dir 2> /dev/null` |
| **줄 수 세기** | `wc -l` | 입력받은 전체 줄 수 출력 | `cat /etc/passwd \| wc -l` |

#### 3. 트러블슈팅

##### ① [미션 1] `sys_log` 오타 & 로그 파일 vs 프로세스 대상 혼동
- **문제:** 미션 1 로그와 프로세스 — `/var/log/syslog`로 마지막 줄 확인과 `ps -ef | grep bash`로 `bash`가 든 프로세스 거르기
- **상황:** `mkdir sys_log` 후 `cd sys_lab` 실패, `head -n 5 /var/log/syslog`·`grep bash /var/log/syslog`로 프로세스 필터링을 시도해 결과 미출력.
- **원인:** 폴더명 오타 및 검색 대상이 프로세스 목록(`ps -ef`)이 아니라 로그 파일(`/var/log/syslog`)이었음.
- **해결:** `mv sys_log sys_lab && cd sys_lab`, 이후 `ps -ef | head -n 5`와 `ps -ef | grep bash`를 **두 명령어로 분리** 실행해 해결.

##### ② [미션 1·2] 파이프(`|`) 누락·역순 & `tail -n 1` 입력 대기 & `df` vs `du`
- **문제:** 미션 1·2 — `ps -ef`에서 위 5줄만 보기(`ps -ef | head -n 5`), `/etc` 총 용량을 한 줄로 보기(`du -h /etc | tail -n 1`)
- **상황:** `ps -ef head -n 5 | grep bash`(`unsupported option`), `grep -n 1 /etc | du`(역순), `tail -n 1` 단독 입력 시 대기 상태 진입, `df -h /etc | tail -n 1`로 `19G` 출력.
- **원인:** 파이프 누락 및 왼쪽/오른쪽 순서 반대. `tail -n 1`은 입력이 없어 `stdin`을 기다렸고, `df`는 디스크 여유 공간 명령.
- **해결:** `Ctrl + C`로 빠져나온 뒤 `du -h /etc | tail -n 1` 실행 → `6.5M /etc` 정상 확인.

##### ③ [심화] `cat a.txt b.txt > c.txt` 실행 시 `c.txt`가 0바이트 & Bing AI 요약 오류 교차 검증
- **문제:** 심화 — 정상 출력과 에러를 `out.txt`·`err.txt`로 나눠 저장, `all.txt`로 합치기(`2>&1`), `/dev/null`로 버리기, `wc -l`로 줄 수 세기
- **상황:** 이미 지워진 `a.txt`·`b.txt`로 실행하니 에러는 화면에 남고 `c.txt`는 0바이트. 또한 검색 AI 요약이 스트림 합치기를 `cat`으로, 에러 버리기를 `2>&1`로 잘못 안내함.
- **원인:** `>`는 `stdout`만 잡아 `stderr`는 안 들어갔고, 외부 AI 요약이 파일 병합과 스트림 리다이렉션을 혼동함.
- **해결:** 직접 `> all.txt 2>&1`(71바이트)과 `2> /dev/null`을 실행해 정상 동작을 교차 검증.

##### ④ [심화] 호기심 실험: `chmod 421 all.txt` 후 `./all.txt` 실행됨
- **문제:** 심화 확장 — `2> /dev/null`로 에러를 버린 뒤 `all.txt`에 `chmod 421`(`x` 권한)을 주고 `./all.txt`가 실행되는지 실험하기
- **상황:** `all.txt`에 직접 실행 시 `command not found`(`$PATH`에 없음) → `./all.txt`는 `Permission denied` → `chmod 421 all.txt`(`-r---w---x`) 후 `./all.txt`를 치자 실행되며 `line 1: ls:: command not found`, `line 2: /etc/hosts: Permission denied` 출력.
- **원인:** `other` 자리 하나에만 `x`가 있어도 `root`는 실행 가능하며(06강 규칙 재검증), 파일 안의 일반 텍스트 줄을 셸 명령어로 실행하려다 에러가 난 것.
- **해결:** `/dev/null`이 `all.txt`를 지우는 게 아니라 `ls`의 에러 글자만 버리는 것이고, `all.txt`의 연두색은 `chmod 421`로 준 `x` 권한 표시임을 함께 확인.

---

> 🏠 [리눅스 README 목차로 돌아가기](../README.md)
