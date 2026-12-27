# Day 23: HTTP 폴링(Polling) vs WebSocket · 실시간 양방향 통신과 게임 로비·채팅 (2026-12-27)

**한 줄 요약:** 일반 **HTTP** 는 클라이언트가 먼저 물어야 서버가 답하는 **요청-응답 단방향** 구조라서, 서버가 먼저 "새 채팅 왔어!", "매칭 잡혔어!"라고 말을 걸기 어렵습니다. 그래서 **Short Polling**(1초마다 "새 거 있어?" 계속 묻기) → **Long Polling**(새 이벤트가 생길 때까지 서버가 응답을 붙잡고 있다가 바로 내려주기) → **WebSocket**(HTTP 핸드셰이크 `Upgrade: websocket` ⇄ `101 Switching Protocols` 로 **같은 TCP 연결을 업그레이드**해 하나의 열린 통로로 **실시간 양방향** 통신, 프레임 헤더 최소 2바이트) 순으로 발전했고, 게임 인프라에서는 **열린 연결 수만큼 메모리와 파일 디스크립터(FD) 점유**, **Ping/Pong 하트비트**, **재연결 폭주(Thundering Herd) → 지수 백오프 + 랜덤 지터**, 그리고 **초당 수십 번 쏘는 FPS 위치 동기화는 여전히 UDP** 라는 운영 감각이 핵심입니다.

---

## 문제 — "채팅이 1초 늦게 떠요" · "매칭 잡힌 걸 서버가 먼저 알려 주질 못해요"

- 같은 날 네 팀에서 실시간 통신 관련 신고가 들어왔습니다.

```text
[게임 클라이언트] "친구가 보낸 귓말이 1초쯤 늦게 뜨고, 가끔 같은 메시지가 두 번씩 뜨기도 해요."
[매칭 서버]       "매칭이 잡혔는지 클라이언트가 계속 물어보게 만들었더니, 대기자 10만 명일 때
                 1초에 10만 건의 빈 요청이 들어와요. DB 조회는 하는데 돌려줄 게 비어 있어요."
[로비 서버]       "로비 인원·방 상태가 바뀔 때마다 10만 명이 동시에 새로고침을 눌러서 CPU가 터져요."
[인프라팀]        "오늘 WebSocket을 붙였는데 ①재배포할 때마다 수만 명이 한꺼번에 재접속해서
                 서버가 죽고 ②60초쯤 아무 말 없으면 연결이 조용히 끊겨요 ③연결이 늘자
                 'Too many open files'가 뜹니다."
```

- 겉으로는 다 "실시간 통신 문제"지만 원인이 갈립니다.
  - **1초 지연·중복 메시지** → 클라이언트가 **주기적으로 물어보는(Polling)** 구조라 주기만큼 지연 + 같은 메시지를 두 번 처리(멱등성·메시지 ID 없음) → **WebSocket(또는 Long Polling) + 커서(`since`)·메시지 ID로 중복 제거**.
  - **대기자 10만 × 1회/초 = 10만 RPS 빈 응답** → **Short Polling**의 빈 응답·헤더 낭비 → **Long Polling 또는 WebSocket**으로 "변경이 있을 때만" 주고받기.
  - **상태가 바뀔 때마다 전원이 새로고침** → HTTP로 상태를 **되묻기**만 하면 안 됨 → 연결을 열어 두고 **서버가 변경을 밀어 주기(WebSocket room broadcast / Pub/Sub)**.
  - **재배포 직후 재접속 폭주** → 클라이언트가 고정 간격(0~1초)으로 즉시 재시도 → **지수 백오프 + 랜덤 지터** + 서버 쪽 **connection draining**.
  - **60초 유휴면 조용히 끊김** → 중간 **LB·프록시 idle timeout**(ALB 기본 60초, Nginx `proxy_read_timeout` 60초) → **Ping/Pong 하트비트(20~30초)** 또는 타임아웃 조정.
  - **`Too many open files`** → 열린 소켓 하나가 **FD 1개** → `ulimit -n`·커널 파라미터·노드당 연결 수 용량 산정.

| 증상 | 먼저 하는 확인 | 원인 감각 |
|---|---|---|
| 메시지가 주기만큼 늦게 뜸 / 같은 메시지 중복 | 클라이언트 폴링 간격(`setInterval`), 서버 로그의 같은 요청 반복, `since`·메시지 ID 처리 | **Short Polling** 지연 + 멱등성 없음 → 커서·중복 제거, WebSocket 전환 |
| 요청 수가 접속자 수 × N/초, 응답 대부분 빈 배열 | LB·APM의 RPS, 요청 경로·응답 크기, 폴링 간격 | **빈 폴링** 과다 → 간격 조정·Long Polling·WebSocket |
| 새로고침 폭주로 CPU 상승 | 상태 조회 API 호출 패턴(같은 시각 몰림), 캐시 여부 | 상태 **구독(push)** 부재 → WebSocket + 채널별 브로드캐스트 |
| 101이 안 옴 / 핸드셰이크 400·403·426·502 | `curl`로 핸드셰이크 직접 확인, Nginx/ALB 로그, `Upgrade`·`Connection` 헤더 전달 여부 | 프록시가 **Upgrade 헤더를 안 넘김**, Origin·인증 실패, 버전(13) 불일치 |
| 연결이 자꾸 끊김(1006) / 1분쯤 자리 비움 | 끊긴 시각의 간격(60초?), 하트비트 유무, LB idle timeout·Nginx 타임아웃 | **idle timeout** 또는 **half-open 연결** → Ping/Pong 20~30초 |
| 재배포·장애 직후 연결 급증·서버 다운 | 재연결 간격 분포(같은 시각 몰림?), close code(1001·1012·1006), accept backlog | **Thundering Herd** → 지수 백오프 + 지터 + 드레인 |
| `Too many open files` / `accept` 실패 | `ulimit -n`, systemd `LimitNOFILE`, `ss -tn \| wc -l`, `/proc/<pid>/fd` | **FD 고갈** → 한도·용량 산정(fd 1개 = 연결 1개) |
| 연결은 있는데 상대가 죽어 있음 | 하트비트 pong 누락, `ss -tn`의 ESTABLISHED 수, 앱 presence | **half-open 연결** 미정리 → pong N회 없으면 끊기 |
| 브라우저에서 `ws://` 연결이 차단·경고 | 페이지가 `https`인데 `ws://`를 쓰는지 | 혼합 콘텐츠 차단 → **`wss://`(443, TLS)** |

- 오늘의 목표는 **"왜 일반 HTTP로는 서버가 먼저 말을 걸 수 없는지, Short/Long Polling이 어떻게 그걸 흉내 내고 무엇을 대가로 치르는지, WebSocket 핸드셰이크(`Upgrade: websocket` ⇄ `101 Switching Protocols`)와 가벼운 프레임이 어떻게 양방향 통신을 만드는지, 그리고 게임 인프라에서 WebSocket을 운영하는 감각(FD·하트비트·재연결 폭주·Pub/Sub·UDP와의 역할 분담)"** 을 설명할 수 있게 되는 것입니다.

---

## 일반 HTTP의 한계 — "클라이언트가 먼저 물어야" 서버가 답한다

- **HTTP**(Day 7·13·15)는 **요청(request) → 응답(response)** 구조입니다. 클라이언트가 요청을 보내야 서버가 그 요청에 대한 응답을 보냅니다. HTTP/1.1·HTTP/2 모두 기본은 이 **클라이언트 주도(client-initiated)** 모델입니다.
- **TCP 연결을 keep-alive로 재사용해도** 마찬가지입니다(Day 16). 응답을 받은 뒤 다음 요청을 보내는 주도권은 **클라이언트**에게 있습니다. 클라이언트가 가만히 있으면 서버는 **그 연결로 아무것도 보낼 수 없습니다**.
- 그래서 이런 상황이 생깁니다.

```text
[클라이언트] ── GET /messages?since=100 ───────────▶ [서버]
[클라이언트] ◀── 200 OK  []  (새 메시지 없음) ────── [서버]
[클라이언트] (가만히 있음)
[서버]       (메시지 101이 도착했지만 — 클라이언트가 다시 물어보기 전엔 알려 줄 방법이 없다)
```

- **"실시간"이 필요한 순간**: 채팅·귓말, 매칭 성사 알림, 친구 접속·초대, 우편·선물 도착, 경매 입찰 갱신, 로비 방 인원·상태 변화, 점검 공지.
- **실시간이 필요 없는 순간**: 프로필 조회, 상점 목록, 인벤토리 조회, 결제 영수증 — 이런 건 **일반 HTTP 요청-응답으로 충분**합니다. 모든 API를 WebSocket으로 바꾸는 건 과설계입니다.
- 그럼 "실시간"을 HTTP 위에서 어떻게 흉내 낼까요? 첫 번째 아이디어가 **"클라이언트가 계속 물어보면 되잖아"** — **Polling**입니다. 여기에 Short와 Long이 있습니다. (HTTP/2의 **Server Push**는 브라우저·서버 생태계에서 사실상 폐기 수순이라 오늘 다루지 않습니다.)

---

## Short Polling — 1초마다 "새 거 있어?" 물어보기

- **Short Polling** 은 클라이언트가 **일정 주기(예: 1초)마다** 가볍게 물어보고 서버는 **즉시** 답하는 방식입니다. 새 게 없으면 빈 목록(`[]`)을 돌려줍니다.

```text
[클라이언트] ── GET /messages?since=100 ──▶ [서버]  t=0.0s   → 200 []   (없음)
[클라이언트] ── GET /messages?since=100 ──▶ [서버]  t=1.0s   → 200 []   (없음)
[클라이언트] ── GET /messages?since=100 ──▶ [서버]  t=2.0s   → 200 []   (없음)
[서버에 메시지 101 도착]                t=2.3s
[클라이언트] ── GET /messages?since=100 ──▶ [서버]  t=3.0s   → 200 [101]  ← 0.7초 늦게 도착
[클라이언트] ── GET /messages?since=101 ──▶ [서버]  t=4.0s   → 200 []   (다음 확인)
```

- **장점**
  - **구현이 가장 쉽다** — `setInterval(fetch, 1000)` 한 줄. 기존 HTTP 인증·쿠키·캐시·방화벽·로드밸런서를 **그대로** 씁니다.
  - **서버가 상태를 안 들고 있어도 된다(stateless)** — 요청 하나가 요청 하나로 끝나므로 **아무 서버나** 처리할 수 있고 수평 확장이 쉽습니다. 연결 유지·하트비트·재연결 설계가 필요 없습니다.
  - 문제 생기면 일반 HTTP 요청처럼 로그·디버깅이 쉽습니다.
- **단점**
  - **대부분의 응답이 "변경 없음"인데도 매번 비용을 낸다** — 요청마다 HTTP 헤더(수백 B~1KB, 쿠키 포함)를 주고받고, 서버는 매번 라우팅·인증·(대개) DB 조회까지 합니다. keep-alive로 TCP·TLS 핸드셰이크는 줄어도 **요청 처리 자체는 매번**입니다.
  - **요청 수 = 동시 접속자 수 ÷ 폴링 주기.** 대기자 **10만 명이 1초마다** 물으면 **초당 10만 건**의 빈 요청 — 하루로 치면 86억 건이 넘습니다. 피크 시간에 몰리면 서버와 DB가 빈 응답을 만들느라 진짜 요청을 못 처리합니다.
  - **지연 = 폴링 주기** — 1초 간격이면 평균 0.5초, 최악 1초 지연. 간격을 줄이면 지연은 줄고 요청 수는 비례해서 늘어납니다(트레이드오프).
- **그래도 쓰는 곳**: 자주 바뀌지 않는 상태(점검 공지, 상태 페이지 30초 확인), **단발성 결과 확인**(결제 완료됐나 3초 간격 몇 번), 내부 관리 도구, 프로토타입. "실시간 채팅"에는 부적합합니다.

---

## Long Polling — "변경이 생길 때까지 붙잡고 있다가" 생기면 바로 내려주기

- **Long Polling** 은 이름은 Polling이지만 발상이 다릅니다. 클라이언트가 요청을 보내면, 서버는 **새 이벤트가 생길 때까지 응답을 보내지 않고 요청을 붙잡고 있다가**, 이벤트가 생기면 **즉시** 응답을 내려줍니다. 클라이언트는 응답을 받자마자 **바로 다음 요청**을 겁니다. 이벤트가 없으면 서버는 일정 시간(보통 20~60초) 뒤 빈 응답으로 닫고, 클라이언트가 다시 요청합니다.

```text
[클라이언트] ── GET /poll?since=100 ───────────────────────────▶ [서버]  t=0.0s
                                                            │ 이벤트 없음 → 응답을 붙잡고 대기
                                                            │ (보통 20~60초 타임아웃)
[서버에 메시지 101 도착]                                      │  t=2.3s
[클라이언트] ◀── 200 OK [101]  (즉시 반환) ─────────────────── [서버]  t=2.3s  ← 지연 거의 없음
[클라이언트] ── GET /poll?since=101 ───────────────────────────▶ [서버]  t=2.3s  (바로 다음 요청)
                                                            │ 대기 …
[클라이언트] ◀── 200 OK []  (타임아웃, 30초 뒤) ─────────────── [서버]  t=32.3s
[클라이언트] ── GET /poll?since=101 ───────────────────────────▶ [서버]  (다시 걸기)
```

- **장점**
  - **빈 응답 트래픽이 확 줄어든다** — 이벤트가 없으면 **요청 하나가 수십 초를 버팁니다**. Short Polling 1초 간격 대비 요청 수가 수십 배 줄어듭니다.
  - **이벤트가 생기면 즉시 전달** — 실시간에 가깝습니다.
  - **기존 HTTP 인프라를 그대로** 씁니다. WebSocket처럼 `Upgrade` 처리·프레임 구현·프록시 설정이 필요 없고, 인증·로드밸런서·방화벽 모델이 일반 HTTP와 같습니다.
  - **서버→클라이언트 단방향 알림**이면 충분한 경우가 많습니다(매칭 성사 알림, 우편 도착 등).
- **단점**
  - **서버가 "대기 중인 요청"을 연결과 함께 붙들고 있어야 한다** — 동시 접속자 수만큼 **대기 연결(FD·메모리)** 이 생깁니다. 이벤트가 없는 상태에서도 자원을 잡고 있습니다.
  - **이벤트가 생긴 걸 어떻게 깨울 것인가** — 서버는 "이 요청을 붙잡은 채" 다른 요청·다른 서버에서 온 이벤트를 기다려야 합니다. 보통 in-memory 큐, **Pub/Sub**(Redis Pub/Sub·Kafka·NATS), PostgreSQL `LISTEN/NOTIFY` 같은 장치로 대기 중인 요청을 깨웁니다(아키텍처가 복잡해짐).
  - **타임아웃·재요청·누락 관리** — HTTP/1.1 브라우저는 **도메인당 동시 연결 6개** 제한이라 여러 탭이면 대기 요청이 자리를 차지합니다(HTTP/2 멀티플렉싱으로 완화). 모바일 백그라운드에서는 연결이 끊기기 쉽고, **LB idle timeout보다 짧게** 서버 타임아웃을 잡아야 502·504가 안 납니다. `since`(커서)로 어디까지 받았는지 관리해 **누락·중복**을 막습니다.
  - **양방향에는 부적합** — 클라이언트가 서버로 보낼 때마다 별도 HTTP 요청을 보내야 합니다. 채팅·로비처럼 양쪽이 자주 말을 거는 경우엔 두 개의 통로(보내기 요청 + 대기 요청)가 지저분해집니다.

### 곁들여 — SSE(Server-Sent Events): "HTTP로 서버가 계속 흘려보내는" 단방향 스트림

- **SSE** 는 HTTP 응답을 닫지 않고 `Content-Type: text/event-stream`으로 이벤트를 계속 흘려보내는 **표준**입니다. 브라우저의 **`EventSource`** 가 연결·자동 재연결·`Last-Event-ID`(끊겨도 마지막 이벤트부터)를 기본으로 처리합니다.
- 서버→클라이언트 **단방향**이면 Long Polling보다 단순하고 깔끔합니다(실시간 대시보드·알림·주가·경기 점수). 다만 **클라이언트→서버는 별도 HTTP 요청**이어야 하고, 바이너리 데이터는 지원이 약합니다. **채팅·로비·게임 상태처럼 양방향이면 WebSocket**이 자연스럽습니다.

---

## WebSocket — 한 번 HTTP로 문을 열고, 연결을 '양방향 통로'로 업그레이드 (RFC 6455)

- **WebSocket**(RFC 6455, 2011)은 하나의 TCP 연결 위에서 **클라이언트·서버 어느 쪽이든 먼저 메시지를 보낼 수 있는 전이중(full-duplex) 통신**을 제공하는 프로토콜입니다.
- 주소는 **`ws://`(기본 80번 포트)** 와 **`wss://`(TLS 위, 기본 443번 포트)** 가 있습니다. **운영에서는 `wss://`만** 씁니다(Day 7·21).
- 핵심은 **처음에는 평범한 HTTP 요청으로 시작해서, 같은 TCP 연결을 WebSocket용으로 "업그레이드"** 한다는 점입니다.

### 핸드셰이크 — `Upgrade: websocket` → `101 Switching Protocols`

```text
[클라이언트]                                                        [서버]
  │ ① TCP 3-Way Handshake (Day 16)  :80 / :443                        │
  │    (wss면 여기서 TLS 핸드셰이크 — Day 7·21)                        │
  │ ② HTTP/1.1 GET /ws  (평범한 HTTP 요청 + 업그레이드 요청)            │
  │    Host: game.example.com                                         │
  │    Upgrade: websocket                                             │
  │    Connection: Upgrade                                            │
  │    Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==   ← 무작위 16바이트 base64 │
  │    Sec-WebSocket-Version: 13                                      │
  │    (Cookie: session=… / Origin: https://game.example.com)         │
  │ ────────────────────────────────────────────────────────────────▶ │
  │                                                                    │ 인증·Origin 확인
  │ ③ HTTP/1.1 101 Switching Protocols                                │
  │    Upgrade: websocket                                             │
  │    Connection: Upgrade                                            │
  │    Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=             │
  │ ◀──────────────────────────────────────────────────────────────── │
  │    = base64( SHA-1( Sec-WebSocket-Key + "258EAFA5-E914-47DA-95CA-C5AB0DC85B11" ) )
  │ ④ 이 순간부터 같은 TCP 연결은 HTTP가 아니라 WebSocket 프레임 통로       │
  │    ⇄ 양쪽이 언제든 먼저 텍스트·바이너리·ping·pong·close 프레임을 보낸다   │
```

| 단계 | 오가는 것 | 핵심 |
|:---:|---|---|
| ① | TCP SYN / SYN-ACK / ACK (+ TLS) | **80 또는 443 포트 그대로**. 새 포트·새 방화벽 규칙이 아니라 **일반 웹 트래픽으로 시작** |
| ② | `GET /ws HTTP/1.1` + `Upgrade: websocket` + `Connection: Upgrade` + `Sec-WebSocket-Key` + `Sec-WebSocket-Version: 13` | "이 연결을 WebSocket으로 바꿔 주세요". `Sec-WebSocket-Key`는 클라이언트가 만든 **무작위 16바이트의 base64** |
| ③ | `HTTP/1.1 101 Switching Protocols` + `Upgrade: websocket` + `Connection: Upgrade` + `Sec-WebSocket-Accept` | 서버가 **"프로토콜 전환 동의"**. `Accept` = base64(SHA-1(key + WebSocket GUID)) |
| ④ | WebSocket 프레임(text / binary / ping / pong / close) | 이제 HTTP는 끝. **한 연결로 양쪽이 자유롭게** 메시지를 주고받음 |

- **`Sec-WebSocket-Key` → `Sec-WebSocket-Accept`** 는 **보안 인증이 아니라 핸드셰이크 확인**입니다. 서버가 요청 그대로의 key에 정해진 GUID(`258EAFA5-E914-47DA-95CA-C5AB0DC85B11`)를 붙여 **SHA-1 해시**(Day 20의 해시 — 여기서는 비밀번호 저장이 아니라 "이 서버가 WebSocket을 정말 이해하는 HTTP 서버인지" 구분용)하고 base64로 돌려줍니다. RFC 6455의 예: key `dGhlIHNhbXBsZSBub25jZQ==` → accept `s3pPLMBiTxaQ9kYGzzhZRbK+xOo=`. (중간 캐시·프록시가 이 응답을 캐시하거나 엉뚱한 서버가 200을 돌려주는 걸 걸러내는 용도이지, 위조를 막는 암호학적 보안은 아닙니다. **기밀성은 `wss://`의 TLS**가 담당합니다.)
- **101 Switching Protocols** — HTTP 응답 코드 중 "이 연결의 프로토콜을 바꾼다"는 뜻(100 Continue와 다릅니다 — 100은 "요청 본문 계속 보내라"는 중간 응답). **101이 오면 같은 TCP 연결·같은 포트**에서 프로토콜만 WebSocket으로 바뀝니다.
- **실패 코드 감각**: `400 Bad Request`(헤더·key 문제), `403 Forbidden`(Origin·인증 거부), `426 Upgrade Required`(버전 불일치 — `Sec-WebSocket-Version: 13`), `502/504`(프록시·백엔드 문제). 프록시가 **`Upgrade`·`Connection` 헤더를 백엔드로 넘기지 않으면** 101이 안 옵니다(아래 운영 절의 Nginx 설정).
- **HTTP/2·HTTP/3 위에서**: RFC 8441 **"Bootstrapping WebSockets with HTTP/2"** — `:protocol = websocket` 인 **extended CONNECT**로 HTTP/2 스트림 위에 WebSocket을 얹습니다(여러 WS를 한 TCP 위에 멀티플렉싱). 브라우저는 보통 HTTP/1.1 Upgrade를 쓰지만, HTTP/3(QUIC, UDP 기반)에는 아예 **WebTransport**(신뢰/비신뢰 데이터그램)라는 별도 대안도 있습니다.

### 프레임 — 헤더가 최소 2바이트로 가볍다

- 핸드셰이크 후에는 **프레임(frame)** 단위로 메시지를 주고받습니다. HTTP 요청처럼 매번 `GET /… Host: … Cookie: … User-Agent: …` 수백~수 KB의 헤더를 붙이지 않습니다.

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-------+-+-------------+-------------------------------+
|F|R|R|R| opcode|M| Payload len |    Extended payload length    |
|I|S|S|S|  (4)  |A|     (7)     |             (16/64)           |
|N|V|V|V|       |S|             |  len==126 → 16비트, 127 → 64비트 |
| |1|2|3|       |K|             |                               |
+-+-+-+-+-------+-+-------------+-------------------------------+
|  MASK=1이면 4바이트 masking key (클라이언트→서버 프레임)            |
+---------------------------------------------------------------+
|  Payload Data …  (7비트에 안 들어가면 Extended length 사용)        |
```

- **헤더 최소 2바이트** — 1바이트에 FIN(마지막 프레임인가)·opcode, 1바이트에 MASK·길이(7비트 = 최대 125바이트). HTTP 헤더(수백 B) 대비 **채팅 한 줄·좌표 한 번 보내는 비용이 확 줄어듭니다**. "가볍다"는 WebSocket의 강점은 바로 이 **프레임 헤더**와 **연결을 다시 만들지 않음**에서 나옵니다.
- **opcode**: `0x1` text(UTF-8), `0x2` binary, `0x0` continuation, `0x8` close, `0x9` ping, `0xA` pong. 메시지가 크면 여러 프레임으로 쪼개지고 첫 프레임에 FIN=0, 마지막에 FIN=1.
- **MASK(마스킹)**: **클라이언트→서버 프레임은 반드시 MASK=1** + 4바이트 마스킹 키로 payload를 XOR합니다. **암호화가 아닙니다** — 중간의 캐시·프록시가 클라이언트가 보낸 데이터를 공격자 의도대로 캐시·오염시키는 것을 막는 규칙입니다. 기밀성은 **`wss://` TLS** 몫. 서버→클라이언트 프레임은 MASK=0.
- **ping / pong / close**(제어 프레임) — ping에는 pong으로 답해야 합니다. close에는 상태 코드가 붙습니다: `1000` Normal(정상 종료), `1001` Going Away(서버 종료·페이지 이탈), `1006` Abnormal Closure(**닫기 프레임을 못 받고 끊김** — 앱이 보내는 코드가 아니라 클라이언트가 "비정상 끊김"을 알게 되는 값), `1011` Internal Error, `1012` Service Restart, `1013` Try Again Later.
- **브라우저의 JavaScript WebSocket API는 ping 프레임을 직접 보낼 수 없습니다** — 그래서 브라우저 클라이언트는 앱 레벨 하트비트(예: `{"type":"ping"}` JSON)를 쓰거나, **서버가 주기적으로 ping 프레임을 보내고 브라우저가 자동 pong**하게 합니다.
- **확장·서브프로토콜**: `Sec-WebSocket-Protocol`(예: `json`, `msgpack`, `protobuf`)으로 메시지 형식을 약속, `permessage-deflate`로 프레임 압축(CPU 비용 있음).

---

## 한눈에 비교 — Short Polling · Long Polling · SSE · WebSocket · UDP(실시간 게임)

| | **Short Polling** | **Long Polling** | **SSE (Server-Sent Events)** | **WebSocket** | **UDP (게임 세션)** |
|---|---|---|---|---|---|
| 전송 기반 | HTTP 요청-응답 반복 | HTTP 요청 하나를 붙잡음 | HTTP 응답 스트림 유지(chunked) | HTTP 핸드셰이크 → **101** → WebSocket 프레임 | UDP 패킷(Day 4) |
| 방향 | 클라→서버 요청/응답 | 서버→클라(응답으로) | **서버→클라 단방향** | **양방향(전이중)** | 양방향(비신뢰·비순서) |
| 실시간성 | 폴링 주기만큼 지연(1초면 평균 0.5초) | 이벤트 즉시 | 즉시 | 즉시 | ms 단위(스냅샷 20~60+/초) |
| 오버헤드 | 큼 — 헤더 + 빈 응답 반복 | 작음 — 대기 1요청/수십 초 | 작음 | 매우 작음 — 프레임 헤더 **2~6바이트** | 매우 작음 |
| 서버 자원 | 매 주기 RPS·DB 조회 | **대기 연결 수만큼 FD·메모리** | 연결 수만큼 FD | **연결 수만큼 FD·메모리 + 구독 상태** | 세션당 소켓 + 게임 루프 |
| 구현 난이도 | 가장 쉬움 | 중간(타임아웃·큐·재요청·커서) | 쉬움(`EventSource` 자동 재연결) | 중간(프레임·하트비트·재연결·스케일아웃) | 어려움(신뢰성·순서·보간 직접 설계) |
| 방화벽·프록시 | 그대로 | 그대로 | 그대로 | **80/443 그대로** (Upgrade 헤더 포워딩 필요) | 게임 전용 UDP 포트 개방 필요 |
| 적합한 곳 | 가끔 바뀌는 상태·프로토타입·단발 확인 | 단발성 알림·업데이트 구독 | 알림·대시보드·점수·주가 | **채팅·매칭·로비·초대·턴제·웹게임** | **FPS·액션·격투의 실시간 위치/입력** |

- WebSocket 위에 올라가는 라이브러리·대안: **Socket.IO**(WebSocket이 안 되면 Long Polling으로 폴백, 자동 재연결·room·ack 제공), Centrifugo, Phoenix Channels, .NET SignalR, 그리고 HTTP/2 양방향 스트림을 쓰는 **gRPC bidi streaming**(단, 브라우저에서는 grpc-web이 양방향을 지원하지 않아 WebSocket이 흔함).
- "그럼 WebSocket이 다 좋나?" — 아닙니다. **연결을 오래 붙들고 있는(stateful) 서버**라 운영 난이도가 확 올라갑니다. 아래 절이 오늘의 실무 핵심입니다.

---

## 게임 인프라 · 운영 실무 — WebSocket은 '연결을 오래 들고 있는' 서버다

### 1) 연결 수 = 자원 — 파일 디스크립터(FD)와 메모리를 계속 점유한다

- 열린 WebSocket 연결 **하나마다**: 커널 소켓 구조체 + 송·수신 버퍼(`net.ipv4.tcp_rmem/wmem`), 애플리케이션의 연결 객체·인증 정보·구독(방/채널) 상태 — 합쳐 **수 KB~수십 KB 이상**. 10만 연결이면 FD 10만 개 + GB 단위 메모리입니다. HTTP처럼 "요청 끝나면 자원 반납"이 아니라 **연결이 살아 있는 동안 계속** 점유합니다.
- **FD 한도**: 프로세스당 `ulimit -n`, systemd 유닛이면 `LimitNOFILE`, 커널 전체 `fs.file-max`. 기본 1024~65535로 띄운 서버는 연결이 몇만 개만 돼도 `Too many open files` / `accept` 실패 → **새 연결 거부**. 컨테이너에서도 별도로 잡아야 합니다.
- **accept 백로그**: `net.core.somaxconn`, 앱의 listen backlog(`ss -lnt`의 Send-Q). 재접속 폭주 때 여기서 밀리면 연결이 타임아웃납니다.
- **C10K → C10M**: 연결 하나에 스레드 하나(thread-per-connection)는 몇천 개에서 한계입니다. **`epoll`(Linux)·`kqueue`·io_uring** 기반 이벤트 루프(Nginx·Node.js·Netty·Python asyncio)로 **한 스레드가 수만 연결**을 다룹니다.
- **무상태 HTTP와 다른 점 — 연결이 특정 서버에 묶인다(stateful)**
  - 일반 API 서버는 요청마다 아무 서버가 받아도 됩니다. WebSocket은 **A 서버에 붙은 유저1**이 **B 서버에 붙은 유저2**에게 메시지를 보내야 하는 순간이 바로 생깁니다.
  - 그래서 확장에는 세 가지가 세트로 필요합니다: ① **로드밸런서가 연결을 한 서버에 고정**(sticky — 같은 방·같은 유저가 같은 서버로; `ip_hash`·ALB stickiness), ② **서버 간 메시지 전달은 Pub/Sub 브로커**(Redis Pub/Sub·Kafka·NATS·SQS) — A 서버가 "방 123에 메시지" 발행 → 각 서버가 자기에게 붙은 방 123 유저에게 전달, ③ **presence 레지스트리**(`user_id → server_id`)를 Redis에 TTL로 두어 "유저1이 지금 어느 노드에 있나" 관리(하트비트 TTL 만료 = 접속 끊김).
- **브로드캐스트(fan-out) 비용** — 방 100명에게 한 메시지 = **write 100번**. 대형 채팅방·전체 공지·길드 브로드캐스트는 한 노드에서 다 밀면 CPU·대역폭이 터지므로 샤드·지역별로 나눕니다.
- **backpressure / slow consumer** — 상대가 느려 수신 버퍼·앱 송신 큐가 쌓이면 **무한히 쌓지 말고** 상한을 두고, 오래 밀린 연결은 끊고(1013 등) 재접속 시 상태를 다시 보내게 합니다. 느린 클라이언트 하나가 서버 메모리를 잡아먹지 않게.
- **용량 산정 예시**: "피크 동시 접속 10만" → 노드당 1만 연결 목표(장애·배포 여유 2배) → 최소 20대 이상. 소켓 메모리·FD 한도·하트비트 CPU·fan-out이 실제로 버티는지는 **부하 테스트**(k6, Artillery WS, 자체 봇)로 확인합니다. "서버 1대에 몇 연결"을 숫자로 답할 수 있어야 합니다.

### 2) 하트비트 — 방화벽·LB가 '조용한 연결'을 끊기 전에 Ping/Pong

- 중간 장비는 **유휴(idle) 연결을 회수**합니다: **ALB idle timeout 기본 60초**, Nginx `proxy_read_timeout` 기본 60초, NAT·사내 방화벽도 수십 초~수 분. 아무 데이터도 오가지 않는 WebSocket은 이 타이머에 걸려 **조용히 끊깁니다**(클라이언트는 보통 1006 Abnormal).
- **TCP keepalive는 기대만큼 빠르지 않습니다** — Linux `net.ipv4.tcp_keepalive_time` 기본 **7200초(2시간)**. 그래서 **앱/프로토콜 레벨 하트비트**로 **일정 간격(예: 20~30초)** 마다 ping/pong을 교환합니다. **하트비트 간격 < 가장 짧은 idle timeout**이어야 합니다.
- 하트비트의 두 가지 일
  1. **idle timeout 회피** — 20~30초마다 작은 프레임이 흐르면 연결이 "유휴"로 보이지 않음.
  2. **죽은 연결(half-open) 탐지** — 상대가 전원이 꺼지거나 Wi-Fi가 끊기면 TCP는 FIN 없이 오랫동안 **ESTABLISHED처럼** 남습니다. `ss -tn`으로 봐도 살아 있어 보입니다. **pong가 N회(예: 2~3회) 연속 안 오면** 끊고 정리합니다(자원 해제, presence 오프, 로비 퇴장 처리).
- 구현: 프로토콜 **ping(opcode 0x9)/pong(0xA)** 프레임, 또는 앱 JSON `{"type":"ping"}`. **브라우저 JS는 ping 프레임을 못 보내므로** 서버가 주기적으로 ping을 보내고 브라우저가 자동 pong 하거나, 앱 핑을 서버·클라이언트가 주고받습니다.
- 비용도 있습니다: 10만 연결 × 1회/30초 = 초당 약 3,300건의 ping/pong — 작지만 공짜는 아니므로 간격을 무작정 짧게 두지 않고 **idle timeout보다 짧게, 과하지 않게** 잡습니다.

### 3) 재연결 폭주(Thundering Herd) — 재배포·장애 직후 수만 명이 한꺼번에 다시 붙는다

- 시나리오: 이벤트 시작 직전 배포 → 서버가 연결을 닫음 → **수만 클라이언트가 거의 동시에 재연결** → 새 서버의 TCP accept·TLS 핸드셰이크·인증·로비 상태 복구가 한꺼번에 몰려 지연 → 클라이언트 타임아웃 → 또 재시도 → **연쇄 장애**.
- 완화책 (클라이언트 + 서버 양쪽):
  - **지수 백오프(Exponential Backoff)** — 실패할수록 대기 시간을 지수로 늘립니다: 1초 → 2초 → 4초 → 8초 → 16초 … **상한(cap, 예: 30~60초)**.
  - **랜덤 지터(Jitter)** — 모두가 같은 간격으로 재시도하지 않게 대기 시간에 **무작위성**을 섞습니다. 흔히 쓰는 **Full Jitter**: `delay = random(0, min(cap, base × 2^attempt))` (AWS Architecture Blog의 권고). 지터가 없으면 지수 백오프여도 **모두 같은 시각에** 몰립니다.
  - **정상 종료와 비정상을 구분** — 서버가 보낸 `1001 Going Away`·`1012 Service Restart`면 "곧 돌아온다"는 뜻이니 안내된 시간(예: Retry-After·`reconnectAfter` ms)만큼 기다렸다가 재연결, `1006 Abnormal`·네트워크 오류면 백오프.
  - **배포 방식 — connection draining** — 한 번에 다 끊지 않습니다. ① 기존 연결은 유지하고 **새 연결은 다른 노드로** 보내며 ② 기존 연결에 "잠시 후 재접속하세요" close를 보내고 ③ LB의 **deregistration delay**(ALB 기본 300초) 동안 남은 연결을 기다린 뒤 내립니다. rolling·blue/green으로 노드별로 나눠서.
  - **서버 쪽 연결 속도 제한** — 과부하 시 새 연결을 **token bucket·accept rate limit**으로 잠시 거절(503 + `Retry-After`)해서, 이미 붙은 정상 연결의 처리와 복구를 우선합니다.
  - **세션 재개(resume)** — 재연결 시 클라이언트가 마지막으로 받은 **메시지 seq/커서**를 보내고, 서버는 **밀린 메시지만** 보내 줍니다. 누락 보충(at-least-once) + **멱등성(메시지 ID로 중복 무시)**.
- 정리: **지수 백오프 + 지터는 클라이언트(게임 앱)의 표준, 드레인·속도 제한은 서버·인프라의 표준** — 둘 다 있어야 배포할 때마다 서버가 안 죽습니다.

```js
// 클라이언트 재연결 의사코드 — 지수 백오프 + full jitter + 정상 종료 구분
let attempt = 0;
function scheduleReconnect(closeCode, retryAfterMs) {
  let delay;
  if (closeCode === 1001 || closeCode === 1012) {
    delay = retryAfterMs ?? 1000 + Math.random() * 2000;   // 서버가 안내한 정상 종료
  } else {
    const base = 1000, cap = 60000;
    delay = Math.random() * Math.min(cap, base * 2 ** attempt); // full jitter
    attempt = Math.min(attempt + 1, 10);
  }
  setTimeout(connect, delay);
}
// 연결 성공(handshake + 인증 완료)하면 attempt = 0으로 초기화
```

### 4) 로드밸런서·프록시 설정 — 101이 통과해야 WebSocket이 산다

- **ALB(L7, Day 8)** 는 WebSocket을 지원합니다 — `Upgrade`·`Connection` 헤더를 보고 연결을 유지합니다. 핸드셰이크가 TCP 연결 하나이므로 **그 연결은 한 대상에 붙습니다**. 단 **idle timeout 기본 60초**(최대 4000초) → 하트비트로 깨우거나 타임아웃을 조정합니다. 대상 그룹의 **stickiness**는 연결이 아니라 세션(쿠키) 고정이라, WS 자체는 연결이 하나라 문제 없지만 스케일아웃 시 방 단위 고정은 pub/sub·presence로 풉니다.
- **NLB(L4)** 는 TCP/UDP를 그대로 통과 — WS에도 되지만 TLS 종료·경로 라우팅·HTTP 헤더(WAF 등)는 없습니다.
- **Nginx 리버스 프록시(Day 13)** — `Upgrade`·`Connection`은 **hop-by-hop 헤더**라 기본 설정으로는 백엔드에 전달되지 않습니다. 반드시 명시합니다.

```nginx
location /ws/ {
    proxy_pass http://lobby_backend;
    proxy_http_version 1.1;                          # 1.0이면 Upgrade 불가
    proxy_set_header Upgrade $http_upgrade;           # ★ 101 핸드셰이크 통과
    proxy_set_header Connection "upgrade";            # ★
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_read_timeout 3600s;                         # 기본 60초에 idle 연결이 끊김 (하트비트와 함께)
    proxy_send_timeout 3600s;
}
upstream lobby_backend {
    ip_hash;          # 같은 IP → 같은 노드(스티키). 더 정교하게는 방·유저 기준 라우팅 + pub/sub
    server 10.0.1.11:8080;
    server 10.0.1.12:8080;
}
```

- **CDN·Cloudflare(Day 12)** 도 WebSocket 프록시를 통과하지만 **캐시 대상은 아닙니다**(동적·연결). Health check는 별도 HTTP 경로(`/healthz`)로 하고, "DB 연결"이 아니라 "연결 수·메모리 여유·이벤트 루프 지연"까지 지표로 봅니다.

### 5) 보안 — WebSocket도 HTTP처럼 인증·검증·최소 권한이 필요하다

- **`wss://` 필수**(TLS, Day 7·21). `ws://`는 평문이라 토큰·채팅·좌표가 그대로 보이고, HTTPS 페이지에서는 **혼합 콘텐츠로 차단**됩니다.
- **인증** — 브라우저 WebSocket API는 임의의 `Authorization` 헤더를 붙이기 어렵습니다. 그래서 ① **쿠키(SameSite)** 로 세션 인증 ② 또는 HTTP로 발급받은 **단기·1회용 티켓**을 핸드셰이크 쿼리·서브프로토콜로 전달. **장수명 토큰을 URL 쿼리에 넣지 않습니다**(프록시·access log에 남음). 게임 서버 흐름: **게임 로그인 API → 짧은 유효기간 WS 티켓 → `wss://` 연결 → 서버가 티켓 검증(+ 첫 메시지 인증)**.
- **Origin 검증(CSWSH)** — 쿠키 인증만 있을 때 다른 사이트가 유저의 브라우저로 내 서비스 WebSocket을 여는 **Cross-Site WebSocket Hijacking**(CSRF의 WebSocket판) → 서버에서 **Origin 화이트리스트** 검사.
- **메시지 검증 — 서버가 권위(authoritative)** — 클라이언트가 보낸 좌표·골드·쿨타임·드롭 아이템을 믿지 않습니다. 스키마·길이 상한(최대 프레임 크기), JSON/바이너리 파싱 오류 처리, **메시지 속도 제한**(초당 N개), 압축 폭탄(`permessage-deflate`)·거대 페이로드 주의.
- **메시지별 인가** — "연결했다"고 그 방·길드·귓말 대상 전부를 볼 수 있는 게 아닙니다. 방 id·유저 id마다 권한 확인(Day 5 최소 권한).
- **감사 로그** — 연결 시각·IP·계정·종료 코드(1000·1001·1006·1011)·사유를 남깁니다(운영 장애·어뷰징 조사에 필수).

### 6) 관측 가능성 — 무엇을 모니터링하나

| 지표 | 왜 보나 |
|---|---|
| **동시 연결 수**(노드별·전체) | 용량·편중 확인. 급감 = 서버·네트워크 장애 |
| **신규 연결/끊김 속도** | 재연결 폭주·배포 영향 감지 |
| **핸드셰이크 실패율**(101 대 400/403/426/502 비율) | 프록시 설정·인증·버전 문제 |
| **하트비트 RTT·pong 누락 수** | 네트워크 품질·half-open 연결 |
| **메시지 지연**(보낸 시각→받은 시각), **fan-out 지연** | 채팅·로비 체감 품질 |
| **송신 큐 깊이·slow consumer 수** | backpressure·메모리 위험 |
| **FD 사용률·힙/GC·이벤트 루프 지연** | `Too many open files`·과부하 전조 |

- 알람 예: 연결 수 급감(노드 다운), 신규 연결 급증(폭주), 핸드셰이크 실패율↑(프록시·인증 오류), pong 누락↑(네트워크), FD 80% 도달.

### 7) 실시간 게임에서 WebSocket vs UDP — "위치는 UDP, 로비·채팅은 WebSocket"

- **FPS·액션·레이싱·격투처럼 초당 20~60회 이상 위치·입력 스냅샷을 주고받는 실시간 세션은 UDP 기반이 여전히 주류**입니다(Day 4). TCP는 신뢰적 순서 보장을 위해 손실 패킷을 재전송하고 그 뒤 데이터를 기다리게 하는 **헤드오브라인 블로킹(head-of-line blocking)** 이 있고, **WebSocket은 TCP 위**라서 이 한계를 그대로 물려받습니다. "3초 전 좌표를 뒤늦게 재전송받는" 건 게임에서 쓰레기 — **최신 좌표로 덮어쓰면 되는** UDP가 맞습니다.
- 게임 UDP 세션은 지연·손실을 전제로 **중요한 이벤트만 재전송** + **스냅샷 보간·클라이언트 예측·서버 보정**을 설계합니다(ENet·KCP·QUIC 같은 라이브러리·전송 계층).
- **WebSocket이 강한 곳**: 로비, 채팅·귓말, 친구 초대·접속 알림, 매칭 성사 알림, 우편·경매 입찰, 턴제·카드·퍼즐·전략(초당 수십 회일 필요 없음), **웹 기반 게임**(브라우저는 UDP 소켓을 직접 못 씀). 브라우저에는 HTTP/3 QUIC 위의 **WebTransport**라는 UDP 기반 대안도 등장했습니다.
- "WebSocket이 UDP보다 빠르다"는 오해 — 둘은 비교 대상이 아닙니다. **WebSocket의 강점은 TCP를 "HTTP 문"으로 열고 양방향으로 쓰는 것**, **UDP의 강점은 손실을 감수하고 지연을 최소화하는 것**입니다.

### 8) 장애 대응 — "WebSocket이 안 붙어요 / 자꾸 끊겨요" 4단계

| 순서 | 할 일 | 보는 법 |
|:---:|---|---|
| 1 | **어느 단계에서 실패하나** — TCP 연결(타임아웃/거절) → TLS → **HTTP 101 핸드셰이크**(400/403/426/502) → 인증 → **연결 후 끊김**(1001/1006) → 메시지 처리 | `curl -i -N`로 핸드셰이크 응답 코드·`Upgrade`·`Sec-WebSocket-Accept` 확인, `wscat -c wss://…`, 브라우저 DevTools → Network → WS → Messages/Close code |
| 2 | **연결·프록시 단계면** — Upgrade 헤더 전달, 타임아웃, 보안 그룹·LB 리스너(Day 5·8) | Nginx `error.log`(`upstream prematurely closed connection`), ALB access log, `ss -lnt`, `curl` 직접 |
| 3 | **연결 후 끊김·자원이면** — idle timeout·하트비트 유무, FD 한도, pong 누락 | 끊긴 간격(정확히 60초?), `ulimit -n`·`LimitNOFILE`, `ss -tn state established \| wc -l`, `/proc/<pid>/fd` 개수, 앱 로그의 close code |
| 4 | **재발 방지** — 하트비트 20~30초, 지수 백오프+지터, connection draining 배포, 부하 테스트, 핸드셰이크 실패율 알람 | 체크리스트를 코드·앱·LB 설정에 반영 |

### 9) 직접 확인해 볼 명령 감각

```bash
# ── 핸드셰이크만 눈으로 보기 (101 + Sec-WebSocket-Accept 가 와야 정상) ─────────
curl -i -N --http1.1 \
  -H "Connection: Upgrade" -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  https://game.example.com/ws
# 기대: HTTP/1.1 101 Switching Protocols
#       Upgrade: websocket
#       Connection: Upgrade
#       Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=   ← *이 예시 key일 때의 값

# Accept 계산을 직접 확인 (RFC 6455 예시)
python3 - <<'EOF'
import base64, hashlib
key = "dGhlIHNhbXBsZSBub25jZQ=="
guid = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"
print(base64.b64encode(hashlib.sha1((key + guid).encode()).digest()).decode())
# s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
EOF

# ── WebSocket 클라이언트 도구 ────────────────────────────────────────────────
npx wscat -c wss://game.example.com/ws -H "Cookie: session=…"   # 대화형으로 메시지 주고받기
websocat -v wss://game.example.com/ws                           # 프레임·opcode까지 보기
# 브라우저: F12 → Network → 필터 WS → 연결 클릭 → Messages / Close code 확인

# ── 서버 운영: 연결 수·FD·한도 ──────────────────────────────────────────────
ss -tn state established | wc -l                 # 현재 ESTABLISHED 연결 수(대략)
ss -tn state established '( sport = :443 )' | wc -l
ss -lnt | grep :443                              # listen backlog(Send-Q)
ulimit -n                                         # 현재 FD 한도
ls /proc/$(pgrep -f lobby-server)/fd | wc -l      # 프로세스가 연 FD 개수
cat /proc/sys/net/core/somaxconn                  # accept 백로그 상한
cat /proc/sys/net/ipv4/tcp_keepalive_time         # TCP keepalive 기본값(7200초 = 2시간)

# ── 하트비트·백오프 감각 ──────────────────────────────────────────────────────
# 하트비트: 연결 유지 중 20~30초마다 ping/pong (LB idle timeout 60초보다 짧게)
# 재연결  : delay = random(0, min(60s, 1s * 2^attempt))  ← 지수 백오프 + full jitter
```

- **실습 예정(브라우저/로컬)**: 간단한 WebSocket 에코 서버(Node `ws` 또는 Python `websockets`)를 로컬에 띄우고 브라우저 DevTools → Network → WS에서 **101 요청/응답 헤더와 프레임**을 직접 보기 → 서버를 껐다 켜며 close code와 재연결을 관찰 → 서버에서 30초마다 ping을 보내고 클라이언트가 pong 하는 코드를 넣어 "하트비트 없으면 60초에 끊기는지" 비교.
- **(부록) 흔한 함정 모음**: Nginx·프록시에서 `Upgrade`·`Connection` 헤더 안 넘김(101 안 옴) · `proxy_http_version 1.0` · idle timeout 60초에 하트비트 없이 끊김 · 브라우저 JS에서 ping 프레임을 보내려다 실패(앱 핑 또는 서버 ping) · 재연결에 지터 없이 고정 간격(Thundering Herd) · 배포 때 연결을 한꺼번에 끊음 · `ulimit -n` 기본값에서 `Too many open files` · `ws://`(평문)·혼합 콘텐츠 차단 · 쿼리 문자열에 장수명 토큰 · Origin 검증 없음(CSWSH) · 클라이언트가 보낸 좌표·골드를 그대로 신뢰 · slow consumer를 그냥 두어 메모리 폭주 · WebSocket을 상태 저장소처럼 쓰다 재배포 때 상태 유실 · FPS 위치 동기화를 WebSocket(TCP)으로 밀어 헤드오브라인 블로킹 · 프론트엔드 WebSocket API가 자동 재연결을 해 준다고 착각(브라우저 WS는 자동 재연결 없음 — `EventSource`만 기본 재연결).

---

## 자주 헷갈리는 구분

| 헷갈리는 것 | 이렇게 정리 |
|---|---|
| **HTTP vs WebSocket** | HTTP = 클라이언트가 물어야 서버가 답하는 **요청-응답 단방향**. WebSocket = HTTP 핸드셰이크로 시작해 **같은 TCP 연결**을 양방향 통로로 업그레이드 |
| **Polling vs Push** | Polling = 클라이언트가 주기적으로 **되묻기** / Push = 서버가 **먼저 보내기**(WebSocket·SSE·푸시 알림) |
| **Short vs Long Polling** | Short = 즉시 빈 응답 반복(1초마다) / Long = 이벤트가 생길 때까지 서버가 **응답을 붙잡았다가** 즉시 반환 후 재요청 |
| **Long Polling vs SSE** | Long = 요청 하나를 붙잡았다 응답 하나 / SSE = HTTP 응답을 **열어 둔 채 이벤트를 계속 흘려보내는** 표준 스트림(`text/event-stream`, `EventSource` 자동 재연결). 둘 다 **서버→클라 단방향** |
| **SSE vs WebSocket** | SSE = HTTP 위 **단방향**, 단순·자동 재연결 / WebSocket = **양방향(전이중)**. 채팅·로비는 WebSocket, 알림·대시보드는 SSE도 좋음 |
| **★ WebSocket은 별도 포트로 시작? (오늘 퀴즈)** | **아니다.** 평범한 **HTTP(80) / HTTPS(443)** 위에서 `Upgrade: websocket` 요청과 `101 Switching Protocols` 응답으로 전환 → 기존 방화벽·NAT·프록시를 그대로 통과 |
| **`ws://` vs `wss://`** | `ws://` = 평문(80), `wss://` = **TLS 위**(443). 운영은 `wss://`만. `ws://`는 혼합 콘텐츠로 차단됨 |
| **WebSocket은 HTTP인가?** | 시작은 HTTP(1.1 Upgrade 또는 HTTP/2 extended CONNECT, RFC 8441), **전환 후에는 HTTP가 아닌 WebSocket 프레임** 통신 |
| **101 vs 100** | `100 Continue` = "요청 본문 계속 보내라"는 중간 응답 / `101 Switching Protocols` = "이 연결의 프로토콜을 바꾼다" |
| **`Sec-WebSocket-Key`/`Accept`는 보안?** | 아니다 — 핸드셰이크가 진짜 WebSocket인지 확인하는 값(SHA-1 + GUID). **기밀성은 `wss://` TLS** |
| **MASK(마스킹)는 암호화?** | 아니다. 클라이언트→서버 프레임에 XOR 하는 규칙(캐시·프록시 오염 방지). 기밀성은 TLS |
| **WebSocket도 자동 재연결되나?** | **브라우저 WebSocket API는 자동 재연결 없음** — 지수 백오프+지터로 직접 구현. (Socket.IO 같은 라이브러리, `EventSource`는 재연결 기본 제공) |
| **ping/pong은 브라우저 JS로 보내나?** | 표준 JS API는 ping 프레임 미노출 → **앱 레벨 JSON ping** 또는 **서버가 ping 보내고 브라우저가 자동 pong** |
| **하트비트 vs TCP keepalive** | TCP keepalive 기본 7200초로 너무 느림 → 앱/프로토콜 하트비트 20~30초. **LB·프록시 idle timeout(ALB 60초)보다 짧게** |
| **하트비트의 목적** | ① 유휴 연결 끊김 방지 ② **half-open(죽은) 연결 탐지** — pong N회 없으면 끊고 정리 |
| **1006 vs 1001** | 1006 = 닫기 프레임 없이 **비정상** 끊김(앱이 보내는 코드 아님) / 1001 = 서버·페이지가 **정상 종료(Going Away)**. 재연결 정책을 다르게 |
| **Thundering Herd** | 장애·배포 직후 **동시에 우르르** 재접속 → accept·TLS·인증 폭주 → 연쇄 장애. **지수 백오프 + 랜덤 지터** + **connection draining** |
| **지터(Jitter)는 왜?** | 지수 백오프만으로는 모두가 **같은 시각에** 재시도 → 대기 시간에 무작위성(Full Jitter) |
| **열린 연결 1개 =?** | 서버에서 **FD(소켓) 1개 + 메모리 버퍼·연결 상태**. 10만 연결이면 그만큼 FD·메모리 → `ulimit -n` 등 |
| **WebSocket 서버는 수평 확장되나?** | 연결이 특정 서버에 **묶임(stateful)** → sticky + **Pub/Sub 브로커** + presence 레지스트리(Redis TTL)가 세트 |
| **ALB vs NLB(WebSocket)** | ALB(L7) = WS 지원, 헤더·경로 라우팅, **idle timeout 기본 60초** / NLB(L4) = TCP 그대로 통과, HTTP 기능 없음 |
| **Nginx에서 101이 안 오는 이유** | `Upgrade`·`Connection` 헤더를 안 넘김(`proxy_http_version 1.1` + `proxy_set_header …` 필요), 타임아웃 |
| **WebSocket vs Socket.IO** | Socket.IO는 WebSocket 위의 **라이브러리** — WS 불가 시 Long Polling 폴백, 자동 재연결·room·ack 제공 |
| **WebSocket vs UDP** | WebSocket = **TCP 위**, 신뢰·순서 보장 대신 헤드오브라인 블로킹 / UDP = 지연 최소·손실 감수. **로비·채팅=WS, FPS 위치=UDP** |
| **WebSocket으로 FPS 동기화?** | 초당 수십 회 위치 스냅샷에는 부적합(재전송 대기). 웹 브라우저는 UDP를 못 쓰니 WebTransport(QUIC) 등장 |
| **gRPC vs WebSocket** | gRPC bidi streaming = HTTP/2 양방향 스트림. 브라우저에서는 grpc-web이 양방향 미지원이라 WebSocket이 흔함 |
| **CSWSH** | 쿠키 인증만 있을 때 다른 사이트가 유저 브라우저로 WS를 여는 탈취 → **Origin 화이트리스트** |
| **wss 인증 토큰은 어디에?** | 쿠키(SameSite) 또는 **단기 1회용 티켓**. 장수명 토큰을 URL 쿼리에 넣지 않기(로그에 남음) |
| **slow consumer** | 수신이 느린 연결의 송신 큐가 쌓이는 것 → 상한·backpressure, 오래 밀리면 끊고 재동기화 |
| **Long Polling의 6개 연결 제한** | HTTP/1.1 브라우저는 도메인당 동시 연결 6개 → 대기 요청이 자리 차지. HTTP/2 멀티플렉싱으로 완화 |

---

## 핵심 용어 정리

| 용어 | 뜻 (한 줄) |
|---|---|
| **Polling** | 클라이언트가 주기적으로 "새 거 있어?" 물어보는 방식. HTTP 요청-응답의 한계를 흉내 내는 첫 해법 |
| **Short Polling** | 일정 간격(예: 1초)마다 즉시 응답 받기. 구현 쉬움, **빈 응답·헤더 낭비·RPS 폭증**, 지연 = 주기 |
| **Long Polling** | 요청을 **이벤트가 생길 때까지 서버가 붙잡았다가** 즉시 응답 후 재요청. 빈 트래픽 감소, **대기 연결·큐·타임아웃 관리** 필요 |
| **SSE (Server-Sent Events)** | HTTP 응답 스트림(`text/event-stream`)으로 서버→클라 **단방향** 이벤트. `EventSource`, 자동 재연결, `Last-Event-ID` |
| **WebSocket (RFC 6455)** | HTTP 핸드셰이크(`Upgrade` → `101`)로 **같은 TCP 연결을 양방향(전이중) 통로**로 업그레이드한 프로토콜 |
| **`ws://` / `wss://`** | WebSocket 평문(80) / TLS 위(443). 운영은 **`wss://`만** |
| **Upgrade: websocket** | HTTP 요청 헤더 — "이 연결을 WebSocket으로 바꿔 달라" |
| **Connection: Upgrade** | hop-by-hop 헤더 — 프록시가 백엔드로 **반드시 포워딩**해야 함 |
| **Sec-WebSocket-Key** | 클라이언트가 만든 무작위 16바이트 base64 값(핸드셰이크 확인용) |
| **Sec-WebSocket-Accept** | `base64(SHA-1(key + GUID))` — 서버의 핸드셰이크 응답 값 |
| **WebSocket GUID** | `258EAFA5-E914-47DA-95CA-C5AB0DC85B11` — Accept 계산에 붙이는 고정 문자열 |
| **Sec-WebSocket-Version: 13** | 현재 WebSocket 프로토콜 버전(121 등은 폐기) |
| **101 Switching Protocols** | "이 연결의 프로토콜을 바꾼다"는 HTTP 응답. 이후 같은 TCP에서 WebSocket 프레임 |
| **WebSocket 프레임** | FIN(1b)+opcode(4b)+MASK(1b)+길이(7b, 126→16b, 127→64b) (+클라→서버면 4b 마스킹 키). **최소 2바이트 헤더** |
| **opcode** | `0x1` text · `0x2` binary · `0x0` continuation · `0x8` close · `0x9` ping · `0xA` pong |
| **MASK / masking key** | 클라이언트→서버 프레임을 4바이트 키로 XOR. 암호화 아님(프록시 캐시 오염 방지) |
| **ping / pong (제어 프레임)** | 생존 확인. 최대 125바이트. 브라우저 JS는 ping 직접 전송 불가 → 앱 핑 또는 서버 ping |
| **Close code** | `1000` Normal · `1001` Going Away · `1006` Abnormal(닫기 프레임 없음) · `1011` Internal Error · `1012` Service Restart · `1013` Try Again Later |
| **Subprotocol (`Sec-WebSocket-Protocol`)** | 핸드셰이크에서 메시지 형식 약속(예: `json`, `protobuf`) |
| **permessage-deflate** | WebSocket 확장 — 프레임 압축(CPU 비용 있음) |
| **HTTP/2 extended CONNECT (RFC 8441)** | HTTP/2 스트림 위에 WebSocket을 얹는 방식(`:protocol = websocket`) |
| **WebTransport** | HTTP/3 QUIC(UDP) 기반의 새 실시간 전송 API — 신뢰/비신뢰 데이터그램 |
| **커서(`since`) · 메시지 ID / seq** | 어디까지 받았는지 표시 → 누락 보충·중복 제거(멱등성) |
| **Pub/Sub (Redis Pub/Sub·Kafka·NATS)** | 여러 WebSocket 서버 사이에서 메시지를 전달하는 브로커 — stateful 연결의 수평 확장 필수 |
| **presence 레지스트리** | `user_id → server_id`(Redis TTL) — "이 유저는 어느 노드에 붙어 있나" 관리 |
| **sticky session / `ip_hash`** | 같은 유저·방의 연결을 같은 노드로 고정하는 로드밸런서 설정 |
| **ALB idle timeout** | ALB 유휴 연결 종료 시간 **기본 60초**(최대 4000초) → 하트비트로 깨우기 |
| **Nginx `proxy_read_timeout`** | 프록시가 백엔드 응답을 기다리는 유휴 시간 기본 60초. `proxy_http_version 1.1` + Upgrade 헤더 필요 |
| **하트비트 (Heartbeat)** | 유휴 끊김 방지·half-open 탐지를 위해 주기(20~30초) 보내는 ping/pong |
| **half-open 연결** | 상대가 사라져도 TCP가 ESTABLISHED처럼 남은 연결 → pong 누락 N회로 정리 |
| **TCP keepalive** | 커널 소켓 유지 옵션. Linux 기본 `tcp_keepalive_time` **7200초**라 앱 하트비트 대체 불가 |
| **Thundering Herd (재연결 폭주)** | 재배포·장애 직후 다수 클라이언트가 **동시에** 재연결해 서버를 무너뜨리는 현상 |
| **Exponential Backoff** | 실패할수록 재시도 간격을 지수로 늘림(1→2→4→8…초, 상한 cap) |
| **Jitter (Full Jitter)** | 대기 시간에 무작위성 추가 — `random(0, min(cap, base×2^attempt))`로 동시 재시도 분산 |
| **Connection draining** | 배포·종료 시 기존 연결은 유지하고 새 연결은 다른 노드로 — 남은 연결이 빠지면 내림 |
| **deregistration delay** | LB가 대상 인스턴스에서 연결을 빼는 걸 기다리는 시간(ALB 기본 300초) |
| **backpressure / slow consumer** | 수신이 느려 송신 큐가 쌓이는 것 → 상한·차단·재동기화 |
| **fan-out** | 한 메시지를 N명에게 배달(write N번) — 대형 방·공지에서 비용이 커짐 |
| **FD (파일 디스크립터) / `ulimit -n`** | 열린 소켓 하나가 FD 하나. 프로세스 한도 초과 시 `Too many open files` |
| **epoll / kqueue / io_uring** | 이벤트 기반 I/O — 한 스레드가 수만 연결을 처리(C10K→C10M) |
| **`net.core.somaxconn`** | accept 백로그(queue) 상한 |
| **헤드오브라인 블로킹** | TCP에서 손실 패킷 재전송을 기다리며 뒤 데이터가 막히는 현상 → FPS엔 UDP |
| **CSWSH** | Cross-Site WebSocket Hijacking — 다른 사이트가 유저 브라우저로 WS를 여는 탈취 → Origin 검증 |
| **1회용 티켓** | HTTP로 발급받는 짧은 유효기간 WS 인증 토큰(장수명 토큰을 URL에 넣지 않기) |
| **Socket.IO / Centrifugo / SignalR** | WebSocket 기반 실시간 라이브러리·서버(폴백·자동 재연결·room·ack 등 제공) |
| **gRPC bidi streaming** | HTTP/2 양방향 스트림. 브라우저는 grpc-web 제약으로 WebSocket이 흔함 |

---

## 확인 문제

> **Q. WebSocket은 처음부터 HTTP와 전혀 다른 별도의 포트(예: 9000번)로만 시작해야 해서 기존 80/443 방화벽을 통과하지 못한다. (O / X)**

<details>
<summary>정답과 해설 보기 (먼저 O/X를 정한 뒤 펼쳐 보세요)</summary>

> **정답: X**
> ① **WebSocket은 평범한 HTTP(80) / HTTPS(443) 요청 위에서 시작합니다.** 클라이언트가 `GET /ws HTTP/1.1`에 `Upgrade: websocket` · `Connection: Upgrade` · `Sec-WebSocket-Key` · `Sec-WebSocket-Version: 13` 헤더를 붙여 보내면, 서버가 `HTTP/1.1 101 Switching Protocols`와 `Sec-WebSocket-Accept`로 답하며 **같은 TCP 연결**을 WebSocket 통로로 바꿉니다. 포트는 80/443 그대로이고 새 포트를 열 필요가 없습니다. 그래서 사내 방화벽·NAT·프록시가 80/443만 열어 둔 환경도 **일반 웹 트래픽처럼 통과**합니다. (`wss://`는 443 위 TLS, `ws://`는 80.)
> ② **"별도 포트로만 시작해야 한다"는 설명 자체가 거꾸로**입니다. WebSocket이 널리 퍼진 이유 중 하나가 바로 **기존 웹 인프라를 그대로 쓴다**는 점입니다. RFC 6455가 HTTP Upgrade를 선택한 것도 "80/443을 통과하는 기존 방화벽 환경"을 위해서입니다. 단, **중간 프록시가 `Upgrade`·`Connection` 헤더를 백엔드로 넘겨야 101이 오므로** Nginx의 `proxy_http_version 1.1` + `proxy_set_header Upgrade $http_upgrade; proxy_set_header Connection "upgrade";` 같은 설정은 필요합니다 — 포트를 새로 여는 문제가 아니라 **헤더를 전달**하는 문제입니다.
> ③ **HTTP/2·HTTP/3에서도** HTML 웹 환경은 443 포트 위에서 WebSocket을 씁니다: HTTP/2는 RFC 8441 **extended CONNECT**(`:protocol = websocket`)로 443 위 스트림에 WebSocket을 얹습니다. **WebSocket = 새 포트·새 방화벽 규칙**이 아닙니다.
> ④ 다만 **실시간 FPS 위치 동기화**처럼 UDP가 적합한 게임 세션은 WebSocket(TCP)이 아니라 게임 전용 **UDP 포트**를 씁니다 — 이건 "WebSocket의 시작 방식"과 다른 이야기(전송 계층 선택)입니다. 그 경우에도 443/80으로 WebSocket을 여는 정상적인 로비·채팅은 그대로 동작합니다.
> ⑤ "WebSocket은 별도 포트로만 시작해 80/443 방화벽을 통과하지 못한다"는 설명은 **틀렸습니다** → 정답 **X**.

</details>

## 오늘의 3줄 정리

1. **HTTP는 클라이언트가 먼저 물어야 답하는 요청-응답 구조**라 서버가 먼저 말을 걸 수 없다 → **Short Polling**(주기적 되묻기, 구현 쉽지만 빈 요청·지연) → **Long Polling**(이벤트 생길 때까지 서버가 붙잡았다가 즉시 응답, 대기 연결·타임아웃 관리 필요) → **SSE**(HTTP 단방향 스트림)로 흉내 낸다.
2. **WebSocket(RFC 6455)** 은 HTTP 핸드셰이크(`Upgrade: websocket` + `Sec-WebSocket-Key` ⇄ `101 Switching Protocols` + `Sec-WebSocket-Accept`)로 **같은 TCP 연결(80/443)** 을 **양방향 전이중 통로**로 업그레이드합니다. 프레임 헤더가 **최소 2바이트**로 가벼워 채팅·매칭·로비·알림·턴제에 적합합니다.
3. 게임 인프라 운영은 **연결 수 = FD + 메모리**(용량 산정·`ulimit -n`·Pub/Sub로 수평 확장), **Ping/Pong 하트비트 20~30초**(ALB·Nginx idle timeout 60초보다 짧게, half-open 정리), **재연결 폭주 → 지수 백오프 + 랜덤 지터 + connection draining**, 그리고 **FPS 위치 동기화는 여전히 UDP**·WebSocket은 로비·채팅·매칭이라는 역할 분담이 핵심입니다.

---

## 다음에 이어서 볼 것

- **WebSocket 실습** — 브라우저 DevTools → Network → WS에서 101 핸드셰이크·프레임 읽기, `wscat`·`websocat`으로 메시지 주고받기, 로컬 에코 서버로 close code·하트비트·재연결 관찰
- **AWS ALB WebSocket 설정** — idle timeout·sticky·대상 그룹, NLB와의 차이, connection draining(deregistration delay)
- **Redis Pub/Sub·Kafka·NATS로 채팅 서버 수평 확장** — presence 레지스트리 TTL, fan-out, slow consumer backpressure
- **HTTP/2·HTTP/3·QUIC·WebTransport** — extended CONNECT(RFC 8441), UDP 기반 실시간 전송
- **게임 서버 아키텍처** — 로비 서버·채널링·게임 서버·매칭 서버 분리와 상태 저장 위치(Day 8·11 연계)
- **모니터링(CloudWatch 지표·알람 / Prometheus·Grafana)** — 동시 연결 수·핸드셰이크 실패율·하트비트 누락 알람
- **컨테이너(Docker)와 Kubernetes** — 파드 재시작·오토스케일 시 WebSocket 연결 드레인, Service·Ingress의 WS 설정
- **CI/CD** — 무중단 배포(rolling·blue/green)와 연결 draining
- 그 밖에 아직 안 본 주제: **스토리지(S3)**, **CI/CD**, **Python/Bash 자동화**

---

## 내가 이해한 비유

> **여기는 내가 직접 채우는 칸입니다.** 오늘 배운 **HTTP 요청-응답 한계 · Short/Long Polling · WebSocket · 하트비트 · 재연결 폭주 · UDP와의 역할**을 **내 말로** 비유해 적어 보세요.
>
> - **일반 HTTP의 요청-응답 한계(서버가 먼저 말을 못 검)** 를 **"______"** 로 한 줄. (내가 물어야만 대답하는 창구 — 먼저 말 걸 수 없다)
> - **Short Polling(1초마다 "새 거 있어?")** 을 **"______"** 로 한 줄. (1초마다 창구에 가서 "있어요?" 묻고 빈손으로 돌아오기)
> - **Long Polling(붙잡았다가 생기면 바로)** 을 **"______"** 로 한 줄. (창구 직원이 "올 때까지 여기서 기다려" 붙잡아 두고, 오면 바로 건네주기)
> - **WebSocket 핸드셰이크(`Upgrade` ⇄ `101 Switching Protocols`)** 를 **"______"** 로 한 줄. (같은 문(80/443)으로 들어가 "이 문 양방향 통로로 바꿔 주세요" → 101)
> - **WebSocket 프레임 헤더(2바이트)** 를 **"______"** 로 한 줄. (매번 편지봉투·인적사항 쓰는 대신, 짧은 쪽지 한 장)
> - **Ping/Pong 하트비트(20~30초)** 를 **"______"** 로 한 줄. (라디오 생존 확인 "여기 있어!" — 60초 조용하면 문이 닫히기 전에)
> - **half-open 연결(pong 누락 N회면 정리)** 을 **"______"** 로 한 줄. (전화 끊긴 줄 모르고 계속 붙들고 있는 수화기)
> - **재연결 폭주(Thundering Herd) + 지수 백오프·지터** 를 **"______"** 로 한 줄. (문 닫혔다 다시 열리자 한꺼번에 몰리는 사람들 — 줄 간격을 점점 늘리고 흩어져서)
> - **열린 연결 1개 = FD 1개·메모리** 를 **"______"** 로 한 줄. (손님 한 명마다 의자 한 개·자리 하나를 계속 내어 주고 있다)
> - **WebSocket(로비·채팅) vs UDP(FPS 위치)** 를 **"______"** 로 한 줄. (대화·매칭은 양방향 통화방, 실시간 좌표는 등기 없는 빠른 쪽지)
> - **SSE vs WebSocket** 를 **"______"** 로 한 줄. (라디오 방송 한 방향 / 양방향 무전기)
> - **CSWSH·wss·1회용 티켓** 을 **"______"** 로 한 줄. (낯선 사이트가 내 이름표(쿠키)로 문을 여는 것 방지 — 출처 확인, 잠근 문(wss), 한 번 쓰고 마는 입장권)
>
> _(아직 비어 있음 — 직접 작성)_
