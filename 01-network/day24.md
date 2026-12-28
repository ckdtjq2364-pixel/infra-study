# Day 24 · 쿠키(Cookie) vs 세션(Session) vs JWT — 게임 로그인 인증과 서버 확장성 (2026-12-28)

**한 줄 요약:** HTTP는 **무상태(Stateless)** 라서 요청이 끝나면 서버가 나를 기억하지 못합니다 — 그래서 **매 요청마다 신분증**이 필요합니다. **쿠키**는 브라우저가 자동으로 붙여 보내는 **작은 쪽지(운반 수단)** 이고, **세션**은 **서버(주로 Redis)가 로그인 상태를 들고** 클라이언트에는 랜덤 세션 ID만 주는 방식(즉시 강제 로그아웃 가능, 수평 확장 시 공유 저장소 필요), **JWT**는 **유저 정보 + 만료시간 + 서버 서명**을 클라이언트가 직접 들고 다니는 방식(`Header.Payload.Signature`, Payload는 **Base64URL 인코딩일 뿐 암호화 아님**, 저장소 조회 없이 서명만 검증해 수평 확장에 유리하지만 **한 번 발급된 토큰을 만료 전에 즉시 무효화하기 어려움** → **짧은 Access Token + Refresh Token** 조합)입니다. 게임 인프라에서는 서명 키·인증키가 유출되면 전체 인증 체계가 무력화되므로 **키 순환(Rotation) · 최소 권한 · 만료 시간 단축 · 이상 접속 탐지**가 핵심입니다.

---

## 문제 — "로그인했는데 자꾸 로그아웃돼요" · "서버 늘렸더니 로그인이 풀려요"

- 같은 날 네 팀에서 로그인·인증 관련 신고가 들어왔습니다.

```text
[게임 클라이언트] "로그인하고 10분쯤 지나면 가끔 ‘다시 로그인하세요’가 뜨고,
                 앱을 껐다 켜면 로그인 상태가 사라져요."
[로그인 서버]     "서버를 2대에서 4대로 늘렸더니, A 서버에서 로그인한 유저가
                 다음 요청에서 B 서버로 가면 ‘로그인이 필요합니다’가 돌아옵니다."
[보안팀]          "정지·탈퇴 처리한 계정인데도 예전에 발급받은 토큰으로 계속 API가 호출되고,
                 비밀번호를 바꿨는데 그 전에 발급된 토큰이 아직 살아 있어요."
[인프라팀]        "브라우저 개발자 도구에서 쿠키 값을 그대로 볼 수 있고, 다른 사이트에서 보낸
                 요청에도 로그인 쿠키가 자동으로 따라갑니다. Redis를 재시작하니 전원이
                 로그아웃되고, 메모리가 차니 세션이 랜덤하게 사라져요."
```

- 겉으로는 다 "로그인 문제"지만 원인이 갈립니다.
  - **자주 로그아웃·재시작하면 풀림** → 쿠키에 `Max-Age`가 없으면 **브라우저를 닫을 때 삭제(세션 쿠키)**, 또는 서버 세션 TTL·토큰 `exp`가 짧음 → 영속 쿠키·Refresh Token·TTL 조정.
  - **서버 늘렸더니 특정 서버에서만 로그인 풀림** → 세션을 **서버 로컬 메모리**에만 저장 → **공유 세션 저장소(Redis)** 또는 sticky session.
  - **정지·비번 변경 후에도 토큰이 통함** → **JWT는 발급 시점부터 `exp`까지 stateless로 유효** → 짧은 Access Token + Refresh 폐기 + denylist / `token_version`.
  - **쿠키가 보이고 다른 사이트 요청에 자동 전송** → `HttpOnly`·`Secure`·`SameSite` 미설정(XSS·CSRF) → 옵션 강화 + CSRF 토큰.
  - **Redis 재시작에 전원 로그아웃 / 세션 랜덤 소실** → 세션 저장소는 메모리 휘발성 + eviction → HA(Multi-AZ·복제)·eviction 정책·모니터링.

| 증상 | 먼저 하는 확인 | 원인 감각 |
|---|---|---|
| 로그인 후 시간이 지나면 자꾸 풀림 | `Set-Cookie`의 `Max-Age`·`Expires`, 서버 세션 `TTL`, 토큰 `exp`, 재로그인 요구 시각 | 영속 쿠키 아님(세션 쿠키) / TTL·exp가 짧음 / Refresh 갱신 로직 없음 |
| 앱(브라우저)을 닫았다 열면 로그아웃 | 쿠키 `Max-Age` 유무, Refresh Token 저장 위치(메모리 vs 보안 저장소) | 메모리에만 둔 토큰 / 세션 쿠키 → Refresh 영속 저장 |
| 서버를 늘리자 특정 서버에서만 로그인 풀림 | LB 알고리즘·sticky 설정, 세션 저장 위치(로컬 vs Redis) | 인스턴스 로컬 메모리 세션 → 공유 저장소·sticky |
| 정지·탈퇴·비번 변경 후에도 접근 가능 | 토큰 `exp`, denylist / `token_version` / Refresh 폐기 여부 | Stateless JWT의 무효화 공백 → 만료 단축·회수 |
| 브라우저 DevTools에서 쿠키가 그대로 보임 / 다른 사이트 요청에 쿠키가 감 | `HttpOnly`·`Secure`·`SameSite`, CSRF 토큰, CORS | 쿠키 옵션 미설정(XSS·CSRF) |
| Redis 재시작 후 전원 로그아웃 / 세션 랜덤 소실 | Redis HA·영속성 설정, `evicted_keys`, `maxmemory`·정책 | 세션 저장소 단일 장애점 / LRU eviction으로 세션 키 밀림 |
| 401·403이 서버마다 다르게 남 | 서버별 시계(`date -u`), 서명 키·`kid`·JWKS, `iss`·`aud` 설정 | 키 회전 중 구 키 제거 / 서버 시계 오차 / JWKS 캐시 |
| 로그인 시도가 비정상적으로 많음 | 로그인 실패율·IP·계정 분포, 발급/갱신 건수 | credential stuffing·자동화 → 속도 제한·2FA |

- 오늘의 목표는 **"HTTP가 무상태라서 왜 매 요청마다 신분증이 필요한지, 쿠키가 무엇이고 어떤 옵션(`HttpOnly`·`Secure`·`SameSite`)으로 지키는지, 세션이 서버(Redis)에 상태를 두는 방식과 수평 확장 시 생기는 문제, JWT의 구조(`Header.Payload.Signature`)와 Payload가 암호화가 아닌 이유, JWT의 확장성 장점과 무효화 한계(Access + Refresh), 그리고 게임 인프라에서 키 관리·강제 로그아웃·이상 접속 탐지를 어떻게 다루는지"** 를 설명할 수 있게 되는 것입니다.

---

## HTTP는 '무상태(Stateless)' — 요청이 끝나면 서버는 나를 잊는다

- **HTTP**(Day 7·13·15·23)는 **요청(request) → 응답(response)** 구조입니다. 각 요청은 **독립적**이고, 서버는 이 요청이 "아까 로그인한 그 사람"과 같은 사람인지 **기억하지 못합니다**. 이것이 **무상태(Stateless)** 입니다.
- **무상태의 장점**: 요청 하나가 요청 하나로 끝나므로 **아무 서버나** 받아도 됩니다 → 로드밸런서 뒤에서 **수평 확장(Scale-out)** 이 쉽습니다(Day 8). 서버 한 대가 죽어도 다른 서버가 그대로 처리합니다.
- **무상태의 단점**: "로그인했어요"라는 사실을 서버가 들고 있지 않으니, **매 요청마다 "내가 누구인지"를 증명하는 신분증**을 첨부해야 합니다. 신분증이 없으면 서버 입장에서는 매 요청이 처음 보는 낯선 사람입니다.
- **TCP keep-alive나 TLS 세션(Day 16·7·21)이 연결을 유지해도** 그것은 "같은 파이프(관로)로 오갔다"는 뜻일 뿐 "같은 사람"이라는 뜻이 아닙니다. 연결이 끊겨 다른 서버로 요청이 가면 서버는 아무것도 모릅니다.

```text
[클라이언트] ── POST /login (id/pw) ──────────────▶ [서버]   "누군지 확인했다"
[클라이언트] ◀── 200 OK ──────────────────────────── [서버]   "여기 신분증(쿠키/토큰) 줄게"
[클라이언트] ── GET /api/character (신분증 첨부) ──▶ [서버]   신분증 보고 "아, 너구나"
[클라이언트] ── GET /api/inventory  (신분증 X) ──▶ [서버]   "누구세요? 401 Unauthorized"
```

- 신분증을 주고받는 방식이 오늘의 세 주인공입니다. **역할이 서로 다릅니다.**
  - **쿠키(Cookie)** — 브라우저가 **자동으로 붙여 보내는 봉투/운반 수단**. 그 자체로 인증 방식은 아닙니다.
  - **세션(Session)** — 서버가 **회원 명부(상태)** 를 들고 있고, 클라이언트는 **번호표(랜덤 세션 ID)** 만 냅니다.
  - **JWT(JSON Web Token)** — 서버 서명 도장이 찍힌 **자체 완결형 신분증**. 내용·만료·서명을 클라이언트가 직접 들고 다닙니다.
- 비교 기준 4가지를 계속 기억하면 됩니다: ① **어디에 저장하나** ② **서버가 상태(State)를 들고 있나** ③ **수평 확장에 유리한가** ④ **탈취·정지 시 즉시 무효화할 수 있나**.

---

## 쿠키(Cookie) — 브라우저에 저장되는 작은 쪽지, 요청마다 자동으로 붙는다

- **쿠키**는 서버가 응답 헤더 **`Set-Cookie`** 로 브라우저에게 저장시키는 작은 `key=value` 조각입니다(RFC 6265). 브라우저는 그 쿠키를 **쿠키 저장소(cookie jar)** 에 보관했다가, **같은 도메인·경로로 보내는 모든 요청**에 **`Cookie` 헤더**로 **자동으로** 붙여 보냅니다. "자동으로"가 핵심이자 위험의 근원입니다.

```text
[서버] ── 200 OK + Set-Cookie: session_id=9f1c…; HttpOnly; Secure; SameSite=Lax ──▶ [브라우저]
                                                                                    │ 쿠키 저장소에 보관
[브라우저] ── GET /api/character  +  Cookie: session_id=9f1c… ───────────────────▶ [서버]  (자동 첨부)
```

```http
HTTP/2 200 OK
Set-Cookie: session_id=9f1c2e7ab34d4c0e8f6a1b2c3d4e5f60; Path=/; Max-Age=1800; HttpOnly; Secure; SameSite=Lax

GET /api/character HTTP/2
Host: game.example.com
Cookie: session_id=9f1c2e7ab34d4c0e8f6a1b2c3d4e5f60
```

- **속성(Attribute)** — 쿠키는 이름·값만이 아니라 **어디에 보낼지·언제 만료할지·스크립트가 읽을 수 있는지**를 정하는 옵션을 함께 가집니다.

| 속성 | 뜻 | 왜 / 주의 |
|---|---|---|
| `Name=Value` | 쿠키의 내용 | **한 쿠키 약 4KB 제한**(RFC 6265 최소 지원 4096바이트), 도메인당 개수 제한 → 큰 JWT를 통째로 넣지 않게 |
| `Domain` | 어느 도메인·서브도메인까지 보낼지 | 생략 시 설정한 **호스트 전용**. `.example.com`으로 넓히면 다른 서브도메인 서비스에도 전송 → 노출면 확대 |
| `Path` | 어느 경로 이하에 보낼지 | `/`면 사이트 전체. `Path=/api`처럼 최소 범위로 |
| `Max-Age` / `Expires` | 만료 시각 | **없으면 세션 쿠키** — 브라우저 종료 시 삭제. `Max-Age`가 `Expires`보다 우선 |
| `Secure` | **HTTPS에서만** 전송 | 평문 스니핑 방지. `SameSite=None`이면 **필수** |
| `HttpOnly` | JS `document.cookie`에서 **안 보임** | **XSS가 세션 ID를 읽어 탈취**하는 것을 차단 |
| `SameSite=Strict / Lax / None` | 다른 사이트에서 시작된 요청에 쿠키를 붙일지 | **CSRF 완화**. `Lax`(최신 브라우저 기본) = top-level GET 이동만 / `Strict` = 다른 사이트발 요청엔 안 붙음 / `None` = 전부(단 `Secure` 필수) |
| `__Host-` / `__Secure-` 접두사 | 브라우저가 속성을 강제 | `__Host-`는 `Secure`+`Path=/`+`Domain` 없음 → 서브도메인이 덮어쓰기 공격 차단 |

- **쿠키의 위험 3가지**
  1. **클라이언트 저장 = 사용자가 마음대로 보고 고칠 수 있다** — 쿠키 값은 평문으로 보이고 조작 가능합니다. 쿠키에 `role=admin` 같은 값을 직접 넣어도 서버가 검증하지 않으면 그대로 통과합니다. → **서명·암호화 없이 권한·민감 정보를 쿠키에 담지 않습니다.**
  2. **자동 전송 = 탈취·CSRF** — ① **XSS**(사이트에 스크립트 삽입)로 `document.cookie`가 읽히거나(→ `HttpOnly`), ② **다른 사이트가 만든 요청**에도 쿠키가 자동으로 따라가(→ **CSRF**, `SameSite`·CSRF 토큰), ③ 평문 HTTP로 보내면 네트워크에서 그대로 보입니다(→ `Secure`).
  3. **범위 문제** — 도메인 전체에 쿠키가 실리므로 `Domain`·`Path`를 넓히면 공격 표면이 커집니다. 서브도메인 중 하나라도 XSS·탈취되면 상위 도메인 쿠키까지 노려집니다.
- **"쿠키 = 로그인"이라는 오해**: 쿠키는 **배달부(운반 수단)** 입니다. 로그인 상태를 유지하는 방식은 그 쿠키 안에 든 것이 **세션 ID(세션)** 냐 **서명된 토큰(JWT)** 이냐로 갈립니다. 반대로 쿠키는 언어 설정·테마·트래킹 같은 로그인과 무관한 값에도 씁니다.

---

## 세션(Session) — 서버가 로그인 상태를 들고, 클라이언트엔 '세션 ID'만 준다

- **세션**은 사용자가 로그인하면 서버가 **세션 저장소**(주로 Redis·Memcached 같은 인메모리 저장소, 또는 DB)에 `세션 ID → { user_id, 권한, 로그인 시각, … }` 을 저장하고, 클라이언트에게는 **추측 불가능한 랜덤 문자열(세션 ID)** 만 쿠키로 전달하는 방식입니다. 이후 요청에 세션 ID가 오면 서버가 저장소를 조회해 사용자를 식별합니다.

```text
[로그인] POST /login (id/pw, 2FA)
   │ 서버: 비밀번호 검증(해시+salt, Day 20)
   │ 세션 ID 생성: CSPRNG 128비트 랜덤 → 32자 hex "9f1c2e7a…"
   │ Redis: SET session:9f1c2e7a… {"user_id":1001,"role":"player"} EX 1800
   ◀── 200 OK  +  Set-Cookie: session_id=9f1c2e7a…; HttpOnly; Secure; SameSite=Lax; Path=/
[다음 요청] GET /api/character   Cookie: session_id=9f1c2e7a…
   │ 서버: Redis GET session:9f1c2e7a… → user 1001 확인 (+ TTL 연장)
   ◀── 200 OK  (캐릭터 정보)
[로그아웃] POST /logout
   │ 서버: Redis DEL session:9f1c2e7a…  +  Set-Cookie: session_id=; Max-Age=0
   ◀── 200 OK
```

- **특징**
  - **서버가 상태를 가진다(Stateful)** — 진짜 권한·사용자 정보는 서버 저장소에 있습니다. 클라이언트는 **열쇠(세션 ID)** 만 가집니다.
  - **불투명(opaque) 토큰** — 세션 ID 자체에는 아무 정보가 없습니다. 랜덤 문자열이라 유출돼도 user_id·권한이 새지 않고, 위조하려면 랜덤을 맞혀야 합니다(사실상 불가능).
  - **즉시 무효화가 쉽다** — 로그아웃 = `DEL`, 강제 로그아웃·정지·비밀번호 변경 시 세션 키 삭제 → **다음 요청부터 바로 차단**. 서버가 "지금 로그인 중인 사용자·기기 목록"을 알 수 있어 동시 접속 제한·기기별 로그아웃도 쉽습니다.
  - **TTL(만료)** — ① **유휴 만료(idle timeout)**: 예) 30분 무활동 시 만료, 요청마다 TTL 연장(슬라이딩) ② **절대 만료(absolute timeout)**: 로그인 후 12시간·1일이 지나면 무조건 재로그인. Redis의 `EX`·`EXPIRE`로 구현합니다.
  - **세션 ID는 반드시 CSPRNG로** — `Math.random()`·타임스탬프·순차 번호는 금지. Python `secrets`, Java `SecureRandom`, Node `crypto.randomBytes`. OWASP 권고 최소 64비트, 실무는 **128비트 이상**.
  - **세션 고정(Session Fixation) 방지** — 로그인 **전**에 받은 세션 ID를 로그인 후에도 그대로 쓰면, 공격자가 미리 심어 둔 ID로 로그인을 유도해 탈취할 수 있습니다 → **로그인 성공 시 세션 ID를 새로 발급(regenerate)** 하고, 로그아웃·비번 변경 시 기존 세션 폐기.
  - **세션 하이재킹** — 세션 ID가 XSS· sniffing·URL에 노출되면 그 ID로 도용 → 쿠키 `HttpOnly`·`Secure`·`SameSite`, URL에 세션 ID를 넣지 않기, 로그인 시 새 ID, 의심 시 강제 폐기.
- **수평 확장(Scale-out) 문제 — "서버 늘렸더니 로그인이 풀린다"**
  - 세션이 **서버 A의 로컬 메모리**에만 있으면, A에서 로그인한 유저의 다음 요청이 **서버 B**로 가는 순간 B는 그 세션을 모릅니다 → 로그인 필요 응답. 해결책:
  1. **공유 세션 저장소(중앙집중) — 가장 흔한 해법** — **Redis**(AWS ElastiCache 등)에 세션을 두고 **모든 서버가 같은 저장소를 조회**합니다. 어느 서버가 받아도 같은 세션을 봅니다.
     - **저장소 장애 = 전원 로그아웃/로그인 불가** → **HA(Multi-AZ·복제본·자동 페일오버·Cluster/Sentinel)** 가 필수.
     - **eviction 주의** — 메모리가 차서 세션 키가 밀려나면 그 유저는 로그아웃됩니다 → 세션 전용 인스턴스 또는 `volatile-lru`/`volatile-ttl` 같은 정책, `maxmemory` 여유, `evicted_keys` 모니터링.
     - **TTL은 Redis가 관리** — 키마다 TTL을 두어 만료된 세션이 자동 정리됩니다.
     - 네트워크 격리(프라이빗 서브넷, Day 10·11) + Redis TLS·AUTH, 세션 저장소 접근은 인증 서버·게이트웨이로 최소화(Day 5 최소 권한).
  2. **스티키 세션(Sticky Session)** — 로드밸런서가 같은 유저를 **같은 서버로 고정**(ALB stickiness 쿠키, Nginx `ip_hash`). 저장소 없이도 동작하지만 **부하가 한쪽에 쏠림**, **그 서버가 죽으면 그 서버 유저들은 전원 로그아웃**, 배포·오토스케일 때 재분배 문제 → 실무는 **공유 Redis(+ 필요 시 스티키)** 가 일반적.
  3. **세션 복제(Replication)** — 서버끼리 세션을 복사 — 대규모에는 비효율적.
  4. **클라이언트 저장 세션(암호화 쿠키)** — 프레임워크가 서명·암호화한 쿠키에 상태를 담아 클라이언트가 들고 다님 → stateless에 가까움(아래 JWT와 같은 트레이드오프).
  - **용량 감각**: 동시 로그인 10만 개 × 세션 1건(수백 B + Redis 오버헤드) ≈ 수십~100MB 수준 — 메모리보다 **p95 조회 지연·장애 시 영향**이 더 중요합니다. 요청마다 Redis를 한 번 더 왕복하므로 게이트웨이에서 캐시·로컬 검증을 고려합니다.

```bash
# 로그인: 128비트 랜덤 세션 ID + 30분 TTL
SID=$(openssl rand -hex 16)
redis-cli SET "session:$SID" '{"user_id":1001,"role":"player"}' EX 1800
redis-cli TTL "session:$SID"       # 1800
# 요청 시: 조회 + TTL 연장(슬라이딩 만료)
redis-cli GET "session:$SID"
redis-cli EXPIRE "session:$SID" 1800
# 강제 로그아웃·정지: 즉시 삭제 → 다음 요청부터 차단
redis-cli DEL "session:$SID"
```

---

## JWT(JSON Web Token) — 서명된 신분증을 클라이언트가 직접 들고 다닌다

- **JWT**(RFC 7519)는 JSON 객체를 **Base64URL 인코딩**하고 **서명**(JWS, RFC 7515)하거나 **암호화**(JWE, RFC 7516)한 토큰입니다. 점(`.`) 두 개로 세 부분을 이어 붙입니다: **`Header.Payload.Signature`**.

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
.eyJzdWIiOiJ1c2VyLTEwMDEiLCJyb2xlIjoicGxheWVyIiwiaXNzIjoiYXV0aC5nYW1lLmV4YW1wbGUuY29tIiwiYXVkIjoiZ2FtZS1hcGkiLCJpYXQiOjE3OTg0NTU2MDAsImV4cCI6MTc5ODQ1NjUwMCwianRpIjoiOWYxYzJlN2EifQ
.yE22lbWc3GMSn0EQcbi9pO3qgnBjx582yxjzbWQWYeA
```

```jsonc
// ① Header (Base64URL 디코딩)  → {"alg":"HS256","typ":"JWT"}
// ② Payload (Base64URL 디코딩) → 누구나 그냥 읽을 수 있음!
{
  "sub": "user-1001",                    // 사용자 ID
  "role": "player",                      // 권한(커스텀 클레임)
  "iss": "auth.game.example.com",        // 발급자
  "aud": "game-api",                     // 이 토큰이 사용될 대상
  "iat": 1798455600,                     // 발급 시각 (2026-12-28 20:00 KST)
  "exp": 1798456500,                     // 만료 시각 (15분 뒤)
  "jti": "9f1c2e7a"                      // 토큰 고유 ID
}
// ③ Signature = HMAC-SHA256("header.payload", 서버 비밀키) 를 Base64URL
```

| 부분 | 담는 것 | 핵심 |
|:---:|---|---|
| **Header** | `alg`(서명 알고리즘), `typ: JWT`, (선택) `kid`(키 ID) | JSON → Base64URL. `alg`는 `HS256`·`RS256`·`ES256` 등. **서버가 허용 알고리즘을 고정**해야 함 |
| **Payload** | **클레임(claims)** — `sub`·`iss`·`aud`·`exp`·`nbf`·`iat`·`jti` + 커스텀(`role` 등) | **인코딩일 뿐 암호화 아님** → 민감 정보 금지 |
| **Signature** | `HMAC-SHA256(header.payload, 비밀키)` 또는 **개인키 서명**(RS256/ES256) | 헤더·페이로드가 **바뀌지 않았고 발급자가 진짜임**을 증명. 비밀키/개인키는 절대 노출 금지 |

- **★ Payload는 Base64URL 인코딩 — 암호화가 아닙니다.** 누구나 디코딩해 내용을 읽을 수 있습니다. 서명(Signature)은 **변조 여부와 발급자**만 보증하고 **기밀성은 제공하지 않습니다**. 비밀번호·주민등록번호·결제 정보·내부 비밀 같은 값은 절대 넣지 않습니다. 기밀성이 필요하면 **JWE**(암호화 토큰) 또는 필요한 최소 정보만 넣습니다.
- **검증 흐름 — 서버 상태 없이(Stateless)**
```text
[로그인] POST /login → 인증 서버가 서명 키로 JWT 발급 (Access exp 15분)
[요청]   Authorization: Bearer eyJhbGci…
            │ 게이트웨이·게임 서버:
            │  ① 서명 검증(비밀키, 또는 공개키 + kid)
            │  ② exp(만료)·nbf(아직 아님)·iss·aud 확인 (clock skew ±1~2분)
            │  ③ (필요 시) jti가 denylist에 있는지 확인
            │  → 통과하면 payload의 sub·role을 신뢰
            │  → DB·Redis에서 세션을 조회하지 않음
            ◀── 200 OK
```
- **장점**
  - **Stateless 검증 → 수평 확장에 유리** — 서버가 세션 저장소를 조회하지 않아도 되니 아무 노드나 요청을 처리할 수 있고, **게이트웨이·마이크로서비스·CDN 경계**에서도 검증할 수 있습니다. 세션 저장소 장애에 영향받지 않습니다(서명 키만 있으면 됨).
  - **자가 완결(self-contained)** — 사용자·권한·만료 정보가 토큰 안에 들어 있습니다.
  - **비대칭키(RS256/ES256) 분리** — 발급 서버는 **개인키**로 서명, 검증 서버는 **공개키**로 검증(**JWKS** `/.well-known/jwks.json`). 검증 서버에 비밀키를 나눠 주지 않아도 되고, 헤더의 **`kid`(Key ID)** 로 여러 공개키 중 맞는 것을 고릅니다 → **무중단 키 순환**에 유리.
  - **브라우저 쿠키를 안 쓰는 환경에 자연스러움** — 모바일 앱·게임 클라이언트는 `Authorization: Bearer <token>` 헤더로 보냅니다.
- **단점**
  - **★ 무효화(revocation)·즉시 강제 로그아웃이 어렵다** — 토큰은 **발급된 순간부터 `exp`까지 유효**합니다. 서버가 "이 토큰 취소"를 별도로 저장하지 않으면, **로그아웃·계정 정지·비밀번호 변경 후에도 만료 전까지 그대로 통과**합니다. 클라이언트에서 토큰을 지우는 로그아웃은 "내 기기에서 안 보이게"일 뿐, 탈취된 토큰은 여전히 살아 있습니다.
    - **완화책**: ① **Access Token을 짧게(5~15분)** + **Refresh Token**(서버 저장·폐기 가능) ② **denylist(블랙리스트)** — 취소한 `jti`를 **남은 `exp` 시간만큼만** Redis에 저장(TTL로 자동 해제) ③ **`token_version`** — 사용자 레코드의 버전과 payload를 비교, 비밀번호 변경·전체 로그아웃 시 버전을 올려 이전 토큰 전부 무효화(이 경우 사용자 조회 1번 발생) ④ `iat`과 비번 변경 시각 비교.
  - **탈취되면 끝까지** — 서명 검증만 통과하면 누구나 쓸 수 있습니다. 저장 위치(localStorage 등)가 XSS에 뚫리면 그대로 탈취 → **HttpOnly 쿠키·메모리·OS 보안 저장소**.
  - **취약한 구현에서 나오는 대표 공격**
    - **`alg: none` 공격** — 헤더 `alg`를 `"none"`으로 바꿔 **서명 없이** 통과시키는 구현 버그 → **허용 알고리즘 화이트리스트**로 검증.
    - **알고리즘 혼동(RS256 → HS256)** — 공개키(누구나 아는 값)를 **HMAC 비밀키인 척** 서명하게 만들어 검증을 통과 → `alg`를 코드에 고정, 서명·검증 키 타입 분리.
    - **약한 HS256 비밀키** — 토큰은 **오프라인에서도** 비밀키 추측을 검증할 수 있어 약한 비밀키는 대입 공격에 뚫립니다 → **256비트 이상 랜덤 비밀키**.
    - **`kid` 인젝션** — `kid` 값을 파일 경로·SQL에 그대로 쓰면 경로 탐색·SQL 주입 → `kid` 화이트리스트, 안전한 조회.
    - **클레임 검증 누락** — `exp`를 안 보거나, `iss`·`aud`를 안 봐서 **다른 서비스의 토큰**을 받아들이거나, 시계 오차를 무시 → leeway 1~2분만 두고 반드시 검사.
  - **토큰 크기** — 세션 ID(32자)보다 훨씬 큽니다(수백 B~1KB+). 매 요청 헤더에 실려 대역폭·해시 계산·로그 크기가 늘고, 쿠키에 담으면 4KB 제한에 부딪힙니다.
  - **"즉시 차단"이 중요한 계정 정지·동시 접속 관리**에는 JWT 단독으로는 부족합니다.
- **Access Token + Refresh Token 조합 — 게임 로그인의 표준 패턴**

| | **Access Token** | **Refresh Token** |
|---|---|---|
| 수명 | **짧게 5~15분** | **길게 2~4주**(정책에 따라 30일) |
| 하는 일 | 매 API 요청에 `Authorization: Bearer` 로 제시 | 오직 **갱신(`/refresh`)** 엔드포인트에만 제시해 새 Access 발급 |
| 서버 저장 | 안 함(또는 denylist만) | **저장소에 해시로 저장**(Redis·DB) — 회수·폐기 가능 |
| 클라이언트 저장 | **메모리** | 웹: **HttpOnly·Secure·SameSite 쿠키** / 앱: **OS 보안 저장소**(Android Keystore·iOS Keychain) |
| 탈취 시 | 최대 15분 피해 | 재사용 탐지로 계열 전체 폐기 |

```text
[로그인] → Access(15분) + Refresh(2주, 서버에 해시 저장) 발급
[요청]   Access로 API 호출 → 만료(401) → Refresh로 /refresh → 새 Access(+ 새 Refresh)
[Rotate] 갱신할 때마다 새 Refresh 발급 + 이전 Refresh 폐기(used 표시)
[탐지]   이미 쓴 Refresh가 다시 오면 = 탈취/복제 의심 → 그 계열 전체 폐기 + 재로그인 + 알림
[로그아웃·정지] 서버의 Refresh 삭제 → 새 Access 발급 차단, 남은 Access는 최대 15분 내 만료(또는 denylist)
```

- **Refresh Token Rotation + 재사용 탐지(reuse detection)** — 갱신할 때마다 Refresh를 **새것으로 교체**하고 이전 것은 1회용으로 폐기합니다. 이미 사용된 Refresh가 다시 제출되면 탈취로 간주해 **그 세션 계열(family) 전체를 폐기**하고 재로그인을 요구합니다.
- 참고: OAuth 2.0·OIDC에서 쓰는 **ID Token**도 JWT이고, 발급자에게 유효성을 묻는 **토큰 인트로스펙션(RFC 7662)** 은 JWT를 stateful하게 검증하는 선택지입니다.

---

## 한눈에 비교 — 쿠키 · 세션 · JWT

| | **쿠키(Cookie)** | **세션(Session) + 세션 ID 쿠키** | **JWT (Stateless 토큰)** |
|---|---|---|---|
| 본질 | 브라우저 저장·자동 전송 **운반 수단** | 서버가 상태 저장, 클라이언트는 **랜덤 ID** | 클라이언트가 **서명된 정보 자체**를 보관 |
| 저장 위치 | 클라이언트(브라우저 쿠키 저장소) | 상태는 **서버(Redis 등)**, ID만 클라이언트 | 클라이언트(헤더·메모리·OS 보안 저장소) |
| 서버 상태 | 없음(그냥 데이터) | **있음(Stateful)** | **없음(Stateless)** — 서명 검증만 |
| 서버 조회 | — | 매 요청 Redis/DB 조회 | 조회 없음(필요 시 denylist·token_version만) |
| 확장성(Scale-out) | 뭐든 가능 | **공유 저장소(Redis) 필요** 또는 sticky | **유리** — 아무 노드·게이트웨이에서 검증 |
| 즉시 무효화·강제 로그아웃 | — | **쉬움** — 세션 삭제로 즉시 차단 | **어려움** — 만료 전까지 유효(짧은 exp·denylist·token_version·Refresh 폐기로 완화) |
| 탈취 시 위험 | 내용 노출·수정 가능 | 세션 ID 탈취 시 만료·폐기까지 도용 → HttpOnly·Secure·SameSite·ID 재발급 | 토큰 탈취 시 `exp`까지 도용; Payload는 누구나 읽음 → 민감정보 금지 |
| 서버가 아는 사용자 정보 | 아무것도(평문) | user_id·권한 등(서버 저장소) | payload(sub·role·exp…) — **노출됨** |
| 클라이언트 수정 | 가능(서버는 신뢰 금지) | 불가능(랜덤 ID) | 불가능(변조 시 서명 검증 실패) |
| 저장소 장애 영향 | 없음 | **저장소 장애 = 로그인 불가/전원 로그아웃** | 저장소 없음 → 영향 적음(키만 있으면) |
| 크기 | 4KB 제한 | 수십 B(ID) | 수백 B~1KB+ |
| 적합한 곳 | 운반(세션 ID·언어·테마·트래킹) | 관리자·커뮤니티 웹, 즉시 차단·동시 접속 관리 | API·마이크로서비스·게임 서버·모바일·CDN 경계 |
| 게임 인프라 활용 | 웹 상점·고객센터에서 세션 ID 운반 | 로그인 세션·강제 로그아웃·동시 접속 관리(게이트웨이 Redis) | **게임 클라이언트 로그인 토큰**(Access/Refresh), 서버 간 인증·캐릭터 서버 입장 티켓 |

- **실무는 섞어 씁니다** — "쿠키 vs JWT"는 사실 비교 층위가 다릅니다. **쿠키는 그릇**, **세션과 JWT는 인증 방식**입니다. JWT를 **쿠키에 담아** 보낼 수도 있고(`HttpOnly` 보호를 얻음), **세션 ID를 JWT 안에 담는 하이브리드**(payload에 `sid`)도 있습니다. "쿠키 vs 세션"도 마찬가지로, **세션 ID를 쿠키로 운반**하는 게 기본형입니다.

---

## 게임 인프라 · 운영 실무 — '확장성'과 '통제'의 줄다리기

### 1) 게임 로그인 전체 흐름 — 어디에서 무엇을 검증하나

```text
[게임 클라이언트(PC·모바일)]
   │ ① ID/PW 또는 플랫폼 SDK 로그인(간편로그인·스토어 계정)
   ▼
[인증 서버 Auth] ── 계정 DB(비밀번호는 해시+salt, Day 20)
   │ ② Access Token(15분) + Refresh Token(2주) 발급  /  또는 세션 생성
   ▼
[게이트웨이 · 로비 · 게임 서버]
   │ ③ Access Token 검증: 서명 + exp·nbf·iss·aud (+kid → JWKS 캐시)
   │    → sub = user_id, role 확인 (DB·세션 조회 없음)
   │ ④ 캐릭터 서버 입장 티켓(짧은 수명·1회용)으로 교환
   ▼
[게임 서버] ── 캐릭터·인벤토리·재화 처리 (서버가 권위, 클라이언트 값 신뢰 금지)
```

- 게임 클라이언트는 브라우저가 아닙니다 → **쿠키 자동 전송·`HttpOnly` 같은 보호를 받지 못합니다**. 토큰은 **메모리 + OS 보안 저장소(Android Keystore·iOS Keychain)** 에 두고, **평문 파일·로그·URL 쿼리**에 남기지 않습니다(프록시·access log·에러 리포트에 남습니다).
- 로그인 서버는 요청이 적고(로그인 시점만), 게임·로비 서버는 요청이 많습니다 → **토큰 검증을 게이트웨이·게임 서버가 로컬에서(Stateless)** 처리하면 인증 서버 병목·장애 전파를 줄입니다. 인증 서버가 잠시 죽어도 **유효한 Access Token은 `exp`까지 게임 접속이 유지**되는 게 JWT의 큰 장점입니다(Refresh만 실패).
- 웹 상점·고객센터·커뮤니티처럼 브라우저에서 접속하는 곳은 **세션 + `HttpOnly` 쿠키** 또는 OIDC 로그인이 자연스럽습니다.

### 2) 서버 확장(Scale-out)과 세션 — "서버 늘렸더니 로그인이 풀린다"

- 원인은 하나입니다 — **세션이 서버 로컬 메모리에만 있음**. 해결 비교:

| 방법 | 동작 | 장점 | 약점 |
|---|---|---|---|
| **공유 세션 저장소(Redis)** | 모든 서버가 같은 저장소 조회 | 어느 서버든 처리·노드 장애에도 세션 유지 | **저장소가 단일 장애점** → HA·eviction 관리 필요 |
| **Sticky session** | LB가 같은 유저를 같은 서버로 고정(ALB stickiness 쿠키, 지속 1초~7일 / Nginx `ip_hash`) | 저장소 없이 적용 쉬움 | **부하 쏠림**, **노드 장애 시 그 서버 유저 전원 로그아웃**, 배포·오토스케일 시 재분배 |
| **JWT(Stateless)** | 서명 검증만으로 처리 | 확장 최적·저장소 불필요 | **무효화·강제 로그아웃 어려움** |

- **Redis(ElastiCache) 세션 저장소 설계 포인트**
  - **TTL** — idle timeout(요청마다 연장)과 절대 만료(별도 `login_at` 저장·비교)를 함께 설계.
  - **eviction 정책** — 메모리 부족으로 세션 키가 밀려나면 그 유저는 로그아웃됩니다 → **세션 전용 인스턴스** 또는 `volatile-lru`/`volatile-ttl` 정책, `maxmemory` 여유, `evicted_keys` 모니터링(`noeviction`은 쓰기 실패로 이어짐).
  - **HA** — Multi-AZ·복제본·자동 페일오버. RDB/AOF 영속성은 장애 후 재로그인 최소화를 위한 선택.
  - **보안** — 프라이빗 서브넷(Day 10)·배스천/SSM(Day 11), Redis TLS·AUTH, 접근은 인증 서버·게이트웨이로 최소화(Day 5).
- **JWT도 통제 요구가 생기면 저장소가 다시 등장** — denylist(`jti`)·Refresh 저장·`token_version`을 Redis/DB에 두면 "stateless의 이점"과 "통제의 비용"을 **어디서 나눌지**가 설계 결정입니다. 보통 **Access는 stateless, Refresh·차단은 저장소**로 나눕니다.

### 3) 강제 로그아웃·차단·중복 로그인 — "정지했는데 왜 아직 들어와요"

- 요구사항: 계정 정지·탈퇴, 비밀번호 변경, 이상 접속 감지, **동시 접속 제한(1계정 1세션)**, 점검·강제 퇴장.
- **세션** — `DEL session:<id>` 한 번으로 끝. `user_id → session_id 목록`을 두어 **전체 기기 로그아웃**, presence 레지스트리(Day 23)에서 어느 노드에 붙었는지 찾아 WebSocket close(1001 Going Away 등)·**Pub/Sub**으로 실시간 연결을 끊습니다.
- **JWT** — ① **짧은 Access `exp`(5~15분)** ② **Refresh 삭제·회수** ③ **denylist `jti`**(남은 TTL만큼만 저장 → TTL 지나면 자동 소멸, 크기 억제) ④ **`token_version`/비번 변경 시각 비교** ⑤ **지금 열린 연결은 별도 계층에서 끊기**(Session/Presence 레지스트리 + Pub/Sub → WebSocket close).
- 정리: **"즉시 차단"은 두 문제로 나뉩니다** — ① 새 요청의 토큰을 거절하는 문제(denylist·짧은 exp·Refresh 회수) ② 이미 열린 실시간 연결을 끊는 문제(WebSocket close·Pub/Sub). JWT라도 ②는 토큰 만료와 무관하게 세션 레지스트리가 필요합니다.

### 4) 서명 키·비밀키 관리 — 유출되면 인증 체계 전체가 무력화

- JWT 서명 키(**HS256 secret / RS256·ES256 개인키**)가 유출되면 공격자가 **아무 user_id·role(관리자 포함)로나 유효한 토큰을 위조**할 수 있습니다. 세션 ID 하나가 유출되면 한 사람이지만, **키는 전체**입니다.
- 원칙
  - **코드·Git·이미지·로그에 절대 저장 금지** → AWS Secrets Manager·KMS·Parameter Store, 컨테이너 시크릿·환경 변수, 파일 권한 `600`. 테스트 코드·설정 파일·예시 문서에 키가 들어가는 것도 노출 경로.
  - **최소 권한(Day 5)** — 키를 읽을 수 있는 IAM·서비스 계정을 **발급 서버로 한정**, 사람 접근은 감사·승인. **운영/스테이징 키 분리**(같은 키 재사용 금지 — 스테이징 유출이 운영을 무너뜨림).
  - **키 순환(Rotation)** — 주기적(예: 90일) 교체. JWT는 헤더 **`kid`** + **JWKS**(공개키 여러 개)로 **새 키로 발급하고 구 키는 검증용으로 잠시 유지 → 제거**하는 무중단 교체가 가능합니다. HS256은 공유 비밀이라 무중단 교체가 번거로움 → **RS256/ES256 권장**.
  - **키 유출 대응 절차** — ① 즉시 새 키로 교체·유출 키 폐기 ② **모든 기존 토큰 무효화**(전체 로그아웃 — `token_version` 증가·denylist) ③ 액세스 로그·발급 로그로 위조 토큰 사용 흔적 조사(`sub`·`jti`·`iss`·발급 시각) ④ 유출 경로 차단·재발 방지.
  - **키 강도** — HS256 비밀키 ≥ **256비트 랜덤**(32바이트, `openssl rand -base64 32`), 사람이 고른 문자열·`secret`·`password` 금지. RS256 ≥ 2048비트, ES256(P-256).
  - **검증 규칙 고정** — 허용 `alg` **화이트리스트**(`none`·알고리즘 혼동 차단), `kid`는 화이트리스트 안에서만, 공개키/JWKS는 **발급자 공식 엔드포인트에서 HTTPS로** 받아 캐시.

### 5) 만료·갱신 설계 — Access 15분, Refresh 회전

- **왜 Access를 짧게?** — 탈취·유출 시 피해 창(window)을 줄이고, 권한 변경·키 교체를 빠르게 반영하기 위해서입니다. 대신 갱신 요청이 잦아지므로 **Refresh Token**으로 처리합니다.
- **Refresh Rotation + 재사용 탐지** — 갱신마다 새 Refresh 발급·이전 Refresh 폐기(1회용). **이미 쓴 Refresh가 다시 오면 탈취로 간주** → 해당 계열 전체 폐기·재로그인·사용자 알림.
- **유휴 만료·절대 만료** — 예) Refresh 수명 2주(사용 중 갱신), 30일 이상 재접속 없으면 만료, 절대 90일 후 재로그인. 민감 작업(결제·계정 변경)은 **재인증(step-up)** 요구.
- **동시 접속·기기 관리** — 기기별 Refresh를 저장(`device_id`, `last_seen`, IP) → 기기별 로그아웃·"모든 기기 로그아웃" 버튼·새 기기 로그인 알림.
- **시계** — `exp`·`nbf` 검증에 **clock skew 여유(leeway) 1~2분**만 허용, 서버 NTP 동기화. leeway를 크게 두면 만료가 늦어집니다.
- **토큰 폐기는 짧을수록 안전하지만 UX를 해친다** — 게임은 로그인 유지가 중요한 만큼 "탈취 시 피해 최소화(Access 짧게)"와 "플레이 중 로그아웃 안 됨(Refresh 매끄러운 갱신)"을 함께 설계합니다.

### 6) 저장·전송 위치 — XSS·CSRF·로그 유출

| 저장 위치 | XSS에 읽히나 | 특징 / 권장 |
|---|---|---|
| `localStorage` / `sessionStorage` | **읽힘(취약)** | 간단·만료 자동 없음 → 장수명 토큰 두기엔 위험 |
| `HttpOnly` + `Secure` + `SameSite` 쿠키 | **못 읽음** | JS 접근 차단, CSRF는 SameSite·CSRF 토큰으로 완화 → **세션 ID·Refresh에 적합** |
| 메모리(JS 변수) | 탈취 창 짧음·새로고침 시 소실 | Refresh로 재발급 → **Access Token에 적합** |
| OS 보안 저장소(Keystore·Keychain) | 앱 밖에서 못 읽음 | 네이티브 게임 클라이언트의 Refresh 저장소 |
| URL 쿼리 문자열 | — | **금지** — 프록시·access log·Referer·히스토리에 남음 |

- **CSRF** — 쿠키는 자동 전송이라 다른 사이트가 유저 브라우저로 상태 변경 요청을 보낼 수 있습니다 → `SameSite=Lax/Strict` + **CSRF 토큰**(동기 토큰·더블 서브밋), 상태 변경은 POST/PUT/DELETE, `Origin`/`Referer` 확인. 반대로 **`Authorization: Bearer` 헤더** 방식은 브라우저가 자동으로 붙이지 않아 CSRF엔 강하지만, XSS엔 여전히 취약합니다.
- **XSS** — 입력 이스케이프·CSP, `HttpOnly`로 `document.cookie` 접근 차단, 토큰을 전역 변수에 오래 두지 않기.
- **로그·모니터링 마스킹** — `Authorization` 헤더·`Cookie` 헤더·쿼리 토큰을 로그·에러 트래킹·APM에 남기지 않기(또는 마스킹).
- **CORS** — `Access-Control-Allow-Origin: *` + credentials 조합 금지, 허용 origin 명시.

### 7) 이상 접속 탐지·속도 제한·계정 보호

- **로그인 시도 제한** — IP·계정·기기 기준 rate limit, 실패 N회 시 지연·잠금·CAPTCHA, **credential stuffing**(유출된 아이디·비번 대입) 탐지: 같은 IP가 여러 계정 시도, 유출 비번 목록 대조, 비정상 시간대.
- **발급·갱신 속도 제한** — 짧은 시간에 많은 토큰 발급/refresh 요청 = 자동화·탈취 의심.
- **토큰 오용 신호** — 같은 Refresh 재사용, 한 토큰이 **짧은 시간에 여러 IP·지역**(불가능 이동), User-Agent·기기 지문 변경, 평소 없는 국가/ASN.
- **2FA·OTP**, 새 기기·새 IP 로그인 알림, 세션·기기 목록 제공.
- **게임 특화** — 계정 공유·대리·매크로 대응: 동시 접속 1회 제한(새 로그인이 기존 세션을 끊음), 기기 지문, 위치 급변 시 재인증, 채널·서버 이동 시 토큰 재검증.

### 8) 관측 가능성 — 무엇을 모니터링하나

| 지표 | 왜 보나 |
|---|---|
| **로그인 성공·실패율**(401·403·5xx 분리) | 장애·비번 오류·공격 탐지 |
| **토큰 발급·갱신 건수, refresh 재사용 탐지 수** | 탈취·자동화·비정상 갱신 |
| **401·403 비율**(서버·경로별) | 키 회전·만료 설정·검증 버그 |
| **서명 검증 실패 사유**(alg·exp·sig 불일치) | 공격 시도·설정 오류 |
| **세션 저장소 hit rate·p95 지연·evicted keys·메모리** | 세션 장애 전조 |
| **활성 세션 수·기기 수** | 용량·이상 급증 |
| **키 나이(마지막 회전 후 일수)·JWKS 캐시 나이** | 키 순환 주기 준수 |
| **로그인 지연(p95)·인증 서버 에러율** | UX·용량 |

- 알람 예: 로그인 실패율 급증(credential stuffing), 401 비율 급증(키 오설정·회전 사고), Redis `evicted_keys > 0`·메모리 80%, refresh 재사용 탐지, 활성 세션 수 급감(저장소 장애).

### 9) 장애 대응 — "로그인이 안 돼요 / 자꾸 풀려요" 4단계

| 순서 | 할 일 | 보는 법 |
|:---:|---|---|
| 1 | **어느 단계에서 실패하나** — 로그인 요청 실패(4xx/5xx) → 발급은 되나 → 다음 요청에서 401(쿠키 미전송·만료·서명 실패) → **서버마다 랜덤으로 401**(세션 저장소 불일치·키 차이) | `curl -i`로 `Set-Cookie`·응답 코드 확인, 브라우저 DevTools → Application → Cookies / Network의 `Cookie`·`Authorization` 헤더, 서버 로그의 검증 실패 사유 |
| 2 | **발급·전달 문제면** — 쿠키 `Domain`·`Path`·`Secure`(http에서 `Secure` 쿠키는 안 실림)·`SameSite`·CORS credentials, 프록시가 `Set-Cookie`·`Authorization` 헤더를 떼는지 | `curl -i`, 응답 헤더, Nginx·ALB access log |
| 3 | **검증·저장소 문제면** — Redis 연결·지연·eviction, `kid`·JWKS·키 회전 시점, 서버 시계(`exp`) | `redis-cli ping`, `TTL`·`GET`, `INFO stats`의 `evicted_keys`, `INFO memory`, 키 회전 로그, `date -u` |
| 4 | **재발 방지** — TTL·`exp` 적정성, 키 회전 절차, 공유 저장소 HA, 이상 접속 알람, 장애 훈련 | 체크리스트를 설정·코드·알람에 반영 |

### 10) 직접 확인해 볼 명령 감각

```bash
# ── 로그인 응답의 Set-Cookie 확인 ─────────────────────────────────────────────
curl -i -X POST https://game.example.com/api/login \
  -H "Content-Type: application/json" \
  -d '{"id":"demo","pw":"…"}'
# 기대: HTTP/2 200
#       set-cookie: session_id=9f1c…; Path=/; Max-Age=1800; HttpOnly; Secure; SameSite=Lax

# ── JWT를 직접 디코딩·서명 검증 (Python, 위 예시 토큰) ─────────────────────────
python3 - <<'EOF'
import base64, hashlib, hmac, json
tok = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyLTEwMDEiLCJyb2xlIjoicGxheWVyIiwiaXNzIjoiYXV0aC5nYW1lLmV4YW1wbGUuY29tIiwiYXVkIjoiZ2FtZS1hcGkiLCJpYXQiOjE3OTg0NTU2MDAsImV4cCI6MTc5ODQ1NjUwMCwianRpIjoiOWYxYzJlN2EifQ.yE22lbWc3GMSn0EQcbi9pO3qgnBjx582yxjzbWQWYeA"
h, p, s = tok.split(".")
pad = lambda x: x + "=" * (-len(x) % 4)
print("Header :", json.loads(base64.urlsafe_b64decode(pad(h))))
print("Payload:", json.loads(base64.urlsafe_b64decode(pad(p))))   # 누구나 읽힘
secret = b"demo-only-secret-key-change-me-32b"                   # 예시용 키 — 운영엔 금지
sig = base64.urlsafe_b64encode(
    hmac.new(secret, f"{h}.{p}".encode(), hashlib.sha256).digest()
).rstrip(b"=").decode()
print("서명 일치:", hmac.compare_digest(s, sig))                  # True
EOF

# ── Redis 세션 확인 ──────────────────────────────────────────────────────────
redis-cli ping
redis-cli --scan --pattern 'session:*' | head
redis-cli TTL "session:9f1c2e7ab34d4c0e8f6a1b2c3d4e5f60"          # 남은 TTL(초)
redis-cli GET "session:9f1c2e7ab34d4c0e8f6a1b2c3d4e5f60"
redis-cli INFO stats | grep evicted_keys                          # >0 이면 세션이 밀릴 수 있음

# ── 비밀키 생성 감각 ─────────────────────────────────────────────────────────
openssl rand -base64 32                                           # HS256용 256비트 비밀키
```

- **실습 예정(브라우저/로컬)**: 간단한 로그인 서버(Flask + Redis 또는 인메모리 dict)로 ① `Set-Cookie` 속성(`HttpOnly`·`Secure`·`SameSite`)을 바꿔 보며 브라우저에서 쿠키 전송·JS `document.cookie` 접근 차이 관찰 ② 서버 2대를 띄우고 로컬 세션 vs Redis 세션을 비교 ③ JWT를 직접 만들어 `exp`를 짧게 두고 만료·서명 변조(`alg:none`)·Payload 디코딩을 실험.
- **(부록) 흔한 함정 모음**: 쿠키에 `HttpOnly`·`Secure`·`SameSite` 빠뜨림 · `SameSite=None`인데 `Secure` 없음(브라우저가 버림) · `Domain=.example.com`으로 서브도메인 전체에 세션 노출 · 세션 ID를 `Math.random()`으로 생성 · 로그인 후 세션 ID 재발급 안 함(세션 고정) · 세션을 서버 로컬 메모리에만 두고 스케일아웃 · Redis 세션 키가 eviction으로 밀림(랜덤 로그아웃) · JWT Payload에 비밀번호·주민번호·내부 정보 넣음 · `exp` 없거나 몇 년짜리 Access · `alg:none` 허용·약한 HS256 비밀키·`kid` 미검증 · 서명만 확인하고 `iss`·`aud`·`exp` 미확인 · 로그아웃 시 클라이언트 저장소만 지우고 Refresh 미폐기 · Refresh 재사용 탐지 없음 · 토큰을 URL 쿼리·로그에 남김 · `localStorage`에 장수명 토큰 · 키를 코드·Git에 커밋 · 운영·스테이징 같은 키 재사용 · 키 회전 절차 없음 · 서버 시계 오차 무시 · 검증 실패 사유를 응답에 상세히 노출(공격 힌트).

---

## 자주 헷갈리는 구분

| 헷갈리는 것 | 이렇게 정리 |
|---|---|
| **쿠키 vs 세션** | 쿠키 = 클라이언트 저장·자동 전송하는 **운반 수단**. 세션 = **서버가 저장한 상태** + 그 ID를 쿠키로 전달 |
| **쿠키 vs JWT** | 쿠키 = **그릇**(어디에 담아 보내나) / JWT = **내용물**(서명된 토큰). JWT를 쿠키에 담기도, `Authorization` 헤더에 담기도 함 |
| **★ JWT 확장성 vs 무효화 (오늘 퀴즈)** | 서버 저장소 조회 없이 서명 검증만 → **수평 확장에 유리**. 그러나 한 번 발급한 토큰은 **만료 전까지 즉시 강제 무효화하기 어려움** → 짧은 Access + Refresh·denylist·token_version |
| **Stateless vs Stateful** | JWT = 상태를 토큰에 담아 서버는 **무상태** / 세션 = **서버가 상태 보관** |
| **세션 ID vs JWT** | 세션 ID는 정보 없는 **랜덤 열쇠**(서버가 조회) / JWT는 정보 담긴 **서명 토큰**(로컬 검증) |
| **Base64URL vs 암호화** | Base64URL은 **인코딩**(누구나 디코딩) / 서명은 변조만 막음 / 암호화는 JWE·TLS |
| **서명(sign) vs 암호화(encrypt)** | 서명 = 무결성·발급자 증명(내용은 노출) / 암호화 = 기밀성. JWT 기본은 서명(JWS) |
| **HS256 vs RS256/ES256** | HS256 = 대칭(같은 비밀키로 서명·검증) / RS256·ES256 = 비대칭(개인키 발급·공개키 검증, JWKS·`kid` 키 순환) |
| **Access vs Refresh Token** | Access = 짧은 수명(5~15분)·매 요청 / Refresh = 긴 수명·저장소 보관·갱신 전용·폐기 가능 |
| **Refresh Rotation·재사용 탐지** | 갱신마다 새 Refresh 발급·이전 것 폐기(1회용) / 사용된 Refresh 재등장 = 탈취 → 계열 전체 폐기 |
| **로그아웃 = JWT 삭제?** | 아니다 — 클라이언트에서 지워도 토큰은 `exp`까지 유효 → Refresh 폐기·denylist·짧은 exp·token_version |
| **`HttpOnly` vs `Secure` vs `SameSite`** | JS 접근 차단 / HTTPS 전용 전송 / 교차 사이트 요청에 전송 제한(CSRF 완화) |
| **`SameSite=Lax` vs `Strict` vs `None`** | Lax = top-level GET 이동만 / Strict = 다른 사이트발 요청엔 안 붙음 / None = 전부(단 `Secure` 필수) |
| **세션 쿠키 vs 영속 쿠키** | `Max-Age`/`Expires` 없음 = 브라우저 닫으면 삭제(**세션 쿠키**, 로그인 "세션"과 다른 말) / 있으면 만료까지 유지 |
| **쿠키 vs localStorage** | 쿠키 = 자동 전송·4KB·`HttpOnly` 가능 / localStorage = JS만 접근·큰 용량·XSS에 그대로 노출 |
| **CSRF vs XSS** | CSRF = 다른 사이트가 유저 쿠키를 자동으로 이용해 요청 / XSS = 사이트에 스크립트 주입해 쿠키·토큰 탈취 |
| **세션 고정(Session Fixation)** | 로그인 전 받은 세션 ID를 로그인 후에도 쓰게 하면 탈취 가능 → 로그인 성공 시 ID 재발급 |
| **Sticky session vs 공유 세션 저장소** | sticky = 같은 서버로 고정(노드 장애 시 로그아웃·부하 불균형) / Redis = 어느 서버든 조회(HA 필요) |
| **Redis eviction과 세션** | 메모리 부족으로 세션 키가 밀리면 로그아웃 → 세션 전용·정책·`evicted_keys` 모니터링 |
| **쿠키 4KB 제한** | JWT를 통째로 쿠키에 넣으면 커질 수 있음 → 헤더·저장 위치 고려 |
| **`alg: none` / 알고리즘 혼동** | 서버는 **허용 `alg` 화이트리스트**로 검증, RS256 공개키를 HS256 비밀키로 오용하지 않게 키 타입 분리 |
| **`kid`** | 헤더의 키 ID — JWKS에서 키 선택·키 회전용. 검증 없이 파일 경로·SQL에 쓰면 인젝션 |
| **`exp`·`nbf`·`iat`** | 만료·아직 유효하지 않음·발급 시각(Unix 초). 시계 오차는 1~2분만 허용 |
| **`iss`·`aud`** | 발급자·대상 → 다른 서비스의 토큰을 이 서비스가 받아들이지 않게 검증 |
| **`jti`** | 토큰 고유 ID → denylist·재사용 탐지·감사 추적 |
| **JWT vs 세션, 뭐가 더 안전?** | 절대 우위 없음. 확장성·모바일 = JWT / 즉시 무효화·통제 = 세션. **조합이 실무 표준** |
| **OAuth·OIDC = JWT?** | JWT는 **토큰 형식**, OAuth 2.0은 **인가** 프레임워크, OIDC는 그 위 **인증** 계층. ID Token이 JWT지만 동의어 아님 |
| **토큰 인트로스펙션(RFC 7662)** | 발급자에게 토큰 유효성을 확인 — JWT인데도 stateful하게 검증하는 선택지 |

---

## 핵심 용어 정리

| 용어 | 뜻 (한 줄) |
|---|---|
| **무상태(Stateless)** | 서버가 요청 사이의 상태를 기억하지 않는 성질. HTTP가 기본으로 이렇다 → 매 요청마다 신분증 필요 |
| **쿠키(Cookie)** | 서버가 `Set-Cookie`로 브라우저에 저장시킨 작은 `key=value`. 같은 도메인·경로 요청마다 자동 전송(운반 수단) |
| **`Set-Cookie` / `Cookie` 헤더** | 응답에서 쿠키를 저장시키는 헤더 / 요청에서 쿠키를 자동으로 실어 보내는 헤더 |
| **`HttpOnly`** | JS `document.cookie` 접근 차단 → XSS로 세션 ID·토큰 탈취 방지 |
| **`Secure`** | HTTPS에서만 쿠키 전송 |
| **`SameSite` (Strict/Lax/None)** | 다른 사이트발 요청에 쿠키를 붙일지 제어 → CSRF 완화. `None`은 `Secure` 필수 |
| **`Max-Age` / `Expires`** | 쿠키 만료. 없으면 **세션 쿠키**(브라우저 종료 시 삭제) |
| **`__Host-` / `__Secure-`** | 브라우저가 속성을 강제하는 쿠키 접두사 — 서브도메인 덮어쓰기 방지 |
| **세션(Session)** | 서버 저장소에 로그인 상태를 저장하고 클라이언트에는 랜덤 세션 ID만 주는 방식(Stateful) |
| **세션 ID** | CSPRNG로 만든 추측 불가능한 랜덤 문자열(실무 128비트+) — 정보가 없는 **불투명 토큰** |
| **세션 저장소(Redis)** | 여러 서버가 공유하는 세션 보관소. HA·eviction·TTL 관리가 핵심 |
| **Sticky session** | 로드밸런서가 같은 유저를 같은 서버로 고정(ALB는 쿠키 기반, 지속 1초~7일). 노드 장애 시 로그아웃 약점 |
| **Idle timeout / Absolute timeout** | 유휴 시 만료(슬라이딩) / 로그인 후 무조건 만료 시각 |
| **세션 고정(Session Fixation)** | 로그인 전 세션 ID를 로그인 후 재사용하게 만들어 탈취 → 로그인 시 ID 재발급 |
| **세션 하이재킹** | 세션 ID를 훔쳐 그 사용자로 행세하는 공격 |
| **JWT(JSON Web Token, RFC 7519)** | `Header.Payload.Signature` 세 부분으로 된 서명된 토큰. 자체 완결형 신분증 |
| **Header / Payload / Signature** | 알고리즘·타입(`alg`, `typ`, `kid`) / 클레임(`sub`, `exp` 등) / 서명. Base64URL 인코딩 |
| **Base64URL** | `+`·`/` 대신 `-`·`_`를 쓰고 패딩 `=`을 뺀 인코딩. **암호화가 아님** — 누구나 디코딩 가능 |
| **클레임(Claims)** | `sub`(사용자)·`iss`(발급자)·`aud`(대상)·`exp`(만료)·`nbf`(이전)·`iat`(발급)·`jti`(고유 ID)+커스텀(`role`) |
| **`alg` / `kid`** | 서명 알고리즘 / 서명 키 ID(JWKS에서 키 선택·키 회전) |
| **HS256 / RS256 / ES256** | HMAC 대칭 서명 / RSA 비대칭 서명 / ECDSA(P-256) 비대칭 서명 |
| **JWS / JWE (RFC 7515·7516)** | 서명 토큰 / 암호화 토큰. JWT는 기본으로 JWS(서명만, 내용은 노출) |
| **JWKS** | 공개키 목록(`/.well-known/jwks.json`) — 검증 서버가 `kid`로 공개키 선택 |
| **Stateless 검증** | 서버 저장소 조회 없이 서명·클레임만 확인 → 수평 확장 유리 |
| **Revocation(무효화)** | 이미 발급한 토큰을 취소하는 것. Stateless JWT의 최대 약점 |
| **Denylist(블랙리스트)** | 취소한 `jti`를 남은 `exp`만큼 저장해 차단(TTL로 자동 해제) |
| **`token_version`** | 사용자 레코드 버전과 payload 비교 — 비번 변경·전체 로그아웃 시 이전 토큰 무효화 |
| **`alg: none` 공격** | 헤더 alg를 `none`으로 바꿔 서명 없이 통과시키는 구현 버그 → 허용 alg 화이트리스트 |
| **알고리즘 혼동 공격** | RS256 공개키를 HS256 비밀키인 척 서명해 통과 → alg 고정·키 타입 분리 |
| **Access Token / Refresh Token** | 짧은 수명(5~15분) 매 요청용 / 긴 수명(2~4주) 갱신 전용·서버 저장·폐기 가능 |
| **Refresh Rotation / 재사용 탐지** | 갱신마다 새 Refresh·이전 것 폐기 / 사용된 Refresh 재등장 시 계열 전체 폐기 |
| **OAuth 2.0 / OIDC / ID Token** | 인가 프레임워크 / 그 위 인증 계층 / 사용자 신원을 담은 JWT |
| **토큰 인트로스펙션(RFC 7662)** | 발급자에게 토큰 유효성을 확인하는 stateful 검증 |
| **CSRF** | 다른 사이트가 유저 브라우저의 쿠키 자동 전송을 이용해 요청 → SameSite·CSRF 토큰 |
| **XSS** | 사이트에 스크립트 주입으로 쿠키·토큰 탈취 → HttpOnly·이스케이프·CSP |
| **CORS** | 브라우저의 교차 출처 요청 허용 규칙 — `*`+credentials 금지, origin 명시 |
| **키 순환(Key Rotation)** | 서명 키를 주기적으로 교체. `kid`+JWKS로 무중단 전환, 구 키는 검증용 유지 후 제거 |
| **Secrets Manager / KMS** | 키를 코드·Git 밖에 보관하는 비밀 관리 서비스 |

---

## 확인 문제

> **Q. JWT 토큰은 서버가 별도 저장소(Redis 등)에 세션을 들고 있지 않아도 검증할 수 있어 수평 확장에 유리하지만, 한 번 발급한 토큰이 탈취되면 만료 전까지 서버가 즉시 강제 무효화하기 어렵다는 단점이 있다. (O / X)**

<details>
<summary>정답과 해설 보기 (먼저 O/X를 정한 뒤 펼쳐 보세요)</summary>

> **정답: O**
> ① **Stateless 검증 → 수평 확장에 유리**: JWT는 유저 정보·권한·만료 시간이 Payload에 들어 있고 서버 비밀키(또는 개인키)로 서명돼 있습니다. 서버는 **서명 검증 + `exp`·`nbf`·`iss`·`aud` 확인**만 하면 토큰을 신뢰할 수 있어, **Redis·DB에서 세션을 조회하지 않아도** 됩니다. 그래서 어느 노드가 받아도 처리할 수 있고 노드를 늘리기 쉽습니다(세션 저장소의 조회 지연·단일 장애점에서 자유로움).
> ② **무효화가 어렵다**: 토큰은 발급된 순간부터 `exp`까지 유효합니다. 서버는 토큰 상태를 들고 있지 않으므로 "이 토큰 취소"를 기록하지 않으면 **로그아웃·계정 정지·비밀번호 변경 후에도 만료 전까지 그대로 통과**합니다. 클라이언트에서 토큰을 지워도 이미 탈취된 토큰은 계속 살아 있습니다.
> ③ **완화책**: **Access Token을 짧게(5~15분)** + **Refresh Token**(서버 저장·회전·재사용 탐지·폐기 가능), **denylist**(취소한 `jti`를 남은 `exp`만큼 저장), **`token_version`**(비번 변경·전체 로그아웃 시 증가), 키 순환(`kid`·JWKS). 다만 denylist·`token_version`은 저장소 조회를 다시 들여와 **stateless 이점을 일부 포기**하는 거래입니다.
> ④ **세션과의 대조**: 세션은 서버에 상태가 있어 `DEL session:<id>` 한 번으로 **즉시 차단**할 수 있지만, 서버를 수평 확장하면 **공유 세션 저장소(Redis)와 HA**가 필요합니다. 즉 "확장성 ↔ 즉시 무효화"가 세션과 JWT의 핵심 트레이드오프입니다.
> ⑤ 문장의 두 부분(**확장성 유리** + **만료 전 즉시 무효화 어려움**)이 모두 맞습니다 → 정답 **O**.

</details>

## 오늘의 3줄 정리

1. **HTTP는 무상태(Stateless)** — 요청이 끝나면 서버가 나를 잊으므로 **매 요청마다 신분증**이 필요하다. **쿠키**는 브라우저가 자동으로 붙여 보내는 **운반 수단**이고, 위험(노출·수정·XSS·CSRF)을 막기 위해 **`HttpOnly` · `Secure` · `SameSite`** 를 걸고 민감 정보는 담지 않는다.
2. **세션**은 서버(주로 **Redis**)가 로그인 상태를 들고 클라이언트엔 **랜덤 세션 ID**만 준다 → **즉시 강제 로그아웃·차단에 강함**, 하지만 **수평 확장 시 공유 저장소(HA·eviction 관리)나 sticky session**이 필요하다. **JWT**는 `Header.Payload.Signature` 구조의 서명된 토큰으로 **저장소 조회 없이 검증 → 확장에 유리**하지만, **Payload는 Base64URL 인코딩일 뿐 암호화가 아니고**, **탈취되면 만료 전까지 즉시 무효화하기 어렵다** → **짧은 Access Token(5~15분) + Refresh Token(회전·재사용 탐지)** 조합으로 완화한다.
3. 게임 인프라에서는 **서명 키가 유출되면 전체 인증 체계가 무력화** → **키 순환(Rotation, `kid`·JWKS) · 최소 권한 · 만료 시간 단축 · 이상 접속 탐지 · 로그 마스킹**이 핵심이고, "즉시 차단"은 **토큰 거절(denylist·Refresh 회수)** 과 **열린 연결 끊기(Pub/Sub·WebSocket close)** 를 나눠 설계해야 한다.

---

## 다음에 이어서 볼 것

- **로그인 서버 실습** — Flask + Redis로 세션 로그인 구현, 서버 2대 띄워 로컬 세션 vs Redis 세션 비교, 쿠키 속성별 동작 관찰
- **JWT 실습** — HS256/RS256 발급·검증, `exp` 만료·`alg:none` 변조 실험, JWKS·`kid` 키 회전
- **OAuth 2.0 · OIDC** — 인가 코드 흐름, ID Token, PKCE, Refresh Token Rotation, 토큰 인트로스펙션
- **AWS** — ElastiCache(Redis) 세션 저장소 HA·Multi-AZ, ALB sticky session, Secrets Manager·KMS·IAM 최소 권한
- **보안 심화** — XSS·CSRF·CORS·클릭재킹, WAF( Day 14)와 로그인 공격(credential stuffing) 방어
- **WebSocket 인증(Day 23 연계)** — 1회용 티켓, Origin 검증, 연결 중 강제 종료(Pub/Sub)
- **모니터링** — 로그인 실패율·401 비율·세션 저장소 지표·키 나이 알람
- **컨테이너(Docker)·CI/CD** — 시크릿 주입, 무중단 배포 시 키 회전·세션 유지
- 그 밖에 아직 안 본 주제: **스토리지(S3)**, **CI/CD**, **Python/Bash 자동화**

---

## 내가 이해한 비유

> **여기는 내가 직접 채우는 칸입니다.** 오늘 배운 **HTTP 무상태 · 쿠키 · 세션 · JWT · Access/Refresh · 키 관리**를 **내 말로** 비유해 적어 보세요.
>
> - **HTTP 무상태(매 요청마다 신분증)** 를 **"______"** 로 한 줄. (요청이 끝나면 서버가 나를 잊는다 — 매번 신분증을 내밀어야 한다)
> - **쿠키(자동으로 붙는 쪽지)** 를 **"______"** 로 한 줄. (브라우저 지갑에 넣어 두면 같은 건물 갈 때마다 알아서 꺼내 보여 주는 쪽지)
> - **`HttpOnly` / `Secure` / `SameSite`** 를 **"______"** 로 한 줄. (스크립트가 못 읽게 잠그기 / 자물쇠 있는 길(HTTPS)에서만 / 다른 집에서 보낸 심부름엔 안 실어 보내기)
> - **세션(서버에 회원 명부 + 번호표)** 을 **"______"** 로 한 줄. (가게가 명부를 가지고 있고, 나는 번호표만 들고 다닌다)
> - **세션 ID 랜덤·불투명** 을 **"______"** 로 한 줄. (번호표에 내 이름·권한이 안 적혀 있어 아무 정보도 안 새는 무작위 숫자)
> - **로그아웃 = 세션 삭제(즉시 차단)** 를 **"______"** 로 한 줄. (명부에서 내 번호표를 찢으면 그 순간부터 못 들어온다)
> - **서버 확장과 세션 저장소(Redis) / sticky** 를 **"______"** 로 한 줄. (지점이 여러 개면 명부를 한 곳(Redis)에 모아 두거나, 내 담당 직원(같은 서버)에게만 가게 한다)
> - **JWT 구조(Header.Payload.Signature)** 를 **"______"** 로 한 줄. (알고리즘 적힌 봉투 + 내 정보 적힌 종이 + 위조 못 하게 찍은 도장)
> - **Payload는 Base64URL(암호화 아님)** 을 **"______"** 로 한 줄. (돌돌 말아 놓은 종이 — 누구나 펴서 읽을 수 있다, 도장은 "안 바뀌었음"만 보증)
> - **JWT Stateless 검증(저장소 조회 없음)** 을 **"______"** 로 한 줄. (서버가 명부를 안 뒤져도 도장만 보고 통과 — 어느 창구든 받는다)
> - **JWT 무효화 어려움(만료 전까지 유효)** 을 **"______"** 로 한 줄. (한 번 발급한 입장권은 유효기간이 끝날 때까지 못 거둬들인다 → 기간을 짧게)
> - **Access + Refresh Token(회전·재사용 탐지)** 을 **"______"** 로 한 줄. (짧은 입장권 + 교환권 — 교환할 때마다 새 교환권, 예전 교환권이 다시 나오면 도난으로 보고 전부 폐기)
> - **서명 키 유출·키 순환(Rotation)** 을 **"______"** 로 한 줄. (도장 원판이 떨어지면 누구나 위조 — 금고에 넣고, 주기적으로 새 도장으로 바꾸고, 새 도장 번호(kid)를 붙인다)
> - **XSS·CSRF·localStorage** 를 **"______"** 로 한 줄. (남의 스크립트가 내 지갑을 뒤지기 / 다른 집에서 내 이름으로 심부름 보내기)
>
> _(아직 비어 있음 — 직접 작성)_
