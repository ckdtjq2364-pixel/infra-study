# 리눅스 기초 · 서비스·`systemctl` (유랑인 8강)

> 🏠 [리눅스 README](../README.md) · ← 이전: [7강 표준 입출력·파이프](05-io-pipe.md) · 다음 → [2027년 1월 · 2~8강 총복습](../2027-01/01-review-2to8.md)

- **핵심 주제:** 서비스와 `systemctl`(`start`/`stop` = 지금, `enable`/`disable` = 부팅 시 자동), `ssh`/`ssh.socket`, `nginx` 설치·제거, `ip addr`·`curl localhost`·`ufw status`
- **수록 일지:** 2026-12-23 ~ 2026-12-24 · 2편 (8강 시청·실습 → 7강 마무리 숙제 + 8강 복습 실습 `svc8_lab`)

---

### 2026-12-23 — 🐧 유랑인 리눅스 기초 8강 (서비스 다루기 · `systemctl`)

- **강의 출처:** [유랑인 - 리눅스 기초 강의 08 | 서비스 다루기 | systemctl로 서비스 조작하기](https://youtu.be/15oMCzh16UE)
- **실습 환경:** Killercoda Ubuntu 24.04 Playground (`root` 계정, 홈 `/root` = `~`)
- **진행 범위:** 08강 시청 + 영상 속 실습 완료 (복습 및 07강 숙제는 다음 실습으로 이월)

#### 1. 핵심 개념 요약

- **서비스(Service):** 언제 올지 모르는 요청을 받기 위해 백그라운드에서 계속 실행 중인 프로그램 (예: 웹서버 `nginx`, 원격 접속 `ssh`). 가게 뒤에서 24시간 대기하는 직원 같은 역할.
- **`start`/`stop` vs `enable`/`disable`:**
  - `start` / `stop`: **지금 당장** 켜고 끄기
  - `enable` / `disable`: 다음 부팅 시 **자동으로** 켜질지 말지 설정
- **배포판 차이 (Rocky Linux vs Ubuntu 24.04):**
  - 패키지 관리자: `dnf` vs `apt`
  - SSH 서비스 이름: `sshd` vs `ssh` (`ssh.socket` 기반 활성화로 `ssh.service`는 기본 `disabled; preset: enabled`, `TriggeredBy: ssh.socket`)
  - 방화벽 서비스 이름: `firewalld` vs `ufw`
  - `nginx` 설치 직후 상태: Rocky는 `dead`/`disabled`지만 Ubuntu는 `apt install nginx`만으로 자동 `enabled` + `active (running)` 적용

#### 2. 새로운 명령어

| 분류 | 명령어 | 설명 및 주요 옵션 | 사용 예시 |
| :--- | :--- | :--- | :--- |
| **서비스 목록** | `systemctl list-units -t service --all` | 비활성·실패 포함 전체 서비스 목록 조회 | `systemctl list-units -t service --all \| grep ssh` |
| **상태 확인** | `systemctl status [서비스]` | 실행 여부(`Active`), 부팅 자동 실행(`enabled`/`disabled`), 최근 로그 확인 | `systemctl status ssh`, `systemctl status nginx` |
| **시작 / 정지** | `systemctl start / stop [서비스]` | 서비스를 지금 즉시 시작하거나 정지 | `systemctl stop ssh`, `systemctl start nginx` |
| **자동 실행** | `systemctl enable / disable [서비스]` | 부팅 시 자동 실행 설정 또는 해제 | `systemctl disable ssh` |
| **IP 확인** | `ip addr` | 현재 서버의 네트워크 인터페이스와 IP 주소 확인 | `ip addr` |
| **웹 응답 확인** | `curl [주소]` | 터미널에서 웹서버에 직접 HTTP 요청 보내기 | `curl localhost` |

#### 3. 트러블슈팅

##### ① [8강 실습] `systemctl list-units -t service --all | grep ssd` — 오타인데 오류 미출력
- **문제:** 8강 영상 실습 — 서비스 전체 목록에서 `grep`으로 `ssh` 찾기 (일부러 `ssd`로 오타 실험)
- **상황:** 일부러 `ssh` 대신 `ssd`로 오타를 냈는데 에러 없이 빈 화면만 나옴.
- **원인:** `grep`은 서비스 존재 검사기가 아니라 **글자 거르는 체(필터)**라서, 일치하는 줄이 없으면 에러 대신 빈 결과를 돌려줌.
- **해결:** 실제 존재 오류는 `systemctl status ssd`처럼 `systemctl`에 직접 서비스 이름을 넘겨야 확인 가능.

##### ② [8강 실습] `systemctl stop ssh` — 비밀번호 미요구 & `ssh.socket` 경고
- **문제:** 8강 영상 실습 — `systemctl stop ssh`로 `ssh` 서비스를 지금 중지하기
- **상황:** 영상과 달리 비밀번호 입력 창이 뜨지 않고, `Stopping 'ssh.service', but its triggering units are still active: ssh.socket` 메시지 출력.
- **원인:** Killercoda는 최고 관리자(`root`) 계정이라 비밀번호 생략. 또한 Ubuntu 24.04는 초인종(`ssh.socket`)을 켜 둔 채 요청이 오면 직원(`ssh.service`)을 깨우는 소켓 활성화 방식을 씀.
- **해결:** `root` 권한 특성 및 우분투 소켓 활성화 구조 확인.

##### ③ [8강 실습] `systemctl status ssh` — `disabled; preset: enabled` 표시
- **문제:** 8강 영상 실습 — `systemctl status ssh`로 `ssh` 서비스 상태·부팅 자동 실행 여부 확인
- **상황:** 영상과 달리 `ssh.service`가 `disabled`로 보였지만 `Active: active (running)` 상태.
- **원인:** Killercoda 오류가 아니라 Ubuntu 24.04 기본 방식 (`TriggeredBy: ssh.socket`). `preset: enabled`는 공장 기본 권장값 표시.
- **해결:** `ssh.socket` 기반으로 동작함을 이해 (`systemctl status ssh.socket`으로 확인 가능).

##### ④ [8강 실습] `sudo reboot` 후 `Press ↵ to Reconnect` 화면 반복
- **문제:** 8강 영상 실습 — `systemctl disable ssh` 뒤 `sudo reboot`으로 부팅 시 자동 실행 설정 확인
- **상황:** `sudo systemctl disable ssh` 후 `sudo reboot` 실행 시 브라우저 터미널 연결이 끊김.
- **원인:** 서버가 재부팅되면서 브라우저 세션이 끊어졌고, 임시 클라우드 환경이라 Hyper-V 같은 별도 콘솔 화면이 없음.
- **해결:** 새로고침 후에도 안 붙으면 탭을 닫고 Killercoda 우분투 페이지를 새로 열어 초기화.

##### ⑤ [8강 실습] `sudo apt install nginx -q -y` → `404 Not Found`
- **문제:** 8강 영상 실습 — `nginx` 설치하기 (`sudo apt install nginx -q -y`)
- **상황:** 사지방 네트워크 차단처럼 보였으나 구버전 패키지(`7.21`)를 못 찾는 `404 Not Found` 에러 발생.
- **원인:** 새로 열린 Killercoda 이미지의 `apt` 패키지 목록이 구버전이라(지난달 메뉴판) 저장소의 최신 버전과 불일치.
- **해결:** `apt update && apt install -y nginx`로 목록을 먼저 갱신한 뒤 정상 설치 완료.

##### ⑥ [8강 실습] `systemctl stop firewalld` → `Unit firewalld.service not loaded`
- **문제:** 8강 영상 실습 — 영상처럼 방화벽 서비스(`firewalld`) 중지해 보기
- **상황:** 방화벽 정지 명령이 실패하며 `Unit firewalld.service not loaded` 출력.
- **원인:** "끄지 말라"는 차단이 아니라, Rocky용 이름(`firewalld`)이 우분투에 없기 때문.
- **해결:** 우분투 기본 방화벽 이름은 `ufw`임을 확인. (실무에선 전체 방화벽을 끄지 않고 `ufw allow 80`처럼 필요한 포트만 개방)

##### ⑦ [8강 실습] `172.30.1.2` 브라우저 접속 불가
- **문제:** 8강 영상 실습 — `ufw`를 끈 뒤 PC 브라우저에서 서버 IP(`172.30.1.2`)로 nginx 접속해 보기
- **상황:** `ufw`를 껐는데도 PC 브라우저에서 Killercoda IP(`172.30.1.2`)로 접속되지 않음.
- **원인:** `172.30.1.2`는 클라우드 내부에서만 통하는 사설 IP(내선 번호)라서 외부 PC 브라우저에서는 도달 불가.
- **해결:** 터미널 내부에서 `curl localhost`를 실행해 `Welcome to nginx!` 응답 정상 확인.

---

### 2026-12-24 — 🐧 7강 마무리 숙제 + 8강 복습 실습 (`svc8_lab` · `systemctl`)

- **실습 환경:** Killercoda Ubuntu 24.04 Playground (`root` 계정, 홈 `/root`)
- **진행 범위:** 7강 마무리(미션 1-3, 오전 완료) + 8강 `systemctl` 실습(미션 4-7, 오후 새 환경에서 완료)

#### 1. 핵심 개념 요약

- **주석·빈 줄 제거 (`grep -v` 연쇄 파이프):** `grep -v ^#`로 주석 줄을 거른 뒤 파이프(`|`)를 한 번 더 걸어 `grep -v '^$'`로 빈 줄(시작 `^`과 끝 `$` 사이가 비어 있는 줄)까지 제거한다.
- **리눅스 확장자·숨김 파일:** 리눅스는 `.tar.gz`처럼 확장자만 적은 것도 유효한 파일명으로 취급하며, 맨 앞이 점(`.`)으로 시작하면 숨김 파일이 되어 `ls -al`로만 보인다.
- **`tar` 묶기(`c`) vs 풀기(`x`):** 새 묶음 파일 생성은 `c`, 해제는 `x`.
- **`systemctl status` vs `curl localhost`:** `status`는 서비스 설명표(사원증)를 보여 주고, `curl localhost`는 80번 포트로 실제 HTTP 요청을 보내 `/var/www/html/index.nginx-debian.html` 기본 웹페이지 HTML을 받아온다.
- **윈도우 vs 리눅스 설치 구조:** 윈도우는 한 폴더에 모으지만, 리눅스는 역할별로 분산 배치한다 (설정 `/etc`, 웹페이지 `/var/www/html`, 로그 `/var/log`).
- **`active`와 `enabled`는 독립:** `stop`해도 `enabled`는 유지되고, `disable`해도 `active (running)`(같은 PID `22340`)은 유지된다. `enable`/`disable`은 `multi-user.target.wants/` 안의 심볼릭 링크를 생성·삭제하는 동작이다.

#### 2. 새로운 명령어

| 분류 | 명령어 | 설명 및 주요 옵션 | 사용 예시 |
| :--- | :--- | :--- | :--- |
| **빈 줄 제거** | `grep -v '^$'` | 시작(`^`)과 끝(`$`) 사이가 빈 줄을 제외 (따옴표 권장) | `grep -v ^# /etc/login.defs \| grep -v '^$' > svc8_lab/login_clear.txt` |
| **방화벽 상태** | `ufw status` | 우분투 방화벽(`ufw`) 활성 여부 및 규칙 확인 | `ufw status`, `systemctl status ufw` |
| **웹 파일 확인** | `cat [경로]` | 웹서버 기본 환영 HTML 파일 내용 확인 | `cat /var/www/html/index.nginx-debian.html` |

> 중복되는 `tar` · `>` · `2>` · `2>&1` · `/dev/null` · `wc -l` · `systemctl` · `curl` · `apt` 명령어는 12-22, 12-23 일지 표 참고

#### 3. 미션별 문제 & 진행 결과

| 미션 | 문제 | 결과 / 상태 | 핵심 확인 내용 |
| :--- | :--- | :--- | :--- |
| **미션 1** | `/etc/sudo.conf`와 `/etc/login.defs`에서 `#` 주석 줄과 빈 줄을 제거하고, `/etc/login.defs` 결과를 `svc8_lab/` 안에 저장하기 | 🔧 트러블슈팅 ① | `/etc/sudo.conf`는 빈 결과 확인, `/etc/login.defs` → `svc8_lab/login_clear.txt`(809B) |
| **미션 2** | 존재하는 경로 + 없는 경로를 조회해 정상·에러 결과를 각각 다른 파일로 분리 저장 (+ 선택: 합치기 / 버리기 / 줄 수 세기) | 🔧 트러블슈팅 ② | `out.txt`, `err.txt`, `all.txt`, `2> /dev/null`, `cat /etc/hosts \| wc -l`, `cat /no_such_dir \| wc -l`(에러 출력 + `0`) |
| **미션 3** | 1-2번 결과 파일들을 `.tar.gz`로 묶어 압축하고, 새 하위 폴더에서 풀어 원본과 크기 비교하기 | 🔧 트러블슈팅 ③ | 원본 합계 951B → `bundle.tar.gz` **668B**, `test_lab/` 압축 해제 후 4개 크기 동일 확인 |
| **미션 4** | `nginx` 설치 여부 확인 후 없으면 설치하고, `nginx`와 우분투 `ssh` 서비스 상태 확인하기 (`ssh`는 건드리지 않기) | 🔧 트러블슈팅 ④ | `nginx` `1.24.0-2ubuntu7.23`(`enabled`, `active (running)`). `ssh`는 `disabled; preset: enabled`, `active (running)`, `TriggeredBy: ssh.socket` 확인만 |
| **미션 5** | `nginx` 중지 전 → 중지 직후 → 재시작 후 내부 웹 응답을 먼저 예측하고 `curl localhost`로 확인하기 | 🔧 트러블슈팅 ⑤·⑥ | HTML → `Failed to connect` → HTML 복구. `/var/www/html/index.nginx-debian.html` 동일 확인 |
| **미션 6** | `nginx` 부팅 자동 실행만 껐다 켜며 `active`와 `enabled`가 따로 움직이는지 확인하기 | 🔧 트러블슈팅 ⑤ | `disable` 시 `disabled` + `active (running)`, `enable` 시 `enabled` 복구(심볼릭 링크 생성·삭제 확인) |
| **미션 7** | 우분투 방화벽 상태만 확인(끄지 않기)하고 `nginx` 삭제 후 정리 확인하기 | ✅ 막힘없음 | `systemctl status ufw`(`enabled`, `active (exited)`), `ufw status`(`Status: inactive`), `apt remove nginx` 완료 |

#### 4. 트러블슈팅

##### ① [미션 1] `scv8_lab` 오타 & `grep -v` 인자 누락·중복
- **문제:** 미션 1 — `/etc/sudo.conf`와 `/etc/login.defs`에서 `#` 주석 줄과 빈 줄을 제거하고, `/etc/login.defs` 결과를 `svc8_lab/` 안에 저장하기
- **상황:** `mkdir scv8_lab` 오타, `grep -v ^# /etc/sudo.conf | grep -v`(패턴 누락), `| grep -v /etc/sudo.conf`(파이프 뒤에 파일명 중복).
- **해결:** `mv scv8_lab svc8_lab` 수정, 파이프 뒤에는 파일명 없이 `grep -v ^$`(권장 `'^$'`)로 완성. (빈 줄 제거를 `sed`로 찾아본 것도 유효하지만, 배운 `grep` 파이프 재사용으로 해결)

##### ② [미션 2] `dev/null` 앞 `/` 누락 & `wc -1` 오타
- **문제:** 미션 2 — 존재하는 경로 + 없는 경로를 조회해 정상·에러 결과를 각각 다른 파일로 분리 저장 (+ 선택: 합치기 / 버리기 / 줄 수 세기)
- **상황:** `2> dev/null` 실패, `cat /etc/hosts wc -1`(파이프 누락 + 숫자 `1`).
- **해결:** 절대경로 `2> /dev/null`, 파이프와 소문자 `l`로 `cat /etc/hosts | wc -l` (`11`).

##### ③ [미션 3] `tar zcvf .tar.gz ...` 후 파일이 안 보임
- **문제:** 미션 3 — 1-2번 결과 파일들을 `.tar.gz`로 묶어 압축하고, 새 하위 폴더에서 풀어 원본과 크기 비교하기
- **상황:** 압축은 성공했는데 `ls -l`에 아무것도 안 보임. (앞선 `tar zxvf`는 풀기 옵션 `x` 오사용)
- **원인:** 파일명 없이 `.tar.gz`만 적어 맨 앞이 `.`인 **숨김 파일**로 생성됨.
- **해결:** `ls -al`로 668B `.tar.gz` 확인 후 `mv .tar.gz bundle.tar.gz`로 변경.

##### ④ [미션 4] `apt install nginx` → `404 Not Found` (구버전 `7.21`)
- **문제:** 미션 4 — `nginx` 설치 여부 확인 후 없으면 설치하고, `nginx`와 우분투 `ssh` 서비스 상태 확인하기 (`ssh`는 건드리지 않기)
- **상황:** 오후 새 Killercoda 환경에서 `nginx` 설치 시 `404 Not Found` 발생.
- **원인:** 초기 패키지 목록이 구버전(지난달 메뉴판)이라 저장소의 최신 버전(`7.23`)과 불일치.
- **해결:** `apt update`로 목록 갱신 후 `apt install -y nginx` 정상 설치.

##### ⑤ [미션 5·6] `systeml` 오타 & `ls /var/www/html/` 내용 미출력
- **문제:** 미션 5·6 — `curl localhost`로 중지 전·중지 직후·재시작 후 응답 확인하기 / `nginx` 부팅 자동 실행만 껐다 켜며 `active`·`enabled`가 따로 움직이는지 확인하기
- **상황:** `systeml enable nginx`(`command not found`), 웹 파일 확인 시 `ls`만 쳐서 파일명만 보임.
- **해결:** `systemctl enable nginx`로 수정, 파일 내용은 `cat /var/www/html/index.nginx-debian.html`로 확인.

##### ⑥ [미션 5] 예측 vs 실제 (`curl localhost`)
- **문제:** 미션 5 — `nginx` 중지 전 → 중지 직후 → 재시작 후 내부 웹 응답을 먼저 예측하고 `curl localhost`로 확인하기
- **예측:** `systemctl` 설명 문구(`A high performance web server...`) 출력, 중지 시 빈 화면.
- **실제:** `Welcome to nginx!` HTML 응답, 중지 시 `curl: (7) Failed to connect to localhost port 80` 연결 실패 에러.

---

> 🏠 [리눅스 README 목차로 돌아가기](../README.md)
