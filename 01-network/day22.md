# Day 22 · SSH 원리 · 공개키 인증과 포트포워딩(터널링) (2026-12-26)

**한 줄 요약:** **SSH(TCP 22)** 는 아이디·비밀번호가 그대로 보이던 구식 **Telnet(TCP 23, 평문)** 을 대체한 **암호화 원격 접속 표준**으로, 연결 첫머리에 **키 교환(ECDH, 최신 OpenSSH는 양자내성 하이브리드 `mlkem768x25519-sha256`)** 으로 **세션키(대칭키)** 를 합의하고, **서버는 호스트 키 서명**으로 자기 신원을 증명(`known_hosts`에 기억), **사용자는 공개키 인증**으로 로그인합니다 — 서버의 **`~/.ssh/authorized_keys`에는 공개키(자물쇠)**, 내 PC의 **`~/.ssh/id_ed25519`에는 개인키(열쇠)** 가 있고, **개인키는 절대 네트워크로 나가지 않습니다**(챌린지-응답 서명만 검증).
**`ssh -L`(로컬 포트포워딩)** 은 내 PC의 로컬 포트를 **SSH 암호화 채널**을 통해 서버 너머 **내부 DB(3306)** 에 이어 주는 **비밀 통로(터널)** 이고, 운영 실무 기본기는 **`PasswordAuthentication no` · `PermitRootLogin no` · 개인키 `chmod 600` · `known_hosts` 지문 확인**, 그리고 AWS에서는 **22번 포트를 닫고 SSM Session Manager**를 쓰는 것입니다.

---

## 문제 — "키를 넣었는데 또 Permission denied" · "내부 DB를 사무실에서 봐야 해요"

- 같은 날 네 팀에서 SSH 관련 신고가 들어왔습니다.

```text
[신입 개발자]   "새 배스천 authorized_keys에 제 공개키를 붙였는데 'Permission denied (publickey)'가 떠요."
[보안팀]        "운영 서버 /var/log/auth.log에 root 비밀번호 대입 시도가 하루 수만 건입니다. 비밀번호 로그인부터 꺼야 해요."
[게임 서버 개발] "RDS(MySQL 3306)를 사무실 DBeaver로 봐야 하는데, 보안 그룹에 사무실 IP를 열자는 말이 나왔어요.
                 RDS는 퍼블릭 접근조차 막혀 있고요."
[모니터링]      "한 서버만 재부팅 뒤 접속할 때마다 'REMOTE HOST IDENTIFICATION HAS CHANGED!' 경고가 떠요."
```

- 겉으로는 다 "SSH 문제"지만 원인이 갈립니다.
  - **`Permission denied (publickey)`** → 키가 **제안되지 않았거나**(`-i`·ssh-agent·`IdentitiesOnly`) 서버가 **그 키를 거부**(`authorized_keys` 권한·홈 디렉터리 권한·`StrictModes`·`AllowUsers`·오타) → **`ssh -v`로 어느 단계에서 거부됐는지 확인**.
  - **비밀번호 대입 공격** → `PasswordAuthentication yes`가 그대로 → **공개키 인증 전환 + 비밀번호 로그인 `no`**.
  - **내부 DB 접근** → 3306을 인터넷·사무실에 열지 말고 **SSH 로컬 포트포워딩(`ssh -L`) 또는 SSM 포트 포워딩 터널**로.
  - **호스트 키 변경 경고** → 서버 재설치일 수도, **중간자(MITM)** 일 수도 있음 → **지우고 접속하지 말고 지문을 별도 경로로 대조**.

| 증상 | 먼저 하는 확인 | 원인 감각 |
|---|---|---|
| `Permission denied (publickey)` | `ssh -v` 로그(어떤 키를 제안했나), `authorized_keys` 내용·권한(600)·`.ssh`(700)·홈 디렉터리 권한(그룹/전체 쓰기 금지) | 키 미제안(agent·`-i`·`IdentitiesOnly`) 또는 서버 거부(`StrictModes`, `AllowUsers`, 키 종류 `ssh-rsa` 비활성) |
| `Permission denied (password)` / 비밀번호만 물어봄 | `sshd -T \| grep -i passwordauth`, `/etc/ssh/sshd_config`와 `sshd_config.d/*.conf`, 키 파일 600 확인 | 서버가 공개키 거부 또는 클라이언트가 키를 안 보냄 |
| `Permission denied`, 비밀번호 인증도 안 됨 | `sshd_config`의 `AllowUsers`·`AllowGroups`·`DenyUsers`, 계정 셸(`/usr/sbin/nologin`), `chage -l` 계정 만료 | 계정·권한 정책 |
| `Connection timed out` | 보안 그룹·NACL·라우팅·방화벽(Day 5), 대상 IP·포트 | **22번 포트 경로가 막힘** |
| `Connection refused` | `sshd` 서비스 상태(`systemctl status ssh`), `ss -lntp \| grep :22` | **sshd 꺼짐·다른 포트·`PermitRootLogin`과 무관(연결 단계)** |
| `REMOTE HOST IDENTIFICATION HAS CHANGED!` / `Host key verification failed` | 서버 재설치·키 재생성 여부, 지문을 콘솔·초기 스크립트 등 **별도 경로(아웃오브밴드)** 로 대조 | 호스트 키 변경(정상 재설치) 또는 **MITM** → 확인 후 `ssh-keygen -R` |
| `no matching key exchange method` / `no matching host key type` / `no mutual signature algorithm` | 양쪽 OpenSSH 버전·`ssh -vvv` 협상 목록, 서버 `KexAlgorithms`·`HostKeyAlgorithms` | **알고리즘 세대 불일치**(구형 클라이언트·`ssh-rsa` 비활성·DSA 제거) |
| `Too many authentication failures` | `ssh-add -l`(agent에 키가 많음), `~/.ssh/config` | agent가 키를 여러 개 내밀다 **`MaxAuthTries` 초과** → `IdentitiesOnly yes` + `IdentityFile` |
| `Permissions 0644 for '…id_ed25519' are too open` | 개인키 파일 권한 | **클라이언트가 개인키를 거부** → `chmod 600` |

- 오늘의 목표는 **"SSH가 무엇을 암호화하고 무엇으로 서로를 믿는지(핸드셰이크·호스트 키), 공개키 인증이 왜 개인키를 보내지 않는지(챌린지-응답 서명), `ssh -L` 터널이 어떻게 내부 DB를 밖에 열지 않고 닿게 하는지, 그리고 운영·게임 인프라에서 SSH를 어떻게 잠그는지(sshd 하드닝·known_hosts·SSM)"** 를 설명할 수 있게 되는 것입니다.

---

## SSH란 — Telnet(23, 평문)을 대체한 암호화 원격 접속 표준 (TCP 22)

- **SSH(Secure Shell)** 는 멀리 있는 서버의 **셸·명령 실행·파일 전송·터널링**을 **암호화된 하나의 연결(TCP 22)** 위에서 하는 프로토콜입니다. OSI 7계층으로는 **응용 계층**(Day 15), 전송은 **TCP 22**(Day 4).
- 그 전에 쓰던 **Telnet(TCP 23)** 은 글자 그대로 **평문**입니다. 아이디·비밀번호·입력한 명령·출력이 **패킷 안에 그대로 보입니다.**

### Telnet vs SSH — 무엇이 바뀌었나

| | **Telnet** | **SSH (SSH-2)** |
|---|---|---|
| 포트 / 전송 | **TCP 23** | **TCP 22** |
| 전송 암호화 | **없음(평문)** | **있음** — 핸드셰이크로 합의한 **세션키(대칭키)** 로 전 구간 암호화(ChaCha20-Poly1305 · AES-GCM 등) |
| 무결성(변조 탐지) | 없음 | 있음 — AEAD 태그 또는 **EtM(Encrypt-then-MAC)** |
| 사용자 인증 | 비밀번호(평문 전송) | **공개키 인증**(기본·권장), 비밀번호, 키보드-인터랙티브(MFA) 등 |
| 서버 신원 확인 | 없음(누가 응답해도 모름) | **호스트 키 + `known_hosts` 지문**(또는 SSH CA 호스트 인증서) |
| MITM·도청 | 그대로 노출 | 세션키 합의 + 호스트 키 서명으로 차단 |
| 파일 전송 | 별도 FTP 등 | **SFTP·SCP**(SSH 위), `rsync -e ssh` |
| 터널링 | 없음 | **포트 포워딩(`-L`·`-R`·`-D`)**, **`ProxyJump`** |
| 오늘의 용도 | 구형 장비·라우터 콘솔, "포트 열렸나" 확인용 클라이언트 | 서버 운영의 **표준**: 관리 접속, 배포(Git·rsync), DB 터널, Ansible·클라우드 접속 |

- **평문이라는 게 왜 치명적인가** — 내 PC와 서버 사이에는 스위치·라우터·ISP·Wi-Fi 공유기·프록시 등 **여러 구간**이 있고, 그중 어느 한 곳(또는 같은 Wi-Fi의 다른 사람)이 패킷을 보면 **비밀번호가 그대로 보이고**, 중간에서 명령을 바꿔 끼울 수도 있습니다. 게다가 사람은 비밀번호를 재사용하므로, 한 번 새면 **다른 서비스까지** 열립니다(Day 20의 "평문·재사용" 문제).
- **SSH의 구조(RFC 4251~4254, SSH-2)** — 한 연결 위에 **세 개의 층**이 겹칩니다.

| 계층 | 이름 | 하는 일 | 관련 RFC |
|---|---|---|---|
| 1 | **전송 계층(Transport)** | **키 교환·세션키 암호화·무결성**, **서버 호스트 키 인증** | RFC 4253 |
| 2 | **인증 계층(User Authentication)** | **사용자 인증**(publickey / password / keyboard-interactive …) | RFC 4252 |
| 3 | **연결 계층(Connection)** | 인증 후 **채널(channel)** 을 여러 개 열어 셸·명령·SFTP·**포트 포워딩**을 같은 연결에 다중화 | RFC 4254 |

```text
┌─────────────────────────────────────────────────────────────┐
│ 연결 계층 (channel)   session(셸·exec·sftp) │ direct-tcpip(ssh -L) │ forwarded-tcpip(ssh -R) │
├─────────────────────────────────────────────────────────────┤
│ 인증 계층            publickey 서명 검증 │ password │ keyboard-interactive(MFA) │
├─────────────────────────────────────────────────────────────┤
│ 전송 계층            세션키 암호화(ChaCha20-Poly1305 / AES-GCM) · 무결성 · 호스트 키 신원 · 재키교환(rekey) │
├─────────────────────────────────────────────────────────────┤
│ TCP 22 → IP (Day 4·15·16)                                    │
└─────────────────────────────────────────────────────────────┘
```

- **SSH-1은 폐기**됐고 **SSH-2**가 표준입니다(우리가 쓰는 `SSH-2.0-OpenSSH_…`). 대표 구현은 **OpenSSH**(OpenBSD), 임베디드·IoT에는 Dropbear, 상용 제품은 Tectia 등이 있습니다. 오늘 노트의 명령·설정 이름은 전부 **OpenSSH 기준**입니다.
- **포트 번호를 22에서 다른 번호로 바꾸는 것**은 보안 대책이 아니라 **로그 소음 줄이기**입니다. 스캐너는 전체 포트를 훑고, 진짜 방어는 **공개키 인증 + 비밀번호 로그인 차단 + 방화벽·보안 그룹(필요한 곳에서만) + MFA·CA 인증서·SSM** 입니다.

---

## SSH 핸드셰이크 큰 흐름 — "인사 → 키 교환 → 세션키 전환 → 로그인 → 채널"

- `ssh user@host` 한 줄 뒤에 실제로는 **TCP 연결 → 버전 교환 → 알고리즘 협상 → 키 교환 + 호스트 키 서명 → NEWKEYS → 사용자 인증 → 채널** 순서로 진행됩니다. **Day 16(TCP) → Day 20(비대칭·대칭·해시) → Day 21(체인 대신 `known_hosts`)의 재료**가 전부 여기서 다시 나옵니다.

```text
[클라이언트 ssh]                                                   [서버 sshd :22]
   │ ① TCP 3-Way Handshake (SYN → SYN/ACK → ACK)  — Day 16            │
   │ ───────────────────────────────────────────────────────────────▶ │
   │ ② 버전 교환: "SSH-2.0-OpenSSH_9.6p1 Ubuntu-…"  ⇄  같은 형식       │
   │ ③ KEXINIT: 내가 지원하는 알고리즘 목록 교환                       │
   │    kex · host key type · cipher · MAC · compression              │
   │    → 양쪽이 모두 지원하는 첫 번째(클라이언트 우선순위) 것을 선택    │
   │ ④ 키 교환(KEX): 임시 키 쌍(ECDH X25519 / mlkem768x25519)을 교환   │
   │    → 둘만 공유 비밀 K 계산 (세션키 자체는 네트워크로 안 보냄)       │
   │    → 핸드셰이크 해시 H 계산                                       │
   │ ⑤ 서버가 H에 자기 호스트 개인키로 서명 ──▶ 클라이언트가              │
   │    known_hosts의 서버 호스트 공개키로 서명 검증  "진짜 이 서버인가?"│
   │ ⑥ NEWKEYS: K·H에서 뽑은 세션키로 전환. 이후 전부 암호화+무결성       │
   │ ══════════════ 이제부터 세션키(대칭키) encrypted ══════════════▶ │
   │ ⑦ ssh-userauth 요청. "허용 방식이 뭐냐?" ← "publickey,password"   │
   │ ⑧ 공개키 인증: 공개키 제안 → PK_OK → 세션ID+요청에 개인키로 서명   │
   │    → 서버가 authorized_keys의 공개키로 서명 검증 ✓                 │
   │ ⑨ 채널 열기: session(셸·exec·sftp) · direct-tcpip(ssh -L 포워딩)    │
```

| 단계 | 오가는 메시지(SSH-2) | 핵심 |
|:---:|---|---|
| ① | TCP SYN / SYN-ACK / ACK | 22번 포트 **TCP** 연결(Day 16). 타임아웃=경로·보안그룹, 거절=sshd 없음 |
| ② | `SSH-2.0-<software> <comment>` | 버전 문자열 교환. 배너에 구현·버전이 드러남 → **패치·최신 유지**가 답 |
| ③ | `SSH_MSG_KEXINIT` | kex · hostkey · cipher · mac · compression **협상**. 예: `mlkem768x25519-sha256`, `curve25519-sha256`, `ssh-ed25519`, `chacha20-poly1305@openssh.com`, `aes256-gcm@openssh.com` |
| ④ | `SSH_MSG_KEX_ECDH_INIT(30)` / `…_REPLY(31)` | **임시(ephemeral) 키 쌍**으로 공유 비밀 K 계산 — **세션키 합의**(순방향 비밀성, Day 20·21) |
| ⑤ | REPLY 안에 **호스트 키 서명** | 서버가 **호스트 개인키**(`/etc/ssh/ssh_host_ed25519_key`)로 핸드셰이크 해시 H에 서명 → 클라이언트가 **`~/.ssh/known_hosts`의 호스트 공개키**로 검증 |
| ⑥ | `SSH_MSG_NEWKEYS(21)` | K·H·세션 ID에서 방향별 암호화 키·무결성 키를 유도해 **대칭키로 전환**. 이후 모든 패킷 암호화+변조 탐지 |
| ⑦ | `SSH_MSG_SERVICE_REQUEST("ssh-userauth")` → `USERAUTH_FAILURE` | 사용자 인증 시작. 서버가 허용 방식 목록을 알려 줌 |
| ⑧ | `USERAUTH_REQUEST(50)` / `PUBKEY_OK(60)` / `SUCCESS(52)` | **공개키 인증**(다음 절). 성공 시 **세션 ID**(= 첫 핸드셰이크 해시 H)가 서명에 묶여 있음 |
| ⑨ | `SSH_MSG_CHANNEL_OPEN(90)` — `"session"`, `"direct-tcpip"`, `"forwarded-tcpip"` | 인증된 **한 연결 안에** 셸·명령 실행·SFTP·**포트 포워딩** 채널을 여러 개 연다 |

- **TLS(Day 21)와 다른 점** — TLS는 **CA 인증서 체인**으로 서버를 믿지만, SSH는 기본적으로 **`known_hosts`에 직접 기억(TOFU)** 합니다. "처음 본 서버의 키를 지문 확인 후 저장 → 다음부터 달라지면 경고". 대규모 서버 무리에서는 **SSH CA가 서명한 호스트·사용자 인증서**로 이걸 자동화하기도 합니다(뒤 실무 절).
- **키 교환은 "연결마다 새 임시 키"**(ECDHE·X25519) → **순방향 비밀성**: 나중에 서버 호스트 개인키나 내 개인키가 털려도 **과거에 캡처한 트래픽은 못 푼다**(Day 20).
- **최신 흐름: 양자내성 하이브리드 KEX** — OpenSSH 9.0(2022)이 `sntrup761x25519-sha512`를 기본으로, **OpenSSH 10.0(2025-04-09)은 `mlkem768x25519-sha256`**(ML-KEM768(X25519 하이브리드)을 기본 키 교환으로 사용합니다. 양끝이 모두 지원하면 이 알고리즘으로 협상되고, 구형 서버와 만나면 `curve25519-sha256`으로 내려갑니다. 같은 10.0에서 **DSA 서명 제거**, sshd의 소수체(finite-field) DH(`diffie-hellman-group*`) 기본 비활성화 — "지금 훔쳐 두고 나중에 푸는" 공격에 대비한 전송 계층 보호이고, **호스트 키·사용자 키 같은 서명용 키는 여전히 고전 알고리즘**이 기본입니다.
- **실제 협상 결과 보기**: `ssh -vvv user@host` 로그의 `kex: algorithm: …`, `kex: host key algorithm: …`, `kex: server->client cipher: chacha20-poly1305@openssh.com MAC: <implicit>`. (MAC이 `<implicit>`이면 AEAD라 별도 MAC이 필요 없다는 뜻.)

---

## 공개키 인증 — 자물쇠(공개키)는 서버에, 열쇠(개인키)는 내 PC에

- **Day 20의 비대칭키**가 SSH 로그인에서 쓰이는 방식입니다. 한 문장으로: **서버는 "자물쇠(공개키)"만 갖고, "열쇠(개인키)"는 내 PC에만 있다. 서버가 낸 문제(챌린지)에 내가 열쇠로 서명(도장)을 찍어 보내면, 서버는 자물쇠로 그 서명이 맞는지만 확인한다. 열쇠는 절대 서버로 보내지 않는다.**

### 어디에 무엇이 있나 — 파일 지도

| 위치 | 파일 | 정체 | 권한 | 누가 보나 |
|---|---|---|---|---|
| **내 PC** | `~/.ssh/id_ed25519` | **개인키(열쇠)** — 절대 공개 금지 | **600** (`~/.ssh` 700) | 나만 |
| **내 PC** | `~/.ssh/id_ed25519.pub` | **공개키(자물쇠)** — 배포해도 안전 | 644 | 누구나 |
| **서버** | `~/.ssh/authorized_keys` | **내가 로그인을 허용할 공개키 목록** | 600 (`~/.ssh` 700) | 그 서버 사용자 |
| **내 PC** | `~/.ssh/known_hosts` | 내가 접속한 **서버들의 호스트 공개키**(지문) | 644 | 내 PC |
| **내 PC** | `~/.ssh/config` | 호스트별 별칭·사용자·키·`ProxyJump`·`LocalForward` 설정 | 600 권장 | 나만 |
| **서버** | `/etc/ssh/ssh_host_ed25519_key(.pub)` | **서버의 호스트 키**(서버 신원 증명용) | 개인키 600(root) | 서버 |
| **서버** | `/etc/ssh/sshd_config`, `sshd_config.d/*.conf` | sshd 설정(하드닝) | 644(root) | 관리자 |
| **내 PC** | `ssh-agent` 메모리 | passphrase를 푼 개인키를 들고 **서명 대행** | — | 내 세션 |

```text
# ~/.ssh/id_ed25519.pub  (공개키 — 이 한 줄을 서버 authorized_keys에 붙인다)
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIG8x...VqE2 me@laptop

# 서버 ~/.ssh/authorized_keys  (같은 한 줄 + 필요하면 옵션을 앞에)
from="10.0.0.0/8",permitopen="db.internal:3306" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIG8x...VqE2 me@laptop

# ~/.ssh/id_ed25519  (개인키 — 이 파일 내용은 아무에게도)
-----BEGIN OPENSSH PRIVATE KEY-----
b3BlbnNzaC1rZXktdjEAAAAABG5vbmUAAAAEbm9uZQAAAAAAAAABAAAAMwAAAAtzc2gtZW
...
-----END OPENSSH PRIVATE KEY-----
```

- **개인키 파일은 passphrase(암호구)로 암호화**해 두는 것이 기본입니다(OpenSSH 개인키는 bcrypt 기반 KDF로 passphrase 보호). passphrase는 **내 PC의 개인키 파일을 여는 열쇠**라서 네트워크로도 서버로도 가지 않습니다.
- 키 만들기: `ssh-keygen -t ed25519 -C "me@laptop"` → `id_ed25519`(개인키)·`id_ed25519.pub`(공개키) 생성. **ed25519 권장**(짧고 빠르고 강함, Day 20). 키 종류 비교는 아래.

### 챌린지-응답 서명 검증 — 네트워크로 오가는 것들

```text
[내 PC ssh]                                                   [서버 sshd]
  1) "publickey 방식으로 로그인할게. 내 공개키는 이거야"
     ── user, service=ssh-connection, method=publickey,  alg=ssh-ed25519, pubkey blob ──▶
                                                              │ authorized_keys에 이 공개키가 있나?
                                                              │ (AuthorizedKeysFile / options: from·permitopen 등)
  2) ◀── SSH_MSG_USERAUTH_PK_OK (alg + pubkey blob) ──────────│ "이 키로 서명해도 된다"
  3) 서명 대상 = 세션 ID(핸드셰이크 해시 H) + 이 로그인 요청
     → 내 개인키로 서명 (개인키는 내 PC를 떠나지 않음)
     ── user, method=publickey, alg, pubkey blob, signature ──▶
                                                              │ ④ authorized_keys의 공개키로 서명 검증
                                                              │    세션 ID까지 맞으면 "이 로그인 요청에 대한
                                                              │    진짜 응답"임이 증명됨 → SUCCESS
```

1. **제안(probe)** — 클라이언트가 "이 공개키로 로그인하겠다"고 **공개키 blob**을 보냅니다(아직 서명 없음). 서버는 그 공개키가 `authorized_keys`(또는 `AuthorizedKeysFile`·`AuthorizedKeysCommand`로 지정한 곳)에 있는지, `from=` 같은 옵션 조건을 만족하는지 봅니다. 있으면 **`SSH_MSG_USERAUTH_PK_OK`** 로 "서명을 보내라"고 답합니다. (없으면 실패 목록을 다시 보냄 — `ssh -v`에 `Offering public key: …` / `Server accepts key: …` 로그가 이 단계입니다.)
2. **챌린지 — 서명할 대상은?** SSH-2의 공개키 인증에서 서명하는 값은 **세션 ID(= 키 교환 때 만든 핸드셰이크 해시 H) + 사용자 인증 요청 내용**입니다. 세션 ID는 **이 연결의 키 교환에서만 나오는 무작위성**을 담은 해시라, 다른 세션·다른 접속에 이 서명을 **복사해 넣어도(재전송 공격) 서버가 거부**합니다. TLS처럼 매번 새 난수를 따로 보내는 방식과 목적은 같습니다 — "**지금 이 세션에서, 이 요청에 대한 응답이라는 것을 증명**".
3. **응답(서명)** — 클라이언트는 그 값에 **개인키로 전자서명**(Ed25519 대응 — Day 20의 전자서명)을 만들어 공개키와 함께 보냅니다.
4. **검증** — 서버는 `authorized_keys`에 있는 **공개키로 서명을 검증**해 맞으면 로그인 성공(`SUCCESS`). 공개키는 누구나 가질 수 있고, 서명은 그 개인키 없이는 만들 수 없습니다.

- **네트워크로 나가는 것**: 공개키 blob · 세션 ID · **서명** · (공개키 종류·사용자명). **절대 안 나가는 것**: **개인키 파일 그 자체와 passphrase**. 그래서:
  - **서버가 털려도** 서버에는 내 공개키만 있어서, 그 서버에서 다른 내 서버로 **재사용할 비밀이 없다**(비밀번호 로그인과의 결정적 차이).
  - **중간자가 패킷을 잡아도** 공개키와 서명은 있어도 개인키는 없다. 게다가 서명은 세션마다 달라서 다른 접속에 쓸 수 없다.
  - 반대로 **내 PC의 개인키 파일이 유출되면** 그 키를 등록한 **모든 서버가 한꺼번에 열립니다** → 그래서 passphrase·`ssh-agent`·600 권한·클라우드 동기화 폴더 금지·`~/.ssh` 백업 금지가 반복되는 것입니다.
  - **비밀번호 인증**은 다릅니다: 전송 구간은 SSH 터널로 암호화되지만 **서버(sshd)는 비밀번호 원문을 검증하려고 받아 봅니다** — 서버가 털리면(또는 로깅·PAM 모듈이 남기면) 비밀번호가 그대로 위험하고, 인터넷의 22번에는 비밀번호 대입 시도가 계속 들어옵니다. 그래서 **`PasswordAuthentication no`** 입니다.

### 키 종류 — 무엇을 써야 하나

| 키 종류 | 명령 | 비고 |
|---|---|---|
| **Ed25519** (권장) | `ssh-keygen -t ed25519` | EdDSA(Curve25519). 256비트로 RSA-3072급 강도, 서명 빠름. OpenSSH 기본 권장 |
| **ECDSA** | `ssh-keygen -t ecdsa -b 256` | NIST 곡선. Ed25519가 없을 때 차선. `nistp256/384/521` |
| **RSA** | `ssh-keygen -t rsa -b 4096` | 구형 장비 호환용. **`ssh-rsa`(SHA-1 서명)는 OpenSSH 8.8부터 기본 비활성** — `rsa-sha2-512/256`으로 협상. RSA 키는 공개키 인증 외에 `ssh-rsa` 문자열이 보여도 지금은 SHA-2 서명을 쓴다 |
| **DSA** | — | **폐기**. OpenSSH 10.0(2025)에서 지원 제거 |
| **(SSH) 사용자·호스트 인증서** | `ssh-keygen -s ca_key …` | CA 개인키로 서명한 인증서. 대규모 서버 무리에 유효기간·권한을 붙여 배포(뒤 절) |

- **지문(fingerprint)**: 공개키에서 뽑은 해시. `ssh-keygen -lf ~/.ssh/id_ed25519.pub` → `256 SHA256:xxxxxxxx me@laptop (ED25519)`. 서버에 키를 등록할 때 **"이 지문이 내 공개키 맞나"** 를 대조하는 데 씁니다(비밀번호처럼 사람이 확인 가능한 짧은 표시).
- `ssh-copy-id -i ~/.ssh/id_ed25519.pub user@host` — 공개키를 서버 `~/.ssh/authorized_keys`에 **올바른 권한으로 추가**해 주는 스크립트(이때 한 번은 비밀번호 인증이 필요). 그 뒤 `ssh -i ~/.ssh/id_ed25519 user@host`로 확인하고, 서버에서 `PasswordAuthentication no`로 잠급니다.

### `authorized_keys` 옵션 — "이 키는 무엇만 할 수 있다"

- 공개키 앞에 옵션을 붙여 **용도·출처를 제한**합니다(공백 없이 쉼표로 연결).

| 옵션 | 뜻 | 예 |
|---|---|---|
| `from="IP/대역"` | 이 주소에서 온 연결만 이 키 허용 | `from="10.0.0.0/8,203.0.113.5"` |
| `command="…"` | 로그인하면 **이 명령만** 실행(강제 명령) | 백업 전용 키: `command="/usr/local/bin/backup.sh"` |
| `restrict` | 편의 기능(포워딩·PTY·X11·agent) **전부 막기**(기본값을 잠근다) | 자동화 키에 `restrict` |
| `no-pty` / `no-port-forwarding` / `no-agent-forwarding` / `no-X11-forwarding` | 개별 차단 | 백업·배포 키 |
| `permitopen="host:port"` | **포워딩을 허용할 대상**만 지정 | `permitopen="db.internal:3306"` — 이 키로는 DB 터널 외엔 못 뚫게 |
| `expiry-time="YYYYMMDD"` | 유효기간(OpenSSH 8.2+) | 임시 협력사 키 |

- 여기에 더해 **sshd_config의 `AllowUsers`/`DenyUsers`/`AllowGroups`**, `AuthenticationMethods publickey,keyboard-interactive`(MFA 강제), `MaxAuthTries`, `LoginGraceTime`, `ClientAliveInterval`로 전체 문을 좁힙니다.
- **`StrictModes yes`(기본)**: sshd는 홈 디렉터리·`~/.ssh`·`authorized_keys`가 **다른 사용자에게 쓰기 가능**하면(**g/w 쓰기 비트**) 그 키를 **조용히 무시**합니다. `chmod 777 ~` 한 번이 공개키 로그인 전체를 막을 수 있는 이유. 서버 로그에 `Authentication refused: bad ownership or modes for file …`가 남습니다.
- **`ssh-agent`와 agent forwarding**: `eval "$(ssh-agent -s)"` → `ssh-add ~/.ssh/id_ed25519` 로 passphrase를 한 번 풀어 세션 동안 서명을 대행. **`ssh -A`(agent forwarding)** 는 원격 서버가 내 PC의 agent에 서명을 요청하게 해 주는 기능 — 개인키 파일이 전송되는 건 아니지만 **그 서버의 root가 내가 로그인한 동안 내 키로 다른 서버에 접속할 수 있습니다.** 공용 배스천에서는 쓰지 말고 **`ProxyJump(-J)`**(키는 내 PC에 두고 SSH 연결만 건너뛰기)를 씁니다(Day 11).

### 호스트 키와 `known_hosts` — 서버 쪽 공개키 인증(TOFU)

- 사용자만 서버를 확인하는 게 아닙니다. **서버도 자기 개인키(호스트 키)로 핸드셰이크 해시에 서명**해 클라이언트가 "**이게 내가 아는 그 서버 맞나**"를 확인합니다. 호스트 키는 SSH를 설치하면 자동 생성되는 `/etc/ssh/ssh_host_ed25519_key`(공개 `.pub`) 등입니다.
- **첫 접속** — 클라이언트는 서버 호스트 공개키를 모릅니다. "이 호스트의 진위를 확인할 수 없다, 지문은 `SHA256:…` 이다, 계속할 것인가?" → **지문을 확인**하고 `yes`하면 `~/.ssh/known_hosts`에 저장합니다. 이 방식이 **TOFU(Trust On First Use, 처음 만난 곳을 믿는다)** 입니다. 처음 연결이 중간자면 그대로 속을 수 있어서, **지문을 콘솔·문서 등 별도 경로와 대조**하는 게 정석입니다.
  - 서버에서 지문 확인: `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` → `256 SHA256:xxxx root@game-db-01 (ED25519)`. 클라이언트가 보여 준 `SHA256:…`와 **같아야** 합니다.
  - `ssh-keyscan host`은 호스트 키를 **검증 없이 긁어오는** 도구입니다 — 그 자체는 확인이 아님(초기 `known_hosts` 구성용으로만, 결과를 대조한 뒤 사용).
- **달라졌을 때** — `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` / `Host key verification failed`. **재설치·키 재생성**이면 정상일 수 있지만 **중간자(MITM)·DNS 하이재킹**일 수도 있습니다. 별도 경로로 새 지문을 확인한 뒤에만 `ssh-keygen -R <host>`로 옛 항목을 지우고 다시 접속합니다. **경고를 지우고 그냥 접속하는 습관이 가장 위험합니다.**
- `known_hosts`에는 `HashKnownHosts`(Debian·Ubuntu 기본 `yes`)로 호스트 이름이 해시돼 저장되기도 합니다 — `ssh-keygen -F host`로 조회, `-R host`로 삭제, `-H`로 해시 저장.
- **TLS의 CA ↔ SSH의 known_hosts, 그리고 SSH CA**
  - TLS(Day 21): 신뢰 저장소의 **Root CA → Intermediate → 서버 인증서** 체인으로 검증.
  - SSH 기본: **`known_hosts`에 직접 기억한 호스트 키**. 공식 CA가 없어서 "처음 한 번"이 사람 몫.
  - 대규모 운영: **SSH CA** — 회사 CA 개인키로 서버 **호스트 인증서**(`ssh-keygen -s ca_host -h -I … -n host1 …`)와 사용자 **인증서**(`ssh-keygen -s ca_user -I … -n deploy -V +1d …`)를 발급. 클라이언트 `known_hosts`에 `@cert-authority *.game.internal ssh-ed25519 AAAA…` 한 줄, sshd에 `TrustedUserCAKeys /etc/ssh/ca_user.pub`. 그러면 **`authorized_keys`를 서버 수백 대에 배포하지 않아도** 되고, 사용자 인증서에 **유효기간(단기)** 을 붙여 퇴사·유출 키를 만료로 끊습니다.

---

## SSH 로컬 포트포워딩(`ssh -L`) — 내부 DB 3306을 밖에 열지 않고 암호화 터널로

- **문제**: RDS·내부 DB(MySQL `3306`)는 **퍼블릭 IP도 없고 3306 인바운드도 없다**. 그런데 사무실 내 노트북의 DBeaver로 봐야 한다. 보안 그룹에 사무실 IP를 열자니 **모든 DB가 내부망·사무실에 노출**되고, 공인 IP가 바뀌면 또 열어야 한다.
- **답**: **SSH 로컬 포트포워딩(`ssh -L`)**. 내 PC의 로컬 포트(예: `127.0.0.1:13306`)로 들어온 연결을, **이미 SSH로 로그인한 서버(배스천·점프 호스트)** 가 대신 받아서 그 서버의 내부망에서 **`db.internal:3306`으로 TCP 연결**해 주고, 두 연결 사이를 **암호화된 SSH 채널**로 이어 줍니다.

```text
[내 PC]                                             [배스천 / 점프 호스트]              [프라이빗 서브넷]
 DBeaver → 127.0.0.1:13306                          sshd (:22)                         db.internal:3306
      │ ① 내 로컬 포트로 접속                              │                                  │
      ▼                                                  │                                  │
   ssh 클라이언트 ── ② SSH 터널(direct-tcpip 채널, 암호화) ─▶ sshd ── ③ TCP 3306 (내부망) ──▶ DB
      (이 구간은 암호화: ChaCha20-Poly1305/AES-GCM)                                    보안그룹: 배스천에서만 3306 허용
```

- **어느 구간이 암호화되나** — **내 PC ↔ SSH 서버 구간**입니다. SSH 서버 → DB 구간은 SSH가 대신 열어 준 **일반 TCP**라서, 그 구간은 DB 자체 TLS(`--ssl-mode=REQUIRED`)를 쓸지, DB가 SSH 서버와 같은 호스트(`localhost`)인지에 따라 달라집니다. "터널이니까 끝까지 다 암호화"가 아니라는 점이 실무에서 자주 놓치는 구분입니다.
- **명령의 해부**

```bash
ssh -L 127.0.0.1:13306:db.internal:3306  -N  -f  -o ExitOnForwardFailure=yes  dbadmin@bastion.game.example.com
#   │              │        │           │      │        │                         │
#   │              │        │           │      │        │                         └ SSH 로그인 계정@점프 호스트 (공개키 인증)
#   │              │        │           │      │        └ 터널이 안 열리면 조용히 성공한 척하지 말고 종료
#   │              │        │           │      └ 백그라운드로 보내기
#   │              │        │           └ 원격 명령(셸)은 실행하지 않고 터널만 (-N)
#   │              │        └ SSH 서버가 내부망에서 접속할 대상 포트 (DB 3306)
#   │              └ SSH 서버가 접속할 대상 호스트 (SSH 서버의 시점에서 이름 해석)
#   └ 내 PC에 열 로컬 주소:포트  — 127.0.0.1(기본)이라 내 PC 밖에서는 못 들어옴
```

  - 접속하는 쪽(내 PC)에서: `mysql -h 127.0.0.1 -P 13306 -u game_ro -p` / DBeaver MySQL 연결 `Host 127.0.0.1`, `Port 13306`.
  - 로컬 포트를 **3306이 아닌 13306**으로 쓰는 이유: 내 PC에 로컬 MySQL이 이미 3306을 쓰고 있거나, 나중에 헷갈리지 않게. 1024 이하 잘 알려진 포트는 로컬에서 관리자 권한이 필요할 수도 있음(3306·13306은 해당 없음).
  - `-L`은 **여러 개** 붙일 수 있고 (`-L 13306:db.internal:3306 -L 16379:redis.internal:6379`), `~/.ssh/config`에 적어 두면 그 호스트로 접속할 때마다 자동으로 열립니다:
    ```text
    Host bastion-db
        HostName bastion.game.example.com
        User dbadmin
        IdentityFile ~/.ssh/id_ed25519
        LocalForward 127.0.0.1:13306 db.internal:3306
        LocalForward 127.0.0.1:16379 redis.internal:6379
        ServerAliveInterval 60
        ServerAliveCountMax 3
        ExitOnForwardFailure yes
    # 사용: ssh -N bastion-db   (또는 그냥 ssh bastion-db 로 셸까지)
    ```
  - **내 PC 밖으로 열지 마세요**: 주소를 생략하면 `-L`은 **loopback(127.0.0.1)에만** 붙습니다(안전). `-g` 옵션이나 `0.0.0.0:` 바인딩은 **같은 Wi-Fi의 다른 사람에게도 터널을 열어 주는 것** → 공용 네트워크에서는 절대 금지. (서버 쪽 원격 포워딩이 외부 인터페이스에 붙는지는 sshd의 `GatewayPorts`, 기본 `no`.)
  - **끊김 방지**: NAT·방화벽이 유휴 연결을 끊으면 터널이 조용히 죽습니다(`Write failed: Broken pipe`). 클라이언트 `ServerAliveInterval 60`·`ServerAliveCountMax 3`, 서버 `ClientAliveInterval 300`·`ClientAliveCountMax 2`.
  - **`ExitOnForwardFailure yes`**: 로컬 포트가 이미 사용 중(`Address already in use`)이라 터널이 안 열렸는데 ssh는 살아 있는 상태가 되기 쉬움 → 이 옵션으로 실패를 바로 드러냄.

### 포트 포워딩 4형제 — `-L` vs `-R` vs `-D` vs `-J`

| | **로컬 포워딩 `-L`** | **원격 포워딩 `-R`** | **동적 포워딩 `-D`** | **ProxyJump `-J`** |
|---|---|---|---|---|
| 방향 | 내 PC 포트 → **내가 SSH로 들어간 서버 너머** | **서버의 포트** → 내 PC(또는 내 PC가 닿는 곳) | 내 PC에 **SOCKS5 프록시**를 열고, 목적지는 접속할 때마다 | SSH 연결 자체를 **점프 호스트를 거쳐** 중계 |
| 명령 예 | `ssh -L 13306:db.internal:3306 bastion` | `ssh -R 8080:localhost:3000 jump` | `ssh -D 1080 -N bastion` | `ssh -J bastion user@internal-app` |
| 결과 | 내 PC `127.0.0.1:13306` → 배스천이 `db.internal:3306`에 접속 | 점프 호스트 `127.0.0.1:8080` → **내 노트북의 3000** | 내 PC `127.0.0.1:1080` SOCKS5 → 배스천이 어디든 접속 | 한 번에 `bastion`을 거쳐 내부 서버로; **키는 내 PC에만** |
| 쓰임 | **내부 DB·관리 콘솔·Redis 접근**(오늘의 핵심) | 외부에서 들어오는 **웹훅·결제 콜백 테스트**를 로컬 개발 서버로 받기, NAT 뒤의 서버에 접근 통로 열기 | 브라우저·`curl --socks5-hostname 127.0.0.1:1080` 로 내부 웹 여러 개 열기 — **권한이 넓다** | 배스천 경유 운영 서버 접속(Day 11), `ProxyCommand ssh -W %h:%p`의 축약 |
| 서버 설정 | `AllowTcpForwarding`(기본 yes) · `PermitOpen` · 키 `permitopen=` | `GatewayPorts`(기본 no → 서버 loopback에만) | `-L`과 같은 채널(`direct-tcpip`), 목적지가 매번 다름 | 점프 호스트에 **TCP 포워딩(`-W`)이 허용**돼 있어야 함 |
| 위험 | DB·내부 서비스가 SSH 계정 하나로 뚫림 → **계정·키를 최소 권한으로** | 내부망에서 내 노트북으로 들어오는 길 — 노트북 보안 수준만큼 내부망도 위험 | 사실상 **내부망 VPN** — 필요 없으면 `AllowTcpForwarding no`/`PermitOpen`으로 막기 | 배스천에 개인키를 두지 않는다는 원칙의 도구적 답(Day 11) |

- **SSH 서버 쪽에서 포워딩을 제한**하기: `sshd_config`에 `AllowTcpForwarding no`(또는 `local`/`remote`), `PermitOpen db.internal:3306`(허용 목적지만), `DisableForwarding yes`(모두 끔), 또는 사용자 키별 `authorized_keys` 옵션 `permitopen="db.internal:3306"`·`restrict`. **주의**: `AllowTcpForwarding no`는 `ProxyJump`가 쓰는 stdio 포워딩(`-W`)까지 막으므로, 점프 호스트로 쓰면서 터널은 제한하려면 `PermitOpen`으로 대상을 좁히는 식으로 설계합니다.
- **터널은 "네트워크 문"이지 "인증"이 아니다** — 터널을 뚫어도 **DB 계정·비밀번호(또는 IAM DB 인증)는 그대로 필요**하고, DB 사용자는 **읽기 전용·최소 권한**으로 따로 만듭니다. 터널은 **전송 구간과 접근 경로**를 안전하게 바꿔 줄 뿐입니다.
- **DB를 인터넷에 직접 열지 않는다** — 공인 IP 3306 노출은 랜섬웨어·스캐너의 1순위 표적입니다. 퍼블릭 액세스 `No` + 보안 그룹은 **배스천(또는 애플리케이션 서버) 보안 그룹에서만 3306 허용** + 관리자는 `ssh -L` 또는 **SSM 포트 포워딩**으로. (애플리케이션 서버는 같은 VPC의 **사설 IP**로 직접 붙으므로 터널이 필요 없습니다 — 터널은 **사람의 관리 접속**용.)
- **대안과 비교**: VPN(Day 11)은 내 PC에서 내부망 전체에 닿게 해 주지만 **네트워크 전체가 열리는** 대신 관리 부담이 큼 / `ssh -L`은 **한 포트·한 대상**만 여는 가느다란 구멍 / **SSM 포트 포워딩**은 같은 일을 **22번 포트·SSH 키 없이** IAM으로 함(아래) / VPN 없이 kubectl port-forward·클라우드 콘솔 세션도 같은 계열.
- **감사 흔적** — 터널을 열면 SSH 로그인(`auth.log`: `Accepted publickey for dbadmin …`)은 남지만 **터널 안에서 무엇을 했는지는 남지 않습니다**. 그래서 ① 공용 계정 금지(사람마다 키) ② 22번은 배스천만 받고 보안 그룹·NACL로 내부 격리 유지 ③ 필요하면 세션 기록(SSM Session Manager 로그, Teleport·bastion 감사 로그) ④ 종료 후 열려 있던 터널 프로세스(`ps`, `ss -lntp`) 정리.

---

## 게임 · 운영 인프라 실무 체크리스트

### 1) `sshd_config` 하드닝 — 최소 권한 원격 접속

```text
# /etc/ssh/sshd_config  (Ubuntu는 맨 위의 Include /etc/ssh/sshd_config.d/*.conf 가 먼저 읽힌다)
PubkeyAuthentication yes
PasswordAuthentication no            # ★ 비밀번호 대입 공격 차단 (공개키만)
KbdInteractiveAuthentication no      # 구 이름 ChallengeResponseAuthentication — MFA를 쓸 때만 yes
PermitRootLogin no                   # ★ root 직접 로그인 금지. 일반 사용자 → sudo
PermitEmptyPasswords no
AllowUsers deploy admin              # (또는 AllowGroups ops)
MaxAuthTries 3
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2
X11Forwarding no
AllowAgentForwarding no              # agent forwarding 금지(공용 배스천)
AllowTcpForwarding yes               # 필요할 때만 local / 아래 PermitOpen으로 대상 제한
PermitOpen db.internal:3306          # 예: 터널 허용 대상을 DB 하나로
# MaxSessions 4
# Port 22 는 바꿔도 된다 — 단 보안이 아니라 스캔 로그 소음 감소 효과
```

- **함정: `sshd_config.d` 우선순위** — OpenSSH는 같은 키워드가 여러 번 나오면 **처음 나온 값**을 씁니다. Ubuntu 22.04/24.04 클라우드 이미지는 `Include /etc/ssh/sshd_config.d/*.conf`가 맨 위에 있고, `50-cloud-init.conf`에 `PasswordAuthentication no`가 들어 있을 수 있습니다. 즉 **본문 아래쪽에 `PasswordAuthentication yes`를 적어도 앞의 `no`가 이깁니다.** 내 설정을 확실히 이기게 하려면 이름이 더 앞서는 파일(예: `00-hardening.conf`)을 만들거나, 기존 파일을 고칩니다.
- **적용 절차(자신을 잠그지 않기 위해)**
  1. `sudo sshd -t` — 설정 문법 검사(오류 시 적용 안 함).
  2. `sudo sshd -T | grep -Ei 'passwordauth|permitroot|pubkey|kbdinteractive|allowusers'` — **기본값까지 반영된 실효 설정** 확인. (파일만 보고 "꺼졌다"고 믿지 않기)
  3. **지금 접속한 세션은 열어 둔 채로** `sudo systemctl reload ssh`(Ubuntu 서비스명 `ssh`, RHEL은 `sshd`).
  4. **새 터미널 창**에서 다른 사용자 키로 접속되는지 확인 → 확인 후 기존 창 닫기. 잠기면 클라우드 콘솔(직렬/SSM/Instance Connect)로 구조.
- **비밀번호 공격·모니터링** — 공인 22번은 하루 종일 스캔됩니다. `sudo tail -f /var/log/auth.log`(또는 `journalctl -u ssh -f`), `Accepted publickey for …` / `Failed password for …` 확인. `fail2ban`·`CrowdSec`으로 반복 실패 IP 차단, **MFA**(`KbdInteractiveAuthentication yes` + `AuthenticationMethods publickey,keyboard-interactive`), **SSH CA 단기 사용자 인증서**, 그리고 **AWS에서는 22번 자체를 닫고 SSM**.
- **키 관리 원칙(Day 20·21 연계)**
  - **사람마다 자기 키**, 공용 계정·공용 키 금지. 퇴사·유출은 `authorized_keys`에서 즉시 제거(인증서라면 만료·폐기).
  - 개인키는 **passphrase + `ssh-agent`**, `~/.ssh` 700 · 개인키 600 · `authorized_keys` 600 · `config` 600 권장, **`.pub`만 644**.
  - **개인키·`.pem`·`.env`를 Git·메신저·클라우드 동기화 폴더에 두지 않기**(저장소 `.gitignore`가 `*.pem`·`*.key`·`.env`를 막고 있음). 실수로 커밋됐다면 이력 삭제 전에 **이미 노출로 보고 키 교체·폐기**.
  - **배스천 서버에 운영 서버의 개인키를 두지 않기**(Day 11) → `ProxyJump(-J)` 또는 SSH CA로.
  - **`known_hosts` 지문을 별도 경로로 확인**: 서버 콘솔(클라우드 직렬 콘솔·SSM 셸)에서 `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`, 초기 프로비저닝 스크립트·인벤토리 문서와 대조. 클라우드 콘솔의 **"키 페어 지문"은 내가 로그인할 때 쓰는 *사용자 키*의 지문**이라 호스트 키 지문과 다릅니다 — 헷갈리지 않기.

### 2) AWS에서의 SSH — "22번 포트를 아예 안 여는" 방향

| 방법 | 무엇인가 | 22번 인바운드 | 자격 증명 | 언제 쓰나 |
|---|---|---|---|---|
| **EC2 키 페어 + 보안 그룹** | 런치 시 공개키가 `~ec2-user/.ssh/authorized_keys`에 주입 | 필요(배스천 SG 등 **특정 출처만**) | SSH 개인키(`.pem`) | 인터넷에 열린 개발·점프 호스트, 기본 |
| **EC2 Instance Connect** | API로 **60초짜리 임시 공개키**를 인스턴스에 밀어 넣어 접속 | 필요(공인 IP 또는 EICE) | IAM 권한 + 임시 키 | 키 배포·회전 없이 콘솔·CLI로 접속. CloudTrail 기록 |
| **EC2 Instance Connect Endpoint(EICE)** | 프라이빗 서브넷 인스턴스에 **공인 IP 없이** SSH하는 AWS 관리형 종단점 | 인스턴스 SG가 EICE SG의 22만 허용 | IAM | 퍼블릭 IP 없는 사설 EC2에 SSH가 꼭 필요할 때 |
| **SSM Session Manager** | SSM Agent가 **아웃바운드 443**으로 AWS에 연결, 셸을 IAM으로 연다 | **불필요(0개)** | **IAM**(임시 자격 증명) | ★ 기본 권장. 배스천·키·22 포트·공인 IP 모두 불필요 |
| **SSM 포트 포워딩** | `ssh -L` 없이 AWS API로 터널을 연다 | **불필요** | IAM | ★ 내부 DB·Redis를 사무실에서 볼 때. `ssh -L`의 클라우드 버전 |

- **SSM Session Manager 준비물**: ① 인스턴스에 **SSM Agent**(Amazon Linux·Ubuntu·Windows 등 공식 AMI에 대개 설치됨) ② 인스턴스 프로필(역할)에 **`AmazonSSMManagedInstanceCore`** ③ SSM 엔드포인트 연결 — 퍼블릭 서브넷은 인터넷(443), **프라이빗 서브넷은 NAT Gateway 또는 VPC 엔드포인트 3개**(`com.amazonaws.<region>.ssm` · `.ssmmessages` · `.ec2messages`) ④ 접속하는 쪽 IAM에 `ssm:StartSession`(쓰면 `ssm:TerminateSession` 등). 서비스 이용 자체는 **추가 요금 없음**(EC2·NAT·로그 비용은 별개).
- **23번이 아니라 22번을 닫는 이유** — 보안 그룹 인바운드 22번이 없으면 **인터넷에서 sshd까지 도달할 수 없습니다**(Day 5 최소 권한). SSH 키를 나눠 주고 회수하는 일, 비밀번호 대입 로그, 배스천 이중화 같은 운영이 통째로 사라지고, **누가 접속했는지 CloudTrail·세션 로그(S3·CloudWatch Logs)로 남습니다**. 세션 기록은 Session Manager 기본 설정에서 S3·CloudWatch로 보낼 수 있습니다(해당 S3 버킷·CloudWatch Logs 권한).
- **SSM으로 자주 쓰는 명령 감각**

```bash
# 1) 관리형 인스턴스 목록에서 대상 찾기 (Instances → ping status Online)
aws ssm describe-instance-information --query "InstanceInformationList[].{ID:InstanceId,Ping:PingStatus,Platform:PlatformName}" --output table

# 2) 셸 열기 (SSH 없이)
aws ssm start-session --target i-0123456789abcdef0

# 3) 내 PC의 로컬 13306 → (SSM 관리형 배스천을 거쳐) db.internal:3306  ← ssh -L 대체
aws ssm start-session --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["db.internal"],"portNumber":["3306"],"localPortNumber":["13306"]}'
#   (원격 호스트 릴레이 문서는 관리형 인스턴스의 SSM Agent 3.1.1374.0 이상 필요)

# 4) 관리형 인스턴스 '자기 자신'의 포트로 포워딩 (예: 인스턴스 안 MySQL 3306)
aws ssm start-session --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["3306"],"localPortNumber":["13306"]}'
```

- **게임 인프라 관점** — 게임 서버·채널링 서버·DB·로그 서버가 수십~수백 대면 **서버마다 `authorized_keys`를 손으로 관리하지 않습니다**: ① 키 배포·회수는 설정 관리(Ansible·SSM Run Command·클라우드 초기화)나 **SSH CA 사용자 인증서**(단기 유효기간) ② 호스트 신원은 **SSH CA 호스트 인증서**(`@cert-authority` in `known_hosts`) ③ 관리 평면은 퍼블릭 서브넷의 **배스천 1대 + 프라이빗 서브넷 서버들**, 또는 아예 **SSM** ④ **DB는 퍼블릭 액세스 `No`**, 개발자는 `ssh -L`·SSM 포트 포워딩·VPN으로만 ⑤ 계정·명령은 **감사 로그**로 남음. "**운영 서버 22번은 인터넷에 열지 않는다**"가 첫 줄입니다.

### 3) 장애 대응 — "SSH가 안 돼요" 4단계

| 순서 | 할 일 | 보는 법 |
|:---:|---|---|
| 1 | **어느 단계에서 실패하나** — 연결(타임아웃/거절)인가, 핸드셰이크(알고리즘·호스트 키)인가, 인증(`Permission denied`)인가 | `ssh -v user@host`(더 자세히 `-vvv`). `Connection timed out` / `Connection refused` / `Host key verification failed` / `Permission denied (publickey)` / `Too many authentication failures` |
| 2 | **연결 단계면** — 보안 그룹·NACL·라우팅(Day 5)·`sshd` 상태·포트 | `ss -lntp \| grep :22`, `systemctl status ssh`, `sudo ss -tn state established '( sport = :22 )'`, 보안 그룹 콘솔 |
| 3 | **인증 단계면** — 클라이언트가 어떤 키를 제안했나 / 서버가 왜 거부했나 | `ssh -v`의 `Offering public key` · `Server accepts key` · `send_pubkey_test`; 서버 `journalctl -u ssh -n 50`, `/var/log/auth.log`의 `Authentication refused: bad ownership or modes`; `sshd -T` 실효 설정; `ls -ld ~ ~/.ssh; ls -l ~/.ssh/authorized_keys`; `id user`, `getent passwd user` 셸·`AllowUsers` |
| 4 | **재발 방지** — 공개키 전환·비밀번호 `no`·`PermitRootLogin no`·`sshd -t` 후 reload·키 회전·`known_hosts` 지문 관리·SSM/CA·접속 실패 알림 | 하드닝 체크리스트를 서버 이미지·IaC에 넣기 |

### 4) 직접 확인해 볼 명령 감각

```bash
# ── 키 만들기·확인 ──────────────────────────────────────────────
ssh-keygen -t ed25519 -C "me@laptop"        # ~/.ssh/id_ed25519, id_ed25519.pub 생성
ssh-keygen -lf ~/.ssh/id_ed25519.pub                # 공개키 지문 (256 SHA256:…)
ssh-keygen -y -f ~/.ssh/id_ed25519                  # 개인키에서 공개키 다시 뽑기(대조용)
ls -la ~/.ssh                                       # 700 / 개인키 600 확인

# ── 서버에 공개키 등록·로그인 ────────────────────────────────────
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server.example.com
ssh -i ~/.ssh/id_ed25519 user@server.example.com
ssh -v user@server.example.com                      # 어느 단계에서 거부되는지 로그로 보기
ssh -vvv user@server.example.com 2>&1 | grep -E "kex:|Offering|Server accepts|cipher"

# ── 호스트 키·known_hosts ────────────────────────────────────────
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub   # (서버에서) 호스트 키 지문 — 클라이언트 경고와 대조
ssh-keygen -F server.example.com                    # known_hosts에서 이 호스트 항목 찾기
ssh-keygen -R server.example.com                    # 지문 대조 후에만 제거
ssh-keyscan -t ed25519 server.example.com           # 키 긁어오기(검증 아님)

# ── 서버 설정 확인 ───────────────────────────────────────────────
sudo sshd -t                                        # 문법 검사
sudo sshd -T | grep -Ei 'passwordauth|permitroot|pubkey|kbdinteractive|allowtcpforwarding|permitopen|allowusers'
sudo systemctl reload ssh                           # (RHEL: sshd)
sudo tail -n 50 /var/log/auth.log                   # 또는 journalctl -u ssh -n 50

# ── 터널 (ssh -L) ────────────────────────────────────────────────
ssh -L 127.0.0.1:13306:db.internal:3306 -N -f -o ExitOnForwardFailure=yes dbadmin@bastion.game.example.com
ss -lntp | grep 13306                               # 내 PC에서 로컬 포트가 열렸나
mysql -h 127.0.0.1 -P 13306 -u game_ro -p           # 터널로 DB 접속
ssh -L 13306:db.internal:3306 -N dbadmin@bastion    # 포그라운드에서 열어 두고 Ctrl+C로 닫기
ssh -J bastion.game.example.com deploy@10.0.2.10    # 배스천을 거쳐 프라이빗 서버로 (키는 내 PC에만)
ssh -R 8080:localhost:3000 jump.example.com         # 역방향: 점프 호스트의 8080 → 내 PC 3000
ssh -D 1080 -N -f bastion.game.example.com          # SOCKS5 프록시 (브라우저·curl --socks5-hostname 127.0.0.1:1080)

# ── ~/.ssh/config 예시 ───────────────────────────────────────────
```

```text
Host game-db
    HostName bastion.game.example.com
    User dbadmin
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    LocalForward 127.0.0.1:13306 db.internal:3306
    ServerAliveInterval 60
    ExitOnForwardFailure yes

Host game-app-01
    HostName 10.0.2.10
    User deploy
    ProxyJump bastion.game.example.com
```

- **실습 예정(Killercoda/로컬)**: `ssh-keygen -t ed25519`로 키 쌍 만들고 `.pub` 내용·권한 확인 → 같은 컨테이너 `ubuntu`(또는 로컬 sshd)의 `~/.ssh/authorized_keys`에 등록해 `ssh localhost`로 공개키 로그인 성공 확인 → `ssh -v`로 `Offered/Server accepts` 흐름 읽어 보기 → `sudo sshd -T`로 실효 설정 보기 → `ssh -L 127.0.0.1:18080:127.0.0.1:8000` 으로 `python3 -m http.server 8000`(SSH 서버 쪽)에 터널로 접속해 보기 → 일부러 개인키를 `chmod 644` 해서 "too open" 거부 메시지를 직접 보기.
- **(부록) 흔한 함정 모음**: `authorized_keys`·`.ssh`·홈 디렉터리 권한 비트(g/w 쓰기 → `StrictModes`가 조용히 거부) · 개인키 644("too open") · agent에 키가 많아 `Too many authentication failures`(`IdentitiesOnly yes`) · `ssh-rsa`(SHA-1) 비활성·DSA 제거로 구형 키·클라이언트 거부 · sshd 설정을 `sshd_config.d`의 앞선 값이 덮음 · reload 누락·`ssh` vs `sshd` 서비스명 · 비밀번호 로그인 끄기 전에 공개키 로그인을 새 창에서 확인 안 함 · `known_hosts` 경고를 지우고 그냥 접속 · `-L`을 `0.0.0.0`에 바인딩해 LAN에 노출 · `ExitOnForwardFailure` 없이 포트 충돌을 "성공"으로 착각 · 터널이 유휴 타임아웃으로 죽음(`ServerAliveInterval`) · `ProxyJump`가 안 되는데 배스천이 `AllowTcpForwarding no` · EC2 콘솔의 키 페어 지문(사용자 키)을 호스트 키 지문으로 착각 · 공용 배스천에서 `ssh -A`(agent forwarding) · 비밀번호 로그인을 켜 둔 채 22번을 `0.0.0.0/0`에 열기.

---

## 자주 헷갈리는 구분

| 헷갈리는 것 | 이렇게 정리 |
|---|---|
| **telnet vs ssh** | Telnet = TCP 23, **평문**(비밀번호·명령 그대로) / SSH = TCP 22, 세션키 대칭키 암호화 + 호스트 키 + 공개키 인증 |
| **SSH는 어느 계층?** | **응용 계층**(TCP 22 위). TCP 3-way handshake(Day 16)가 먼저 끝난 뒤 SSH 버전 교환부터 시작 |
| **SSH에서 무엇이 암호화되나** | **전송 계층 전체**(인증 요청·서명·셸·SFTP·터널 데이터). 세션키(대칭키)는 **연결마다 새로** 합의 |
| **SSH도 하이브리드 암호화?** | 그렇다. **키 교환(ECDH/양자내성)** 으로 세션키를 **네트워크로 보내지 않고 각자 계산** → 실제 데이터는 **대칭키**(ChaCha20-Poly1305·AES-GCM) |
| **SSH에서 서버를 믿는 근거** | **호스트 키 서명** + 클라이언트 **`known_hosts`의 공개키**(처음엔 TOFU 지문 확인). CA 인증서(Day 21)가 아님 — 대신 **SSH CA 호스트 인증서**로 자동화 가능 |
| **SSH 사용자 인증의 근거** | 서버 **`~/.ssh/authorized_keys`의 공개키**로 클라이언트의 **서명**을 검증. 서버는 비밀을 모른다 |
| **★ 개인키가 서버로 가나? (오늘 퀴즈)** | **안 간다.** 오가는 건 공개키 제안·세션 ID·**서명**. 서버는 공개키(자물쇠)로 서명만 확인. 개인키(열쇠)는 내 PC를 떠나지 않는다 |
| **`authorized_keys`에 있는 건?** | **공개키**(+옵션). 개인키를 서버에 두는 게 아니다 |
| **서명 대상(챌린지)은?** | **세션 ID(첫 핸드셰이크 해시 H) + 로그인 요청**. 세션마다 달라서 다른 접속에 재사용 불가 |
| **비밀번호 인증은 안전한가?** | 전송은 암호화되지만 **서버가 비밀번호 원문을 받아 검증** → 서버 유출·재사용·대입 공격에 취약. 그래서 `PasswordAuthentication no` |
| **passphrase vs 비밀번호 로그인** | passphrase = **내 PC의 개인키 파일을 여는 자물쇠**(네트워크로 안 감) / 서버 비밀번호 = 서버에 보내는 자격 증명. 둘은 다르다 |
| **ssh-agent vs agent forwarding** | agent = 내 PC에서 서명 대행(안전) / `ssh -A` forwarding = 원격 서버가 내 agent를 쓸 수 있음(공용 배스천에서 금지) |
| **`id_ed25519` vs `id_ed25519.pub`** | 앞 = **개인키**(600, 비밀) / 뒤 = **공개키**(644, 서버에 배포). 내용이 헷갈리면 머리말: `BEGIN OPENSSH PRIVATE KEY` vs `ssh-ed25519 AAAA…` |
| **키 권한이 왜 중요** | 클라이언트: 개인키가 남에게 읽히면 거부("too open") / 서버: `~`·`~/.ssh`·`authorized_keys`에 g/w 쓰기 비트가 있으면 `StrictModes`가 **조용히 무시** |
| **ssh-keygen -lf** | **공개키 파일**의 지문(`SHA256:…`)을 보여 준다. 개인키 파일로도 `-y`로 공개키를 뽑을 수 있음 |
| **`known_hosts` 변경 경고** | 재설치일 수도, **MITM**일 수도. 지문을 콘솔 등 **별도 경로로 대조**한 뒤에만 `ssh-keygen -R` |
| **EC2 콘솔 "키 페어 지문"** | 내가 로그인할 때 쓰는 **사용자 키 쌍**의 지문. **호스트 키 지문**이 아니다 |
| **`ssh-keyscan`** | 호스트 키를 **검증 없이** 수집하는 도구. 그 자체로 신뢰가 생기지 않는다 |
| **`ssh -L`이 암호화하는 구간** | **내 PC ↔ SSH 서버**까지. 서버 → DB 구간은 별도(DB TLS 또는 같은 호스트) |
| **`-L` vs `-R`** | `-L`: 내 PC 포트 → SSH 서버 너머 / `-R`: SSH 서버 포트 → 내 PC(또는 내가 닿는 곳) |
| **`-L` vs `-D`** | `-L`: 한 목적지로 고정 / `-D`: SOCKS5 프록시 — **목적지 자유**(권한이 넓어 위험) |
| **`-J`(ProxyJump) vs `ssh -L`** | `-J`: SSH **연결 자체**를 점프 호스트로 중계(키는 내 PC에) / `-L`: 접속한 뒤 **다른 서비스**로 통로를 뚫음. `-J`는 점프 호스트의 TCP 포워딩(`-W`)이 허용돼야 함 |
| **`GatewayPorts`** | 서버 쪽 원격 포워딩(`-R`)이 loopback 밖으로 바인딩할지 여부. 기본 `no` |
| **`AllowTcpForwarding no`의 부작용** | 로컬·원격·`-W`(ProxyJump) 포워딩까지 막힘 → 터널만 제한하려면 `PermitOpen` |
| **터널을 뚫으면 DB 로그인도 되나?** | 아니다. 터널은 **경로·암호화**만. DB 계정·권한은 따로(최소 권한 읽기 전용 등) |
| **터널 쓰면 DB를 퍼블릭으로 열어도 되나?** | 절대 아니다. 퍼블릭 액세스 `No` + 보안 그룹은 배스천 SG만 3306 허용 유지 |
| **22번 포트를 바꾸면 안전?** | 아니다. 스캔 소음만 줄어듦. 방어는 공개키 전용 + 접근 출처 제한 + MFA/CA + SSM |
| **`PermitRootLogin no`** | root의 **네트워크 로그인** 금지. 일반 사용자로 들어가 `sudo`로 관리하는 표준 방식 |
| **SSM Session Manager = SSH?** | 다른 제품이지만 **같은 목적(원격 셸·포워딩)**. SSM Agent가 **아웃바운드 443**으로 나가면 되고 **22번 인바운드 0개**, 자격 증명은 **IAM**. `ssh -L` 대신 SSM 포트 포워딩 |
| **SSM에 필요한 것** | Agent + 인스턴스 프로필(`AmazonSSMManagedInstanceCore`) + SSM 엔드포인트 연결(프라이빗 서브넷은 NAT 또는 VPC 엔드포인트 3개: ssm·ssmmessages·ec2messages) |
| **SSH 사용자/호스트 인증서** | 회사 CA 개인키로 서명한 인증서. 유효기간·principal로 통제 → `authorized_keys` 대량 배포·단기 키 회수 문제 해결. sshd `TrustedUserCAKeys`, known_hosts `@cert-authority` |
| **SSH-1 vs SSH-2** | SSH-1은 폐기(취약). 지금은 전부 **SSH-2**(RFC 4251~4254). 버전 문자열의 `SSH-2.0`이 그것 |
| **OpenSSH 알고리즘 세대(2026)** | 8.8부터 `ssh-rsa`(SHA-1) 기본 비활성 / **10.0(2025-04)부터 기본 KEX `mlkem768x25519-sha256`(양자내성 하이브리드)**, DSA 제거, sshd 소수체 DH(`diffie-hellman-group*`) 기본 비활성 |
| **SCP vs SFTP** | 둘 다 SSH 위 파일 전송. OpenSSH 9.0부터 **`scp`는 내부적으로 SFTP**를 사용(옛 프로토콜은 `scp -O`) |

---

## 핵심 용어 정리

| 용어 | 뜻 (한 줄) |
|---|---|
| **SSH (Secure Shell)** | 암호화된 원격 셸·파일 전송·터널링 프로토콜. **SSH-2(RFC 4251~4254)**, **TCP 22** |
| **Telnet** | TCP 23의 평문 원격 접속. 비밀번호·명령이 그대로 보임 → SSH가 대체 |
| **OpenSSH** | 가장 널리 쓰는 SSH 구현(ssh 클라이언트·sshd·sftp·scp·ssh-keygen…). sshd/ssh 서비스명이 배포판마다 다름(RHEL `sshd`·Ubuntu `ssh`) |
| **전송 계층 (Transport)** | SSH 1층 — 키 교환·세션키 암호화·무결성·호스트 키 인증·재키교환(RFC 4253) |
| **인증 계층 (User Auth)** | SSH 2층 — publickey / password / keyboard-interactive(RFC 4252) |
| **연결 계층 (Connection)** | SSH 3층 — 채널 다중화: `session`(셸·exec·sftp)·`direct-tcpip`(-L)·`forwarded-tcpip`(-R)(RFC 4254) |
| **버전 교환 / 배너** | `SSH-2.0-OpenSSH_9.6p1 …` 문자열을 주고받는 첫 단계. 구현·버전 노출 |
| **KEXINIT** | 지원 알고리즘 목록(kex·hostkey·cipher·mac·compression) 교환·협상 메시지 |
| **키 교환 (KEX)** | 임시 키 쌍으로 공유 비밀 K 계산. 예: `mlkem768x25519-sha256`(OpenSSH 10.0 기본, 양자내성 하이브리드), `curve25519-sha256` |
| **호스트 키 (Host Key)** | 서버 신원용 키 쌍. `/etc/ssh/ssh_host_ed25519_key(.pub)` — 핸드셰이크 해시 H에 서명 |
| **호스트 키 서명 검증** | 클라이언트가 `known_hosts`의 서버 공개키로 서버 서명을 확인 = "이 서버가 진짜 그 서버" |
| **`~/.ssh/known_hosts`** | 클라이언트가 기억하는 서버 호스트 공개키(지문) 목록. `HashKnownHosts`로 해시 저장 가능. `ssh-keygen -F/-R/-H` |
| **TOFU (Trust On First Use)** | 처음 만난 서버의 키를 지문 확인 후 저장하고 그다음부터 대조하는 신뢰 방식 |
| **`REMOTE HOST IDENTIFICATION HAS CHANGED!`** | 호스트 키가 `known_hosts`와 다름. 재설치 또는 MITM → 별도 경로로 지문 대조 후에만 `-R` |
| **`ssh-keygen`** | 키 생성·지문(`-lf`)·호스트 키 조회(`-F`)·삭제(`-R`)·인증서 서명(`-s`) 도구 |
| **지문 (Fingerprint)** | 공개키의 해시 표시 `SHA256:…`. `ssh-keygen -lf` |
| **개인키 (Private Key)** | `~/.ssh/id_ed25519` — **열쇠**, 600, passphrase, **절대 전송·노출 금지** |
| **공개키 (Public Key)** | `~/.ssh/id_ed25519.pub` — **자물쇠**, 서버 `authorized_keys`에 등록 |
| **`~/.ssh/authorized_keys`** | 서버가 "이 공개키의 서명이면 로그인 허용"이라고 적어 둔 목록. 600 |
| **공개키 인증 흐름** | 공개키 제안 → `PK_OK` → **세션 ID+요청에 개인키 서명** → 서버가 등록 공개키로 검증 |
| **세션 ID (Session Identifier)** | 첫 키 교환 해시 H. 인증 서명에 묶여 **재전송·다른 세션 재사용**을 막음 |
| **`SSH_MSG_USERAUTH_PK_OK`** | "이 공개키로 서명해도 된다"는 서버 응답(60). `ssh -v`의 `Server accepts key` |
| **passphrase** | 개인키 파일을 암호화하는 암호. 내 PC 안에서만 쓰임 — 서버 비밀번호와 다름 |
| **ssh-agent / `ssh-add`** | passphrase를 푼 개인키를 메모리에 들고 **서명을 대행**. `eval "$(ssh-agent -s)"`, `ssh-add ~/.ssh/id_ed25519` |
| **agent forwarding (`ssh -A`)** | 원격 서버가 내 agent로 서명하게 함. **개인키 전송은 아니지만** 그 서버 root가 내 키를 쓸 수 있음 → 공용 배스천 금지 |
| **`ssh-copy-id`** | 공개키를 서버 `authorized_keys`에 올바른 권한으로 추가 |
| **`authorized_keys` 옵션** | `from=`·`command=`·`restrict`·`no-pty`·`permitopen=`·`expiry-time=` — 키의 출처·용도 제한 |
| **`StrictModes`** | sshd가 홈·`.ssh`·`authorized_keys`의 **g/w 쓰기 비트**를 검사해 어긋나면 키를 거부(기본 yes) |
| **`PasswordAuthentication no`** | 비밀번호 로그인 차단 — 공개키 전용의 핵심 한 줄 |
| **`PermitRootLogin no`** | root의 네트워크 로그인 금지 — 일반 사용자 + `sudo` |
| **`KbdInteractiveAuthentication`** | 키보드-인터랙티브 인증(구 `ChallengeResponseAuthentication`). OTP·MFA에 사용 |
| **`AllowUsers` / `AllowGroups`** | 로그인 허용 계정·그룹 화이트리스트 |
| **`MaxAuthTries`** | 한 연결에서 인증 시도 횟수 제한. agent 키가 많으면 여기서 걸림(`IdentitiesOnly yes`) |
| **`sshd -t` / `sshd -T`** | `-t` 설정 문법 검사 / `-T` 기본값·Include 반영 **실효 설정 출력** |
| **`ssh -v` (`-vvv`)** | 어느 단계(연결·핸드셰이크·호스트 키·인증)에서 실패했는지 로그로 보는 첫 도구 |
| **`Permission denied (publickey)`** | 공개키 인증 실패. 키 미제안 또는 서버 거부 — `-v`와 서버 `auth.log`·권한 확인 |
| **`Too many authentication failures`** | agent가 키를 여러 개 내밀다 `MaxAuthTries` 초과 → `IdentitiesOnly yes`·`IdentityFile` |
| **`Permissions 0644 … are too open`** | 개인키 권한이 느슨해 클라이언트가 거부 → `chmod 600` |
| **`chmod 600` / 700** | 개인키·`authorized_keys` 600, `.ssh` 700, `.pub` 644 |
| **로컬 포트 포워딩 (`ssh -L`)** | `-L [로컬주소:]로컬포트:대상호스트:대상포트` — 내 PC 포트 → SSH 서버가 대신 접속. 기본 loopback 바인딩 |
| **`direct-tcpip` 채널** | `ssh -L`이 여는 SSH 연결 계층 채널. SSH 서버가 `대상호스트:대상포트`로 TCP 연결 |
| **원격 포트 포워딩 (`ssh -R`)** | SSH 서버의 포트 → 내 PC(또는 내가 닿는 곳). 웹훅 테스트·역터널. `GatewayPorts`(기본 no) |
| **동적 포워딩 (`ssh -D`)** | 내 PC에 SOCKS5 프록시를 여는 것. 목적지 자유 — 권한이 넓어 주의 |
| **`ProxyJump (-J)`** | SSH 연결 자체를 점프 호스트 경유. 키는 내 PC에만. 배스천에 키를 두지 않는 표준(Day 11) |
| **`-N` / `-f` / `-T` / `-g`** | 원격 명령 없음 / 백그라운드 / PTY 없음 / 로컬 포워딩을 외부 인터페이스에도 바인딩(위험) |
| **`ExitOnForwardFailure yes`** | 포워딩 실패 시 ssh 종료 — 포트 충돌을 "성공"으로 착각하지 않게 |
| **`ServerAliveInterval` / `ClientAliveInterval`** | 유휴 NAT·방화벽 타임아웃으로 터널이 조용히 죽지 않게 하는 keepalive |
| **`AllowTcpForwarding` / `PermitOpen` / `DisableForwarding`** | sshd 포워딩 허용·대상 제한·전면 금지. `permitopen=`은 키별 제한 |
| **`GatewayPorts`** | `-R` 원격 포워딩을 서버 loopback 밖에 바인딩할지(기본 no) |
| **UNIX 소켓/PTY/X11 포워딩** | SSH 채널의 다른 쓰임(`session`·`x11`·`auth-agent@openssh.com` 등). 운영 sshd는 X11·agent 기본 차단 권장 |
| **`localForward` (config)** | `~/.ssh/config`의 `LocalForward 13306 db.internal:3306` — 접속 때마다 자동 터널 |
| **`IdentitiesOnly yes`** | config의 `IdentityFile`만 제안 — agent 키 과다·`Too many authentication failures` 방지 |
| **호스트 인증서 / SSH CA** | CA가 서명한 서버·사용자 인증서. `known_hosts`의 `@cert-authority`, sshd `TrustedUserCAKeys` |
| **SSM Session Manager** | AWS Systems Manager로 **22번 포트·SSH 키 없이** IAM 권한으로 셸을 여는 서비스. SSM Agent **아웃바운드 443** |
| **`AmazonSSMManagedInstanceCore`** | SSM 관리형 인스턴스가 되는 인스턴스 프로필 정책 |
| **SSM 포트 포워딩** | `aws ssm start-session --document-name AWS-StartPortForwardingSession(ToRemoteHost)` — `ssh -L`의 클라우드 버전. 원격 호스트 릴레이는 Agent 3.1.1374.0+ |
| **VPC 엔드포인트 (ssm·ssmmessages·ec2messages)** | 프라이빗 서브넷 인스턴스가 NAT 없이 SSM에 붙기 위한 인터페이스 엔드포인트 3개 |
| **EC2 Instance Connect / EICE** | API로 60초 임시 공개키를 밀어 넣는 접속 / 공인 IP 없이 프라이빗 인스턴스에 SSH하는 관리형 종단점 |
| **`mlkem768x25519-sha256`** | OpenSSH 10.0(2025-04) 기본 키 교환. ML-KEM768 + X25519 **양자내성 하이브리드** |
| **`curve25519-sha256`** | 고전 ECDH(Curve25519) 키 교환 — 구형 서버와 만나면 이것으로 협상 |
| **`ssh-rsa` 비활성 (8.8)** | SHA-1 서명 기반 RSA(`ssh-rsa`)는 OpenSSH 8.8부터 기본 비활성 → `rsa-sha2-512/256` 사용. RSA 키 자체는 가능 |
| **DSA 제거 (10.0)** | OpenSSH 10.0에서 DSA 지원 완전 제거. 160비트·SHA-1 약함 |
| **fail2ban / CrowdSec** | 반복 인증 실패 IP를 방화벽 규칙으로 차단 — 비밀번호 로그인을 켜 둔 곳의 보조 |
| **`auth.log` / `journalctl -u ssh`** | SSH 로그인 성공·실패·권한 거부가 남는 로그 |

---

## 확인 문제

> **Q. SSH 공개키 인증으로 로그인할 때는 내 컴퓨터에 있는 개인키(Private Key) 파일이 네트워크를 통해 서버로 전송되어 서버가 직접 열어 확인한다. (O / X)**

<details>
<summary>정답과 해설 보기 (먼저 O/X를 정한 뒤 펼쳐 보세요)</summary>

> **정답: X**
> ① **개인키는 네트워크로 나가지 않습니다.** 공개키 인증 흐름은 이렇게 됩니다 — 클라이언트가 **공개키(자물쇠)** 를 먼저 제안하면, 서버는 그 공개키가 **`~/.ssh/authorized_keys`** 에 있는지 확인하고 **`SSH_MSG_USERAUTH_PK_OK`**("이 키로 서명해도 된다")를 돌려줍니다. 그러면 클라이언트가 **세션 ID(첫 핸드셰이크 해시 H) + 로그인 요청**에 자기 **개인키(열쇠)** 로 **서명**을 만들어 보내고, 서버는 **등록된 공개키로 그 서명을 검증**합니다. 오가는 것은 공개키·세션 ID·서명뿐이고, **개인키 파일은 내 PC를 떠나지 않습니다.**
> ② **"서버가 개인키를 열어 확인한다"는 구조 자체가 거꾸로**입니다. 서버는 비밀이 필요 없습니다 — 서버가 가진 건 누구에게나 공개해도 되는 **공개키 목록**뿐이고, 서버가 침해돼도 그 목록으로는 로그인할 수 없습니다. (비밀번호 인증과의 결정적 차이: 비밀번호는 서버가 원문을 받아 검증해야 해서 서버 유출·재사용·대입 공격에 취약합니다.) 만약 개인키가 전송되는 구조라면 서버 관리자·침입자·중간자에게 열쇠가 그대로 넘어가는 셈입니다.
> ③ **passphrase도, ssh-agent도 개인키를 보내지 않습니다.** passphrase는 내 PC에서 개인키 파일을 여는 데만 쓰이고, `ssh-agent`는 복호화된 개인키를 **내 PC 메모리**에 두고 **서명을 대신** 만들 뿐입니다. (단 **agent forwarding `ssh -A`** 는 원격 서버가 내 agent에 서명을 요청하게 하는 기능이라 — 개인키 자체가 전송되는 건 아니지만 — 공용 배스천에서는 쓰지 않습니다. 키는 내 PC에 두고 연결만 건너뛰는 `ProxyJump -J`가 정답.)
> ④ **서명은 세션마다 달라 재사용할 수 없습니다.** 서명 대상에 그 연결에서만 나오는 **세션 ID**가 묶여 있어서, 패킷을 가로채 다른 세션에 그대로 넣어도 서버가 거부합니다. 그리고 개인키 파일이 유출되면 등록된 **모든 서버가 열리므로** `chmod 600`·passphrase·`ssh-agent`·백업 금지가 반복해서 강조됩니다.
> ⑤ "개인키 파일이 네트워크로 전송되어 서버가 직접 열어 확인한다"는 설명은 **틀렸습니다** → 정답 **X**.

</details>

## 오늘의 3줄 정리

1. **SSH(TCP 22)는 Telnet(23, 평문)의 암호화 후계자** — 연결 첫머리에 **키 교환(ECDH, OpenSSH 10.0부터는 양자내성 하이브리드 `mlkem768x25519-sha256`)으로 세션키(대칭키)를 합의**하고(순방향 비밀성), **서버는 호스트 키 서명**으로 자기 신원을 증명(`known_hosts`·TOFU). TLS가 CA 체인으로 믿는다면 SSH는 **직접 기억한 호스트 키**로 믿는다(대규모는 SSH CA).
2. **공개키 인증 = 자물쇠는 서버(`authorized_keys`), 열쇠는 내 PC(`~/.ssh/id_ed25519`)** — 서버가 공개키를 보고 "서명해도 된다"고 답하면 클라이언트가 **세션 ID+요청에 개인키로 서명**하고 서버가 **공개키로 검증**한다. **개인키 파일은 절대 네트워크로 나가지 않는다.**
3. **`ssh -L 로컬포트:대상호스트:대상포트`** 는 내 PC의 포트를 SSH 암호화 채널 너머 **내부 DB(3306)** 에 잇는 터널(암호화 구간은 내 PC↔SSH 서버까지). 운영 기본기는 **`PasswordAuthentication no` · `PermitRootLogin no` · 개인키 `chmod 600` · `known_hosts` 지문 확인(변경 경고 무시 금지)**, 그리고 AWS에서는 **22번 포트를 닫고 IAM 기반 SSM Session Manager(셸·포트 포워딩)** 로.

---

## 다음에 이어서 볼 것

- **SSH 심화 실습** — `ssh-keygen -t ed25519`, `ssh-copy-id`, `~/.ssh/config`(`ProxyJump`·`LocalForward`·`IdentitiesOnly`), `ssh -v`로 핸드셰이크·인증 로그 읽기, `sshd -T`로 실효 설정 확인
- **SSH CA · 단기 인증서** — `ssh-keygen -s ca_user`·`TrustedUserCAKeys`·`@cert-authority`, ansible/SSM Run Command로 수백 대 키 배포 없이 관리
- **AWS IAM·SSM 깊게** — IAM 역할·정책·인스턴스 프로필, SSM Session Manager Preferences(S3·CloudWatch 로그), SSM 포트 포워딩 문서 2종, EC2 Instance Connect Endpoint
- **VPN과 네트워크 경계** — Site-to-Site VPN·AWS Client VPN, 프라이빗 서브넷 설계(Day 10·11 연계)
- **스토리지(S3)** — 객체 스토리지·버킷 정책·퍼블릭 액세스 차단·멀티파트 업로드
- **모니터링(CloudWatch 지표·알람)** — 인증 실패 급증·SSM 세션·인증서 만료 알림
- **컨테이너(Docker)와 Kubernetes 접근** — `kubectl port-forward`, 노드 접근·SSH 없는 불변 인프라(immutable infra)
- 그 밖에 아직 안 본 주제: **스토리지(S3)**, **모니터링(CloudWatch 지표·알람)**, **CI/CD**, **Python/Bash 자동화**

---

## 내가 이해한 비유

> **여기는 내가 직접 채우는 칸입니다.** 오늘 배운 **Telnet vs SSH · 공개키 인증 · known_hosts · `ssh -L` 터널링 · SSM** 을 **내 말로** 비유해 적어 보세요.
>
> - **Telnet → SSH** 를 **"______"** 에 비유해 보세요. (엽서에 비밀번호를 적어 보내기 vs 봉인된 상자에 넣어 보내기 — 연결마다 새 열쇠를 약속)
> - **공개키 인증(`authorized_keys` 공개키 ↔ `id_ed25519` 개인키)** 을 **"______"** 로 한 줄. (서버엔 자물쇠만, 열쇠는 내 주머니에 — 열쇠를 건네지 않고 도장만 찍어 보낸다)
> - **챌린지-응답 서명 검증(세션 ID + 서명)** 을 **"______"** 로 한 줄. (그날그날 다른 문제에 그날그날 다른 도장 — 다른 날 도장은 못 쓴다)
> - **개인키는 절대 네트워크로 나가지 않는다** 를 **"______"** 로 한 줄. (passphrase·ssh-agent도 내 PC 안 이야기)
> - **passphrase vs 서버 비밀번호** 를 **"______"** 로 한 줄. (주머니 열쇠를 여는 자물쇠 vs 문 앞에 말하는 암호)
> - **`known_hosts` 와 TOFU(지문 확인)** 를 **"______"** 로 한 줄. (처음 만난 서버의 신분증을 사진 찍어 두기 — 바뀌면 경고)
> - **`ssh -L` 로컬 포트 포워딩(내부 DB 3306)** 을 **"______"** 로 한 줄. (내 PC의 작은 문 → 암호화된 통로 → 서버 너머 창고 문 — 창고를 밖에 열지 않는다)
> - **암호화되는 구간(내 PC ↔ SSH 서버)** 을 **"______"** 로 한 줄. (통로는 암호화, 그 끝에서 DB까지의 마지막 길은 별개)
> - **`-L` vs `-R` vs `-D` vs `-J`** 를 **"______"** 로 한 줄. (안쪽으로 뚫기 / 밖에서 들어오게 / 어디로든 가는 우산 / 건너가는 다리)
> - **`PasswordAuthentication no` · `PermitRootLogin no`** 를 **"______"** 로 한 줄. (비밀번호라는 초인종을 떼고, 정문 열쇠는 대리인에게만)
> - **`chmod 600` 과 `StrictModes`** 를 **"______"** 로 한 줄. (열쇠를 남이 읽을 수 있게 두면 그 열쇠는 없는 것과 같다)
> - **SSM Session Manager(22번 포트 없이)** 를 **"______"** 로 한 줄. (정문·열쇠·경비원 배치 없이, 회사 ID 카드(IAM)로 관리자 출입구에서만 들어간다)
>
> _(아직 비어 있음 — 직접 작성)_
