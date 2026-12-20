# Day 16 · TCP 3-Way Handshake · 4-Way Handshake와 TIME_WAIT (2026-12-20)

**한 줄 요약:** TCP는 데이터를 주고받기 전에 **3-Way Handshake(`SYN` → `SYN+ACK` → `ACK`)** 로 "둘 다 보내고 받을 준비가 됐는지"와 **시퀀스 번호**를 서로 확인하고, 통신이 끝나면 **4-Way Handshake(`FIN` → `ACK` → `FIN` → `ACK`)** 로 양쪽 방향을 하나씩 안전하게 닫습니다.
먼저 연결을 끊자고 한 쪽(Active Close)은 **마지막 ACK가 무사히 갔는지**와 **옛 연결의 패킷이 새 연결에 섞이지 않는지**를 확인하려고 **TIME_WAIT** 상태에서 잠시(2MSL, 리눅스 기본 60초) 기다립니다.
이 절차는 Day 14의 **SYN Flooding**(3-Way 1단계를 악용)과, 짧은 연결이 폭주할 때 생기는 **TIME_WAIT 누적·임시 포트 고갈**로 바로 이어집니다.

---

## 문제 — "로그인은 되는데 새 연결이 안 돼요", "SYN만 잔뜩 들어옵니다"

- 주말 저녁, 로그인 API 서버에서 장애 알림이 울렸습니다.

```text
[유저 A]  "로그인 버튼 누르면 가끔 'Cannot assign requested address' 오류가 떠요"
[유저 B]  "처음 몇 명은 되다가 갑자기 다 같이 무한 로딩이에요"
[모니터링] 서버 소켓 상태: TIME_WAIT 28,000개 돌파 · SYN_RECV 급증 · 신규 연결 실패
[로그]     앱 서버 → 인증 서버 호출마다 "새 TCP 연결을 만들었다"는 로그가 초당 수백 줄
```

- 두 증상 모두 **오늘 배우는 "연결을 여는 절차"와 "닫는 절차"** 에서 원인을 찾을 수 있습니다.
  - **TIME_WAIT 28,000개** → 연결을 짧게 열고 닫기를 반복해 **임시 포트(Ephemeral Port)가 바닥**났습니다.
  - **SYN_RECV 급증** → 3-Way의 1단계(`SYN`)만 보내고 `ACK`를 안 보내는 **SYN Flooding(Day 14)** 이거나, 서버의 연결 대기열이 꽉 찬 상태입니다.

| 증상 | 먼저 볼 상태 | 원인 감각 |
|---|---|---|
| `Cannot assign requested address` / 새 연결 실패 | 클라이언트·앱 서버의 **TIME_WAIT** | 짧은 연결 폭주로 임시 포트 고갈 → **Keep-Alive·커넥션 풀** |
| 신규 접속만 무한 대기, 접속 시도가 몰림 | 서버의 **SYN_RECV / SYN Backlog** | SYN Flooding 또는 백로그 부족 → **SYN Cookie·Shield/WAF·Rate Limiting** |
| `Connection refused` (즉시 거부) | — | 닫힌 포트로 접속 → 서버가 **RST** (Day 15) |
| 연결은 되는데 앱이 소켓을 안 닫음 | **CLOSE_WAIT** 누적 | Passive Close 쪽 애플리케이션이 `close()`를 안 함 → **앱 버그** |
| 연결이 자주 끊김 | `ESTABLISHED`가 사라짐 | Idle timeout·NAT 세션 만료·방화벽이 오래된 연결을 정리(Day 5) |

- 오늘의 목표는 **"연결이 열리고 닫히는 순간 소켓이 어떤 상태를 거치는지"** 를 그림으로 그릴 수 있게 되는 것입니다.

---

## TCP가 연결을 "맺는다"는 것 — Day 4 TCP의 약속을 다시 꺼내면

- Day 4에서 TCP는 **연결 지향(connection-oriented)** 이고 **순서·재전송**을 보장한다고 배웠습니다. 그 약속을 시작하기 전에 서로 **준비 상태와 번호표**를 맞추는 절차가 **핸드셰이크(Handshake)** 입니다.
- 핵심 성질 세 가지:
  1. **양방향(Full-Duplex)** — 보내는 방향과 받는 방향이 **따로** 열리고 **따로** 닫힙니다. 그래서 열 때는 3단계, 닫을 때는 4단계입니다.
  2. **시퀀스 번호(Sequence Number)** — 데이터에 몇 번부터 번호를 붙일지 양쪽이 각자 정해 알려 줍니다. 첫 번호를 **ISN(Initial Sequence Number)** 이라고 하고, **예측하기 어려운 랜덤 값**으로 고릅니다. 예측되면 공격자가 패킷을 위조해 끼워 넣기 쉬워지기 때문입니다.
  3. **제어 플래그** — TCP 헤더 안의 1비트짜리 신호들입니다.

| 플래그 | 이름 | 뜻 (한 줄) |
|:---:|---|---|
| **SYN** | Synchronize | **연결을 시작**합니다. 시퀀스 번호를 동기화하자고 제안 |
| **ACK** | Acknowledgment | **잘 받았습니다.** `ack` 번호 = "다음엔 이 번호를 주세요" |
| **FIN** | Finish | **이 방향으로는 더 보낼 데이터가 없습니다.** 연결 종료 요청 |
| **RST** | Reset | 연결을 즉시 **리셋**합니다. 닫힌 포트에 접속했을 때 돌아오는 거절(Day 15 `Connection refused`) |

> **한 줄 감각:** "핸드셰이크는 **번호표를 교환하는 전화 통화**다 — `SYN`은 '여보세요? 제 번호표는 1000번이에요', `ACK`는 '1000번 잘 받았어요, 다음은 1001번 주세요'."

---

## 3-Way Handshake — 연결 수립 (전화 통화 "여보세요?")

### 전화 통화 비유

| 단계 | 전화 통화 | 패킷 플래그 | 하는 일 |
|:---:|---|---|---|
| ① | **"여보세요?"** | **SYN** | 클라이언트가 연결하고 싶다고 요청하며 내 **ISN(`seq=x`)** 을 알려 줌 |
| ② | **"네, 잘 들려요! 제 말 들려요?"** | **SYN + ACK** | 서버가 요청을 받았다는 확인(`ack=x+1`)과 함께 자기 **ISN(`seq=y`)** 을 알려 줌 |
| ③ | **"네, 시작해요!"** | **ACK** | 클라이언트가 서버의 번호표도 받았다고 확인(`ack=y+1`) → 양쪽 모두 대화 시작 |

### 패킷 교환 그림 (문서용 예시 IP·포트)

```text
클라이언트 192.0.2.10:54321                          서버 203.0.113.7:443
   │                                                       │
   │ ① SYN            seq=1000                             │  (클라이언트: SYN_SENT)
   ├──────────────────────────────────────────────────────▶│  (서버: SYN_RECEIVED — 반쯤 열린 연결)
   │                                                       │
   │ ② SYN+ACK        seq=5000   ack=1001                  │
   │◀──────────────────────────────────────────────────────┤
   │                                                       │
   │ ③ ACK            seq=1001   ack=5001                  │
   ├──────────────────────────────────────────────────────▶│
   │                                                       │
   │              ESTABLISHED ◀── 데이터 전송 시작 ──▶ ESTABLISHED
```

- **숫자를 읽는 법:**
  - ① 클라이언트가 `seq=1000`으로 시작 → **SYN 플래그도 시퀀스 번호 1개를 소비**합니다. 그래서 서버는 "다음에 1001번을 기대한다"는 뜻으로 **`ack=1001`** 을 보냅니다.
  - ② 서버는 자기 번호 `seq=5000`을 알려 주고, 클라이언트는 "서버의 다음 번호는 5001"이라고 **`ack=5001`** 로 답합니다.
  - ③ 이 `ACK`가 도착하면 양쪽 모두 **`ESTABLISHED`** — 이제부터 `seq`·`ack`를 주고받으며 실제 데이터(HTTP 요청·게임 패킷)가 흐릅니다.
- **왜 3단계일까? (2-Way면 안 되는 이유)**
  - 서버 입장에서 ① `SYN`만 받고 연결을 열어 버리면, 그 `SYN`이 **예전 연결에서 늦게 도착한 낡은 패킷**이거나 **공격자가 출발지 IP를 위조해 보낸 것**일 수 있습니다. 클라이언트가 ③ `ACK`로 "그거 내 거 맞다"고 확인해 줘야 서버도 안심하고 연결을 성립시킵니다.
  - 클라이언트 입장에서도 ② `SYN+ACK`를 받아야 **서버의 번호표**를 알 수 있어 양방향 통신이 가능합니다.
- **상태 전이 한눈에:**

| 주체 | 시작 | ① 후 | ② 후 | ③ 후 |
|---|---|---|---|---|
| **클라이언트** | `CLOSED` | `SYN_SENT` | `SYN_SENT` (ACK 보낼 준비) | **`ESTABLISHED`** |
| **서버** | `LISTEN` | `SYN_RECEIVED` (SYN Backlog에 자리) | `SYN_RECEIVED` | **`ESTABLISHED`** |

- **패킷이 유실되면?** 클라이언트가 `SYN`을 보내고 `SYN+ACK`를 못 받으면 일정 시간 뒤 **`SYN`을 다시 보냅니다**(재전송, 점점 간격을 늘림). 서버도 `SYN+ACK`를 못 받으면 다시 보냅니다. 이 재전송을 기다리는 **「반쯤 열린 연결(`SYN_RECEIVED`)」** 이 SYN Flooding의 표적입니다.
- **실무 확인:** `ss -tan state established`(맺어진 연결), `ss -tan state syn-recv`(아직 ③을 못 받은 반쯤 열린 연결), `ss -s`(상태별 소켓 요약).

---

## 4-Way Handshake — 연결 종료 (두 방향을 각각 닫는다)

- 연결을 닫을 때는 **보낼 데이터가 아직 남아 있을 수 있습니다.** 그래서 서버는 클라이언트의 `FIN`을 받자마자 "알겠어요(`ACK`)"만 보내고, **남은 데이터를 다 보낸 뒤에** 자기 `FIN`을 보냅니다. 이 사이에 "남은 데이터 전송"이 끼어들기 때문에 **3단계가 아니라 4단계**가 됩니다.
- 이렇게 **한 방향만 먼저 닫고, 반대 방향은 아직 열려 있는 상태**를 **반만 닫힘(Half-Close)** 이라고 합니다.

### 단계별 정리

| 단계 | 보내는 쪽 | 패킷 | 상태 변화 | 의미 |
|:---:|---|---|---|---|
| ① | Active Close (보통 클라이언트) | **FIN** (`seq=u`) | `ESTABLISHED` → **`FIN_WAIT_1`** | "저는 더 보낼 게 없어요. 이 방향 닫을게요" |
| ② | Passive Close (서버) | **ACK** (`ack=u+1`) | `ESTABLISHED` → **`CLOSE_WAIT`** / 클라이언트 → **`FIN_WAIT_2`** | "알겠어요. 근데 보낼 게 남아서 조금만 기다려 주세요" |
| ③ | Passive Close (서버) | (남은 데이터 전송 후) **FIN** (`seq=v`) | `CLOSE_WAIT` → **`LAST_ACK`** | "저도 이제 다 보냈어요. 이 방향 닫을게요" |
| ④ | Active Close (클라이언트) | **ACK** (`ack=v+1`) | 클라이언트 → **`TIME_WAIT`** / 서버는 ACK 받으면 `CLOSED` | "네, 잘 받았어요. 끊습니다" |

### 패킷 교환 그림

```text
클라이언트 (Active Close)                           서버 (Passive Close)
   │ ESTABLISHED                                         │ ESTABLISHED
   │ ① FIN            seq=u                              │
   ├──────────────────────────────────────────────────────▶│  (서버: CLOSE_WAIT)
   │ ② ACK            ack=u+1                            │
   │◀──────────────────────────────────────────────────────┤
   │ (FIN_WAIT_2)                                         │  ← 남은 데이터 전송 중…
   │                                                       │
   │ ③ FIN            seq=v                              │
   │◀──────────────────────────────────────────────────────┤  (서버: LAST_ACK)
   │ ④ ACK            ack=v+1                            │
   ├──────────────────────────────────────────────────────▶│  (서버: CLOSED)
   │ (TIME_WAIT)                                          │
   │        … 2MSL 동안 대기 (리눅스 기본 60초) …            │
   │ CLOSED                                                │
```

### 상태 이름 헷갈리지 않기

- **`FIN_WAIT_1` → `FIN_WAIT_2`** — 먼저 끊는 쪽(Active Close)이 `FIN`을 보내고 상대의 마지막 `FIN`을 기다리는 상태입니다.
- **`CLOSE_WAIT`** — `FIN`을 받은 쪽(Passive Close)이 `ACK`는 보냈지만, **아직 내 애플리케이션이 `close()`를 호출하지 않아** 머무는 상태입니다. 서버에 `CLOSE_WAIT`가 수천 개 쌓여 있으면 대부분 **앱이 소켓을 반환하지 않는 버그**(예: 예외 처리에서 `close()` 누락)입니다. 네트워크 문제가 아닙니다.
- **`LAST_ACK`** — Passive Close가 자기 `FIN`까지 보내고 마지막 `ACK`를 기다리는 상태입니다.
- **`TIME_WAIT`** — 마지막 `ACK`를 보낸 **Active Close** 쪽이 잠시 머무는 상태입니다. 아래에서 자세히.
- **누가 Active Close인가?** `FIN`을 **먼저** 보내는 쪽입니다. 평소 HTTP에서는 클라이언트가 먼저 끊지만, 서버가 `Connection: close`로 먼저 끊거나 타임아웃으로 정리하면 **서버 쪽에 `TIME_WAIT`** 가 생깁니다.

---

## TIME_WAIT — 먼저 끊은 쪽이 왜 잠시 기다릴까

- 마지막 `ACK`를 보낸 **Active Close** 는 바로 소켓을 없애지 않고 **`TIME_WAIT`** 상태에서 **2MSL** 동안 기다렸다가 닫습니다.
  - **MSL(Maximum Segment Lifetime)** = 세그먼트가 네트워크에 머물 수 있는 최대 시간. 2MSL은 "상대가 다시 보낼 수 있는 최대 시간(1 MSL) + 내 ACK가 도달할 시간(1 MSL)"입니다.
  - 리눅스는 2MSL을 **고정 60초**로 구현합니다.

### 이유 두 가지

| 이유 | 무슨 일이 일어날 수 있는데? | TIME_WAIT가 막는 방법 |
|:---:|---|---|
| ① **마지막 ACK 유실 대비** | ④ `ACK`가 중간에 사라지면, 서버(`LAST_ACK`)는 `FIN`을 **다시 보냅니다**. 그때 Active Close가 이미 사라졌으면 서버는 **`RST`** 를 받고 "연결이 비정상 종료됐다"고 오해합니다. | 아직 소켓이 살아 있으니, 다시 온 `FIN`에 **`ACK`를 다시 보내 줄 수 있음** |
| ② **옛 패킷이 새 연결에 섞이는 것 차단** | 같은 4-tuple(출발 IP·포트, 도착 IP·포트)로 바로 새 연결을 열면, **이전 연결의 늦게 도착한 패킷**이 새 연결의 데이터로 잘못 들어갈 수 있습니다. | 2MSL을 기다려 옛 연결의 패킷이 **네트워크에서 전부 수명이 끝나도록** 한 뒤 같은 조합을 재사용 |

> **한 줄 감각:** "TIME_WAIT는 **가게 문을 닫고도 2분 더 서 있는 사장님**이다 — 손님이 '아까 계산 틀렸어요' 하고 다시 오면 받아 줘야 하고(ACK 재전송), 방금 나간 손님이 두고 간 물건(늦은 패킷)이 다음 손님에게 섞이지 않게 하려고."

### TIME_WAIT가 쌓이면? — 임시 포트 고갈(Ephemeral Port Exhaustion)

- TCP 연결은 **출발지 IP:포트 ↔ 도착지 IP:포트** 의 4-tuple로 구분합니다. 연결을 맺을 때 보통 클라이언트·아웃바운드 요청 쪽은 OS가 빌려주는 **임시 포트(Ephemeral Port)** 를 하나 씁니다.
  - 리눅스 기본 범위: **32768 ~ 60999** → 약 **2.8만 개**.
- `TIME_WAIT` 소켓은 **같은 4-tuple로 바로 재사용할 수 없습니다.** 만약 API 서버가 인증 서버·DB에 요청할 때마다 **새 TCP 연결을 열고 닫는다면**, 초당 수백 연결 × 60초 대기 = 순식간에 2.8만 개가 차고, 그다음부터는 **`connect: Cannot assign requested address`** 오류로 새 연결을 못 맺습니다.
- 계산 감각: 임시 포트 28,000개 ÷ 60초 ≈ **초당 약 470개**가 같은 도착지(IP:포트)로 향하는 짧은 연결의 상한입니다.
- 서버가 먼저 `FIN`을 보내는 구조라면 `TIME_WAIT`가 **서버 쪽**에 쌓입니다. 이때는 새 연결을 받는 것은 계속되지만, 서버가 다른 서비스로 **아웃바운드 연결**을 맺을 때 쓰는 임시 포트·소켓 메모리를 압박합니다.

### 대응 — "TIME_WAIT를 없애는" 게 아니라 "연결을 재사용한다"

| 대응 | 어떻게 | 효과 |
|---|---|---|
| **HTTP Keep-Alive** | 한 TCP 연결로 여러 요청·응답을 주고받음(HTTP/1.1 기본) | 연결당 핸드셰이크 1번뿐 → TIME_WAIT·RTT 모두 감소 |
| **커넥션 풀(Connection Pool)** | 미리 맺어 둔 연결을 돌려 씀 — DB(HikariCP 등), HTTP 클라이언트 | 요청마다 새 연결·TIME_WAIT 안 생김 |
| **리버스 프록시 · ALB** | 클라이언트와는 연결을 길게 유지(keep-alive), 백엔드로는 **커넥션 풀**로 재사용 | 앞단 연결 수 폭주를 흡수(Day 8·13). ALB 기본 idle timeout 60초 |
| **임시 포트 범위 확장** | `net.ipv4.ip_local_port_range` 를 `1024 65535`처럼 넓힘 | 늘리지만 근본 해법은 아님 |
| **아웃바운드 연결의 목적지 분산** | 같은 도착지에만 몰리지 않게 | 4-tuple 조합 수 증가 |
| **커널 옵션(보조)** | `net.ipv4.tcp_tw_reuse`(타임스탬프가 켜진 환경에서 **아웃바운드 새 연결**에 한해 TIME_WAIT 재사용), `net.ipv4.tcp_max_tw_buckets` | 상황에 따라 주의해서. `tcp_tw_recycle`은 NAT 뒤 여러 클라이언트에서 문제를 일으켜 **리눅스 4.12에서 제거** — 쓰지 말 것 |
| **`SO_REUSEADDR`** | 서버가 TIME_WAIT 소켓이 있어도 **같은 로컬 포트에 `bind()`** 허용 | 서버 재시작이 바로 되게 함. 단, 같은 4-tuple로 새 연결을 만드는 것은 아님 |

- **흔한 오해:** "TIME_WAIT가 많으면 서버가 위험하다" — 아닙니다. 짧은 연결이 많은 서비스라면 정상적으로도 수만 개가 생깁니다. 문제 신호는 **임시 포트 고갈(새 연결 실패)·특정 포트에 TIME_WAIT 급증·앱이 매번 새 연결을 여는 정황**입니다.

---

## 게임 인프라 · 보안 실무 관점

### 1) SYN Flooding — 3-Way의 1단계(`SYN`)를 악용한다 (Day 14 연결)

- Day 14에서 배운 **SYN Flooding** 이 바로 오늘의 3-Way Handshake 구조를 노린 공격입니다.
  1. 공격자는 **출발지 IP를 위조**해 `SYN`만 대량 전송합니다.
  2. 서버는 `SYN`을 받을 때마다 **`SYN_RECEIVED`(반쯤 열린 연결)** 자리를 **SYN Backlog(SYN queue)** 에 잡아 두고 `SYN+ACK`를 보낸 뒤 클라이언트의 `ACK`를 기다립니다.
  3. 공격자는 `ACK`를 보내지 않으므로 그 자리는 재전송이 끝날 때까지(수십 초) 점유됩니다. 대기열이 가득 차면 **정상 유저의 `SYN`이 들어갈 자리가 없어** 새 접속이 막힙니다.

```text
정상 유저        SYN ─────▶ ┌───────────────────────────┐
                             │  서버 SYN Backlog (대기열)  │
공격자 (IP 위조)  SYN ─────▶ │  [SYN_RECEIVED][SYN_RECEIVED]...  가득 참! │
                SYN ─────▶ └───────────────────────────┘
                             (공격자는 ACK를 보내지 않음 → 자리만 점유)
```

- **방어 — 한 겹이 아니라 여러 겹으로:**
  - **SYN Cookie** — 서버가 대기열에 자리를 잡지 않고, 클라이언트의 `SYN` 정보를 압축한 값을 **자기 ISN(쿠키)으로 계산**해 `SYN+ACK`에 실어 보냅니다. 클라이언트가 보낸 `ACK`의 값이 맞아떨어지면 그때 비로소 연결 자리를 만듭니다. **진짜 클라이언트(=ACK를 보내는 쪽)만** 자원을 쓰게 됩니다. (리눅스 `net.ipv4.tcp_syncookies=1`)
  - **AWS Shield / WAF** — Shield는 L3/L4 대량 공격(SYN·UDP Flood)을 엣지에서 흡수하고, WAF의 **속도 기반 규칙(Rate-based Rule)** 은 L7 요청 폭주를 IP 단위로 제한합니다. 로드밸런서(NLB/ALB)가 앞단에서 **SYN 프록시**처럼 동작해 백엔드에는 완성된 연결만 전달하기도 합니다.
  - **Rate Limiting** — IP·서브넷·계정 단위로 초당 연결·요청 수 상한(Day 13 Nginx `limit_req` 등).
  - **커널 튜닝** — `net.core.somaxconn`(accept 대기열), `net.ipv4.tcp_max_syn_backlog`(SYN 대기열) 크기 조정, `net.ipv4.tcp_synack_retries`(SYN+ACK 재전송 횟수) 낮춰 점유 시간을 줄임.
- **확인 명령:**
  - `ss -lnt` — LISTEN 소켓의 `Recv-Q`(현재 대기 중인 연결 수) / `Send-Q`(최대 backlog)
  - `ss -tan state syn-recv | wc -l` — 반쯤 열린 연결 수
  - `ss -s` — 상태별 소켓 요약, `nstat -az | grep -i -E 'Syn|Listen'` — SYN 드롭·쿠키 통계

### 2) TIME_WAIT 누적 → 포트 고갈 — 짧은 연결이 폭주할 때

- 게임 서비스의 **로그인·API 서버**처럼 요청마다 응답이 짧은 서비스는 연결 생성/종료가 잦습니다. 특히 마이크로서비스 구조에서 **서버 A → 서버 B** 로 매 요청마다 새 HTTP 연결을 열면, A는 **클라이언트 입장**이 되어 아웃바운드 임시 포트와 `TIME_WAIT`를 소비합니다.
- 증상: 신규 로그인·API 호출이 간헐적으로 실패하며 로그에 `Cannot assign requested address` / `connect: connection timed out` · `ss -s`에 `TIME-WAIT` 수가 비정상적으로 높음.
- **대응 우선순위:**
  1. **연결 재사용이 1순위** — HTTP 클라이언트·프록시·ALB에서 Keep-Alive/커넥션 풀을 켜서 **짧은 연결 수 자체를 줄임**.
  2. **적절한 타임아웃 정렬** — ALB·프록시·앱의 idle timeout을 서로 맞춰서, 한쪽이 먼저 끊어 생기는 불필요한 `TIME_WAIT`·`RST`를 줄임.
  3. **관측** — `ss -tan state time-wait | wc -l` 로 개수, `ss -tan state time-wait | awk '{print $4}' | cut -d: -f2 | sort | uniq -c | sort -rn | head` 로 어느 포트·피어에 몰렸는지 확인.
  4. **커널 옵션은 보조** — 임시 포트 범위 확장·`tcp_tw_reuse` 등은 근본 해결이 아니므로, 연결 재사용을 먼저 손봅니다.
- **면접 한 줄 대답:** "짧은 연결이 폭주하면 TIME_WAIT가 60초 동안 4-tuple을 붙잡고 있어 임시 포트가 고갈됩니다. 그래서 HTTP Keep-Alive와 커넥션 풀, ALB·리버스 프록시의 커넥션 재사용으로 연결 수를 줄이고, `ss -s`·`ss -tan state time-wait`로 모니터링합니다."

### 3) 상태별 소켓을 읽는 법 — "지금 서버가 어디서 막혔나"

| 상태 | 누구의 상태인가 | 의미 | 많으면 의심할 것 |
|---|---|---|---|
| `LISTEN` | 서버 | 연결을 기다리는 포트 | 정상 |
| `SYN_RECV` | 서버 | 3-Way 1단계 `SYN`만 받은 반쯤 열린 연결 | **SYN Flooding** · 백로그 부족 |
| `ESTABLISHED` | 양쪽 | 연결 성립·데이터 교환 중 | 정상 (급감하면 끊김·타임아웃) |
| `FIN_WAIT_1/2` | Active Close | 내가 먼저 `FIN`을 보냄, 상대 `FIN` 대기 | 상대가 `FIN`을 안 보내면 적체 |
| `CLOSE_WAIT` | Passive Close | 상대 `FIN` 받고 `ACK` 했는데 **앱이 `close()` 안 함** | **애플리케이션 버그**(소켓 반환 누락) |
| `LAST_ACK` | Passive Close | 내 `FIN` 보내고 마지막 `ACK` 대기 | 일시적 정상 |
| `TIME_WAIT` | Active Close | 마지막 `ACK` 후 2MSL 대기 | **임시 포트 고갈** · 짧은 연결 폭주 |

---

## 자주 헷갈리는 구분

| 헷갈리는 것 | 이렇게 정리 |
|---|---|
| **SYN vs FIN** | `SYN` = **연결 시작**(3-Way 1단계), `FIN` = **연결 종료**(4-Way). 클라이언트가 보내는 **첫 패킷은 언제나 SYN** |
| **3-Way vs 4-Way** | 열 때는 서버가 `SYN+ACK`를 한 번에 합쳐 보내 **3단계**, 닫을 때는 `ACK`와 `FIN` 사이에 "남은 데이터 전송"이 끼어들어 **4단계** |
| **Active Close vs Passive Close** | **먼저 `FIN`을 보내는 쪽이 Active Close** → `TIME_WAIT`는 Active 쪽에 생김. 평소엔 클라이언트지만, **서버가 먼저 끊으면 서버에 `TIME_WAIT`** |
| **TIME_WAIT vs CLOSE_WAIT** | `TIME_WAIT` = **Active Close가 정상 종료 후 2MSL 대기** / `CLOSE_WAIT` = **Passive Close의 앱이 `close()`를 안 해서 머무는 상태**(앱 버그) |
| **TIME_WAIT vs SYN_RECEIVED** | `TIME_WAIT`는 **정상적으로 끝난 연결**의 안전 대기 / `SYN_RECEIVED`는 **아직 연결이 끝나지 않은 반쯤 열린 연결**(SYN Flood가 쌓는 것) |
| **TIME_WAIT가 많으면 무조건 문제?** | 아니다. 짧은 연결이 많은 서비스는 정상적으로도 많다. 문제 신호는 **임시 포트 고갈·새 연결 실패·특정 피어에 급증** |
| **`tcp_tw_recycle`로 없애면?** | NAT 뒤 여러 클라이언트의 타임스탬프를 오판해 연결을 끊어 버려 **리눅스 4.12에서 제거**. `tcp_tw_reuse`는 아웃바운드 새 연결에 한해 쓰는 보조 옵션 |
| **RST vs FIN** | `FIN`은 "정중한 종료 요청", `RST`는 "즉시 리셋". 닫힌 포트에 접속하면 `RST` → 클라이언트는 **Connection refused**(Day 15) |
| **ISN은 왜 랜덤?** | 번호를 예측할 수 있으면 공격자가 패킷을 위조·끼워 넣기 쉬움. 연결마다 예측 불가능한 값으로 시작 |
| **ACK 번호 vs 시퀀스 번호** | `seq` = **내가 보내는 데이터의 번호**, `ack` = **상대에게 "다음엔 이 번호를 주세요"라고 알려 주는 번호**. `SYN`·`FIN`도 번호 1개를 소비 |

---

## 핵심 용어 정리

| 용어 | 뜻 (한 줄) |
|---|---|
| **TCP 3-Way Handshake** | 연결 수립 절차 — `SYN` → `SYN+ACK` → `ACK` |
| **TCP 4-Way Handshake** | 연결 종료 절차 — `FIN` → `ACK` → `FIN` → `ACK` |
| **SYN (Synchronize)** | 연결 시작·시퀀스 번호 동기화 플래그. 시퀀스 번호 1개 소비 |
| **ACK (Acknowledgment)** | "잘 받았습니다" 확인. `ack` 번호 = 다음에 받기를 기대하는 시퀀스 |
| **FIN (Finish)** | "이 방향으로 더 보낼 데이터가 없다"는 종료 요청. 1개 소비 |
| **RST (Reset)** | 연결을 즉시 리셋. 닫힌 포트 거부(Connection refused)·비정상 종료 |
| **ISN (Initial Sequence Number)** | 연결 시작 시 양쪽이 각자 정하는 첫 시퀀스 번호(예측 불가한 랜덤) |
| **Half-open (`SYN_RECEIVED`)** | `SYN`은 받았지만 아직 최종 `ACK`가 오지 않은 반쯤 열린 연결. SYN Flood가 채우는 대상 |
| **Half-close (`CLOSE_WAIT`)** | 한 방향만 닫힌 상태. `FIN` 받은 쪽이 `ACK` 후 남은 데이터를 마저 보낼 수 있음 |
| **Active Close / Passive Close** | 먼저 `FIN`을 보내는 쪽(→ `TIME_WAIT`) / `FIN`을 받고 나중에 닫는 쪽(→ `CLOSE_WAIT`·`LAST_ACK`) |
| **TIME_WAIT** | Active Close가 마지막 `ACK` 후 2MSL 동안 유지하는 안전 대기 상태 |
| **MSL (Maximum Segment Lifetime)** | 세그먼트가 네트워크에 머물 수 있는 최대 시간. `TIME_WAIT`는 보통 2MSL, 리눅스는 60초 |
| **SYN Backlog / SYN Queue** | 아직 `ACK`를 못 받은 half-open 연결 대기열. 가득 차면 새 연결 거부 |
| **SYN Cookie** | 대기열에 자리를 잡지 않고 `ISN`에 상태를 압축해 담아 `SYN+ACK`를 보내는 SYN Flood 방어 기법 |
| **Ephemeral Port (임시 포트)** | 클라이언트·아웃바운드 연결의 출발 포트로 쓰는 범위. 리눅스 기본 32768~60999(약 2.8만 개) |
| **Ephemeral Port Exhaustion** | 임시 포트·4-tuple 고갈로 새 연결을 못 맺는 상황(TIME_WAIT 누적 시 발생) |
| **4-tuple** | 연결을 구분하는 조합 — 출발 IP·출발 포트·도착 IP·도착 포트 |
| **Keep-Alive** | 한 TCP 연결을 여러 요청에 재사용. 핸드셰이크·TIME_WAIT 비용 감소 |
| **Connection Pool (커넥션 풀)** | 미리 맺어 둔 연결을 돌려 쓰는 풀(DB·HTTP 클라이언트·ALB·리버스 프록시) |
| **SO_REUSEADDR** | TIME_WAIT 소켓이 있어도 서버가 같은 로컬 포트에 `bind()`할 수 있게 하는 옵션 |

---

## 확인 문제

> **Q. TCP 3-Way Handshake에서 클라이언트가 서버에 보내는 첫 연결 요청 패킷은 FIN이다. (O / X)**

<details>
<summary>정답과 해설 보기 (먼저 O/X를 정한 뒤 펼쳐 보세요)</summary>

> **정답: X**
> ① 3-Way Handshake는 **연결을 여는** 절차입니다. 클라이언트가 처음 보내는 패킷은 **`SYN`**(Synchronize, "여보세요?")이고, 서버가 **`SYN+ACK`**(`seq=y`, `ack=x+1`)로 답한 뒤 클라이언트가 **`ACK`**(`ack=y+1`)를 보내면 양쪽이 `ESTABLISHED`가 됩니다.
> ② **`FIN`**(Finish)은 반대로 **연결을 닫는** 4-Way Handshake에서 보내는 패킷입니다. 먼저 끊는 쪽이 `FIN` → 받은 쪽이 `ACK` → 남은 데이터를 다 보낸 뒤 `FIN` → 마지막 `ACK` 순서로 닫습니다.
> ③ 정리하면 **SYN = 시작(열기)**, **FIN = 끝(닫기)**, **ACK = 확인**, **RST = 즉시 리셋**. 첫 연결 요청은 언제나 `SYN`입니다.
> ④ 이 3-Way의 1단계(`SYN`)만 대량으로 보내 `ACK`를 받지 않는 것이 Day 14의 **SYN Flooding**이고, 그 대기열이 **SYN Backlog**입니다. 방어가 **SYN Cookie**이고요.
> ⑤ 연결을 닫은 뒤 먼저 끊은 쪽이 잠시 머무는 상태가 **TIME_WAIT**(2MSL, 리눅스 60초)입니다 — 마지막 `ACK` 유실 대비와 늦은 패킷 차단이 이유입니다.

</details>

## 오늘의 3줄 정리

1. **연결 시작은 3-Way** — `SYN(여보세요?) → SYN+ACK(네 잘 들려요, 제 말 들려요?) → ACK(네 시작해요!)`. 서로 준비 상태와 **시퀀스 번호(ISN)** 를 확인하고 양쪽 `ESTABLISHED`.
2. **연결 종료는 4-Way** — `FIN → ACK → (남은 데이터 전송 후) FIN → ACK`. TCP는 양방향이라 한 방향만 먼저 닫는 **반만 닫힘(half-close)** 이 가능하고, 서버가 보낼 게 남아 있으면 `FIN`을 미룹니다. **먼저 끊은 쪽(Active Close)** 은 마지막 `ACK` 뒤 **TIME_WAIT(2MSL)** 에서 잠시 기다립니다(마지막 ACK 유실 재전송 + 옛 패킷 차단).
3. **실무 연결** — **SYN Flooding**(3-Way 1단계 악용)은 **SYN Cookie·Shield/WAF·Rate Limiting**으로, **TIME_WAIT 누적에 따른 임시 포트 고갈**은 **Keep-Alive·커넥션 풀(리버스 프록시/ALB)** 로 막습니다. `ss -s`·`ss -tan state time-wait`·`ss -tan state syn-recv`로 눈으로 확인합니다.

---

## 다음에 이어서 볼 것

- **TCP 흐름 제어·혼잡 제어** — 수신 윈도우, Slow Start·혼잡 회피·빠른 재전송 (게임 서버 레이턴시와 연결)
- **연결 상태 직접 그려 보기** — `ss -tan`으로 `ESTABLISHED`·`TIME_WAIT`·`CLOSE_WAIT`·`SYN_RECV` 전이를 눈으로 보고, `tcpdump`로 SYN·FIN 패킷 잡아 보기(실습 가능해지면)
- **Keep-Alive·커넥션 풀 핸즈온** — Nginx upstream `keepalive`, ALB idle timeout, 앱 HTTP 클라이언트 풀을 설정해 `TIME_WAIT` 감소 확인
- **SYN Cookie·백로그 튜닝** — `net.core.somaxconn`, `net.ipv4.tcp_max_syn_backlog`, `net.ipv4.tcp_syncookies` 값 확인
- **TCP Fast Open(TFO)** — `SYN`에 데이터를 싣는 방식, QUIC·HTTP/3가 핸드셰이크를 줄이는 방법과 비교
- **TLS 핸드셰이크와의 관계(Day 7)** — TCP 3-Way가 끝나야 TLS 핸드셰이크가 시작됨 → 연결 지연이 몇 RTT인지 계산해 보기
- **프록시·로드밸런서의 연결 종료** — ALB 커넥션 드레이닝, Nginx graceful shutdown, 무중단 배포
- **방화벽·보안 그룹의 상태 저장(stateful)** — SG가 연결 상태를 기억해 응답 트래픽을 자동 허용(Day 5)
- 그 밖에 아직 안 본 주제: **DHCP**, **스토리지(S3)**, **모니터링(CloudWatch 지표·알람)**

---

## 내가 이해한 비유

> **여기는 내가 직접 채우는 칸입니다.** 오늘 배운 TCP 3-Way Handshake · 4-Way Handshake · TIME_WAIT를 **내 말로** 비유해 적어 보세요.
>
> - **3-Way Handshake**를 **"전화 통화를 시작할 때의 ______ → ______ → ______"** 로 써 보세요.
> - **4-Way Handshake**를 **"전화를 끊을 때 ______"** 에 빗대어, 왜 3단계가 아니라 4단계인지 함께 써 보세요.
> - **TIME_WAIT**를 **"______가 문을 닫고도 ______만큼 더 서 있는 이유"** 형태로 써 보세요. (두 가지 이유: 마지막 ACK 유실 / 늦게 온 옛 패킷)
> - **SYN Flooding**이 3-Way의 어느 단계를 악용하는지, **SYN Cookie**가 그것을 어떻게 막는지 한 줄.
> - **TIME_WAIT 누적 → 포트 고갈**을 **"______"** 로 비유하고, 해결책(Keep-Alive)을 한 줄.
>
> _(아직 비어 있음 — 직접 작성)_
