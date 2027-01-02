# 🧯 리눅스 에러 메시지 사전

터미널에 영어 에러가 뜨면 **여기부터** 봅니다.
영어를 다 알 필요는 없습니다. 대부분의 에러는 **맨 뒤에 붙은 짧은 영어 문구 하나**만 알아보면 원인이 잡힙니다.

- **실습 환경:** Killercoda Ubuntu 24.04 Playground (`root` 계정)
- **읽는 순서:** ① 아래 **3초 요령**으로 구조를 익히고 → ② **사전**에서 맨 뒤 문구를 찾고 → ③ **실전 예시**로 눈에 익히기

---

## 1. 영어 에러 읽는 3초 요령

### ① 대부분 이 구조다

```text
명령어: 대상: 핵심 에러 원인
```

예를 들어 이 줄은

```text
cp: cannot stat 'etc': No such file or directory
```

이렇게 세 덩어리로 쪼개서 읽습니다.

| 덩어리 | 내용 | 내가 확인할 것 |
| :--- | :--- | :--- |
| 맨 앞 `cp` | 내가 방금 친 **명령어** | 명령어를 맞게 쳤나? |
| 중간 `cannot stat 'etc'` | 문제가 생긴 **대상** | 그 파일·경로가 지금 있는 자리에 있나? |
| 맨 뒤 `No such file or directory` | **진짜 이유** | 이 문구를 아래 사전에서 찾기 |

### ② 콜론(`:`) 맨 뒤가 진짜 이유다

앞부분은 "어느 명령어가, 무엇을 하다가"이고, **마지막 콜론 뒤의 영어 문구**가 결론입니다.
그래서 에러를 만나면 앞은 흘려 읽고 **맨 뒤만 정확히 읽으면** 됩니다.

```text
mkdir: cannot create directory 'study': File exists
```

→ 맨 뒤 `File exists` = "그 이름이 이미 있다" → `ls`로 확인하고, 그래도 되면 `mkdir -p` 아니면 다른 이름으로 만든다.

### ③ 3초 안에 이 순서로 본다

1. **맨 앞 단어** = 내가 친 명령어 → 오타 없나? (`ecgo` ≠ `echo`)
2. **중간의 경로** = 파일·폴더명 → `pwd`로 지금 위치, `ls -al`로 실제 이름 확인 (리눅스는 **대소문자 구분**: `Log` ≠ `log`)
3. **맨 뒤 문구** = 원인 → 아래 사전에서 같은 문구 찾기

> 💡 에러가 **한국어로** 나와서 검색이 안 될 때는 명령어 앞에 `LANG=C`를 붙이면 영어 원문으로 보입니다.
> 예: `LANG=C ls 없는파일` → `ls: cannot access '없는파일': No such file or directory`

---

## 2. 자주 만나는 에러 사전

### 2-1. 파일 · 경로 관련

경로를 다루다 나오는 에러입니다. 대부분 **"지금 내가 어디에 있고, 그 이름이 실제로 무엇인지"** 를 확인하면 풀립니다.

| 에러 원문 | 한글 뜻 | 자주 뜨는 상황 | 바로 해볼 해결법 |
| :--- | :--- | :--- | :--- |
| `No such file or directory` | 그 파일이나 폴더가 없다 | · 경로 오타<br>· 맨 앞 `/` 때문에 루트 기준으로 찾음 (`/app` vs `app`)<br>· 이미 `mv`로 옮긴 파일을 원래 자리에서 찾음<br>· 대소문자가 다름 (`Log` vs `log`) | `pwd`로 현재 위치 확인 → `ls -al`로 실제 이름 확인 → 맨 앞 `/`가 필요한지 보기 → **Tab 자동완성**으로 경로 입력 |
| `Is a directory` | 그건 폴더라서 이 작업은 못 한다 | · 폴더에 `cat`을 하거나 `>`로 내용을 쓰려고 함<br>· `-r` 없이 `rm 폴더` 실행 | `ls 폴더`로 안을 확인 → 내용 보기는 `cat 폴더/*` → 삭제는 `rm -r 폴더` |
| `Not a directory` | 그건 폴더가 아니라 파일이다 | · 파일에 `cd` 시도 (`cd abc`)<br>· 파일 이름 뒤에 `/`를 붙여 더 들어가려 함 (`a.txt/b`)<br>· 없는 이름에 `/`를 붙여 복사 (`cp a ../nodir/`) | `ls -l`로 맨 앞 글자 확인 (`d`=폴더, `-`=파일) → `cd`는 폴더에만 → 목적지 폴더는 `mkdir`로 먼저 만들기 |
| `File exists` | 그 이름이 이미 있다 | · 이미 있는 이름으로 `mkdir`<br>· `ln -s`로 같은 이름의 링크를 또 만들려 함 | `ls`로 먼저 확인 → 있어도 괜찮으면 `mkdir -p` (있으면 넘어감) → 아니면 다른 이름 사용 |
| `Directory not empty` | 폴더가 비어 있지 않다 | · 내용이 있는 폴더에 `rmdir` | `rmdir`은 **빈 폴더 전용** → `rm -r 폴더` (지우기 전 `pwd`·`ls`로 위치와 대상 확인) |

### 2-2. 권한 관련

"내 계정에 그럴 권한이 없다"는 뜻입니다. `ls -l`로 누가 소유자인지 보는 습관이 제일 중요합니다.

| 에러 원문 | 한글 뜻 | 자주 뜨는 상황 | 바로 해볼 해결법 |
| :--- | :--- | :--- | :--- |
| `Permission denied` | 권한이 없어서 거부됐다 | · `root` 소유 파일을 일반 계정으로 수정·삭제<br>· 실행 권한 없는 스크립트를 `./script.sh`로 실행<br>· 일반 계정에서 `/etc` 아래 파일 작업 | `ls -l`로 **소유자·권한** 확인 → 관리자 권한이 필요하면 `sudo 명령어` → 스크립트면 `chmod +x 파일`<br>※ `root` 계정(프롬프트가 `root@…`)에서는 거의 안 뜬다 |
| `Operation not permitted` | 권한을 올려도(`sudo`를 써도) 안 되는 작업이다 | · `chattr +i`로 잠근(변경 불가) 파일을 고치거나 지우려 함<br>· 커널·시스템 수준 설정을 바꾸려 함<br>· 컨테이너에서 막힌 기능 사용 | `lsattr 파일`로 `i` 표시 확인 → `sudo chattr -i 파일`로 잠금 해제 후 작업 → 그래도 안 되면 그 환경이 지원하지 않는 기능이니 방법을 바꾼다 |
| `Read-only file system` | 이 파일 시스템은 읽기 전용이라 쓰기를 못 한다 | · 디스크 오류로 시스템이 안전을 위해 `ro`로 다시 마운트<br>· ISO·squashfs 같은 읽기 전용 이미지 안<br>· 쓰기 잠금된 USB·메모리 | `mount \| grep " / "`로 `ro`인지 확인 → 저장은 쓰기 가능한 경로(`~`)로 → 디스크 오류라면 `dmesg`로 원인 확인이 먼저, `mount -o remount,rw /`는 원인을 고친 뒤에 |

### 2-3. 명령어 · 실행 관련

"내가 친 명령어 자체가 틀렸다"는 뜻입니다. 이건 **오타나 옵션 실수**가 대부분이라 제일 빨리 고칠 수 있습니다.

| 에러 원문 | 한글 뜻 | 자주 뜨는 상황 | 바로 해볼 해결법 |
| :--- | :--- | :--- | :--- |
| `command not found` | 그런 명령어가 없다 | · 오타 (`ecgo`, `mir`)<br>· 설치하지 않은 프로그램<br>· 현재 폴더의 실행 파일을 `./` 없이 침<br>· 한글 입력 상태로 명령어를 침 | 오타 확인 (`did you mean …` 힌트가 나오면 그대로 쓰기) → `apt install 패키지` → 현재 폴더 파일은 `./script.sh` → 계속 안 되면 `echo $PATH` |
| `invalid option` | 그 명령어에 그런 옵션은 없다 | · `ls -tree` → `ls: invalid option -- 'e'` (`tree`는 `ls`의 옵션이 아니라 독립 명령어)<br>· `rmdir -r` (`rmdir`에 `-r`은 없음)<br>· `ls -/etc2`처럼 `-` 뒤에 경로가 붙음 | 옵션 글자를 하나씩 확인 → `명령어 --help`나 `man 명령어`로 옵션 확인 → `-`와 경로 사이는 **띄어쓰기** |
| `missing operand` | 필요한 재료(인자)가 빠졌다 | · `cp abc`만 입력 → `missing destination file operand`<br>· `mv study`만 입력<br>· 재료가 두 개 필요한 명령어에 하나만 줌 | `cp 원본 목적지`, `mv 원본 목적지`처럼 **두 인자**를 채운다 (여러 개일 때는 맨 마지막이 목적지) |

### 2-4. 패키지(`apt`) 관련

Ubuntu 패키지 관리에서 자주 나오는 세 가지입니다.

| 에러 원문 | 한글 뜻 | 자주 뜨는 상황 | 바로 해볼 해결법 |
| :--- | :--- | :--- | :--- |
| `Unable to locate package` | 그 이름의 패키지를 못 찾겠다 | · 패키지명 오타 (`apt install treee`)<br>· `apt update`를 안 해서 목록이 오래됨<br>· 기본 저장소에 없는 패키지(별도 저장소 필요) | `sudo apt update` 먼저 → 이름을 소문자로 정확히 확인 → `apt search 키워드`로 실제 이름 찾기 → 그래도 없으면 저장소 추가가 필요한 패키지 |
| `Could not get lock`<br>(`Unable to acquire the dpkg frontend lock`) | 다른 작업이 이미 `apt`/`dpkg`를 쓰고 있어 잠금을 못 잡았다 | · 다른 터미널에서 설치가 진행 중<br>· 자동 업데이트(`unattended-upgrades`)가 도는 중<br>· 이전 작업이 비정상 종료돼 잠금 파일이 남음 | **먼저 기다린다**(자동 업데이트는 몇 분이면 끝) → `ps aux \| grep -E "apt\|dpkg"`로 실제 작업 확인 → 정말 아무 작업도 없을 때만 `sudo rm /var/lib/dpkg/lock*` 후 `sudo dpkg --configure -a`<br>⚠️ 잠금 파일을 습관적으로 지우면 패키지 DB가 깨질 수 있다 |
| `Hash Sum mismatch` | 내려받은 파일이 원본과 체크섬이 안 맞는다 (다운로드가 깨졌다) | · 네트워크가 불안정<br>· 미러 서버 캐시가 오래됨<br>· 프록시가 파일을 바꿔 놓음 | `sudo apt clean` → `sudo apt update` → 다시 설치 → 계속되면 다른 미러 사용 · 네트워크 확인 · `sudo rm -rf /var/lib/apt/lists/*` 후 `apt update` |

### 2-5. 프로세스 · 네트워크 · 디스크 관련

서비스나 서버를 다루기 시작하면 만나는 에러입니다. **"지금 뭐가 돌고 있고, 뭐가 꽉 찼나"** 를 보는 명령으로 원인이 바로 보입니다.

| 에러 원문 | 한글 뜻 | 자주 뜨는 상황 | 바로 해볼 해결법 |
| :--- | :--- | :--- | :--- |
| `Connection refused` | 연결은 갔는데 그쪽이 받아 주지 않는다 (그 포트에서 듣고 있는 게 없다) | · 서비스가 꺼져 있음<br>· 포트 번호가 다름 (`8080` vs `80`)<br>· `127.0.0.1`에 띄웠는데 다른 주소로 접속<br>· 방화벽이 거부 | `ss -tulnp \| grep :포트`로 듣고 있는지 확인 → `systemctl status 서비스`로 상태 보기 → 주소·포트 다시 확인 (내 PC 안이면 `localhost`) |
| `Temporary failure in name resolution` | 도메인 이름을 IP로 바꾸지 못했다 (DNS 문제) | · 인터넷 자체가 끊김<br>· DNS 서버 설정이 잘못됨<br>· `/etc/resolv.conf`가 비어 있음<br>· VPN·프록시 문제 | `ping 8.8.8.8`로 인터넷 확인 → **IP는 되고 이름만 안 되면 DNS 문제** → `cat /etc/resolv.conf` 확인 → `nameserver 8.8.8.8` 지정 또는 네트워크 재연결 |
| `No space left on device` | 디스크에 공간이 없다 | · 로그·캐시가 쌓여 꽉 참<br>· `/var`나 `/tmp`처럼 작은 파티션만 꽉 참<br>· 파일 개수(inode) 한도 초과<br>· 실습 이미지의 용량 제한 | `df -h`로 **어느 파티션**이 꽉 찼는지 → `du -sh *`로 큰 폴더 찾기 → `journalctl --vacuum-size=100M`, `sudo apt clean`으로 정리 → 용량은 남았는데 안 되면 `df -i`(inode) 확인 |
| `Address already in use` | 그 포트를 이미 다른 프로그램이 쓰고 있다 | · 같은 서비스를 두 번 실행<br>· 이전 프로세스가 안 죽고 남아 있음<br>· 다른 프로그램이 그 포트를 사용 중 | `ss -tulnp \| grep :포트`로 **PID(범인)** 확인 → 정말 그 프로그램이 맞는지 보고 `kill PID` → 아니면 설정에서 포트 변경 |

---

## 3. 실전 읽기 예시 (내가 실제로 만난 것)

에러를 쪼개 읽는 연습입니다. 왼쪽 줄을 보고 **맨 뒤 문구**로 원인을 찾는 습관을 들입니다.

| 실제로 나온 줄 | 쪼개서 읽기 | 그때 해결 |
| :--- | :--- | :--- |
| `cp: missing destination file operand after 'abc'` | 명령어 `cp` / 대상 `abc` / 이유 **재료가 빠짐** | `cp abc copy_abc`처럼 목적지까지 입력 |
| `bash: cd: abc: Not a directory` | 명령어 `cd` / 대상 `abc` / 이유 **폴더가 아님** | `abc`가 파일이라 `cd` 불가 → 폴더 이름을 다시 확인 |
| `rmdir: failed to remove 'Log': Directory not empty` | 명령어 `rmdir` / 대상 `Log` / 이유 **폴더가 안 비었음** | `rm -r Log`로 통째로 삭제 |
| `ls: invalid option -- 'e'` | 명령어 `ls` / 옵션 글자 `e` / 이유 **그런 옵션 없음** | `-tree`를 붙인 게 원인 → `tree conf_bak`처럼 독립 명령어로 실행 |
| `ecgo: command not found` | 명령어 `ecgo` / 이유 **그런 명령어 없음** | `echo` 오타 → 에러의 "did you mean" 확인 후 다시 입력 |
| `ls: cannot access '/app/logs': No such file or directory` | 명령어 `ls` / 대상 `/app/logs` / 이유 **없음** | 맨 앞 `/`가 루트 기준이 된 것 → 실제 위치 `/root/app/logs`로 수정 |
| `E: Unable to locate package ngnix` | 명령어 `apt` / 패키지 이름 `ngnix` / 이유 **패키지를 못 찾음** | `nginx` 오타 → `apt install nginx`로 이름을 바로잡아 설치 |
| `rm: cannot remove 'lcs1,': No such file or directory` | 명령어 `rm` / 대상 `lcs1,` / 이유 **그런 파일 없음** | `lsc1` 오타에 쉼표(`,`)가 파일명 일부로 붙음 → `ls`로 실제 생긴 이름을 확인 |

---

## 4. 에러 났을 때 제일 먼저 치는 5개

무슨 에러인지 몰라도, 이 5개만 쳐 보면 원인의 절반은 눈에 보입니다.

| 명령 | 보는 것 |
| :--- | :--- |
| `pwd` | 지금 내가 어디에 있나 (경로 에러의 절반은 여기서 풀린다) |
| `ls -l` | 파일이 실제로 있나, 폴더(`d`)인가 파일(`-`)인가, 권한은 누구 것인가 |
| `df -h` | 디스크가 꽉 찼나 (`No space left`일 때) |
| `ss -tulnp` | 어떤 포트를 누가 쓰고 있나 (`Connection refused`·`Address already in use`일 때) |
| `systemctl status 서비스` | 서비스가 살아 있나 (`Connection refused`일 때) |

---

## 5. 오늘의 한 줄 정리

> 영어 에러는 **`명령어: 대상: 진짜 이유`** 구조다. 앞은 흘려 읽고 **마지막 콜론 뒤 문구**만 사전에서 찾으면 된다.

<!-- 새 에러를 만나면 해당 분류 표에 한 줄씩 추가합니다. -->
