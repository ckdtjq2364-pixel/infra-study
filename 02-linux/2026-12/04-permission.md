# 리눅스 기초 · 소유권과 허가권 (유랑인 6강)

> 🏠 [리눅스 README](../README.md) · ← 이전: [5강 `vi`/`vim` 편집기](03-vi-vim.md) · 다음 → [7강 표준 입출력·파이프](05-io-pipe.md)

- **핵심 주제:** `ls -l` 9칸 권한 읽기, `chmod` 숫자(`644`·`750`·`600`)·기호(`u+x`·`o-r`·`-R`), `chown`/`chgrp` 분리 변경, `root` 권한 우회와 `Permission denied` 점검 순서
- **수록 일지:** 2026-12-17 ~ 2026-12-20 · 4편 (6강 1회차 → 미션 3~4 완료 → 2회차 통합 → 심화 실습)

---

### 2026-12-17 — 🐧 유랑인 6강 실습 (소유권과 허가권 1회차)

- **강의 출처:** [유랑인 - 리눅스 기초 강의 06 | 소유권과 허가권 이해하기 | 파일과 폴더 접근 권한 이해하기](https://www.youtube.com/watch?v=Ra2h4U1fjxA)
- **실습 환경:** Killercoda Ubuntu 24.04 Playground (`root` 계정, 홈 `/root` = `~`)
- **진행 상태:** 필수 4개 미션 중 미션 1~2 완료, 미션 3 진행 중(실행 권한 거부까지 확인), 미션 4 대기 중

#### 1. 핵심 개념 요약

- **파일 유형과 9칸 구조:** `ls -l` 맨 앞 글자가 `d`면 디렉터리, `-`면 일반 파일이다. 이어지는 9칸은 3칸씩 **user(소유자)** / **group(소유 그룹)** / **other(그 외)** 권한이고, 각 칸은 `r`(읽기) · `w`(쓰기) · `x`(실행)이다.
- **소유자와 그룹 이름이 같아도 별개:** `root root`처럼 글자가 같아도 앞은 **사용자(계정, UID)**, 뒤는 **그룹(GID)**이다. 서로 다른 개념이라 권한 칸도 따로 적용된다.
- **`chmod` 숫자 표기법:** 세 자리 숫자([소유자][그룹][그 외])이고, 각 자리는 `r=4`, `w=2`, `x=1`, 없음 `0`의 합이다. (예: `400` = `r--------`, `000` = `----------`, `640` = `rw-r-----`)
- **`root`는 r/w를 우회하지만 `x`는 아니다:**
  - `root`(UID 0)는 일반 파일의 r/w 권한 체크를 무시하므로 `chmod 000 alpha.txt` 상태에서도 `cat alpha.txt`가 정상 출력(`hi`)된다.
  - 반면 실행 권한(`x`)이 하나도 없으면(`-rw-------`) `root`조차 직접 실행(`./run.sh`) 시 `Permission denied`로 막힌다. (영상 속 `cp` 실험은 other의 `x`만 뺀 상태여서 `root`는 계속 실행할 수 있었던 것)

#### 2. 새로운 명령어

| 분류 | 명령어 | 설명 및 주요 옵션 | 사용 예시 |
| :--- | :--- | :--- | :--- |
| **권한 변경 (숫자)** | `chmod [숫자] [파일]` | 세 자리 숫자로 소유자·그룹·그 외 권한을 한 번에 지정 (`r=4`, `w=2`, `x=1` 합산) | `chmod 400 alpha.txt`<br>`chmod 000 beta.txt` |
| **권한 변경 (기호)** | `chmod [기호] [파일]` | `u`/`g`/`o`/`a` + `+`/`-`/`=` + `r`/`w`/`x`로 지정. 여러 권한은 **공백 없이** 붙여 씀 | `chmod u+rw beta.txt` |
| **스크립트 실행** | `./[스크립트]` | 현재 폴더의 파일을 프로그램처럼 직접 실행 (`cat`은 읽기만) — 실행 권한 `x` 필요 | `./run.sh` |

> 중복되는 `touch` · `mkdir` · `ls -al` · `cat` 등은 이전 일지 표 참고 · `chmod -R` · `chown` · `chgrp`는 다음 실습 완료 후 추가

#### 3. 실습 진행 내역 및 결과

**미션 1 (준비와 9칸 읽기) — 완료**
- `mkdir perm_lab` → `cd perm_lab` → `touch alpha.txt beta.txt run.sh` → `mkdir sub` → `cd ~` → `ls -al perm_lab`
- 확인 결과: `alpha.txt`·`beta.txt`·`run.sh`는 `-rw-------`, `sub`는 `drwx------`, 소유자/그룹은 모두 `root root`.

**미션 2 (권한 바꾸기: 숫자와 기호) — 완료**
- `sudo chmod 400 alpha.txt` → `-r--------`
- `sudo chmod 000 beta.txt` → `----------`
- `sudo chmod u+rw beta.txt` → `-rw-------`
- `echo "hi" > alpha.txt` → `chmod 000 alpha.txt` → `cat alpha.txt` → `hi` 출력 확인 (`root`는 r/w 권한을 무시)

**미션 3 (실행 권한과 `-R` 하위 전체 적용) — 12.18 완료**
- `echo "ok" > run.sh` 후 `./run.sh` → `bash: ./run.sh: Permission denied`
- `echo 'echo "ok"' > run.sh` 후 `./run.sh` → `bash: ./run.sh: Permission denied`
- 이어서 완료(12-18 일지): `chmod +x run.sh` → `./run.sh`로 `ok` 확인 → `sub/run.sh` 생성 후 `*` vs `-R` 비교

**미션 4 (소유자·그룹 변경, `/etc/passwd`, 정리) — 12.18 완료**
- `/etc/passwd`에서 `root`·`nobody`의 UID/GID 확인 → `chown`으로 소유자를 `nobody`로 변경 → `chgrp`으로 그룹 변경 → `chgrp -R`로 하위 전체 변경 → 삭제 전 `pwd`로 위치 확인 → `perm_lab` 삭제 및 `ls -al` 확인

#### 4. 트러블슈팅

##### ① [미션 1] `root root`를 같은 개념으로 오해
- **문제:** 미션 1 준비와 9칸 읽기 — `perm_lab`을 만들고 `ls -al perm_lab`으로 9칸 권한 읽기
- **상황:** `ls -al`에서 소유자와 그룹이 `root root`로 같게 보여 둘을 같은 개념으로 이해했다.
- **원인:** 앞은 **사용자(UID)**, 뒤는 **그룹(GID)**으로 서로 별개다. 계정을 만들 때 같은 이름의 개인 그룹이 자동 생성되어 글자만 같아 보일 뿐, 권한 칸은 따로 적용된다.
- **해결:** 두 칸을 소유자/그룹으로 나눠 읽는다.

##### ② [미션 2] `sudo alpha.txt chmod 400` — 인자 순서 오류
- **문제:** 미션 2 권한 바꾸기 — `alpha.txt`를 `400`(소유자만 읽기)으로 바꾸기
- **상황:** `sudo: alpha.txt: command not found` (`sudo alpha.txt chusr 400`, `sudo alpha.txt 400`도 같은 에러).
- **원인:** `명령어 [권한] [파일]` 순서에서 파일명이 맨 앞에 와서 `alpha.txt`를 명령어로 인식했다.
- **해결:** `chmod 400 alpha.txt` 순서로 입력한다. (Killercoda는 이미 `root`라 `sudo`는 생략 가능)

##### ③ [미션 2] `sudo chmod u+r u+w beta.txt` — 기호 사이 공백 오류
- **문제:** 미션 2 권한 바꾸기 — `beta.txt`를 `000`으로 뺐다가 기호 표기법으로 소유자에게 `rw` 다시 주기
- **상황:** `chmod: cannot access 'u+w': No such file or directory`.
- **원인:** 기호 표기 사이에 공백을 두면 뒤의 `u+w`를 권한이 아니라 파일 이름으로 인식한다.
- **해결:** `chmod u+rw beta.txt`처럼 **공백 없이** 붙여 쓴다.

##### ④ [미션 2] 예측 교정 — `chmod 000 alpha.txt`인데 `cat alpha.txt`가 읽힘
- **문제:** 미션 2 — `alpha.txt`를 `000`으로 둔 채 `cat alpha.txt`로 읽기가 되는지 확인하기 (`root`는 r/w를 우회하는지)
- **상황:** 소유자도 `root`라 읽기가 막힐 것으로 예상했는데 `hi`가 그대로 출력됐다.
- **원인:** `root`(UID 0)는 일반 파일의 r/w 권한 검사를 우회한다.
- **해결:** r/w는 우회되지만 `x`는 우회되지 않는다 — 실행 권한은 ⑥ 참고.

##### ⑤ [미션 3] 예측·개념 교정 — `echo "ok" > run.sh` vs `echo 'echo "ok"' > run.sh`, `./run.sh` vs `cat`
- **문제:** 미션 3 — `run.sh`에 실행할 명령(`echo "ok"`)을 넣어 `./run.sh`로 직접 실행해 보기
- **상황:** 직접 실행과 `cat`을 혼동했고, 처음엔 파일에 `"ok"` 문자열만 넣었다.
- **원인:** `cat`은 읽기(`r`), `./run.sh`는 실행(`x`)이다. 스크립트로 실행하려면 파일 안에 실제 명령어(`echo "ok"`)가 들어 있어야 한다.
- **해결:** `echo 'echo "ok"' > run.sh`처럼 실제 명령어를 넣는다. (내용을 고쳐도 실행 권한이 없으면 ⑥ 에러는 그대로다)

##### ⑥ [미션 3] `bash: ./run.sh: Permission denied` — `root`인데 실행 거부
- **문제:** 미션 3 — 실행 권한(`x`) 없이 `./run.sh` 직접 실행해 보기
- **상황:** `root` 계정임에도 `./run.sh` 실행이 거부됐다.
- **원인:** r/w와 달리 실행 권한(`x`)이 하나도 없으면(`-rw-------`) `root`도 직접 실행이 막힌다.
- **해결:** `chmod +x run.sh` 후 `./run.sh`를 실행한다. (12-18 일지에서 완료)

#### 5. 이어서 진행한 체크리스트 (완료)

- [x] 미션 3 마무리: `chmod +x run.sh` → `./run.sh` (`ok` 확인) → `sub/run.sh` 생성 → `*` vs `-R` 비교
- [x] 미션 4 진행: `/etc/passwd` UID/GID 확인 → `chown` → `chgrp` → `chgrp -R` → `perm_lab` 삭제 및 `ls -al` 확인

---

### 2026-12-18 — 🐧 유랑인 6강 실습 이어서 완료 (소유권과 허가권 1회차 · 미션 3~4)

- **강의 출처:** [유랑인 - 리눅스 기초 강의 06 | 소유권과 허가권 이해하기 | 파일과 폴더 접근 권한 이해하기](https://www.youtube.com/watch?v=Ra2h4U1fjxA)
- **실습 환경:** Killercoda Ubuntu 24.04 Playground (`root` 계정, 홈 `/root` = `~`, 어제 상태 복구 후 진행)
- **진행 범위:** 06강 필수 미션 3 마무리(3~4번) ~ 미션 4(1~5번) 완료 (복습 2회 원칙 적용 대상)

#### 1. 핵심 개념 요약

- **실행 권한(`x`)과 직접 실행:** `chmod u+x run.sh`로 실행 권한을 주면 `./run.sh`로 스크립트(`ok`)가 실행된다. (`x`가 없으면 `root`도 `Permission denied`)
- **`*` vs `-R`:** `chmod +x *`는 현재 폴더(`perm_lab`) 안의 파일·폴더 자체에만 적용되고 하위 폴더 안의 `sub/run.sh`는 바뀌지 않는다. 하위 전체까지 적용하려면 대문자 **`-R`**이 필수다 (`chmod -R +x *`).
- **`/etc/passwd`의 UID·GID:** 콜론(`:`) 기준 1번째 칸은 사용자 이름, 3번째 칸은 **UID**, 4번째 칸은 **GID**다 (`root`=`0:0`, `nobody`=`65534:65534`, `ubuntu`=`1000:1000`).
- **소유자와 그룹 분리 확인:** `chown nobody alpha.txt`로 소유자만 바꾸면 `nobody root`, 이어서 `chgrp daemon alpha.txt`로 그룹만 바꾸면 `nobody daemon`으로 각각 독립적으로 바뀐다. `chgrp -R ubuntu .`로 `sub/run.sh`까지 일괄 변경 완료.
- **파일 삭제 기준:** 소유자가 `nobody`인 파일도 `root`는 삭제할 수 있다. 리눅스 파일 삭제는 파일 자체의 소유자나 권한이 아니라 **부모 디렉터리(`perm_lab`)의 쓰기 권한**과 `root`(UID 0) 권한으로 결정된다.

#### 2. 새로운 명령어

| 분류 | 명령어 | 설명 및 주요 옵션 | 사용 예시 |
| :--- | :--- | :--- | :--- |
| **하위 일괄 권한** | `chmod -R [권한] *` | 현재 폴더와 하위 폴더·파일 전체에 권한 일괄 적용 (`-R` 필수) | `chmod -R +x *` |
| **소유자 변경** | `chown [소유자] [파일]` | 파일·폴더의 소유자만 변경 | `chown nobody alpha.txt` |
| **그룹 변경** | `chgrp [그룹] [파일]` | 파일·폴더의 소유 그룹만 변경 (하위 전체는 **`-R`**) | `chgrp daemon alpha.txt`<br>`chgrp -R ubuntu .` |
| **계정 정보 조회** | `grep [계정] /etc/passwd` | `/etc/passwd`에서 특정 계정의 UID·GID 줄 검색 | `grep root /etc/passwd`<br>`grep nobody /etc/passwd` |

> 중복되는 `chmod [기호]` · `./[스크립트]` · `rm -r` · `ls -al` 등은 12-17 및 이전 일지 표 참고

#### 3. 실습 요약

1. **미션 3 마무리:** `chmod u+x run.sh` 후 `./run.sh`로 `ok` 출력 확인 → `sub/run.sh` 생성 후 `chmod +x *`는 현재 폴더만 바뀌고 `sub/run.sh`(`-rw-------`)는 그대로임을 확인 → `chmod -R +x *`로 `sub/run.sh`까지 `-rwx------`로 일괄 변경 확인.
2. **미션 4 완료:** `grep root /etc/passwd`, `grep nobody /etc/passwd`로 UID/GID 확인 → `chown nobody alpha.txt` → `chgrp daemon alpha.txt` → `chgrp -R ubuntu .`로 `sub` 하위까지 변경 → `pwd` 확인 후 `cd ~` → `rm -r perm_lab`으로 `nobody` 소유 파일까지 삭제됨을 확인하고 `ls -al`로 정리 완료.

#### 4. 트러블슈팅

| 문제 | 겪은 일 | 원인 | 기억할 것 |
| :--- | :--- | :--- | :--- |
| **미션 4** · `/etc/passwd`에서 `root`·`nobody`의 UID/GID 확인하기 | `tail -n 10 /etc/passwd`에 `root`·`nobody`가 안 보임 | 두 계정은 `/etc/passwd`의 더 위쪽 줄에 위치 | 끝 몇 줄에 없으면 `grep 계정 /etc/passwd`로 바로 찾는다 |
| **미션 4** · `/etc/passwd`에서 `root` 계정 줄 찾기 (`grep root /etc/passwd`) | `gerp` 오타 후 `apt install \| grep root /etc/passwd` 입력 시 우연히 결과 출력 (`apy` 오타도 발생) | 에러 안내의 `apt install` 문구까지 같이 입력됐고, `grep`에 파일명을 직접 넘겨 앞 파이프(`\|`)가 무시됨 | 불필요한 앞 명령 없이 `grep root /etc/passwd`처럼 단독 입력 |
| **미션 4** · `perm_lab`과 하위 전체(`sub/run.sh`)의 소유 그룹을 `ubuntu`로 한꺼번에 바꾸기 | `chgrp -R py perm_lab` · `chgrp -R ubuntu perm_lab` · `chgrp -R ubuntn .` 에러 (`invalid group` / `No such file or directory`) | 없는 그룹명·오타(`py`, `ubuntn`)와 이미 `~/perm_lab` 안인데 `perm_lab`을 다시 지정 | 그룹명 철자를 확인하고 현재 폴더 안에서는 `.`으로 지정 (`chgrp -R ubuntu .`) |
| **미션 4** · `nobody` 소유 파일까지 지워지도록 `perm_lab` 정리하기 | `rm -r .`(`refusing to remove '.'`) / `rm -r perm_lab` 실패 및 `nobody` 소유 파일 삭제 예측 교정 | 현재 폴더 내부에서는 자기 자신을 지울 수 없고, 파일 삭제는 부모 폴더 쓰기 권한 + `root` 권한으로 결정됨 | `pwd`로 위치 확인 → `cd ~`로 나온 뒤 `rm -r perm_lab` |

#### 5. 오늘의 한 줄 정리

> 하위 폴더까지 바꾸려면 `-R`을 붙이고, 소유자(`chown`)·그룹(`chgrp`)은 따로 움직이며, 파일 삭제는 부모 폴더 권한과 `root` 지위로 결정된다.

---

### 2026-12-18 — 🐧 유랑인 6강 2회차 복습 · 소유권과 허가권 통합 미션 (sec_lab)

- **강의 출처:** [유랑인 - 리눅스 기초 강의 06 | 소유권과 허가권 이해하기 | 파일과 폴더 접근 권한 이해하기](https://www.youtube.com/watch?v=Ra2h4U1fjxA)
- **실습 환경:** Killercoda Ubuntu 24.04 Playground (`root` 계정, `~/sec_lab`)
- **핵심 목표:** 8진수/기호 `chmod` 교차 검증, 재귀(`-R`) 적용 범위 확인, `chown`/`chgrp` 분리 변경, `root` 권한 우회 특성 및 `Permission denied` 점검 순서 체득
- **진행 범위:** 06강 2회차 복습 — 통합 미션 1~4 완료 (복습 2회 원칙 적용 완료)

#### 1. 핵심 개념 요약

- **실무 권한 숫자 패턴:** 설정 파일은 `644`(`-rw-r--r--`), 실행 스크립트는 `750`(`-rwxr-x---`), 비밀 키는 `600`(`-rw-------`). "누가 읽고, 누가 쓰고, 누가 실행하는가"를 세 자리 숫자로 바로 잡는 것이 기본형이다.
- **숫자 ↔ 기호 교차 검증:** `chmod o-r`(그 외 읽기 제거) · `chmod o+x`(그 외 실행 추가)처럼 **대상 글자(`u`/`g`/`o`)를 반드시 명시**해 한 칸씩 수정할 수 있다. 숫자로 바꾼 뒤 기호로 검증하거나, 기호로 바꾼 결과를 다시 숫자로 역산해 예측과 맞춰 보는 식으로 교차 확인한다. (예: `640` → `u+x` · `g-r` → `700`)
- **`root`의 권한 우회:** 소유자만 읽기(`400`)인 파일도 `root`는 `echo "test" > config.env`로 덮어쓰기가 된다. 일반 계정과 달리 `rwx` 권한 검사와 소유권 제한을 대부분 우회하기 때문이다.
- **`-R`의 적용 범위:** `chmod -R g+w logs` · `chgrp -R daemon logs`는 폴더 자체뿐 아니라 하위 파일(`logs/a.log`)까지 한 번에 바꾼다. `-R`을 빼면 폴더 한 겹만 바뀐다.
- **소유자와 그룹은 분리 변경:** `chown ubuntu secret.key` + `chgrp daemon secret.key`로 소유자(사용자, UID)와 그룹(GID)을 각각 따로 바꾼다. `/etc/passwd`에서 `ubuntu`는 `1000:1000`, `daemon`은 `1:1` 확인.
- **`Permission denied` 점검 순서 4단계:** ① 누구로 접속했나(계정·소속 그룹) → ② 파일의 소유자/그룹 일치 여부 → ③ 해당 칸(`u`/`g`/`o`)에 `rwx` 권한이 있나 → ④ 그 파일이 든 상위 디렉터리 권한.

#### 2. 새로운 명령어 (실무 권한 패턴만 추가)

| 분류 | 명령어 / 패턴 | 설명 및 주요 옵션 | 사용 예시 |
| :--- | :--- | :--- | :--- |
| **설정 파일 패턴** | `chmod 644` | 소유자 `rw-`, 그룹·그 외 `r--` — 설정 파일 기본값 | `chmod 644 app.conf` |
| **실행 스크립트 패턴** | `chmod 750` | 소유자 `rwx`, 그룹 `r-x`, 그 외 없음 — 배포 스크립트 | `chmod 750 deploy.sh` |
| **비밀 키 패턴** | `chmod 600` | 소유자만 `rw-`, 그룹·그 외 접근 불가 | `chmod 600 secret.key` |
| **부분 기호 수정** | `chmod o-r` / `o+x` / `g+w` | 대상 글자(`u`/`g`/`o`)를 명시해 한 칸만 빼거나 더함 | `chmod o-r app.conf`<br>`chmod o+x deploy.sh` |
| **한 명령 다중 수정** | `chmod u+x,g-r [파일]` | 쉼표로 여러 기호 수정을 한 번에 적용 | `chmod u+x,g-r app.sh` |
| **하위 일괄 그룹 쓰기** | `chmod -R g+w [폴더]` | 폴더와 하위 파일 전체에 그룹 쓰기 추가 | `chmod -R g+w logs` |

> `chmod [숫자]` · `chmod [기호]` · `chmod -R` · `./[스크립트]` · `chown` · `chgrp` · `chgrp -R` · `grep [계정] /etc/passwd` · `rm -r` · `ls -al` 등은 12-17 · 12-18 1회차 표 참고

#### 3. 실습 진행 내역 및 결과

**미션 1 (실무 권한 설정 · 숫자 표기) — 완료**
- `app.conf`: `644` → `-rw-r--r--` (소유자 `rw-`, 그룹·그 외 `r--`)
- `deploy.sh`(실습 중 `depoly.sh`로 오타 입력): `750` → `-rwxr-x---` (소유자 `rwx`, 그룹 `r-x`, 그 외 없음). `echo 'echo "hi"'` 작성 후 `./depoly.sh` 실행 → `hi` 출력 확인
- `secret.key`: `600` → `-rw-------` (소유자만 `rw-`)
- `ls -al` 상세 목록으로 세 파일의 9칸이 의도대로인지 한 줄씩 확인

**미션 2 (숫자와 기호 교차 검증 & 덮어쓰기 테스트) — 완료**
- 기호 수정: `chmod o-r app.conf` → `-rw-r-----` / `chmod o+x depoly.sh` → `-rwxr-x--x`
- 역산 검증: `app.sh`를 `640`으로 맞춘 뒤 소유자에게 실행 추가(`u+x`)·그룹 읽기 제거(`g-r`)를 한 명령으로 적용 → 치기 전에 예측한 `700`(`-rwx------`)과 일치 확인
- `root` 덮어쓰기 검증: `config.env`를 `400`(`-r--------`)으로 둔 뒤 `echo "test" > config.env` 실행 → `test` 기록됨. 일반 계정과 달리 `root`는 `rwx` 권한·소유권 제한을 우회

**미션 3 (하위 일괄 적용 및 소유권 분리) — 완료**
- `logs/a.log`, `logs/b.log` 생성 후 `chmod -R g+w logs` → `logs`와 하위 파일까지 그룹 쓰기(`w`) 반영 확인
- `/etc/passwd` 확인: `ubuntu` = `1000:1000`, `daemon` = `1:1`
- `chown ubuntu secret.key` + `chgrp daemon secret.key` → 소유자(`ubuntu`)·그룹(`daemon`)이 각각 따로 바뀜 확인
- `chgrp -R daemon logs` → `logs`와 `logs/a.log`의 소유 그룹이 일괄 `daemon`으로 바뀜 확인

**미션 4 (정리 및 장애 추적 순서) — 완료**
- `cd ~` → `rm -r sec_lab` → `ls -al`로 잔여 흔적 없음 확인
- `Permission denied` 점검 순서: ① 계정·소속 그룹 확인 → ② 파일 소유자/그룹 일치 여부 → ③ 해당 칸(`u`/`g`/`o`) `rwx` 권한 → ④ 상위 디렉터리 권한
- `root`에서 에러가 덜 보인 이유: 최고 관리자 권한으로 일반 권한 검사·소유권 제한을 대부분 우회하기 때문

#### 4. 트러블슈팅

| 문제 | 겪은 일 | 원인 | 기억할 것 |
| :--- | :--- | :--- | :--- |
| **미션 1** · `app.conf`를 소유자 `rw-`, 그룹·그 외 `r--`(`644`)로 설정하기 | `chmod 622 app.conf` 오입력 → 그룹·기타에 `w`가 들어가고 이어 `611`로 꼬임 | 숫자 한 자리를 잘못 쳐 그룹·그 외에 쓰기 권한이 열림 | `chmod 644 app.conf`로 재설정 복구 — 변경 직후 `ls -al` 9칸으로 의도한 값인지 바로 확인 |
| **미션 1** · `deploy.sh`(`750`)에 `echo` 한 줄을 넣고 `./deploy.sh`로 직접 실행해 `hi` 확인하기 | `./depoly.sh: line 1: hi: command not found` | `echo "hi" > depoly.sh`로 파일에 `echo` 명령어가 빠지고 `hi`만 들어감 | `echo 'echo "hi"' > depoly.sh`로 수정, 오타 잔여 파일 `depoiy.sh` 삭제 — 스크립트에는 실행할 명령어 전체를 넣는다 |
| **미션 2** · `config.env`를 `400`으로 둔 뒤 `root`가 덮어쓰기 되는지 확인하기 | `chmod: missing operand after '400'` (`chmod 400 > config.env`) | `>` 리다이렉션이 뒤의 `config.env`를 가로채 파일 인자가 비어 권한 미변경 | `chmod 400 config.env`로 분리 실행 — `>` 앞에는 명령어 인자를 다 써야 한다 |
| **미션 3** · `logs/a.log`, `logs/b.log`를 만들고 `logs` 하위 전체에 그룹 쓰기 권한 주기 · `/etc/passwd`에서 `ubuntu`·`daemon` UID/GID 확인하기 | `logs` 외부에 파일 생성(`touch ./logs a.log b.log`) / `grep` 앞 파이프라인 `apt` 경고 | `touch`는 파일만 만들 뿐 폴더로 옮기지 않아 `sec_lab` 직하위에 `a.log`·`b.log` 생성 / `grep` 앞 파이프라인 명령이 `apt` 경고 출력 | 외부 `a.log`, `b.log` 삭제 후 `logs/` 내부로 이동, `/etc/passwd` 조회는 `grep` 단독 사용(`grep ubuntu /etc/passwd`)으로 정리 |

#### 5. 오늘의 한 줄 정리

> 권한은 숫자(`644`·`750`·`600`)로 잡고 기호(`o-r`, `g+w`)로 한 칸씩 교차 검증하며, `Permission denied`는 계정 → 소유자/그룹 → 권한 칸 → 상위 폴더 순으로 쫓는다.

#### 6. 다음 심화 메모

- [x] 일반 계정 전환(`su`/`sudo`) 상태에서 `Permission denied`를 직접 띄운 로그 한 줄 추가 — `root`에서는 보이지 않는 권한 거부를 눈으로 확인하면 06강 2회차 기록의 완성도가 한 단계 더 올라간다.
- [x] 06강 복습 2회 원칙 적용 완료 (1회차 12-17~12-18 → 2회차 12-18 통합 미션)

---

### 2026-12-20 — 🐧 유랑인 6강 심화 실습 (권한 연산자 · `root` 우회 · `su -` 전환 · 상위 폴더 차단)

- **강의 출처:** [유랑인 - 리눅스 기초 강의 06 | 소유권과 허가권 이해하기 | 파일과 폴더 접근 권한 이해하기](https://www.youtube.com/watch?v=Ra2h4U1fjxA)
- **실습 환경:** Killercoda Ubuntu 24.04 Playground (`root` 계정, `~/perm_r2`)
- **진행 범위:** 06강 심화 실습 — 미션 1~4 + 히든미션 완료

#### 1. 핵심 개념 요약

- **권한 연산자:** `+`/`-`는 기존 권한을 유지한 채 증감(여러 변경은 쉼표 `,`로 조합), `=`는 기존 권한을 무시하고 지정한 집합으로 덮어쓰기 (`u-w,u+x` ≡ `u=rx`).
- **`root` 권한 특성:** 일반 권한 검사를 우회해 `r`/`w`는 막혀도 읽고 쓰기가 되지만, `x`(실행)는 파일 비트 상태에 따라 실행 여부나 동작이 달라질 수 있음.
- **계정 전환과 경로(`su -`):** `su - ubuntu`처럼 로그인 셸 옵션으로 전환하면 `~`가 `/root`에서 `/home/ubuntu`로 바뀌어 상대/홈 기준 경로가 어긋날 수 있음.
- **상위 폴더 권한(히든미션):** `note.txt`를 `444`로 열어 두어도 `ubuntu`가 `/root/perm_r2/note.txt`를 읽을 때 `Permission denied`가 뜨는 이유는 상위 디렉터리(`/root` `drwx------`)에 진입(`x`) 권한이 없기 때문.
- **소유권 변경 구분:**
  - `chgrp -R daemon ./` : 현재 디렉터리 기준 하위 파일·폴더(`sub/sub_run.sh` 포함)까지 소유 그룹을 일괄 변경.
  - `chown nobody note.txt` : 기존 그룹(`daemon`)은 유지한 채 소유자만 `nobody`로 변경.
- **UID/GID 확인:** `root`(0:0, `/bin/bash`), `nobody`(65534:65534, `/usr/sbin/nologin`) — 시스템/서비스 계정 특성 확인.
- **`Permission denied` 점검 루틴:** 접속 계정 확인 → 파일 소유자·그룹 확인 → 9칸 `rwx` 권한 비트 확인 → 상위 디렉터리 통과(`x`) 권한 확인.

#### 2. 새로운 명령어

| 분류 | 명령어 | 설명 및 주요 옵션 | 사용 예시 |
| :--- | :--- | :--- | :--- |
| **여러 권한 조합 변경** | `chmod u-w,u+x [파일]` | 쉼표(`,`)로 여러 변경을 한 번에 조합 — 기존 권한을 유지한 채 증감 | `chmod u-w,u+x note.txt` |
| **권한 덮어쓰기** | `chmod u=rx [파일]` | `=`는 기존 권한을 무시하고 지정한 집합으로 덮어씀 (`u-w,u+x` ≡ `u=rx`) | `chmod u=rx note.txt` |
| **계정 전환 (로그인 셸)** | `su - [계정]` | `-` 옵션으로 로그인 셸 전환 — 환경과 홈(`~`)도 그 계정 기준으로 바뀜 | `su - ubuntu` |
| **현재 위치 기준 하위 그룹 변경** | `chgrp -R [그룹] ./` | 현재 디렉터리(`./`) 기준 하위 파일·폴더까지 그룹을 일괄 변경 | `chgrp -R daemon ./` |
| **소유자만 변경** | `chown [소유자] [파일]` | 기존 그룹은 유지한 채 소유자만 변경 | `chown nobody note.txt` |

> 중복되는 `chmod` · `chown` · `chgrp` · `chgrp -R` · `grep [계정] /etc/passwd` · `rm -r` · `ls -al` 등은 12-17 · 12-18 1·2회차 표 참고

#### 3. 미션별 진행 요약

**미션 1~2 (`perm_r2` 구성 및 `root` 우회) — 완료**
- `note.txt` `000` 상태에서 읽기/덮어쓰기 확인.
- 중간에 `chomd` 오타와 `u-rx`로 권한이 비었던 건 `chmod`·`u+r`/`u+x`로 복구.
- `cd ~` 후 `>` 테스트를 하면서 `/root/note.txt`가 따로 생긴 점은 확인·정리.

**미션 3 & 히든미션 (`ubuntu` 전환/차단) — 완료**
- `uduntu` 오타 수정 후 `su - ubuntu` 전환 성공.
- `/tmp/note_t.txt`(`600`) 차단 확인 후 `444`로 풀었을 땐 읽혔고, `/root/perm_r2/note.txt`(`444`)로 상위 폴더 차단까지 재현 완료.

**미션 4 (일괄 변경·소유자 분리·정리) — 완료**
- `perm_r2` 안에서 `chgrp -R daemon perm_r2`가 실패한 건 현재 경로 기준 `./`로 수정해 통과.
- `rm -rf perm_r2`, `rm -f /tmp/note_t.txt` 후 `ls -al ~` 및 `ls -al /tmp`로 잔재 확인 완료.

#### 4. 트러블슈팅

| 문제 | 겪은 일 | 원인 · 해결 · 기억할 것 |
| :--- | :--- | :--- |
| **미션 1~2** · `perm_r2`에서 `note.txt`를 `000`으로 두고 읽기·덮어쓰기 확인하기 | `chomd` 오타, `u-rx`로 권한이 비어 버림 | `chmod`·`u+r`/`u+x`로 복구 |
| **미션 1~2** · `cd ~`로 옮긴 뒤 `>` 테스트하기 | `/root/note.txt`가 따로 생김 | 홈에서 만든 파일은 확인 후 정리 |
| **미션 3 & 히든미션** · `su - ubuntu`로 일반 계정 전환하고 `/tmp/note_t.txt`·`/root/perm_r2/note.txt` 차단 확인하기 | `uduntu` 오타로 전환이 한 번 실패 | 계정 이름을 확인하고 `su - ubuntu`로 다시 입력 |
| **미션 4** · `perm_r2`와 하위 파일의 그룹을 `daemon`으로 일괄 변경하기 | `chgrp -R daemon perm_r2`가 실패 (이미 `perm_r2` 안) | 현재 경로 기준 `./`로 지정 (`chgrp -R daemon ./`) |
| **미션 1~2** · 권한 여러 개를 한 번에 바꾸기 (`u-w,u+x` ≡ `u=rx`) | `chmod u+rx \| u-w`처럼 파이프로 쓰기 쉬움 | 파이프가 아니라 쉼표(`,`)로 조합 (`chmod u-w,u+x note.txt`) |
| **미션 3** · `su - ubuntu` 전환 뒤 경로 확인하기 | `~`가 `/root`에서 `/home/ubuntu`로 바뀜 | `su -` 후엔 `~` 변경을 의식해 절대경로로 대조 |
| **미션 4** · `perm_r2` 내부 파일·폴더를 대상으로 지정하기 | 경로를 다시 적으면 못 찾음 | 내부 대상 지정 시엔 `./` 사용 |

#### 5. 오늘의 한 줄 정리

> `+`/`-`는 기존 권한을 유지한 채 증감하고 `=`는 덮어쓰며, `Permission denied`는 계정 → 소유자·그룹 → 9칸 `rwx` 비트 → 상위 디렉터리 통과(`x`) 권한 순으로 확인한다.

---

> 🏠 [리눅스 README 목차로 돌아가기](../README.md)
