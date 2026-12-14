# 리눅스 기초 치트시트

리눅스 명령어와 개념을 **직접 쳐 보면서** 남기는 실습 기록입니다.
외우려고 하지 않고, 하루에 배운 것을 **핵심 개념 → 명령어 표 → 트러블슈팅** 순서로, 직접 쳐 본 것만 남깁니다.

## 학습 소스

| 소스 | 내용 |
|---|---|
| 유랑인의 리눅스 기초 (2강~) | 파일·디렉터리, 권한, 프로세스, 패키지 |
| IT기초탄탄 | 서버 운영 기초 개념 정리 |
| Killercoda Ubuntu 24.04 Playground (`root` 계정) | 브라우저에서 바로 명령어 연습 |

## 기록 형식

하루에 한 번, 아래 틀에 맞춰 적습니다. 실제로 쳐 본 것만 남기고, 그날 막힌 게 없으면 3번은 비워 둡니다.

```markdown
### YYYY-MM-DD — 🐧 제목

- **강의 출처:** (영상·강의 링크)
- **실습 환경:** Killercoda Ubuntu 24.04 Playground (`root` 계정)

#### 1. 핵심 개념 요약

- 오늘 이해한 개념을 내 말로 2~3줄

#### 2. 명령어 정리

| 분류 | 명령어 | 설명 및 주요 옵션 | 사용 예시 |
| :--- | :--- | :--- | :--- |
| 이동 | `cd [경로]` | 지정한 디렉터리로 이동 | `cd ..`, `cd ~` |

#### 3. 트러블슈팅

##### ① 상황 제목
- **상황:** 무엇을 했을 때 어떤 에러가 났는지
- **원인:** 왜 났는지
- **해결:** 어떻게 풀었는지
```

## 명령어 메모 (누적)

| 명령 | 하는 일 | 자주 쓰는 형태 |
|---|---|---|
| `pwd` | 현재 경로 | `pwd` |
| `ls` | 목록 보기 | `ls -al`, `ls -lh` |
| `tree` | 디렉터리 구조 계층 출력 | `tree conf_bak` |
| `cd` | 이동 | `cd /var/log` |
| `cp` / `mv` / `rm` | 복사 / 이동 / 삭제 | `cp -r dir1 dir2` |
| `cat` / `less` | 파일 내용 보기 | `less /var/log/syslog` |
| `chmod` / `chown` | 권한 / 소유자 변경 | `chmod 644 f`, `chown ubuntu:f f` |
| `ps` / `top` | 프로세스 확인 | `ps aux \| grep java` |
| `ss` | 열려 있는 포트 확인 | `ss -tulnp` |
| `df` / `du` | 디스크 / 폴더 용량 | `df -h`, `du -sh *` |
| `journalctl` | 시스템 로그 조회 | `journalctl -u nginx -f` |
| `tail` | 로그 실시간 추적 | `tail -f access.log` |
| `systemctl` | 서비스 관리 | `systemctl status nginx` |
| `apt` | 패키지 관리 (갱신·조회·설치·삭제) | `apt update`, `apt install -y pkg`, `apt autoremove -y` |

> ⚠️ `rm -rf` 는 되돌릴 수 없습니다. 경로를 두 번 확인하는 습관부터.

## 일지

<!-- 아래에 날짜별로 기록을 추가합니다. -->

### 2026-12-08 — 🐧 유랑인 리눅스 기초 2강 시청 정리

- **강의 출처:** [유랑인 - 리눅스 기초 강의 02 | 파일과 폴더 다루기](http://www.youtube.com/watch?v=py5MMlTKPs8)
- **실습 환경:** Killercoda Ubuntu 24.04 Playground (`root` 계정)

#### 1. 핵심 개념 요약

- 리눅스는 명령어와 파일·폴더명의 **대소문자를 구분**한다 (윈도우는 구분하지 않음).
- `.`으로 시작하는 파일은 윈도우의 숨김 파일과 같아서, `ls`만으로는 보이지 않고 `ls -al`처럼 옵션을 붙여야 확인된다.
- 2강에서는 경로 확인·이동(`pwd`, `cd`, `..`, `~`)부터 파일·디렉터리 조작(`mkdir`, `touch`, `cp`, `mv`, `rm`, `rmdir`, `rm -r`)과 와일드카드(`*.xml`)까지 기초 명령어를 훑었다.

> 📎 상세 명령어 표와 실습 정리는 아래 **2026-12-09 일지**에 통합했습니다. 12-08에 못 했던 사지방 실습(`pwd`, `ls -al`, `mkdir`, `touch`, `mv`, `rm` 6개)도 그날 Killercoda에서 완료.

---

### 2026-12-09 — 🐧 유랑인 리눅스 기초 2강 실습 정리

- **강의 출처:** [유랑인 - 리눅스 기초 강의 02 | 파일과 폴더 다루기](http://www.youtube.com/watch?v=py5MMlTKPs8)
- **실습 환경:** Killercoda Ubuntu 24.04 Playground (`root` 계정)

#### 1. 핵심 개념 요약

- **디렉터리(Directory):** 윈도우의 '폴더'에 해당하는 정식 명칭이다.
- **경로 구분자 & 대소문자:** 리눅스는 슬래시(`/`)를 경로 구분자로 사용하며, 명령어와 파일·폴더명의 **대소문자를 엄격히 구분**한다 (`AAA`와 `AaA`는 서로 다른 폴더).
- **숨김 파일(`.`):** 이름이 `.`으로 시작하는 파일은 윈도우의 숨김 파일과 같다. `ls`로는 보이지 않으므로 `-a`(숨김 포함), `-l`(상세 정보)을 붙인 `ls -al`로 확인한다. 옵션을 붙일 때는 `ls -al`처럼 **명령어와 옵션 사이를 띄어 써야** 한다 (`ls- al`은 오류).
- **출력 없음 = 성공:** 리눅스 명령어는 오류가 없을 때 별도의 완료 메시지를 띄우지 않고 다음 프롬프트로 넘어간다.
- **경로 지정 방식:**
  - **상대 경로:** 현재 위치를 기준으로 이동 (`..`은 상위 디렉터리, `~`는 홈 디렉터리)
  - **절대 경로:** 최상위(`/`)부터 전체 경로를 명시 (예: `/root/AaA`)
- **와일드카드(`*`):** 특정 패턴을 가진 여러 파일을 한 번에 지정할 때 사용 (예: `*.xml`, `a*`)
- **삭제 주의:** 리눅스 터미널에는 휴지통이 없어 `rm`으로 삭제한 파일은 복구할 수 없다.

#### 2. 명령어 정리

| 분류 | 명령어 | 설명 및 주요 옵션 | 사용 예시 |
| :--- | :--- | :--- | :--- |
| **화면/위치** | `clear` | 터미널 화면 정리 | `clear` |
| | `pwd` | 현재 작업 중인 디렉터리의 전체 경로 출력 | `pwd` |
| **목록 조회** | `ls` | 현재 디렉터리의 파일 및 폴더 목록 조회 | `ls` |
| | `ls -al` | 숨김 파일(`.`) 포함 모든 항목의 상세 정보 조회 | `ls -al` |
| **이동** | `cd [경로]` | 지정한 디렉터리로 이동 (`..`: 상위, `~`: 홈) | `cd AAA`, `cd ..`, `cd ~` |
| **생성** | `mkdir [폴더명]` | 새 디렉터리 생성 | `mkdir bbb` |
| | `touch [파일명]` | 빈 파일 생성 (윈도우의 '새로 만들기'와 유사) | `touch text.txt` |
| **이동/이름변경** | `mv [원본] [대상]` | 파일·폴더 이동 또는 이름 변경 | `mv text.txt text.xml`<br>`mv text.xml ../AAA` |
| **복사** | `cp [원본] [대상]` | 파일 복사 (디렉터리 복사 시 **`-r`** 옵션 필수) | `cp abc copy_abc`<br>`cp -r 123 123_copy` |
| **삭제** | `rm [파일명]` | 파일 삭제 | `rm test.txt`, `rm *.xml` |
| | `rmdir [폴더명]` | **비어 있는** 디렉터리 삭제 | `rmdir DDD` |
| | `rm -r [폴더명]` | 내부 파일이 있는 디렉터리까지 통째로 삭제 | `rm -r CCC` |

#### 3. 트러블슈팅

##### ① 명령어 띄어쓰기 및 한영키 오타
- **상황:** `ls -al` 대신 `ls- al`을 입력하거나, 한글 입력 상태에서 `cd ..`를 입력해 `Command not found` 에러 발생.
- **원인:** 명령어(`ls`)와 옵션(`-al`) 사이 띄어쓰기 누락 및 한영 전환 미확인.
- **해결:** 터미널 입력 전 항상 영문 상태인지 확인하고, 명령어와 옵션/인자 사이를 정확히 띄어 쓴다.

##### ② 현재 위치(`pwd`)와 이미 이동된 파일 착각
- **상황:** `~/bbb` 안에서 `mv text.xml ../`를 이미 실행한 뒤, 다시 `mv text.xml ../AAA`와 `cd AAA`를 입력해 `No such file or directory` 에러 발생.
- **원인:** `text.xml`은 이미 상위 폴더(`/root`)로 이동했고, `AAA` 폴더 역시 `~/bbb` 내부가 아니라 상위 폴더(`/root`)에 위치함.
- **해결:** `cd ..`로 상위 디렉터리(`/root`)로 먼저 이동한 뒤 `mv text.xml AAA` 실행.

##### ③ 실습 환경 계정 차이 (`root` vs 일반 사용자)
- **상황:** 강의 화면(`/home/yurangin/AaA`)을 따라 `/home/root/AaA`로 파일 이동을 시도했으나 실패.
- **원인:** 일반 사용자의 홈 디렉터리는 `/home/계정명`이지만, `root` 계정의 홈 디렉터리는 `/root`임.
- **해결:** `pwd`로 확인한 실제 경로(`/root/AaA`)를 사용해 `mv test2.cfg /root/AaA`로 이동 완료.

##### ④ `cp` 명령어 목적지 누락 및 파일에 `cd` 시도
- **상황:**
  1. `cp abc`처럼 원본만 입력해 `missing destination file operand` 에러 발생.
  2. 생성한 파일(`abc`)에 `cd abc`를 입력해 `Not a directory` 에러 발생.
- **해결:**
  1. `cp`는 `cp [원본] [복사할 위치/이름]` 형태로 두 개의 인자를 모두 지정하고, 폴더 복사 시 `cp -r` 사용.
  2. `cd`는 디렉터리 전용 명령어이므로 파일에는 사용할 수 없음을 확인.

---

### 2026-12-11 (점심) — 🐧 리눅스 기초 02 복습 실습 (미션 1~4 완주)

- **실습 환경:** Killercoda Ubuntu 24.04 Playground (`root` 계정, 기본 홈 `/root` = `~`)
- **복습 범위:** 디렉터리/파일 생성(`mkdir`, `touch`), 숨김 파일 조회(`ls -al`), 이동·이름 변경(`mv`), 폴더 복사(`cp -r`), 와일드카드 삭제(`rm *log`), 폴더 삭제(`rm -r`)

#### 1. 핵심 개념 / 실습 요약

- **미션 1 · 폴더/파일 세팅 및 숨김 파일 확인:** `~`에서 `mkdir study` → `cd study`로 이동한 뒤 `touch memo.txt`, `touch .secret` 생성. `ls -al`로 숨김 파일(`.secret`) 포함 여부를 확인하고, `ls`와 비교해 숨김 파일이 숨겨지는 차이를 확인.
- **미션 2 · 이름 바꾸기와 이동:** `mkdir study/backup` 생성 후 `memo.txt`를 `memo.bak`으로 변경 및 `~/study/backup`으로 이동. `cd study` → `cd backup` → `ls -al`로 `memo.bak` 위치 확인.
- **미션 3 · 폴더 통째로 복사하기:** `~`에서 `cp -r study study_copy`로 디렉터리와 하위 항목을 복사한 뒤, `study_copy/backup` 내부 `ls -al`로 `memo.bak` 포함 확인.
- **미션 4 · 와일드카드 삭제 및 폴더 정리:** `~/study_copy/backup`에서 `touch a.log b.log c.txt` 생성 후 `rm *log`로 `.log` 파일만 일괄 삭제(`c.txt`, `memo.bak` 유지 확인). `~`로 나온 뒤 `rm -r study_copy`로 복사 폴더를 통째로 지우고 `ls -al`로 제거 확인.

#### 2. 트러블슈팅

| 구분 | 발생 상황 | 원인 및 해결 방법 |
| :--- | :--- | :--- |
| **목적지 누락** | `mv study`, `cp -r study` 입력 시 `missing destination file operand` 발생 | `mv`, `cp`는 원본과 목적지 두 인자가 필요하므로 대상 경로를 함께 지정 |
| **상대 경로(`../`) 실수** | `~/study`에서 `mv memo.bak ../backup` 실행 후 `~/study/backup`에 파일 미표시 | 한 단계 위(`~`)로 이동하면서 당시 `~/backup` 폴더가 없어 `memo.bak`이 **`~/backup` 파일**로 이름 변경됨. `~`에서 `mv backup memo.bak`으로 되돌린 뒤 `mv memo.bak study/backup/`로 이동 |
| **디렉터리 삭제 위치** | `rm -r study_copy` 실행 전 현재 위치 확인 필요 | `study_copy` 내부가 아닌 상위 폴더(`~`)로 나온 뒤 `rm -r study_copy` 실행 |

---

### 2026-12-11 (저녁) — 🐧 12-09 복습 변형 실습 (클로드가 짜준 실습 미션 1~4단계)

- **실습 환경:** Killercoda Ubuntu 24.04 (`root`, 기본 홈 `~` = `/root`)
- **핵심 명령어:** `cd`, `mkdir -p`, `touch`, `ls`, `ls -al`, `ls -l`, `cp`, `cp -r`, `mv`, `rmdir`, `rm`, `rm -r`, 와일드카드(`*`), `echo ... >`, `cat`

#### 1. 핵심 개념 / 실습 요약

1. **미션 1 (`../` 복사 & 목적지 `/` 방어 실험)**
   - `mkdir -p lab/src lab/dst`로 중첩 폴더 생성 후 `~/lab/src`에서 `app.cfg`, 숨김 파일 `.env` 생성 및 `cp app.cfg .env ../dst/` 복사
   - `ls ../dst`와 `ls -al ../dst` 비교로 숨김 파일(`.env`) 표시 차이 확인
   - **함정 실험:** 폴더가 없는 `../nodir`에 `cp app.cfg ../nodir` 실행 시 파일(`-`)로 생성되는 현상 확인 후 `rm ../nodir`로 정리, 이후 `cp app.cfg ../nodir/`처럼 슬래시(`/`)를 붙여 폴더 부재 에러(`Not a directory`)를 유도하며 오생성 방지 확인
2. **미션 2 (내용 작성 & 이동하며 이름 변경)**
   - `~/lab/src/notes.txt` 생성 후 `mv lab/src/notes.txt lab/dst/notes_old.txt`로 이동 및 이름 변경
   - `cat`으로 내용 유지 확인, `ls lab/src/notes.txt`로 원본 위치에서 이동 완료 확인
3. **미션 3 (절대경로 복사 & 대소문자 / `rmdir` 검증)**
   - `/tmp`에서 `cp -r /root/lab /root/lab_v2` 실행 및 `/root/lab_v2/dst` 하위 파일 복사 확인
   - `~`에서 `mkdir Log log` 생성 후 `Log/err.log` 배치, `rmdir Log log` 실행 시 빈 폴더 `log`만 삭제되고 파일이 있는 `Log`는 `Directory not empty` 에러 발생 확인 후 `rm -r Log`로 정리
4. **미션 4 (와일드카드 삭제 & 전체 정리)**
   - `~/lab_v2`에서 `temp_1.tmp`, `temp_2.tmp`, `keep.txt` 생성 후 `ls temp_*`로 대상 선확인 및 `rm temp_*` 실행(`keep.txt` 보존 확인)
   - `cd ~` 이동 후 `rm -r lab lab_v2`로 실습 디렉터리 전체 삭제 및 `ls -al`로 원상복구 확인

#### 2. 트러블슈팅

- **목적지 `/` 습관:** 대상 디렉터리가 없을 때 슬래시(`/`) 없이 복사·이동하면 의도치 않은 파일로 생성될 수 있으므로, 디렉터리 목적지 끝에 `/`를 붙여 실수를 조기에 차단한다.
- **`rmdir` vs `rm -r`:** `rmdir`은 빈 디렉터리만 지울 수 있으며, 내부 파일·하위 디렉터리가 있으면 `rm -r`을 사용한다.
- **와일드카드(`*`) 안전 실행:** `rm`으로 패턴 삭제를 하기 전 `ls`로 실제 매칭되는 대상을 먼저 확인한 뒤 실행한다.
- **오타 점검:** `-al` 옵션과 경로 사이 띄어쓰기 누락(`ls -al/dst`)이나 잘못된 문자 입력 시 셸 에러 메시지를 읽고 명령어를 바로잡는다.

---

### 2026-12-12 — 🐧 12-09 복습 변형 실습2 (클로드가 짜준 실습 미션 1~4단계)

- **실습 환경:** Killercoda Ubuntu 24.04 (`root`, 홈 `/root` = `~`)
- **주제:** 리다이렉션(`>`, `>>`), 절대경로 복사, `?` 와일드카드, 위치 확인 후 정리

#### 1. 핵심 개념 요약

- **`>` 덮어쓰기 / `>>` 덧붙이기:** 기호 개수 하나로 결과가 갈린다. `>`는 기존 내용을 지우고 새로 쓰고, `>>`는 기존 내용 뒤에 이어 붙인다.
- **절대경로 vs 상대경로:** 경로 맨 앞의 `/` 유무가 기준을 정한다. `/`로 시작하면 루트부터, 아니면 현재 위치부터 시작한다.
- **`?` vs `*`:** `?`는 글자 정확히 1개, `*`는 글자 수 상관없이(0개 포함) 대신한다.
- **삭제 전 확인 습관:** `rm` 전에 같은 패턴으로 `ls`를 먼저 실행해 대상을 눈으로 확인한다.

#### 2. 명령어 정리

| 명령어 | 의미 | 예시 |
|---|---|---|
| `echo "글자"` | 글자를 그대로 출력 | `echo "server start"` |
| `>` | 출력을 파일에 **덮어쓰기** | `echo "server start" > app/logs/sys.log` |
| `>>` | 출력을 파일 뒤에 **덧붙이기** | `echo "user login" >> app/logs/sys.log` |
| `cat 파일` | 파일 내용을 화면에 출력 | `cat app/logs/sys.log` |
| `ls -l 경로` | 자세히 보기 (크기·시간 포함) | `ls -l app/logs` |
| `?` | 글자 정확히 1개 대신 | `ls day?.log` |

#### 3. 실습 내용

**미션 1 · 덮어쓰기 vs 덧붙이기**
- `mkdir -p app/logs`로 폴더를 만들고 `sys.log`에 `server start`를 `>`로 저장했다.
- `user login`을 `>>`로 덧붙이고 `cat`으로 두 줄이 모두 남은 것을 확인했다.

**미션 2 · 절대경로로 백업**
- `/tmp`로 이동한 뒤, 이동하지 않고 `/root`부터 시작하는 전체 경로로 `sys.log`를 `sys.log.bak`으로 복사했다.
- `ls -l app/logs`로 두 파일이 모두 있고 크기가 같은(24바이트) 것을 확인했다.

**미션 3 · `?` 와일드카드**
- `day1.log`, `day2.log`, `day10.log`, `readme.txt`를 만들고 `ls day?.log`로 먼저 확인했다. `day10.log`는 빠지고 `day1.log`, `day2.log`만 나왔다.
- 같은 패턴으로 삭제했다.
- 파일을 다시 만들어 `day?.log`와 `day*.log`를 비교했다.

| 패턴 | 결과 |
|---|---|
| `day?.log` | day1.log, day2.log |
| `day*.log` | day1.log, day10.log, day2.log |

**미션 4 · 위치 확인 후 전체 정리**
- `cd ~` 후 `ls -al`로 위치를 확인하고 `rm -r app`으로 하위 파일까지 삭제했다.
- `ls -al`로 `app`이 사라진 것을 확인했다.

#### 4. 트러블슈팅

| 겪은 일 | 원인 | 해결 / 기억할 것 |
|---|---|---|
| `ecgo` 명령어를 찾을 수 없음 | `echo` 오타 | 에러 메시지의 "did you mean"을 확인 |
| 덧붙이려 했는데 `server start`가 사라짐 | `>>`가 아니라 `>`를 사용 | `>`는 덮어쓰기, `>>`는 덧붙이기 |
| `ls -logs`, `ls -app` 결과가 이상함 | `-` 뒤의 글자가 옵션으로 읽힘 | 옵션과 경로는 띄어쓰기로 구분 (`ls -l app/logs`) |
| `ls -l /app/logs`에서 No such file | 맨 앞 `/`가 루트 기준 절대경로가 됨 (실제 위치는 `/root/app/logs`) | 경로 맨 앞 `/` 유무가 절대·상대경로를 가름 |
| `rm *day?.log`로 삭제 | 확인한 패턴(`day?.log`)과 달리 앞에 `*`를 추가 | 확인에 쓴 패턴과 삭제 패턴을 완전히 동일하게 |
| `rmdir -r app`에서 invalid option | `rmdir`에는 `-r` 옵션이 없음 | 내용 있는 폴더는 `rm -r` |

#### 5. 오늘의 한 줄 정리

> 지우기 전에는 `ls`로 먼저 확인하고, 경로 맨 앞의 `/`와 기호 개수(`>` vs `>>`) 한 글자가 결과를 완전히 바꾼다.

---

### 2026-12-12 (연등) — 🐧 유랑인 리눅스 기초 3강 (`cp`, `sudo`)

- **실습 환경:** Killercoda Ubuntu 24.04 Playground (`root` 계정)

#### 1. 핵심 개념 요약

- **`cp` 인자 규칙:** 인자가 여럿일 때 **맨 마지막 인자가 목적지**, 앞부분이 복사할 원본(`cp /etc/*.conf ./etc2`)
- **권한 차이(`root` vs 일반 계정):** 일반 계정은 일부 시스템 파일 복사 시 `Permission denied` 발생 → `sudo`로 관리자 권한 실행. Killercoda는 `root`라 오류 없이 바로 복사됨
- **정리:** `rm -rf *`로 현재 위치 전체 삭제 시 경로 꼭 확인 (`pwd`)

#### 2. 트러블슈팅

- **`cp /etc/*.conf etc ./etc2` → `cannot stat 'etc'`:** 중간에 `etc`를 한 번 더 넣어 원본 파일로 인식됨. 불필요한 인자 빼고 `cp /etc/*.conf ./etc2`로 실행
- **영상과 달리 `Permission denied` 미발생:** 영상은 일반 계정(`yurangin`)이라 읽기 권한 없는 파일에서 막히고 `sudo`를 쓰지만, 실습 환경은 `root`라 권한 제한이 걸리지 않음
- **`ls -/etc2` → `invalid option -- '/'`:** `-` 뒤에 경로가 붙어 옵션으로 해석됨. `ls ~/etc2`처럼 `-` 없이 입력

---

### 2026-12-12 (연등) — 🐧 유랑인 리눅스 기초 4강 (패키지 관리 `dnf` vs `apt`)

- **강의:** 유랑인 리눅스 기초 04 — 리눅스에서 업데이트, 설치, 삭제 하는 법 (rpm과 yum 대신에 dnf를 쓰는 이유)
- **실습 환경:** Killercoda Ubuntu 24.04 Playground (`root` 계정)

#### 1. 핵심 개념 요약

- **환경 차이 (`dnf` vs `apt`):** 강의는 RHEL/Rocky 계열의 `dnf`를 기준으로 설명하지만, 실습 환경은 Ubuntu 24.04이므로 `dnf`가 아닌 `apt`를 사용함
- **설치 방식 변천사:** 소스 컴파일(빌드 도구·보안 부담) → RPM(단일 패키지 설치/삭제, 다중 종속성 자동 해결 한계) → yum(종속성 자동 해결) → dnf/apt(RHEL 계열 `dnf` vs Debian/Ubuntu 계열 `apt`, 모듈러 방식으로 다중 버전 관리 지원)
- **종속성(Dependency):** 패키지 실행·설치에 함께 필요한 다른 패키지·라이브러리 관계 (`nginx` 설치 시 `nginx-common` 등 동반 설치)
- **모듈러 방식:** 같은 패키지라도 여러 버전·스트림을 환경에 맞게 선택·관리할 수 있는 구조
- **환경 차이:** 강의는 `dnf` 기준, 실습(Ubuntu 24.04)은 `apt` 기준. 실습은 `root` 계정이라 바로 실행되지만, 운영 환경에서는 실수·장애 방지를 위해 일반 계정에서 `sudo`를 붙여 권한을 올림

#### 2. 명령어 정리 (Ubuntu 기준)

| 명령어 | 설명 |
| :--- | :--- |
| `apt list --installed` / `apt list --installed \| grep <검색어>` | 설치된 패키지 조회 및 파이프(`\|`)로 키워드 필터링 |
| `apt info <패키지명>` | 패키지 상세 정보 확인 (`sudo`, `systemd` 등 대상 패키지명 필수) |
| `apt update` | 전체 패키지 목록 최신화 (인자 없이 실행) |
| `apt install nginx` vs `apt install nginx -y` (또는 `apt install -y nginx`) | `-y` 생략 시 `[Y/n]` 확인 후 진행, `-y` 포함 시 자동 승인 |
| `apt remove nginx` / `apt autoremove` | 패키지 제거 및 더 이상 쓰지 않는 종속성 정리 |

#### 3. 트러블슈팅

- **`WARNING: apt does not have a stable CLI interface...`:** 치명적 오류가 아니라 스크립트 자동화 시 출력 형식 변경 주의 안내 문구. 결과 목록이 나왔다면 정상 동작
- **`apt info` 입력 시 `E: No packages found`:** 조회할 패키지 이름을 빠뜨려서 발생 (`apt info sudo`처럼 이름 지정)
- **`apt update sudo` 입력 시 `E: The update command takes no arguments`:** `apt update`는 전체 목록 갱신 명령이라 패키지 인자를 받지 않음
- **오타 및 명령어 실수:**
  - `sudo remove nginx`: `apt` 누락으로 `remove` 명령어 미인식 (`sudo apt remove nginx`로 입력)

---

### 2026-12-13 — 🐧 유랑인 리눅스 기초 3·4강 복습 실습 (`cp`, `sudo`, `apt`)

- **실습 환경:** Killercoda Ubuntu 24.04 Playground (`root` 계정, 홈 `/root` = `~`)
- **복습 범위:** 3강 다중 인자 `cp`와 계정 권한(`root` vs 일반 계정, `sudo`), 4강 `apt` 목록 갱신·조회·설치·삭제·정리 흐름(`tree` 실습)

#### 1. 핵심 개념 요약

- **프롬프트 읽는 법:** `root@ubuntu:~$`의 `@` 앞 `root`는 최고 관리자 계정이다. `~`는 그 계정의 홈(`/root`).
- **계정과 권한:** `root` 계정에서는 일반 계정에 비해 `Permission denied`가 덜 발생한다. 일반 계정은 관리자 권한이 필요한 작업을 할 때 `sudo`를 붙여 권한을 올려서 실행한다.
- **`cp` 다중 인자 규칙(3강 복습):** 원본이 여럿이면 **맨 마지막 인자가 목적지**다. `~/conf_bak`을 만들고 `/etc` 아래 `.conf` 파일들을 한 번에 복사한 뒤 `ls -l`로 결과를 확인했다.
- **패키지 관리 흐름:** 목록 갱신 → 패키지 검색/상태 확인 → 상세 정보 조회 → 설치 → 폴더 구조 출력 → 삭제(`-y`로 확인 프롬프트 생략) → 불필요 자동 설치 패키지 정리 순서로 진행했다.
- **`-y` 옵션:** `[Y/n]` 확인 프롬프트 없이 바로 진행한다.
- **`tree`는 독립 명령어:** 디렉터리와 파일 구조를 계층 형태로 출력하는 명령어이며, `ls`의 옵션이 아니다.

#### 2. 명령어 정리

| 분류 | 명령어 | 설명 및 주요 옵션 | 사용 예시 |
| :--- | :--- | :--- | :--- |
| **복사 준비** | `mkdir [폴더명]` | 디렉터리 생성 | `mkdir ~/conf_bak` |
| **복사 (3강)** | `cp [원본 ...] [목적지]` | 원본 여러 개를 한 번에 복사. 목적지는 맨 마지막 인자 | `cp /etc/*.conf ~/conf_bak/` |
| **확인** | `ls -l [경로]` | 권한·크기·시간까지 상세 목록 조회 (`-l`과 경로 사이 띄어쓰기) | `ls -l ~/conf_bak` |
| **목록 갱신** | `apt update` | 전체 패키지 목록 최신화. 뒤에 패키지 이름을 붙이지 않음 | `apt update` |
| **설치 여부 확인** | `apt list --installed \| grep [검색어]` | 설치된 패키지 목록을 파이프(`\|`)로 필터링 | `apt list --installed \| grep tree` |
| **정보 조회** | `apt info [패키지명]` | 패키지 상세 정보 확인 (패키지명 필수) | `apt info tree` |
| **설치** | `apt install [패키지명]` | 패키지 설치 (`-y`를 붙이면 확인 없이 진행) | `apt install tree` |
| **구조 출력** | `tree [경로]` | 디렉터리·파일 구조를 계층으로 출력 (`ls` 옵션이 아닌 독립 명령어) | `tree conf_bak` |
| **삭제** | `apt remove -y [패키지명]` | 패키지 제거, `-y`로 확인 프롬프트 생략 | `apt remove -y tree` |
| **종속성 정리** | `apt autoremove -y` | 더 이상 쓰지 않는 자동 설치 패키지 정리 | `apt autoremove -y` |
| **폴더 정리** | `rm -r [폴더명]` | 하위 항목까지 폴더 통째로 삭제 | `rm -r ~/conf_bak` |

#### 3. 트러블슈팅

##### ① `apt install`만 입력 — 아무 동작도 하지 않음
- **상황:** `apt install`까지만 입력했더니 설치가 진행되지 않고 다음 프롬프트로 넘어감.
- **원인:** 설치할 패키지 이름을 지정하지 않아 대상이 없음.
- **해결:** `apt install tree`처럼 설치할 패키지명을 함께 입력.

##### ② `apt installed` — `Invalid operation installed`
- **상황:** 설치된 패키지를 확인하려고 `apt installed`를 입력했더니 `E: Invalid operation installed` 에러 발생.
- **원인:** `installed`는 `apt`의 하위 명령이 아니라서 하위 명령 자리에서 인식되지 않음.
- **해결:** `apt install tree`로 정상 설치. 설치 여부 조회는 `--installed` 옵션을 쓰는 `apt list --installed \| grep tree`로 확인.

##### ③ `ls -tree conf_bak/*.conf` — `invalid option -- 'e'`
- **상황:** `ls -tree conf_bak/*.conf`를 입력했더니 `ls: invalid option -- 'e'` 에러 발생.
- **원인:** `tree`를 `ls`의 옵션처럼 붙여서 `-t`, `-r`, `-e`, `-e`가 옵션 글자로 하나씩 해석됨.
- **해결:** `tree`는 옵션이 아닌 독립 명령어이므로 `tree conf_bak`으로 실행해 정상 출력.

##### ④ `tree` 삭제 후 남은 자동 설치 패키지 (`squashfs-tools`)
- **상황:** `apt remove -y tree`로 삭제한 뒤, 더 이상 필요 없는 자동 설치 패키지로 `squashfs-tools`가 남아 있다는 안내가 나옴.
- **원인:** 패키지를 지워도 함께 설치된 종속성 패키지는 자동으로 지워지지 않음.
- **해결:** `apt autoremove -y`로 잔여 자동 설치 패키지까지 정리.

### 2026-12-14 — 🐧 리눅스 실습 일지 (유랑인 3·4강 복습)

**환경:** Killercoda Ubuntu 24.04 (`root`, 홈 `/root` = `~`)
**주제:** 다중 원본 `cp`, `*` 패턴 범위, `apt` 설치·삭제 흐름, `root` vs 일반 계정

### 1. 핵심 원리

- **`cp` 다중 복사:** `cp [옵션] 원본1 원본2 ... 목적지` 구조. 원본은 각각 별개 경로로 **공백**으로 구분하고, 목적지는 **맨 마지막 하나**. 원본이 여러 개면 목적지는 이미 존재하는 폴더여야 한다.
- **디렉터리 복사는 `-r` 필수:** 없으면 `omitting directory` 에러.
- **`*` 위치가 범위를 결정:** `*s.conf`는 `s`로 **끝나는** 이름만 매칭되고, `*s*.conf`는 `s`가 **중간이나 앞뒤 어디에든 들어간** 이름까지 매칭된다.
- **확인 → 실행:** 복사·삭제에 쓸 패턴은 `ls`로 먼저 확인하고 **같은 패턴 그대로** 사용한다.
- **`apt` 흐름:** 목록 갱신 → 설치 여부 조회 → 상세 정보 → 설치 → 버전 확인 → 삭제 → 종속성 정리.
- **`root` vs 일반 계정:** 프롬프트 `root@ubuntu:~$`의 `@` 앞이 현재 계정. `root`는 최고 관리자라 `Permission denied`가 없고, 일반 계정은 관리자 권한(`root` 권한)으로 한 번 실행하기 위해 `sudo`를 붙여야 한다.

### 2. 명령어

| 명령어 | 의미 | 예시 |
|---|---|---|
| `cp -r 원본1 원본2 목적지` | 파일·디렉터리 한 줄 복사 | `cp -r /etc/adduser.conf /etc/apt lab_backup` |
| `ls -l 경로` | 폴더에 들어가지 않고 상세 목록 확인 | `ls -l lab_backup` |
| `apt update` | 패키지 목록 갱신 (패키지 이름 안 붙임) | `apt update` |
| `apt list --installed \| grep 이름` | 설치 여부 조회 | `apt list --installed \| grep tree` |
| `apt info 이름` | 패키지 상세 정보 | `apt info tree` |
| `apt install 이름` | 설치 | `apt install tree` |
| `apt remove 이름` | 삭제 | `apt remove tree` |
| `apt autoremove` | 안 쓰는 종속성 정리 | `apt autoremove` |

### 3. 실습 요약

1. **복사 심화:** `lab_backup`에 파일 1개 + 디렉터리 1개를 한 줄로 복사. `ls -l /etc/*s*.conf`로 확인 후 같은 패턴으로 복사하고 홈에서 `ls -l lab_backup`으로 결과 확인.
2. **apt 흐름:** `jq`가 이미 설치돼 있어 `tree`로 대체. `apt info` → `apt install` → `tree --version`(v2.1.1)까지 확인.
3. **권한 감각:** 프롬프트로 계정 확인, `root`라 `/etc` 작업에 제한 없음을 정리.
4. **정리:** `apt remove tree` → `apt autoremove tree`에서 제거 대상 목록(`squashfs-tools`)을 읽고 승인 → `pwd`로 위치 확인 → `rm -rf lab_backup` 삭제 → `ls -al`로 확인.

### 4. 트러블슈팅 / 주의점

| 겪은 일 | 원인 | 기억할 것 |
|---|---|---|
| `cp: -r not specified; omitting directory` | 디렉터리 복사에 `-r` 누락 | 디렉터리가 섞이면 `-r` |
| `Not a directory` (`/etc/adduser.conf/apt/...`) | 원본 여러 개를 `/`로 이어 한 경로로 만듦 | `/`는 "안에 있는", 원본은 **공백**으로 구분 |
| `/lab_backup`을 못 찾음 | 맨 앞 `/`가 루트 기준 절대경로가 됨 | 홈 기준이면 `lab_backup` (`/` 없이) |
| `*s.conf`로 끝나는 파일만 복사됨 | `s`로 끝나는 이름만 매칭 | 중간·앞뒤 `s`까지 포함하려면 `*s*.conf` |
| `autoremove` 대상으로 `squashfs-tools`가 뜸 | 방금 지운 `tree`와 직접 관계 있는지 **확인 필요** (환경에 원래 있던 자동 설치 패키지일 수 있음) | `y` 누르기 전에 제거 목록을 반드시 읽기 |
| `apt autoremove tree`처럼 이름을 붙여 실행 | 기본형은 인자 없이 `apt autoremove` (이름을 붙일 때의 정확한 동작은 **확인 필요**) | 정리 명령은 기본형 확인 후 사용 |
| `rm -rf lab_backup` 사용 | `-f`는 확인 없이 강제 삭제하는 새 옵션 | 폴더 하나 지우기엔 `rm -r`로 충분, 삭제 전 `pwd` 확인 |

**관찰:** `cp /etc/*s*.conf`에 포함된 링크 파일(`resolv.conf`, `vconsole.conf`)은 에러 없이 복사됐고, 결과에는 화살표 없이 일반 파일로 보였다(링크 복사 옵션 차이는 추후 확인 필요). 종속성 정리 대상이 0개로 나오는 경우도 에러가 아니라 정상이다.

### 5. 오늘의 한 줄 정리

> `cp`는 원본을 공백으로 나열하고 목적지를 맨 뒤에 두며, 패턴·삭제 대상은 `ls`와 제거 목록을 먼저 읽고 승인한다.
