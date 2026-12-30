# Day 26 · HTTP Keep-Alive와 커넥션 풀링(Connection Pooling) — 게임 서버 부하와 지연 줄이기 (2026-12-30)

**한 줄 요약:** TCP 연결은 여는 데 **3-Way Handshake 1 RTT**, 여기에 HTTPS라면 **TLS 핸드셰이크(Day 7)**, DB라면 **DB 인증·세션 초기화(Day 16·20)** 까지 붙어서, 요청 하나 보낼 때마다 **문을 새로 열고 닫으면 그 비용을 요청 수만큼 내야** 합니다. 게다가 먼저 끊은 쪽은 **`TIME_WAIT`(리눅스 60초, Day 16)** 에서 4-tuple과 임시 포트를 붙잡으므로, 짧은 연결이 초당 수백 개만 몰려도 **임시 포트가 바닥**납니다. **HTTP Keep-Alive(지속 연결, HTTP/1.1 기본)** 는 **하나의 TCP 연결에서 요청·응답을 여러 번 주고받는 것**(손님이 이어질 때 문을 매번 잠갔다 풀지 않고 잠시 열어 두기)이고, **커넥션 풀링(Connection Pooling)** 은 **DB·Redis 같은 백엔드 연결을 미리 열어 둔 통로(Pool)에서 빌려 쓰고(borrow) 다시 반납(return)** 하는 구조입니다. 게임 인프라에서는 **패치·이벤트 오픈 순간의 로그인·상점·우편 조회 폭주**에서 **레이턴시를 줄이고 CPU·임시 포트 고갈을 막는** 핵심 수단이지만, **무리한 풀 확장은 DB `max_connections`를 고갈**시키고, **`Slowloris` 같은 연결 점유 공격**은 열린 통로를 잠가 버리므로 **`Idle Timeout`·최대 풀 크기 제한·헬스체크(검증)** 를 반드시 함께 설계합니다.

---

## 문제 — "패치 열리자 API가 5초씩 걸려요" · "새 연결이 안 돼요" · "DB가 연결을 거부해요"

- 같은 날 네 팀에서 응답 지연·연결 관련 신고가 들어왔습니다.

```text
[운영팀]    "패치·이벤트 오픈 직후 로그인·상점 API 응답이 5초까지 늘어요.
            서버 CPU는 30%인데, 큐가 밀리고 몇몇 요청은 502예요."
[백엔드팀]  "요청 하나마다 DB·Redis에 새 연결을 맺고 끊는 코드였어요.
            ss 로 보니 서버 소켓에 TIME_WAIT 가 3만 개 가까이 쌓였고
            로그에 'Cannot assign requested address' 가 찍힙니다."
[DB 운영]   "앱 서버를 4대에서 8대로 늘리고 풀 크기도 키웠더니
            갑자기 'FATAL: sorry, too many clients already' 로 DB가 거부해요."
[보안팀]    "느리게 요청 헤더를 보내는 클라이언트가 수천 개의 연결을
            잡고 있어요. 실제 요청은 오지 않는데 서버의 연결 슬롯이 꽉 찼습니다."
```

- 겉으로는 다 "느리다·연결이 안 된다"지만 원인이 갈립니다.
  - **요청마다 연결을 새로 열고 닫음** → 핸드셰이크 RTT·TLS·`TIME_WAIT` 비용이 요청마다 붙음 → **HTTP Keep-Alive·커넥션 풀**.
  - **`TIME_WAIT` 3만·`Cannot assign requested address`** → 짧은 연결 폭주로 **임시 포트 고갈(Day 16)** → 연결 자체를 재사용해 **짧은 연결 수를 줄임**.
  - **서버 늘렸더니 `too many clients`** → 앱 인스턴스 수 × 풀 크기가 **DB `max_connections`를 넘음** → **풀 크기 상한·총량 예산**.
  - **연결은 많은데 요청이 안 옴** → **Slowloris** 같은 연결 점유 공격 → **헤더·Idle Timeout·연결 수 제한·WAF**.

| 증상 | 먼저 하는 확인 | 원인 감각 |
|---|---|---|
| 응답 지연이 트래픽에 비례해 커짐 · CPU는 한가함 | 새 연결 생성 빈도(`ss -s`, 앱 로그), 응답 시간 중 **DB 대기 시간**, 핸드셰이크 발생 수 | 요청마다 **새 TCP/TLS/DB 연결** → Keep-Alive·풀 재사용 누락 |
| 앱 로그에 `Cannot assign requested address` · `TIME_WAIT` 급증 | `ss -tan state time-wait \| wc -l`, `ss -s`, 아웃바운드 포트 분포 | **임시 포트 고갈**(Day 16) → 연결 재사용·Keep-Alive로 연결 수 자체를 줄임 |
| `too many clients` · `max_connections` 초과 · DB 거부 | DB `max_connections`, `pg_stat_activity` / `SHOW PROCESSLIST`, 앱 인스턴스 수 × `maximumPoolSize` | **풀 총량 > DB 한도** → 풀 크기 상한·총량 예산·외부 풀러(PgBouncer·RDS Proxy) |
| 502·504가 간헐적 · 특정 순간에만 | LB idle timeout(ALB 60초 등)과 앱·프록시 keep-alive timeout 비교 | **idle timeout 불일치 레이스** — 한쪽이 닫은 연결을 다른 쪽이 재사용 → `RST`·502 |
| 연결은 많은데 요청은 안 옴 · 연결 슬롯 포화 | Nginx `client_header_timeout`·`limit_conn`, 연결 지속 시간 분포, WAF 로그 | **Slowloris** — 헤더를 느리게 보내 연결을 오래 점유(Day 14) |
| 풀은 남는데 5xx · `connection timeout` | 대여 대기(`active`·`pending`·`idle` 지표), 느린 쿼리, 커넥션 누수(leak) | **풀 고갈** — 긴 트랜잭션·반납 누락·느린 의존성 → 타임아웃·누수 탐지·격리 |
| 재시작·배포 직후 DB 접속 폭주 | 기동 시 풀 `initial size`·동시 `fill`, DB SYN/백로그·CPU | **커넥션 스톰** — 서버 여러 대가 동시에 풀을 채움 → 초기 크기 작게·점진 워밍 |
| 몇 분 놀면 첫 요청만 500·timeout | 방화벽/NAT/LB idle timeout, 풀 `maxLifetime`·`keepaliveTime`, 검증 쿼리 | **죽은 연결(zombie)** 재사용 → `maxLifetime` < 인프라 idle timeout, 주기 검증 |

- 오늘의 목표는 **"TCP 3-Way Handshake(+TLS)로 연결을 열고 닫는 비용과 `TIME_WAIT` 누적(Day 16 연계), HTTP Keep-Alive(지속 연결, HTTP/1.1 기본)의 동작과 설정, 커넥션 풀링(DB·Redis 연결을 빌려 쓰고 반납하는 구조)과 풀 크기 계산, 게임 패치·이벤트 트래픽 급증 순간에 레이턴시 단축·CPU·임시 포트 고갈 방지, 그리고 무리한 풀 확장의 `max_connections` 고갈과 `Slowloris` 같은 연결 점유 공격에 대한 `Idle Timeout`·최대 풀 크기 제한·헬스체크"** 를 설명할 수 있게 되는 것입니다.

---

## 연결을 여닫는 비용 — TCP 3-Way Handshake(+TLS)와 TIME_WAIT (Day 16 연계)

- **연결 하나를 여는 데는 '약속'이 필요합니다.** Day 4·16에서 본 대로 TCP는 데이터를 보내기 전에 **3-Way Handshake(`SYN` → `SYN+ACK` → `ACK`)** 로 서로 준비와 시퀀스 번호를 확인합니다. 여기에 HTTPS(Day 7)라면 **TLS 핸드셰이크**가 또 붙고, DB라면 **TCP + (TLS) + DB 인증·세션 초기화**까지 이어집니다.

| 연결 종류 | 여는 절차 | 최소 왕복(RTT) | 실제 예(서울↔도쿄 30ms) |
|---|---|---:|---:|
| **TCP** | `SYN` → `SYN+ACK` → `ACK` | **1 RTT** | ~30 ms |
| **TCP + TLS 1.3** | TCP 1 RTT + TLS 1 RTT (세션 재개 시 0~1 RTT) | **2 RTT** | ~60 ms |
| **TCP + TLS 1.2** | TCP 1 RTT + TLS 2 RTT | **3 RTT** | ~90 ms |
| **DB 연결(PostgreSQL 등)** | TCP + (TLS) + 인증 + 세션 초기화(파라미터·타임존 등) | **수 RTT + 서버 작업** | 수십~수백 ms |
| **재사용 연결(Keep-Alive·Pool)** | 없음(이미 열린 통로) | **0 RTT** | ~0 ms |

- **"요청 하나 = 새 연결"이면 그 비용을 요청마다 내는 셈입니다.** 국내(같은 리전, RTT 1~5ms)는 티가 덜 나지만, **서버 간 통신이 다른 리전·AZ를 넘거나 TLS·DB 인증이 붙으면** 요청 처리 시간이 수 ms인데 연결 준비에 수십 ms가 붙어 **"CPU는 한가한데 느린" 상태**가 됩니다.
- **CPU·메모리도 듭니다.** 연결을 받는 서버(특히 DB)는 연결마다 **소켓·버퍼·프로세스/스레드(PostgreSQL은 연결당 프로세스)** 를 할당합니다. TLS는 핸드셰이크마다 **공개키 연산(비대칭키, Day 20)** 이 들어가 CPU를 먹습니다. 연결을 자주 만들면 **커널·앱·DB 모두의 CPU가 연결 처리에 낭비**됩니다.
- **닫는 비용 — `TIME_WAIT`가 4-tuple과 임시 포트를 붙잡습니다.** Day 16에서 본 대로 **먼저 `FIN`을 보낸 쪽(Active Close)** 은 마지막 `ACK` 뒤 **2MSL(리눅스 60초)** 동안 `TIME_WAIT`로 기다립니다. 그동안 **같은 4-tuple(출발 IP·출발 포트·도착 IP·도착 포트)** 로 새 연결을 만들 수 없습니다.

```text
요청 1개마다 새 연결 (Keep-Alive 없음)          연결 재사용 (Keep-Alive · Pool)

  앱 ── SYN ─────▶ DB                            앱 ── (이미 열린 연결) ──▶ DB
  앱 ◀── SYN+ACK ─ DB                              요청1 → 응답1
  앱 ── ACK ─────▶ DB                              요청2 → 응답2
  앱 ── (인증/TLS) ▶ DB                             요청3 → 응답3
  앱 ── 요청 ─────▶ DB                              ... 같은 통로 재사용 (0 RTT)
  앱 ◀── 응답 ──── DB
  앱 ── FIN ─────▶ DB   ← 먼저 끊으면 앱에 TIME_WAIT 60초
  ... 임시 포트 1개 = 60초간 잠김                     연결 수·TIME_WAIT·핸드셰이크 거의 없음
```

- **숫자 감각 (Day 16 연계)** — 리눅스 임시 포트 범위 **32768~60999(약 2.8만 개)**, `TIME_WAIT` 60초 → **같은 목적지(IP:포트)로 초당 약 470개**의 짧은 연결이 상한입니다. 이 값이 낮아 보여도 게임 로그인·상점 API는 **초당 수천 요청**이 쉽게 나오므로, 요청마다 새 연결을 만들면 **몇 초 만에** 고갈됩니다.
- **핵심은 "`TIME_WAIT`를 없애는" 게 아니라 "연결을 재사용해 연결 수 자체를 줄이는" 것**입니다(Day 16의 결론 그대로). 오늘의 두 도구가 바로 그 역할을 합니다 — **HTTP Keep-Alive**와 **커넥션 풀링**.

---

## HTTP Keep-Alive — 지속 연결, HTTP/1.1 기본

- **HTTP Keep-Alive(지속 연결, Persistent Connection)** 는 **하나의 TCP 연결에서 HTTP 요청·응답을 여러 번 주고받는 것**입니다. HTTP/1.1(RFC 9112 계열)부터는 **기본이 지속 연결**이고, 더 이상 쓰지 않을 때 `Connection: close`를 보내 끊습니다. HTTP/1.0은 기본이 요청마다 끊기(`Connection: close`)라, 예전에는 `Connection: keep-alive` 헤더로 요청했지만 지금은 반대입니다.
- **비유:** **손님이 이어질 때 문을 매번 열쇠로 잠갔다 풀지 않고 잠시 열어 두기.** 손님이 한 명 오면 문을 열어 주고, 그 손님이 계속 이것저것 물어볼 때마다 문을 잠갔다 다시 열지 않습니다. **"잠시"** 동안만 열어 두고(Idle Timeout), 너무 오래 아무도 안 오면 문을 닫습니다.

```text
[HTTP/1.0 기본 — 요청마다 연결]
클라이언트 ── TCP+TLS 연결 ──▶ 요청1 ──▶ 응답1 ── FIN ─▶ 연결 종료
클라이언트 ── TCP+TLS 연결 ──▶ 요청2 ──▶ 응답2 ── FIN ─▶ 연결 종료   (매번 핸드셰이크·TIME_WAIT)

[HTTP/1.1 Keep-Alive — 한 연결로 여러 번]
클라이언트 ── TCP+TLS 연결 (1번) ──▶ 요청1 ──▶ 응답1
                                  ├── 요청2 ──▶ 응답2
                                  ├── 요청3 ──▶ 응답3
                                  └── (Idle Timeout까지 유휴 → 그때 FIN)   연결 1번, 핸드셰이크 1번
```

- **동작 흐름**
  1. 클라이언트가 TCP(+TLS) 연결을 맺고 **첫 요청**을 보냅니다.
  2. 서버는 응답을 보낼 때 연결을 닫지 않고 **열어 둡니다**(HTTP/1.1 기본).
  3. 클라이언트는 **같은 연결**로 다음 요청을 보냅니다 — 핸드셰이크·TLS·새 포트가 필요 없습니다.
  4. 일정 시간 요청이 없으면(**Idle Timeout**) 한쪽이 `FIN`을 보내 정리합니다. 또는 서버가 `Connection: close`를 보내거나, 응답에 `Keep-Alive: timeout=5, max=100` 같은 한도를 알리고 그 횟수(요청 수)·시간이 차면 닫습니다.
- **헤더·설정 감각**

| 항목 | 뜻 | 실무 값 감각 |
|---|---|---|
| `Connection: keep-alive` / `close` | 연결을 유지할지 / 닫을지 | HTTP/1.1은 **기본 유지** — 끊으려면 `close`. HTTP/2·3은 헤더 자체가 제한됨 |
| `Keep-Alive: timeout=N, max=M` | 이 연결을 **N초 유휴**까지, **최대 M요청**까지 허용 | Nginx `keepalive_timeout 75s`, `keepalive_requests 1000` |
| **Idle Timeout** | 아무 요청이 없을 때 연결을 유지하는 시간 | **ALB 기본 60초**(1~4000초 조정), NLB TCP 유휴 350초 고정, Nginx 기본 75초 |
| **keepalive_requests** | 한 연결에서 처리할 최대 요청 수 | 다 쓰면 닫고 새로 맺게 해 연결 1개에 오래 쌓이는 것 방지 |
| **HTTP/2 멀티플렉싱** | 한 TCP 연결 위에 **여러 스트림(요청)을 동시에** | HTTP/1.1은 한 연결에 한 요청씩 직렬(파이프라이닝은 사실상 안 씀) → **연결 여러 개** 필요, HTTP/2는 **1개로 동시에** |
| **HTTP/3(QUIC)** | TCP 대신 **UDP 기반 QUIC** 위에 스트림·TLS 내장 | 연결 마이그레이션(IP 바뀌어도 유지)·0-RTT 재개 — CDN·앱에 점차 확산 |

- **Keep-Alive는 누가 해 주나?** — **클라이언트(브라우저·앱·HTTP 라이브러리)↔서버** 사이는 보통 기본으로 켜져 있고, 문제는 **중간 구간**입니다. **리버스 프록시·로드밸런서 ↔ 앱 서버**, **앱 서버 ↔ 백엔드(API·DB)** 구간은 우리가 설정해야 합니다(Day 13의 "프록시↔앱 서버 구간은 우리가 설정" 그대로).
- **함정 — Idle Timeout 레이스.** 예를 들어 **ALB는 60초**에 놀고 있는 연결을 끊는데, **앱(예: Node.js 기본 `keepAliveTimeout` 5초)** 이 그보다 먼저 닫거나, 반대로 앱이 **더 길게** 들고 있으면:
  - **앱이 더 짧게 끊는 경우** — ALB가 막 재사용하려는 순간 앱이 이미 닫은 연결 → **502** 간헐 발생.
  - **앱이 더 길게 들고 있는 경우** — ALB가 먼저 끊은(mid-open이 아니라 완료된) 연결을 앱이 다시 쓰려다 `RST` → 요청 실패·재시도.
  - 그래서 실무 규칙은 **"앱·프록시의 keep-alive timeout을 LB idle timeout보다 조금 길게"** — 예: **ALB 60초 → Nginx 75초(기본값이 그렇게 잡혀 있음), Node.js는 `keepAliveTimeout`을 65초 안팎으로 올림**. 그리고 **HTTP keep-alive는 TCP keep-alive(OS의 생존 확인, 리눅스 `tcp_keepalive_time` 기본 7200초)와 다른 것**입니다.

---

## 커넥션 풀링(Connection Pooling) — 미리 열어 둔 통로에서 빌려 쓰고 반납한다

- **커넥션 풀(Connection Pool)** 은 **DB·Redis 같은 백엔드와의 연결을 미리 여러 개 열어 두고(풀), 요청이 오면 하나를 빌려(borrow) 쓰고, 다 쓰면 닫지 않고 돌려주는(return)** 구조입니다. **비유:** 호텔 프런트에 미리 세워 둔 **택시 여러 대(풀)** — 손님(요청)이 오면 바로 태우고(빌림), 도착하면 다시 대기 줄에 세웁니다(반납). 손님마다 택시를 새로 사서 뽑지 않습니다(연결 생성 비용 0). 대기 줄이 비면 새 택시를 한 대 더 뽑고(풀 확장), 한도를 넘게 오면 **"잠시만 기다려 주세요"(대기열)** 하거나 **"지금은 어렵습니다"(빠른 실패)** 합니다.

```text
            ┌────────────────────── Connection Pool (미리 열어 둔 연결들) ──────────────────────┐
 요청1 ───▶ │  [연결 A] 대여(borrow) ──▶ SQL 실행 ──▶ 반납(return) ─▶ (idle, 다음 요청 대기)       │
 요청2 ───▶ │  [연결 B] 대여 ──▶ SQL 실행 ──▶ 반납                                                │
 요청3 ───▶ │  [연결 C] 사용 중(active) ...                                                       │
 요청4 ───▶ │  사용 가능한 연결 없음 → 대기(최대 대기 시간) → 여유 생기면 대여 / 초과 시 오류        │
            │  [연결 D] 새 연결 생성(풀 크기·minIdle 여유가 있을 때만)                             │
            └──────────────────────────────────────────────────────────────────────────────────┘
```

- **왜 쓰나 — 4가지**
  1. **연결 생성 비용 제거** — 핸드셰이크·TLS·DB 인증 RTT를 요청마다 안 냅니다.
  2. **`TIME_WAIT`·임시 포트 절약** — 연결 수 자체가 줄어듭니다(Day 16).
  3. **동시 연결 수 상한** — DB가 감당할 수 있는 **연결 총량을 앱 쪽에서 제한**해 과부하를 막습니다(뒤의 `max_connections`).
  4. **자원 재사용** — DB의 연결별 프로세스/메모리·세션 상태를 재사용합니다.

- **어디에 쓰나 — 백엔드별 대표 도구**

| 대상 | 대표 라이브러리·구조 | 핵심 감각 |
|---|---|---|
| **JDBC(Java/Kotlin)** | **HikariCP**(Spring Boot 기본), Apache DBCP | `maximumPoolSize`(기본 10), `connectionTimeout`(기본 30초), `idleTimeout`(10분), `maxLifetime`(30분), `keepaliveTime`, `leakDetectionThreshold` |
| **Go `database/sql`** | 표준 `sql.DB` 풀 | `SetMaxOpenConns`(기본 제한 없음), `SetMaxIdleConns`(기본 2), `SetConnMaxLifetime`, `SetConnMaxIdleTime` — **기본값이 그대로면 위험** |
| **Python** | SQLAlchemy `pool_size`/`max_overflow`, asyncpg pool | 기본값 확인, pgbouncer와 중복 풀 주의 |
| **Node.js** | `pg` Pool `max`(기본 10), `idleTimeoutMillis`, `connectionTimeoutMillis` | 비동기지만 풀 크기 초과 시 대기 |
| **Redis** | Lettuce(기본은 **단일 연결 멀티플렉스**), Jedis Pool(`maxTotal` 기본 8), Redisson | 멀티플렉스=한 연결로 여러 명령 동시 처리 / Pool=여러 연결 |
| **HTTP 클라이언트** | `OkHttp` ConnectionPool, Python `requests`/`urllib3`, Go `http.Transport.IdleConnTimeout`, `MaxIdleConnsPerHost` | API 서버 간 호출도 **HTTP Keep-Alive·HTTP 클라이언트 풀**로 재사용 |
| **외부 풀러(프록시)** | **PgBouncer**, **Amazon RDS Proxy** | 앱 ↔ 풀러 ↔ DB — **트랜잭션 단위**로 연결을 빌려주어 **앱 인스턴스가 많아도 DB 연결 총량**을 제한 |

- **풀에서 헷갈리는 상태·설정**

| 용어 | 뜻 | 실무 감각 |
|---|---|---|
| **borrow(대여)** | 요청이 풀에서 연결을 받아 감 | 코드에서 `getConnection()`/`pool.acquire()` |
| **return(반납)** | 다 쓴 연결을 **닫지 않고** 풀에 돌려줌 | `try-with-resources`·`defer pool.release()` — **누락하면 풀 고갈(leak)** |
| **active / idle / pending** | 사용 중 / 대기 중 / 대여를 기다리는 요청 | `active == max` && `pending > 0` 오래 지속 → **성능 저하의 신호** |
| **`initialSize` · `minIdle`** | 처음·유휴 시 유지할 연결 수 | 서버 시작 직후 **커넥션 스톰** 막으려 적게 시작·점진 워밍 |
| **`maxPoolSize` / `maximumPoolSize`** | 풀 최대 연결 수 | **DB 총량 예산의 핵심** — 무제한 아님 |
| **대기 시간(`connectionTimeout`/borrow timeout)** | 연결이 없을 때 얼마나 기다릴지 | 너무 길면 **요청 스레드가 줄줄이 묶임** → 짧게 두고 **빠른 실패 + 백프레셔** |
| **`maxLifetime` · `idleTimeout`** | 연결의 최대 수명 / 유휴 연결 정리 시간 | **인프라 idle timeout보다 짧게** (뒤의 좀비 연결) |
| **`keepaliveTime` · 검증(`SELECT 1`/`validationQuery`)** | 유휴 연결이 살아 있는지 주기 확인·검사 | 방화벽·DB·LB가 먼저 끊은 연결 걸러내기 |
| **누수 탐지(`leakDetectionThreshold`)** | 연결을 빌린 채 오래 있으면 경고 | 반납 누락·긴 트랜잭션 찾기 |

- **풀 크기는 어떻게 정하나 — 감각**
  - **Little의 법칙** 감각: **필요한 동시 연결 수 ≈ 초당 요청 수(TPS) × 평균 처리 시간(초)**. 예: 초당 500건, DB 응답 평균 20ms → `500 × 0.02 = 10` 연결이면 대체로 감당, 여유를 2~3배(20~30)로 잡습니다. **"많이"가 아니라 "그 순간 동시에 DB에 있는 요청 수"** 만큼이면 됩니다.
  - **DB가 연결마다 자원을 쓰므로** "풀 크기를 크게" 하면 DB의 프로세스·메모리·락 경합이 늘어 **오히려 느려질 수 있습니다**. HikariCP 문서도 **"작은 풀 + 짧은 대기"** 를 권장하는 맥락이 있습니다.
  - **총량 예산**: `앱 인스턴스 수 × maximumPoolSize + 운영/배치/모니터링 연결 ≤ DB max_connections - 여유`. 예: **인스턴스 8대 × 20 = 160**인데 **DB `max_connections=100`** 이면 **어느 순간 DB가 연결을 거부**합니다(오늘의 문제 ③).

---

## 게임 인프라 실무 — 패치·이벤트 트래픽 급증 순간에 레이턴시를 지킨다

### 1) 이벤트·패치 오픈의 '로그인 스톰' — 연결을 재사용해야 버틴다

- **이벤트·패치 오픈 직후 1~5분**에 유저가 몰립니다. 게임 API(로그인·상점·우편함·출석 보상)는 **짧은 요청이 초당 수천 건**이고, 각 요청이 **세션 조회(Redis, Day 24) → 유저 조회·보상 지급(DB) → 응답**의 2~3개 백엔드 연결을 씁니다.
- 연결을 매번 새로 맺으면: **① 요청당 핸드셰이크·인증 RTT가 곱해져 지연 ② 앱·DB CPU가 연결 처리에 낭비 ③ `TIME_WAIT`·임시 포트 고갈로 새 연결 실패**. **Keep-Alive·풀을 켜면 이 세 비용이 사라집니다** — 같은 하드웨어로 처리량이 몇 배 오르기도 합니다.

```text
[이벤트 오픈 — 유저 폭주]
 유저 수천 ──▶ ALB(keep-alive, 기본 idle 60s) ──▶ 로그인/상점 API (N개 인스턴스)
                                                       │  DB 풀(예: 인스턴스당 20) · Redis(멀티플렉스/풀)
                                                       │  HTTP 클라이언트 keep-alive (→ 내부 API)
                                                       ▼
                                          RDS / ElastiCache  (max_connections 예산 안에서)

 재사용 없음: 요청마다 TCP+TLS+DB 인증 → RTT·CPU·TIME_WAIT 급증
 재사용 있음: 연결 1번 맺고 수백~수천 요청 → 지연·CPU·포트 모두 절약
```

### 2) 어느 구간에 무엇을 켜야 하나 — 구간별 연결 재사용 지도

| 구간 | 수단 | 대표 설정 | 없으면 생기는 일 |
|---|---|---|---|
| **유저 ↔ ALB/CDN** | HTTP/2·HTTPS Keep-Alive (클라이언트·LB 기본) | ALB idle timeout 60초(기본), HTTP/2 | 재방문마다 핸드셰이크 — 체감은 덜하지만 LB CPU·연결 수 증가 |
| **ALB ↔ 앱(Nginx·서버)** | LB → 타깃 연결 재사용 + 앱 keep-alive timeout | 앱 timeout > ALB 60초 (Nginx 75초, Node `keepAliveTimeout` 65초 등) | **502/504 레이스**, 타깃 CPU·연결 슬롯 낭비 |
| **Nginx ↔ 앱** | `upstream { keepalive 32; }` + `proxy_http_version 1.1;` + `proxy_set_header Connection "";` | 업스트림 유지 연결 수, `keepalive_requests` | 프록시가 요청마다 백엔드 연결 새로 맺음 |
| **앱 ↔ DB** | **커넥션 풀**(HikariCP 등) | `maximumPoolSize`·`idleTimeout`·`maxLifetime`·검증 | 연결 수십 ms 지연·DB 프로세스 폭증·`TIME_WAIT` |
| **앱 ↔ Redis** | Lettuce 멀티플렉스(1 연결) 또는 Jedis Pool | 명령 처리량·응답 지연 모니터링 | 세션 조회마다 새 연결 |
| **앱 ↔ 내부 API(인증·우편·매칭)** | HTTP 클라이언트 **Keep-Alive 풀** | `MaxIdleConnsPerHost`, idle timeout, keep-alive | 서비스 간 호출이 `TIME_WAIT`·임시 포트를 태움(마이크로서비스에서 특히) |
| **앱 ↔ 외부 결제·플랫폼 API** | HTTP 클라이언트 풀 + 긴 타임아웃 분리 | 호스트별 풀 크기·재시도 예산 | 느린 외부 API가 **내 풀·스레드를 붙잡음** → 격리(bulkhead) 필요 |

- **Nginx 업스트림 keep-alive 설정 예시**

```nginx
upstream game_api {
    server 10.0.1.11:8080;
    server 10.0.1.12:8080;
    keepalive 32;                 # 업스트림으로 유지할 유휴 연결 수
    keepalive_requests 1000;      # 한 연결당 최대 요청 수(다 쓰면 재생성)
    keepalive_timeout 60s;        # 유휴 연결 유지 시간
}

server {
    location /api/ {
        proxy_pass http://game_api;
        proxy_http_version 1.1;              # 1.0이면 keepalive 헤더 의미가 달라짐
        proxy_set_header Connection "";      # 클라이언트의 Connection 헤더를 비워 업스트림 재사용
    }
}
```

- **서버 기동·오토스케일링 때의 함정 — 커넥션 스톰·콜드 스타트**
  - 인스턴스를 새로 띄우면 **풀이 비어 있어 첫 요청들이 연결 생성**에 시간을 씁니다(콜드 스타트). 오토스케일링으로 여러 대가 **동시에 풀을 가득 채우면** DB가 순간적으로 연결 폭주를 받습니다.
  - 완화: **`initialSize`를 작게** 두고 필요할 때 채우기, **기동 워밍(소량 연결 미리 열고 `SELECT 1`)**, **헬스체크 통과 전에는 트래픽을 안 받게**(ALB 헬스체크·readiness) 해 한 대씩 부드럽게 합류, `minIdle`로 유휴 연결 유지.
  - **배포·종료 시**: `SIGTERM`을 받으면 **새 연결 받기를 멈추고**(graceful shutdown) **진행 중 요청을 마친 뒤 풀을 닫습니다** — drain 시간 안에 끝나야 하므로 LB의 deregistration delay(기본 300초)와 함께 봅니다.
- **관측 포인트** — 응답 시간만 보지 말고 ① **풀 지표**(active·idle·pending·대기 시간·timeout 횟수) ② **DB 연결 수**(`pg_stat_activity`·`Threads_connected`) ③ **`TIME_WAIT`·임시 포트 사용량**(`ss -s`) ④ **LB 4xx/5xx·타깃 연결 오류** ⑤ **DB CPU·커넥션 생성률** 을 함께 봅니다.

```bash
# 관측 명령 감각
ss -s                                     # TIME-WAIT·총 소켓 요약
ss -tan state time-wait | wc -l           # TIME_WAIT 개수
ss -tanp | grep :5432 | head              # DB(5432)로 향하는 연결 상태
# DB 쪽 (PostgreSQL)
#   SELECT count(*), state FROM pg_stat_activity GROUP BY state;   -- 연결 수·상태
#   SHOW max_connections;                                          -- DB 상한
#   SELECT count(*) FROM pg_stat_activity WHERE state = 'idle in transaction';  -- 누수·긴 트랜잭션
# MySQL: SHOW STATUS LIKE 'Threads_connected'; SHOW VARIABLES LIKE 'max_connections';
```

---

## 장애·보안 주의 — 풀 확장의 함정: `max_connections` 고갈과 Slowloris

### 1) "풀을 크게"가 항상 안전하지 않다 — DB `max_connections` 고갈

- **DB는 연결 슬롯이 유한합니다.** PostgreSQL은 **연결마다 프로세스**를 띄우고 메모리를 할당하므로, 연결 수는 메모리·CPU와 직결됩니다. 클라우드 관리형 DB도 **`max_connections` 상한**이 있습니다(예: Amazon RDS PostgreSQL `max_connections` 기본값은 대략 `LEAST(DBInstanceClassMemory / 9531392, 5000)` 공식 — 1GiB 인스턴스면 110개 안팎, 정확한 값은 인스턴스 클래스·파라미터 그룹별 확인).
- **초과하면 무슨 일이?** 새 연결이 `FATAL: sorry, too many clients already` / `Too many connections`로 거부됩니다. **앱은 연결을 못 얻어 대기→타임아웃→5xx**, **이미 있던 연결의 쿼리도 느려지고**, 급기야 **운영자·배치·모니터링 연결까지 못 들어와 장애 대응이 어려워집니다.**
- **흔한 실수 3가지**
  1. **앱 인스턴스 수를 늘리면서 풀 크기를 그대로** 둠 → `인스턴스 수 × 풀` 이 DB 한도를 넘음(오늘의 문제 ③). **오토스케일링 최대 대수까지 곱해서 예산**을 잡아야 합니다.
  2. **"일단 풀을 무제한·크게"** → 트래픽이 몰릴 때 모든 인스턴스가 한꺼번에 풀을 키워 DB가 먼저 죽음.
  3. **풀러(PgBouncer·RDS Proxy) 없이** 앱·람다·배치가 각자 연결 — **서버리스·많은 인스턴스** 환경에서 특히 고갈.
- **대응 원칙**
  - **최대 풀 크기 제한 + 총량 예산**: `모든 인스턴스(최대 대수) × maximumPoolSize ≤ DB max_connections × 0.7~0.8` — 나머지는 운영·배치·장애 대응용으로 남깁니다.
  - **짧은 대기·빠른 실패·백프레셔**: 대기 시간을 짧게 두고, 넘치면 **429/503 + 재시도 안내** 또는 **비동기 큐로 넘기기**(Day 14의 큐·백프레셔).
  - **외부 풀러(PgBouncer·RDS Proxy)**: 앱 연결 수백 개를 **DB 쪽 연결 수십 개**로 묶어 줍니다. 단 **트랜잭션 단위 풀링**에선 세션 상태(임시 테이블·prepared statement·`SET`)가 공유되지 않으므로 주의.
  - **격리(bulkhead)**: **랭킹·배치·무거운 통계 조회**는 **별도 풀**로 분리해, 그것들이 **로그인·상점**의 풀을 잡아먹지 않게.

### 2) Slowloris — 열린 연결을 "열어 두고 놀리기" (Day 14 연계)

- **Slowloris**는 요청을 한 번에 보내지 않고 **HTTP 헤더를 아주 조금씩, 아주 천천히** 보내 **서버의 연결 슬롯(스레드·소켓)을 오래 붙잡는** L7 공격입니다(Day 14). 정상 요청은 아직 완성되지 않았으니 타임아웃이 없으면 서버는 **"아직 받는 중"** 으로 계속 기다리며, **동시 연결 한도(`worker_connections`·스레드 풀)** 가 차면 **정상 유저가 못 들어옵니다**.
- **Keep-Alive와의 관계** — 지속 연결은 **여러 요청을 위해 연결을 열어 두는 정상 기능**입니다. 공격자는 그 **"열어 두는 성질"을 악용**해, **요청을 끝내지 않는 연결을 수천 개** 붙잡습니다. **커넥션 풀은 앱↔백엔드 쪽 자원**이고, Slowloris는 **클라이언트↔서버** 쪽 슬롯을 공격합니다 — 막는 곳이 다릅니다.

| 방어 수단 | 어디서 | 무엇을 하며 |
|---|---|---|
| **헤더·바디 타임아웃** | Nginx `client_header_timeout 5s; client_body_timeout 10s;` / 앱 서버 read timeout | 헤더가 늦게 오면 연결을 **끊음** → Slowloris의 핵심 방어 |
| **Idle Timeout(유휴 연결 정리)** | LB·프록시 `keepalive_timeout`, ALB idle timeout | 놀고 있는 연결을 **정리**해 슬롯 반환 (단, **너무 짧으면 레이스** → 위의 timeout 정렬) |
| **연결 수·요청 수 제한** | Nginx `limit_conn addr 20;`, `limit_req`, `keepalive_requests`, 서버 max connections | **IP당 동시 연결 수·요청 속도** 제한 |
| **최소 데이터·버퍼** | Nginx `client_body_buffer_size`, `client_max_body_size`, `lingering_close` | 느린 바디·비정상 연결 정리 |
| **전면 방어** | CDN·CloudFront·ALB(연결 종료) + WAF rate rule·봇 탐지 | 공격 연결을 **앱 앞단에서** 끊어 앱 슬롯 보호 |
| **모니터링** | 연결 수·지속 시간 분포, 4xx 비율, 워커 슬롯 사용률 | "연결은 많은데 요청은 적다" 이상 징후 알림 |
| **HTTP/2·3** | HTTP/2 Rapid Reset 같은 새 공격 유형 주의(Day 14), 구현 최신 패치 | 공격 유형이 옮겨 가는 곳 — 패치·연결 한도 관리 |

### 3) 좀비(dead) 연결과 헬스체크 — "살아 있다고 믿었는데 이미 끊긴 통로"

- 풀에 **이미 상대가 끊은 연결**이 남아 있을 수 있습니다. 원인: **방화벽·NAT Gateway·LB의 idle timeout**(NAT Gateway idle timeout 350초, NLB TCP 350초, ALB 60초)이 DB·앱보다 먼저 유휴 연결을 회수 → 풀은 "연결 있음"이라 믿고 빌려줌 → **`broken pipe`·`connection reset` 오류**가 **몇 분 놀다가 첫 요청에서만** 튀는 패턴.
- **대응**
  - **`maxLifetime`(예: HikariCP 30분) < 인프라 idle timeout**으로 수명을 명시 — 연결이 먼저 **우아하게 교체**되게.
  - **주기적 생존 확인(헬스체크)**: `keepaliveTime`(30초~5분), `SELECT 1` 같은 검증 쿼리, TCP keepalive 조정.
  - **DB 쪽 idle 세션 타임아웃** 확인·정렬(PostgreSQL `idle_in_transaction_session_timeout` 등으로 긴 트랜잭션 정리).
  - **`maxLifetime`·`idleTimeout`과 DB·LB 설정을 함께 기록**해 두어야 하고, 배포 후 "첫 요청 지연"이 보이면 이 값을 먼저 봅니다.
- **보안 기본기** — 풀·연결 설정에도 최소 권한(Day 5)이 적용됩니다.
  - **DB 자격증명은 코드·설정 파일에 평문 금지** → 시크릿 매니저·IAM DB 인증·자동 교체.
  - DB·Redis는 **프라이빗 서브넷 + TLS(Day 7)** — 관리형 DB는 TLS 종료·인증서 회전 확인.
  - 앱별 DB 계정을 **용도별 최소 권한**으로, 풀러 도입 시 **인증서·ACL**로 보호.
  - 연결 개수를 계정·IP별로 제한해 **한 앱의 풀 폭주가 다른 서비스·운영 연결을 죽이지 않게**.

---

## 자주 헷갈리는 구분

| 헷갈리는 것 | 이렇게 정리 |
|---|---|
| **HTTP Keep-Alive vs TCP keep-alive** | HTTP Keep-Alive = **애플리케이션(HTTP) 층의 연결 재사용**(요청 여러 번을 한 TCP 연결로). TCP keepalive = **OS 커널이 유휴 연결의 상대 생존을 확인**하는 프로브(리눅스 기본 `tcp_keepalive_time` 7200초). 이름만 비슷하고 하는 일이 다르다 |
| **HTTP Keep-Alive vs WebSocket** | Keep-Alive = **한 연결로 요청↔응답을 여러 번**, 여전히 클라이언트가 먼저 묻는다. WebSocket = HTTP로 연결한 뒤 **`101 Switching Protocols`로 양방향 통로**로 업그레이드(Day 23) |
| **Keep-Alive vs Connection Pooling** | Keep-Alive = **HTTP 클라이언트↔서버** 구간의 지속 연결. 커넥션 풀 = **DB·Redis 등 백엔드 연결을 미리 열어 두고 빌려 쓰는 구조**(HTTP 클라이언트에도 응용 가능) |
| **HTTP/1.1 vs HTTP/2 vs HTTP/3** | 1.1 = 한 연결에 한 요청씩 직렬(여러 요청은 연결 여러 개). /2 = **한 TCP 연결에 여러 스트림(멀티플렉싱)**. /3 = **UDP 기반 QUIC**에 스트림·TLS 내장·연결 마이그레이션 |
| **풀 크기↑ = 더 안전?** | 아니다 — **DB 연결마다 자원(프로세스·메모리)을 쓴다.** 총량 예산(인스턴스 수 × 풀 ≤ `max_connections`)을 넘으면 **DB가 먼저 죽는다** |
| **대기열 vs 빠른 실패** | 대기를 길게 → 요청 스레드가 줄줄이 묶임(지연 전파). 실무는 **짧은 대기 + 빠른 실패(503/429)·백프레셔** |
| **`max_connections` vs 풀 크기** | `max_connections` = **DB가 받는 전체 연결 상한**. 풀 크기 = **앱 한 인스턴스가 쥐는 상한**. `인스턴스 수 × 풀 + 운영분 ≤ max_connections` |
| **Idle Timeout vs Read Timeout vs 헤더 타임아웃** | Idle Timeout = **놀고 있는 연결**을 정리. Read/요청 타임아웃 = **요청을 받는 도중** 제한 시간. `client_header_timeout` = 헤더가 다 안 오면 끊음(Slowloris 방어) |
| **중간자(LB·NAT) idle timeout이 더 짧으면** | **좀비 연결**: 그 연결이 먼저 사라진 것을 앱·풀은 모름 → 다음 대여 시 `RST`/`broken pipe`. 풀 `maxLifetime`을 더 짧게 |
| **LB timeout이 앱 timeout보다 짧으면** | 앱이 더 길게 들고 있으면 LB가 끊은 연결을 앱이 재사용 시도 → 502/504. **앱 keep-alive timeout을 LB보다 조금 길게** (ALB 60초 → Nginx 75초 등) |
| **Keep-Alive인데 왜 502가?** | 레이스(앱이 먼저 닫음), 백엔드 타임아웃·오류, 또는 HTTP/1.0 설정·`Connection: close`로 재사용이 안 되어 연결 폭주 → 설정 확인 |
| **Slowloris vs HTTP Flood** | Slowloris = **연결을 아주 느리게 붙잡아 슬롯을 고갈**(소량으로도 가능). HTTP Flood = **정상처럼 보이는 대량 요청**으로 CPU·DB·풀 고갈(Day 14) |
| **커넥션 풀 고갈 vs DB max_connections** | 풀 고갈 = **앱의 풀이 비었다**(앱 대기·타임아웃, DB 연결 수는 아직 여유). max_connections 초과 = **DB가 거부**(`too many clients`). 원인·대응이 다르다 |
| **풀러(PgBouncer·RDS Proxy) 있으면 풀 불필요?** | 아니다 — 풀러도 **앱 쪽 풀**이 있거나 없으면 앱이 보내는 연결이 늘고, **트랜잭션 풀링**의 세션 상태 제약·아이들 타임아웃을 이해하고 씁니다 |
| **Keep-Alive를 쓰면 TIME_WAIT가 0?** | 아니다 — **줄어들 뿐**, 연결이 결국 닫히면 `TIME_WAIT`는 생깁니다. **연결 수·빈도가 줄어** 임시 포트 고갈이 사라지는 것 |

---

## 핵심 용어 정리

| 용어 | 뜻 (한 줄) |
|---|---|
| **3-Way Handshake** | TCP 연결 수립(`SYN`→`SYN+ACK`→`ACK`) — 1 RTT(Day 16) |
| **4-Way Handshake / TIME_WAIT** | 연결 종료. Active Close가 2MSL(리눅스 60초) 대기(Day 16) |
| **TLS 핸드셰이크** | HTTPS 암호화 협상(Day 7) — TLS 1.3 1 RTT, 재개 0~1 RTT |
| **임시 포트(Ephemeral Port)** | 아웃바운드 연결의 출발 포트 범위(리눅스 32768~60999, 약 2.8만) |
| **HTTP Keep-Alive(지속 연결)** | 한 TCP 연결로 HTTP 요청·응답을 여러 번. **HTTP/1.1 기본** |
| **`Connection: close` / keep-alive** | 연결을 닫겠다는 / 유지한다는 HTTP 헤더 |
| **`Keep-Alive: timeout=N, max=M`** | 연결 유휴 유지 시간 N초·최대 요청 M개 |
| **Idle Timeout** | 아무 요청 없이 연결을 유지하는 시간(ALB 60초, Nginx 75초, NLB TCP 350초) |
| **keepalive_requests / keepalive_timeout** | Nginx: 한 연결 최대 요청 수 / 유휴 유지 시간 |
| **HTTP/2 멀티플렉싱 / HTTP/3(QUIC)** | 한 TCP 연결에 여러 스트림 동시 처리 / UDP 기반 QUIC(0-RTT·연결 마이그레이션) |
| **커넥션 풀(Connection Pool)** | 백엔드 연결을 미리 열어 두고 빌려 쓰고 반납하는 구조 |
| **borrow / return** | 풀에서 연결 대여 / 사용 후 반납(닫지 않고 돌려줌) |
| **active / idle / pending** | 사용 중 / 유휴 / 대여 대기 중인 연결·요청 |
| **maximumPoolSize · minIdle · initialSize** | 풀 최대 / 유휴 최소 유지 / 초기 연결 수 |
| **connectionTimeout(borrow timeout)** | 연결이 없을 때 기다리는 최대 대기 시간 |
| **maxLifetime / idleTimeout** | 연결의 최대 수명 / 유휴 연결 정리 시간 — **인프라 idle timeout보다 짧게** |
| **keepaliveTime / validationQuery(`SELECT 1`)** | 유휴 연결 생존 확인 주기·검증 |
| **leakDetectionThreshold** | 빌린 연결을 오래 안 반납하면 경고(누수 탐지) |
| **HikariCP** | JDBC 대표 커넥션 풀(Spring Boot 기본). 기본 maximumPoolSize 10 등 |
| **`database/sql` 풀(Go)** | `SetMaxOpenConns`·`SetMaxIdleConns`·`SetConnMaxLifetime` — 기본값 주의 |
| **Lettuce / Jedis Pool** | Redis 클라이언트 — 멀티플렉스 단일 연결 / 연결 풀 |
| **PgBouncer · Amazon RDS Proxy** | 외부 DB 풀러 — 앱↔풀러↔DB로 DB 연결 총량 제한 |
| **Little의 법칙** | 동시 연결 수 ≈ TPS × 평균 처리 시간 |
| **`max_connections`** | DB가 동시에 받는 연결 상한(PostgreSQL은 연결당 프로세스·메모리) |
| **너무 많은 연결 오류** | `FATAL: sorry, too many clients already` / `Too many connections` |
| **커넥션 스톰 / 콜드 스타트** | 서버 여러 대가 동시에 풀을 채워 DB에 폭주 / 기동 직후 빈 풀에서 연결 생성 |
| **좀비(dead) 연결** | 방화벽·NAT·LB가 먼저 끊은 줄 모르고 풀에 남아 재사용 시 오류 |
| **Slowloris** | HTTP 헤더를 느리게 보내 연결 슬롯을 오래 점유하는 L7 공격(Day 14) |
| **client_header_timeout / limit_conn** | Nginx 헤더 타임아웃 / 동시 연결 수 제한 |
| **graceful shutdown** | 배포·종료 시 새 연결 중단 → 진행 요청 마침 → 풀 닫기 |
| **백프레셔 / 빠른 실패 / 격리(bulkhead)** | 과부하를 전파 대신 제한(429/503·큐·별도 풀) |

---

## 확인 문제

> **Q. 커넥션 풀링(Connection Pooling)은 DB 연결 부족을 막으려고, 게임 서버마다 DB 연결 수를 무조건 무제한으로 크게 열어 두는 것이 가장 안전하다. (O / X)**

<details>
<summary>정답과 해설 보기 (먼저 O/X를 정한 뒤 펼쳐 보세요)</summary>

> **정답: X**
> ① **풀 크기는 "클수록 안전"이 아니라 "예산 안에서"가 정답입니다**: DB는 연결마다 **프로세스·메모리(PostgreSQL은 연결당 프로세스)** 를 쓰고, **`max_connections`라는 전체 상한**이 있습니다. 게임 서버(앱 인스턴스)가 여러 대라면 **`인스턴스 수 × maximumPoolSize + 운영·배치 연결 ≤ DB max_connections - 여유`** 로 **총량을 제한**해야 합니다. 풀을 무제한·크게 열면 DB가 `FATAL: sorry, too many clients already`로 **새 연결을 거부**하고, 앱은 연결을 못 얻어 대기·타임아웃·5xx로 이어집니다. 서버를 늘리면서 풀 크기를 그대로 두는 것도 같은 사고의 원인입니다.
> ② **무제한 풀은 과부하를 증폭시킵니다**: 트래픽이 몰리면 모든 인스턴스가 한꺼번에 풀을 키워 **DB가 먼저 죽고**, 연결이 늘어날수록 **락 경합·컨텍스트 스위치·메모리**로 오히려 느려집니다. 그래서 **최대 풀 크기 제한·짧은 대기(빠른 실패)·백프레셔·필요하면 PgBouncer/RDS Proxy 같은 외부 풀러**로 DB가 감당할 만큼만 연결을 엽니다.
> ③ **함께 지켜야 할 것**: `Idle Timeout`·`maxLifetime` 정렬(좀비 연결 방지), 주기적 **헬스체크(검증 쿼리)**, `maxLifetime < 방화벽·LB·NAT idle timeout`, **Slowloris** 같은 연결 점유 공격에 대한 **헤더/유휴 타임아웃·연결 수 제한**, 그리고 **풀 모니터링(active/idle/pending·대기 시간)**.
> ④ 문장의 "**게임 서버마다 DB 연결 수를 무조건 무제한으로 크게 열어 두는 것이 가장 안전하다**"가 틀립니다 → 정답 **X**.

</details>

## 오늘의 3줄 정리

1. **연결을 새로 여는 비용은 요청마다 붙는다** — TCP 3-Way 1 RTT + TLS(Day 7) + DB 인증, 그리고 먼저 끊은 쪽에는 **`TIME_WAIT`(리눅스 60초, Day 16)** 가 임시 포트(약 2.8만 개)를 붙잡는다. **HTTP Keep-Alive**는 한 TCP 연결로 요청·응답을 여러 번(HTTP/1.1 기본), **커넥션 풀링**은 DB·Redis 연결을 미리 열어 두고 **빌려 쓰고 반납**하는 구조다.
2. 게임 인프라에서는 **패치·이벤트 로그인 스톰**에서 **LB↔앱·앱↔DB·앱↔Redis·앱↔내부 API** 구간마다 연결을 재사용해 **레이턴시를 줄이고 CPU·임시 포트 고갈을 막는다** — 앱의 keep-alive timeout은 **LB idle timeout(ALB 60초)보다 조금 길게**(Nginx 75초), 풀은 **`maxLifetime`을 인프라 idle timeout보다 짧게** 두고 **헬스체크**로 좀비 연결을 거른다.
3. 풀은 **클수록 안전이 아니다** — `인스턴스 수 × maximumPoolSize ≤ DB max_connections - 여유` 예산으로 **최대 풀 크기를 제한**하고, **짧은 대기·빠른 실패·백프레셔·외부 풀러(PgBouncer·RDS Proxy)** 로 과부하를 견디며, **`Slowloris`** 같은 연결 점유 공격은 **헤더·Idle Timeout·연결 수 제한·WAF**로 막는다.

---

## 다음에 이어서 볼 것

- **실습(로컬)**: `curl -v`로 HTTP/1.1 keep-alive 재사용 확인, `ab`/`hey`/`wrk`로 Keep-Alive on/off 처리량 비교, `ss -tan state time-wait | wc -l` 관찰
- **Nginx 실습**: `upstream keepalive`·`proxy_http_version 1.1`·`client_header_timeout`·`limit_conn` 설정해 Slowloris 유사 트래픽 실험
- **DB 풀 실습**: PostgreSQL + HikariCP(또는 Go `database/sql`)로 `maximumPoolSize`와 `max_connections` 상호작용, `pg_stat_activity`로 active·idle·idle in transaction 관찰
- **PgBouncer·RDS Proxy** 개념: 트랜잭션 풀링·세션 풀링 차이와 제약
- **HTTP/2·HTTP/3(QUIC)** — 멀티플렉싱·0-RTT·연결 마이그레이션, ALB/NLB의 HTTP/2·gRPC 지원
- **오토스케일링 워밍·graceful shutdown** — ALB deregistration delay·헬스체크와 풀 콜드 스타트
- **다음 주제 흐름** — HTTP 최적화 다음은 **캐시(HTTP Cache-Control/ETag)** 또는 **서버 운영·보안 → AWS → Docker → CI/CD → 모니터링 → 게임 서비스 인프라**
- 그 밖에 아직 안 본 주제: **스토리지(S3)**, **CI/CD**, **Python/Bash 자동화**

---

## 내가 이해한 비유

> **여기는 내가 직접 채우는 칸입니다.** 오늘 배운 **TCP/TLS 연결 비용 · HTTP Keep-Alive · 커넥션 풀링 · max_connections 고갈 · Slowloris · Idle Timeout · 헬스체크**를 **내 말로** 비유해 적어 보세요.
>
> - **연결 새로 열기(TCP 3-Way + TLS)의 비용** 을 **"______"** 로 한 줄. (전화할 때마다 인사·본인 확인을 처음부터 다시 하는 것)
> - **TIME_WAIT 누적** 을 **"______"** 로 한 줄. (통화를 끊고도 1분간 그 번호를 못 쓰게 묶어 두는 것)
> - **HTTP Keep-Alive** 를 **"______"** 로 한 줄. (손님이 이어질 때 문을 매번 잠갔다 풀지 않고 잠시 열어 두기)
> - **커넥션 풀링** 을 **"______"** 로 한 줄. (프런트에 세워 둔 택시 여러 대 — 손님이 오면 바로 태우고, 도착하면 대기 줄에 돌려세운다)
> - **풀 고갈(대기·대여)** 을 **"______"** 로 한 줄. (택시가 다 나갔으니 대기 줄에 서서 기다리는 손님)
> - **`max_connections` 고갈** 을 **"______"** 로 한 줄. (택시 회사에 택시는 늘렸는데 도로(주차장)가 꽉 차서 새 차가 못 들어옴)
> - **풀 크기의 "적정선"** 을 **"______"** 로 한 줄. (택시는 손님이 동시에 타는 수만큼, 더 많이 세워 두면 도로만 막힌다)
> - **Idle Timeout** 을 **"______"** 로 한 줄. (잠시 열어 둔 문 — 한참 손님이 없으면 조용히 닫는다)
> - **Timeout 불일치 레이스(502)** 를 **"______"** 로 한 줄. (문 닫는 시간을 서로 다르게 알아서, 한쪽이 문을 잠근 줄 모르고 들어가다 넘어짐)
> - **좀비 연결·헬스체크** 를 **"______"** 로 한 줄. (이미 끊긴 통화를 붙잡고 말 걸기 전에 "여보세요?" 하고 먼저 확인하는 것)
> - **Slowloris** 를 **"______"** 로 한 줄. (용건은 말 안 하고 "저기…"만 계속 끊어가며 전화를 1시간 붙잡는 장난꾸러기)
> - **커넥션 스톰(기동 직후 폭주)** 을 **"______"** 로 한 줄. (가게 문 열자마자 모든 직원이 동시에 창고로 달려가는 것)
> - **외부 풀러(PgBouncer·RDS Proxy)** 를 **"______"** 로 한 줄. (택시 승강장의 안내원 — 손님은 많아도 실제로 도로에 나가는 차는 정해진 만큼)
>
> _(아직 비어 있음 — 직접 작성)_
