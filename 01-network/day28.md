# Day 28 · SOP(동일 출처 정책)와 CORS(교차 출처 리소스 공유) — 게임 웹 상점·API 보안 (2027-01-01)

**한 줄 요약:** 브라우저는 **출처(Origin) = 프로토콜 + 도메인 + 포트** 세 가지가 모두 같은지만 따지고, **다른 출처의 응답은 읽지 못하게 막는 것이 SOP(Same-Origin Policy · 사옥 출입 통제)** 입니다. `https://shop.game.com`과 `https://api.game.com`은 같은 `game.com` 아래여도 **서브도메인이 다르므로 다른 출처**입니다. 다른 출처끼리 꼭 읽어야 할 때 서버가 응답 헤더 **`Access-Control-Allow-Origin`** 등으로 **"이 출처는 허가했다"** 는 출입증을 붙여 푸는 규칙이 **CORS(Cross-Origin Resource Sharing)** 이고, `PUT`·`DELETE`·`Authorization`·`Content-Type: application/json` 같은 요청은 본 요청 전에 **`OPTIONS` 사전 요청(Preflight)** 으로 먼저 허락을 묻습니다. 운영·보안에서는 **`*`과 `Allow-Credentials: true` 조합**, **요청 Origin을 검증 없이 그대로 돌려주는 반사형(echo) 설정**, **화이트리스트 없는 서브도메인 와일드카드**가 사고의 원인이 되며, **CORS는 브라우저의 읽기 제한일 뿐 인증·인가 자체를 대체하지 않습니다**(curl·모바일 앱은 CORS를 무시합니다).

---

## 문제 — "로컬에선 되는데 배포하면 CORS 에러" · "서버 로그엔 결제가 찍혔는데 유저는 실패라고 해요"

- 웹 상점 리뉴얼 배포 직후 네 팀에 문의가 몰렸습니다.

```text
[프론트팀]  "결제 버튼을 누르면 콘솔에 CORS 에러가 뜹니다. 로컬(localhost:3000)에서는
            잘 되는데 배포하니 실패해요. 서버는 200을 준다고 합니다."
[백엔드팀]  "api.game.com 로그엔 결제 요청이 '성공'으로 찍혀 있는데 유저 화면엔
            실패라고 뜨고, 유저가 다시 눌러서 같은 주문이 두 번 결제됐어요."
[보안팀]    "점검에서 api.game.com이 요청 Origin을 그대로 반사(echo)하면서
            Allow-Credentials: true로 응답한다고 나왔습니다. 아무 사이트나
            로그인한 유저의 상점 정보를 읽을 수 있는 상태입니다."
[운영팀]    "CDN 캐시에 Access-Control-Allow-Origin 헤더가 붙어 있어서, 먼저 캐시된
            출처의 허가 헤더가 다른 출처 응답에 그대로 나갈 수 있다는 경고가 왔어요."
```

- 겉으로는 다 "CORS 에러"인데 원인이 갈립니다.
  - **로컬은 되고 배포는 실패** → 허용 목록(allowlist)에 `https://shop.game.com`이 빠짐(또는 `localhost`만 있음) → 운영 도메인을 **정확히** 추가.
  - **서버 로그엔 성공, 브라우저엔 실패** → 요청은 서버에 **도달해 처리됐는데** 브라우저가 응답을 못 읽은 것 → **재시도 멱등성(Idempotency-Key)** 이 없으면 **중복 결제**.
  - **아무 사이트나 읽을 수 있음** → **Origin 반사 + credentials** → **정확한 화이트리스트**로 교체.
  - **캐시가 다른 출처에 섞임** → `Vary: Origin` 누락, Origin을 캐시 키에 안 넣음 → **`Vary: Origin`·캐시 분리**.
  - **401·403·WAF 차단인데 CORS 에러로 보임** → 게이트웨이·WAF 오류 응답에 CORS 헤더가 없음 → **오류 응답에도 헤더**(`always`)·Network 탭에서 **실제 상태 코드** 확인.

| 증상 | 먼저 하는 확인 | 원인 감각 |
|---|---|---|
| 로컬은 되는데 **배포 도메인만 CORS 실패** | 허용 목록에 운영 Origin이 있나, `http`/`https`·끝 슬래시·포트 다름 | **화이트리스트 누락** 또는 Origin 문자열 불일치 |
| 서버 로그엔 200인데 **브라우저는 실패** | 서버 액세스 로그의 상태 코드·응답 헤더, Network 탭 응답 헤더 | 요청은 처리됨, **브라우저가 응답 읽기를 차단** → CORS 헤더 없음/불일치 |
| **같은 주문이 두 번 결제**됨 | 결제 로그의 중복 요청 시각, `Idempotency-Key` 유무 | CORS 실패 화면을 본 유저가 **재시도** → 서버는 이미 처리 |
| 어느 Origin에나 `Access-Control-Allow-Origin: <요청 Origin>` | `curl -H "Origin: https://evil.example"` 응답 헤더 | **반사형 Origin + credentials** — 아무 사이트나 인증 응답을 읽음 |
| 콘솔에 `credentials mode is 'include'` 오류 | 응답의 `ACAO`가 `*`인가, `Allow-Credentials: true`인가 | **`*` + credentials는 브라우저가 금지** — 와일드카드를 정확한 Origin으로 |
| `OPTIONS` 요청이 401·403·405 | 로그의 `OPTIONS` 응답 코드, 인증 미들웨어·WAF 규칙 | **Preflight는 인증 정보를 싣지 않음** → `OPTIONS`를 인증으로 막으면 전체 실패 |
| `Authorization`·`X-...` 헤더 추가하니 실패 | `Access-Control-Allow-Headers`에 그 헤더가 있나 | **허용 헤더 누락** — `*`는 `Authorization`을 포함하지 않음 |
| 다른 도메인 응답에 **남의 허가 헤더**가 섞임 | CDN 캐시 키, `Vary: Origin` 헤더 | 공유 캐시가 출처별 응답을 구분하지 않음 |
| WAF 차단인데 **CORS 에러**로 표시 | Network 탭 **Status**(403)·응답 본문(HTML 차단 페이지) | 차단 페이지에 ACAO 헤더가 없어 브라우저가 CORS 오류로 덮어 버림 |
| WebSocket 연결이 아무 사이트에서나 붙음 | 핸드셰이크 로그의 `Origin` 헤더, 서버의 Origin 검증 | **CORS는 WebSocket에 적용되지 않음** → 서버가 직접 Origin 검사(Day 23) |

- 오늘의 목표는 **"출처(Origin)의 3요소(프로토콜+도메인+포트)와 `shop.game.com` vs `api.game.com`, SOP(브라우저의 기본 보안 통제), CORS(`Access-Control-Allow-Origin` 응답 헤더 기반 허가)·`OPTIONS` Preflight(사전 요청), `Allow-Origin: *`·`Allow-Credentials: true`와 반사형 Origin의 위험, 화이트리스트 최소 권한, 개발자 도구 Network 탭에서의 진단, 그리고 CORS가 서버 인증·인가를 대체하지 않는다는 점"** 을 설명할 수 있게 되는 것입니다.

---

## 출처(Origin) — 프로토콜 + 도메인 + 포트 세 가지가 모두 같아야 같은 출처

- **Origin(출처)** 은 RFC 6454·Fetch 명세의 개념으로 **`scheme(프로토콜) :// host(도메인) : port`** 세 요소로 정해집니다. 하나라도 다르면 **다른 출처(cross-origin)** 입니다. 기본 포트는 생략해도 같습니다(`https` = 443, `http` = 80).
- 브라우저는 페이지 스크립트가 임의로 바꿀 수 없는 **`Origin` 요청 헤더**를 fetch·XHR 같은 요청에 자동으로 붙입니다. 서버가 "누가 이 요청을 보냈는가"를 헤더로 보는 근거가 되지만, **`curl`이나 공격자는 이 헤더를 얼마든지 위조**할 수 있습니다 — 그래서 Origin 헤더는 **보조 신호**일 뿐 인증이 될 수 없습니다.

| 비교 | 같은 출처? | 이유 |
|---|:---:|---|
| `https://shop.game.com` vs `https://shop.game.com` | ✅ | 프로토콜·도메인·포트(443) 모두 같음 |
| `https://shop.game.com` vs `https://shop.game.com:443` | ✅ | 기본 포트는 생략과 같음 |
| `http://shop.game.com` vs `https://shop.game.com` | ❌ | **프로토콜(scheme) 다름** |
| `https://shop.game.com` vs `https://api.game.com` | ❌ | **서브도메인(host) 다름** — 상점 프론트와 API는 다른 출처 |
| `https://shop.game.com` vs `https://shop.game.com:8443` | ❌ | **포트 다름** |
| `https://shop.game.com` vs `https://game.com` | ❌ | `www`/서브도메인 유무가 host를 바꿈 |
| `https://shop.game.com` vs `https://shop.game.com.evil.com` | ❌ | 도메인 끝이 다름 — 문자열 앞부분만 보면 속음 |
| `https://shop.game.com` vs `https://shop-game.com` | ❌ | 다른 도메인 |

### 같은 출처(Origin)와 같은 사이트(Site)는 다릅니다

- **Same-site**는 도메인의 **등록 가능한 단위(eTLD+1)** — 예: `game.com` — 가 같으면 같은 사이트입니다. `shop.game.com`과 `api.game.com`은 **다른 출처이지만 같은 사이트**입니다.
- 이 구분이 실무에서 중요한 이유: 쿠키의 **`SameSite`**(Day 24)는 **사이트** 기준이라 `SameSite=Lax` 쿠키는 `shop.game.com`에서 `api.game.com`으로 가는 요청에도 실려 갑니다. 그런데 그 응답을 **스크립트가 읽으려면** 출처 기준의 **CORS 허가**가 있어야 합니다. 즉 **"쿠키는 갔다(같은 사이트)" ≠ "응답을 읽을 수 있다(CORS)"**.
- 반대로 `evil.com` → `api.game.com`은 **다른 사이트·다른 출처**라, 브라우저의 `SameSite`가 쿠키를 막거나(피해 유저 정보 유출 방지) CORS가 응답 읽기를 막습니다(아래 SOP).

```text
페이지:  https://shop.game.com/shop   (출처 A = https://shop.game.com)
호출:    fetch("https://api.game.com/shop/items", { credentials: "include" })
         └─ 출처 B = https://api.game.com → 출처 A와 "host"가 달라 cross-origin

같은 사이트(game.com)라 SameSite=Lax 쿠키는 실려 갈 수 있지만,
그 응답을 shop.game.com 스크립트가 읽으려면 CORS 허가가 있어야 한다.
```

---

## SOP(Same-Origin Policy) — 브라우저의 기본 보안 통제, 사옥 출입 통제

- **SOP**는 **한 출처에서 실행 중인 스크립트가 다른 출처의 리소스·데이터를 읽지 못하게 막는 브라우저의 기본 규칙**입니다. 브라우저가 비밀번호처럼 지켜 주는 **출입 통제**이고, 기본값은 **닫힘(거부)** 입니다.
- **사옥 출입 통제 비유**: 사옥(`api.game.com`)에 직원(`shop.game.com`)의 사원증(쿠키·토큰)이 있어도, **다른 회사 사무실(`evil.com`)에서 같은 사원증을 들고 들어와 서류를 열람하면 안 됩니다**. 사원증이 있어도 **허가된 회사(출처)만** 서류를 읽을 수 있고, 출입구가 다르면(프로토콜·도메인·포트) 다른 사옥으로 봅니다.

### SOP가 막는 것 / 막지 않는 것

| 구분 | 내용 |
|---|---|
| **막는 것(읽기)** | 다른 출처의 **fetch·XHR 응답 본문** 읽기, `<iframe>` 안 다른 출처 DOM 접근, `<canvas>`로 다른 출처 이미지를 그린 뒤 **픽셀 읽기**(tainted canvas), 다른 출처의 `localStorage`·`IndexedDB` 접근 |
| **막지 않는 것(요청 자체)** | `<img>`·`<script>`·`<link>`·`<form>`으로 다른 출처에 **요청을 보내는 것** — 이미지·스크립트 로드는 되고 **내용을 읽지 못하는 것** |
| **SOP와 별개 규칙** | 쿠키의 **domain/path/`HttpOnly`/`SameSite`**(Day 24) — 쿠키는 SOP가 아니라 쿠키 정책으로 통제 |
| **적용 안 되는 것** | **서버 간 통신, `curl`, 모바일 네이티브 앱, Postman, 봇** — 브라우저 밖에는 SOP가 없습니다 |
| **막지 못하는 것(전송)** | **CSRF(Cross-Site Request Forgery)** — `text/plain` 폼 POST 같은 **단순 요청은 SOP가 보내는 것까지는 막지 못합니다** → `SameSite` 쿠키 + **CSRF 토큰** + 서버의 **Origin·Referer 검사**로 방어 |
| **대응하는 공격** | **같은 출처 안의 XSS** — 악성 스크립트가 `shop.game.com`에서 실행되면 같은 출처 권한을 그대로 가지므로 SOP·CORS로는 막을 수 없습니다(CSP·출력 인코딩·입력 검증) |

- 정리하면 SOP는 **"원치 않는 정보 유출(읽기)"을 막는 기본값**이고, **"원치 않는 요청 전송(쓰기)"이나 인증·인가는 별개의 문제**입니다. 이 "기본값"에 **예외를 허가**하는 장치가 CORS입니다.

---

## CORS(Cross-Origin Resource Sharing) — 응답 헤더로 여는 공식 출입증

- **CORS**는 서버가 **응답 헤더**로 **"이 출처는 내 응답을 읽어도 된다"** 고 알려 주는 표준(RFC 6454·Fetch)입니다. 브라우저는 ① 요청에 `Origin`을 붙여 보내고, ② 응답의 **`Access-Control-Allow-Origin`** 이 이 페이지의 출처와 맞는지 확인해, 맞을 때만 스크립트에 응답을 넘깁니다. **허가가 없으면 브라우저가 응답을 버리고 콘솔에 CORS 오류를 냅니다** — 서버는 이미 처리했을 수 있습니다.

### 핵심 응답 헤더

| 헤더 | 뜻 | 메모 |
|---|---|---|
| `Access-Control-Allow-Origin` | 허용할 **출처 하나** 또는 `*` | **출처를 여러 개 나열할 수 없음** — 여럿이면 서버가 검증 후 하나를 골라 씀 |
| `Access-Control-Allow-Credentials` | `true`면 **쿠키·Authorization 같은 자격 증명**을 함께 허용 | `true`일 때 `ACAO`는 `*`이면 **브라우저가 거부** — 정확한 출처를 반사해야 성립 |
| `Access-Control-Allow-Methods` | Preflight에서 허용할 메서드 | `GET, POST` 등 — `*`은 자격 증명 시 제한 |
| `Access-Control-Allow-Headers` | Preflight에서 허용할 **요청 헤더** | `Authorization`·`X-Idempotency-Key` 등은 명시 필요 — **`*`은 `Authorization`을 포함하지 않음** |
| `Access-Control-Expose-Headers` | JS가 **읽을 수 있는 응답 헤더** 목록 | 기본 공개는 `Cache-Control`·`Content-Type`·`Last-Modified` 등 소수 — `X-Request-Id`·`Content-Disposition`은 명시해야 보임 |
| `Access-Control-Max-Age` | Preflight 결과를 브라우저가 **캐시하는 초** | 길게 두면 허용 목록을 바꿔도 늦게 반영 — 600~3600초 절충 |
| `Vary: Origin` | 응답이 Origin에 따라 달라진다고 **캐시에 알림** | **CDN·프록시 캐시 필수** — 없으면 남의 허가 헤더가 섞임 |

### 단순 요청(Simple Request) vs 사전 요청(Preflight · OPTIONS)

- **단순 요청** — `GET`·`HEAD`·`POST`이고, `Content-Type`이 **`application/x-www-form-urlencoded`·`multipart/form-data`·`text/plain`** 중 하나, 헤더도 안전 목록(`Accept`·`Accept-Language`·`Content-Language`·`Range` 등)뿐이면 **Preflight 없이 바로** 보냅니다. 응답을 읽을 수 있는지는 응답의 `ACAO`로 그때 판정합니다.
- **Preflight(사전 요청)** — `PUT`·`PATCH`·`DELETE`, **`Content-Type: application/json`**(안전 목록 밖), **커스텀 헤더**(`Authorization`·`X-Idempotency-Key` 등)처럼 **서버 상태를 바꿀 수 있는 요청**은 본 요청 전에 **`OPTIONS`** 로 먼저 묻습니다.
  - `OPTIONS` 요청에는 **`Access-Control-Request-Method`**(본 요청 메서드)와 **`Access-Control-Request-Headers`**(본 요청 헤더)가 실립니다.
  - 서버는 **2xx(보통 204)** 와 허용 헤더들로 답해야 합니다. 이때 **Preflight에는 쿠키·Authorization이 실리지 않습니다** — 브라우저가 인증 정보를 Preflight에 싣지 않으므로, **`OPTIONS`를 인증 미들웨어로 막으면(401) 모든 요청이 실패**합니다.
  - Preflight가 통과해야 브라우저가 **본 요청**을 보내고, 그때 `credentials: "include"`면 쿠키가, 헤더면 `Authorization`이 실립니다.

```text
[단순 요청 — Preflight 없음]  GET /shop/notice (text/plain, 안전 헤더만)
  브라우저 ── GET + Origin: https://shop.game.com ─────────────▶ api.game.com
  브라우저 ◀── 200 + Access-Control-Allow-Origin: https://shop.game.com ──┘
        → Origin이 허용 목록과 같으면 응답 본문을 JS에 전달

[Preflight — OPTIONS 먼저]  POST /shop/purchase  (application/json + Authorization)
  브라우저 ── OPTIONS /shop/purchase
               Origin: https://shop.game.com
               Access-Control-Request-Method: POST
               Access-Control-Request-Headers: authorization, content-type ──▶
  브라우저 ◀── 204 No Content
               Access-Control-Allow-Origin: https://shop.game.com
               Access-Control-Allow-Methods: POST
               Access-Control-Allow-Headers: Authorization, Content-Type
               Access-Control-Allow-Credentials: true
               Access-Control-Max-Age: 600 ─────────────────────────────────┘
        → 허용되면 본 요청
  브라우저 ── POST /shop/purchase  + Origin + Authorization + Cookie ──▶
  브라우저 ◀── 201 + Access-Control-Allow-Origin + Access-Control-Allow-Credentials: true
```

---

## 게임·보안 실무 — 어디서 위험해지고, 어떻게 최소 권한으로 여나

### 1) 위험한 CORS 설정과 대응

| 위험한 설정 | 무엇이 터지나 | 대응 |
|---|---|---|
| **`Access-Control-Allow-Origin: *`** (인증 API에) | 자격 증명 없이 **어느 사이트나 응답을 읽음** — IP 제한·사내망을 믿는 관리 API, 공개 랭킹·공지에 쓰면 가벼운 문제지만 **로그인·결제 API에는 부적절**. `Allow-Credentials: true`와 같이 쓰면 **브라우저가 거부해 동작하지도 않음** | 인증 API는 **정확한 출처 화이트리스트**. `*`은 진짜 공개(read-only, 무인증) API에만 |
| **반사형 Origin(echo)** — `ACAO: <요청 Origin 그대로>` + `Allow-Credentials: true` | **어느 사이트든** 유저의 로그인 쿠키로 `api.game.com`을 호출하고 **응답을 읽어** 유출(계정 정보·주문 내역·주소·쿠폰) — "아무나 출입 허가" | **허용 목록에 있는 Origin만** 반사. 목록에 없으면 헤더 없이 응답 |
| **`null`을 허용 목록에** | `sandbox` iframe·`file://`·`data:` 페이지의 Origin이 `null` — 공격자가 `null`이 되는 페이지를 쉽게 만들어 악용 | **`null`은 허용하지 않음** |
| **와일드카드 서브도메인 `*.game.com`** (정규식 포함) | **댕글링 DNS·서브도메인 탈취**(사내 서브도메인이 외부 SaaS로 넘어감), UGC·스테이징 서브도메인 하나가 뚫리면 **같은 출처**가 되어 인증 응답을 읽음 | **정확한 출처 목록**(상점·어드민·모바일 웹 각각)만. 서브도메인 자산도 DNS·소유권 관리 |
| **접두·접미 문자열 비교** (`startsWith("https://game.com")`, 정규식에서 `.` 미이스케이프) | `https://game.com.evil.com`, `https://game.com-evil.com` 통과 | `new URL(origin)`로 **프로토콜·host·포트를 정확히 비교**, `https`만, 소문자 정규화 |
| **정규식 오류 / 여러 출처 나열 시도** | `ACAO`는 **한 값만** 유효 — `a, b` 나열은 브라우저가 거부 | 요청 Origin이 목록에 있으면 **그 하나만** 반사 |
| **`Allow-Headers: *`에 `Authorization`을 기대** | `Authorization`은 `*`로 커버되지 않아 Preflight 실패 | 필요한 헤더를 **명시**(`Authorization, Content-Type, X-Idempotency-Key`) |
| **`Max-Age`가 너무 김** | 허용 목록에서 도메인을 빼도 **브라우저가 오래 캐시한 허가**로 계속 통과 | 10분~1시간 수준, 도메인 폐기 시 배포·캐시 초기화 |
| **`Vary: Origin` 누락 · CDN 캐시 공유** | 먼저 캐시된 출처의 `ACAO`가 다른 출처 응답에 재사용 | `Vary: Origin` **항상**, CloudFront 캐시 정책에 **Origin 헤더 포함**, 자격 증명 응답은 캐시하지 않음 |
| **오류 응답(401·403·429·5xx)에 CORS 헤더 없음** | 브라우저가 진짜 원인을 **CORS 오류로 가림**(디버깅 지옥) | Nginx **`add_header ... always`** — **모든 상태 코드에** 헤더. WAF 차단 페이지도 예외 아님 |
| **`OPTIONS`를 인증·WAF 규칙으로 차단** | Preflight는 인증 정보가 없어 **401**, 이어서 모든 요청 실패 | `OPTIONS` Preflight는 **인증 예외**로 204 응답, 본 요청에서 인증 |
| **리다이렉트(302)로 로그인 페이지 이동** | cross-origin 리다이렉트 중 CORS 헤더가 사라져 실패 | API는 **401 JSON**으로 답하고, 로그인 화면 이동은 프론트에서 |

### 2) CORS는 인증·인가를 대체하지 않습니다

- **CORS는 브라우저가 "응답을 읽을지"만 정하는 정책**입니다. 서버 입장에서 CORS 오류는 아무것도 막아 주지 않습니다.
  - **비브라우저 클라이언트는 무시** — `curl`, 공격 스크립트, **모바일 네이티브 앱(Unity·SDK)**, Postman은 `Origin`을 안 보내거나 마음대로 바꿉니다. 그래서 **인증(세션·JWT, Day 24)과 인가(내 주문만 조회·환불 권한)**, **레이트 리밋·WAF(Day 14)** 는 서버에서 따로 해야 합니다.
  - **`Origin` 헤더는 위조 가능** — 서버가 Origin을 화이트리스트로 검사하는 것은 **CSRF 완화 보조**이지 인증이 아닙니다.
  - **XSS에는 무력** — `shop.game.com`에서 실행되는 스크립트는 **같은 출처**라 CORS를 걸치지 않고 모든 API를 그대로 호출합니다. CORS로 막을 수 있는 대상이 아닙니다.
  - **CSRF는 "쓰기"** — 단순 요청(`text/plain` 폼 POST)은 CORS 허가 없이도 **서버에 도달**합니다. 그래서 상태 변경 요청은 **`SameSite=Lax/Strict` 쿠키**(Day 24) + **CSRF 토큰** + **(Authorization 같은 커스텀 헤더로 Preflight를 유도)** + 서버 **Origin·Referer 검사**를 겹칩니다.
  - **결제·쿠폰 같은 비멱등 요청** — CORS 실패 화면은 "서버가 처리하지 않았다"는 뜻이 **아닙니다**. 유저 재시도로 **중복 결제**가 나지 않도록 **`Idempotency-Key`**(주문 요청 ID)로 한 번만 처리되게 하고, CORS 오류 시 **서버 로그·주문 조회로 결과를 먼저 확인**하게 설계합니다.

### 3) 게임 웹 상점 구조 — 같은 출처로 두면 CORS가 아예 필요 없습니다

- 가장 흔하고 안전한 패턴은 **상점 페이지와 API를 같은 출처(같은 도메인·같은 경로)로 배포**하는 것입니다. 그러면 **SOP 안에서 끝나 CORS 허가 자체가 필요 없고**, 쿠키도 **퍼스트파티**라 브라우저의 서드파티 쿠키 차단(사파리·크롬) 영향을 받지 않습니다.
  - 예: `https://shop.game.com/` → S3·CloudFront 정적 파일, `https://shop.game.com/api/*` → ALB·API Gateway로 **경로 기반 라우팅**(CloudFront Behaviors, Day 12·13).
- **불가피하게 출처를 나눌 때(`shop.game.com` ↔ `api.game.com`)** 원칙:
  - **허용 목록은 환경별로 정확히** — 운영 `https://shop.game.com`(필요 시 `https://admin.game.com`), 스테이징 `https://shop-stg.game.com`, **`http://localhost:3000`은 개발 프로필에만**. 운영 설정에 `localhost`·`*`·`null` 금지.
  - **`Allow-Credentials: true`는 필요한 API에만**, 메서드·헤더는 최소(`GET, POST` / `Content-Type, Authorization, X-Idempotency-Key`), `Max-Age`는 짧게, **`Vary: Origin`**.
  - **공개 API(공지·랭킹·패치 정보)** 는 `*`로 열어도 되지만, **로그인·결제·쿠폰·우편 API는 절대 `*`가 아니라 출처 화이트리스트**.
  - **WebSocket(실시간 로비·채팅, Day 23)** 은 **CORS 대상이 아닙니다** — 브라우저가 핸드셰이크에 `Origin`을 붙이니 **서버가 직접 허용 Origin인지 검사**해야 합니다(다른 사이트가 유저의 쿠키로 WS를 여는 CSWSH 방지).
  - **모바일 네이티브 앱**에는 CORS가 없으니 **토큰 인증·레이트 리밋·WAF**가 유일한 방어선입니다.

```nginx
# Nginx — 정확한 화이트리스트만 반사 (Origin을 검증 없이 echo하지 않는다)
map $http_origin $cors_origin {
    default                  "";
    "https://shop.game.com"  $http_origin;
    "https://admin.game.com" $http_origin;
}

server {
    location /api/ {
        if ($request_method = OPTIONS) {          # Preflight는 인증 없이 204
            add_header Access-Control-Allow-Origin      $cors_origin always;
            add_header Access-Control-Allow-Credentials "true" always;
            add_header Access-Control-Allow-Methods     "GET, POST" always;
            add_header Access-Control-Allow-Headers     "Content-Type, Authorization, X-Idempotency-Key" always;
            add_header Access-Control-Max-Age           600 always;
            add_header Vary Origin always;
            return 204;
        }
        add_header Access-Control-Allow-Origin      $cors_origin always;
        add_header Access-Control-Allow-Credentials "true" always;
        add_header Access-Control-Expose-Headers    "X-Request-Id" always;
        add_header Vary Origin always;            # 캐시가 출처별로 갈리게
        proxy_pass http://shop_api;
    }
}
```

```js
// Express (cors 패키지) — 함수 origin으로 허용 목록 검사
const allow = new Set(["https://shop.game.com", "https://admin.game.com"]);
app.use("/api", cors({
  origin: (origin, cb) => cb(null, origin && allow.has(origin) ? origin : false), // 목록 밖이면 헤더 없음
  credentials: true,
  methods: ["GET", "POST"],
  allowedHeaders: ["Content-Type", "Authorization", "X-Idempotency-Key"],
  maxAge: 600,
}));
```

- **AWS 감각**: **API Gateway HTTP API**는 `CorsConfiguration`(AllowOrigins·AllowCredentials·MaxAgeSeconds)이 콘솔·CDK에 내장, **REST API**는 **`OPTIONS` 메서드를 목(Mock) 통합으로 직접** 만들어야 합니다. **ALB는 CORS 기능이 없어** 앱·Nginx가 처리합니다. **CloudFront**는 `Origin` 헤더를 캐시 정책에 포함하고 `Vary: Origin`이 붙게 해야 합니다. **WAF**의 커스텀 규칙에서 **허용 목록 외 Origin의 상태 변경 요청을 차단**하는 것은 추가 방어층이지 CORS 대체가 아닙니다.

### 4) 개발자 도구 Network 탭에서 장애 진단하기

| 볼 곳 | 확인 | 알 수 있는 것 |
|---|---|---|
| **요청 헤더 `Origin`** | 실제 페이지의 출처가 서버 허용 목록과 **문자열까지 같은가**(`http`/`https`, 포트, 서브도메인) | 화이트리스트 불일치의 근원 |
| **요청 목록의 `OPTIONS`** | 별도 행으로 Preflight가 있나, 응답 **상태 코드**(204/200 vs 401/403/405) | Preflight가 거부되면 본 요청은 **아예 안 나감** |
| **응답 헤더 `Access-Control-Allow-Origin`** | 요청 `Origin`과 정확히 같은가, `*`인가, 아예 없나 | SOP가 응답을 버리는 이유 |
| **`Access-Control-Allow-Credentials`** | `true`인데 `ACAO`가 `*`가 아닌가 | 쿠키 요청이 읽히는지 |
| **`Access-Control-Allow-Headers`** | 보낸 `Authorization`·`X-...` 헤더가 들어 있나 | Preflight 거부의 단골 |
| **응답 헤더 `Vary`** | `Origin`이 붙었나(캐시 HIT면 원 응답 헤더가 안 보일 수 있음) | CDN 캐시 혼선 |
| **Status가 `(failed) net::ERR_FAILED`** | **Timing 탭**·응답 본문 있음/없음, Console 메시지 | 요청이 서버에 **닿았는데 응답을 못 읽은 것** vs 네트워크·CORS 차단 |
| **Console의 CORS 문구** | `No 'Access-Control-Allow-Origin' header`, `credentials mode is 'include'`, `redirect is not allowed` | 오류 종류를 정확히 구분 |
| **Status 401/403인데 "CORS error"** | 응답 본문(HTML WAF 페이지?), `Server` 헤더 | **진짜 원인은 인증·WAF** — CORS는 증상 |
| **필터 `Method: OPTIONS`·`Protocol: h3/h2`** | Preflight 캐시 여부, `Max-Age` | 서버 설정 변경 후 브라우저 캐시로 안 바뀌는지 |
| **서버 액세스 로그 `$http_origin`·`$request_method`** | 같은 시각의 `OPTIONS`·`POST`와 응답 코드 | "서버엔 성공, 화면엔 실패" 확인 |

```bash
# curl은 SOP/CORS를 따지지 않는다 — 서버가 내려주는 헤더 자체를 확인하는 용도
curl -s -D - -o /dev/null -H "Origin: https://shop.game.com" https://api.game.com/shop/items \
  | grep -i -E '^HTTP/|access-control|vary'

# Preflight 흉내 — 허용 목록 밖 Origin으로도 확인 (ACAO가 비어 있어야 정상)
curl -s -D - -o /dev/null -X OPTIONS https://api.game.com/shop/purchase \
  -H "Origin: https://evil.example" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: authorization,content-type" \
  | grep -i -E '^HTTP/|access-control|vary'
```

---

## 자주 헷갈리는 구분

| 헷갈리는 것 | 이렇게 정리 |
|---|---|
| **SOP vs CORS** | SOP = 브라우저의 **기본 통제(닫힘)**. CORS = 서버가 응답 헤더로 특정 출처에 **여는 예외** |
| **Origin vs Site** | Origin = **프로토콜+도메인+포트**. Site = **등록 도메인(eTLD+1)**. `shop`/`api.game.com`은 **다른 출처·같은 사이트**(쿠키 SameSite는 사이트 기준) |
| **`shop.game.com` vs `api.game.com`** | 서브도메인이 다르므로 **다른 출처** — CORS 허가 없으면 상점 스크립트가 API 응답을 못 읽음 |
| **CORS 오류 = 서버가 요청을 거부했다?** | 아니다 — **요청은 서버에 도달해 처리됐는데 브라우저가 응답을 읽지 못한 것**일 수 있다. 서버 로그·응답 상태를 먼저 확인, 재시도는 멱등 키로 |
| **단순 요청 vs Preflight** | `GET/HEAD/POST` + 안전한 `Content-Type` + 안전 헤더 = Preflight 없음. `JSON`·`Authorization`·`PUT/DELETE` = **`OPTIONS` 먼저** |
| **Preflight에 쿠키·토큰이 실리나** | **실리지 않는다** — `OPTIONS`를 인증으로 막으면(401) 모든 요청이 실패한다 |
| **`Allow-Origin: *` + `Allow-Credentials: true`** | **브라우저가 금지**해 동작하지 않는다. 안전해서가 아니라 **무효**라서 실패 — 그래서 반사형으로 바꾸는 잘못을 하게 된다 |
| **`*` vs Origin 반사(echo)** | 둘 다 "아무 출처나 허용"인데, **반사형 + credentials**는 **로그인한 유저의 응답을 아무 사이트나 읽게** 해 실제 유출로 이어진다 |
| **`Allow-Origin`에 여러 출처 나열** | **한 값만** 유효 — 목록에 있으면 **요청 Origin 하나만** 반사, 없으면 헤더 없음 |
| **`Allow-Headers: *`** | `Authorization`은 `*`로 안 덮인다 — **명시적으로** 넣어야 함 |
| **`Expose-Headers`** | 응답 헤더를 읽으려는 것 — `X-Request-Id`·`Content-Disposition`은 기본 비공개라 **명시 필요** |
| **CORS vs CSRF** | CORS는 **응답 읽기** 차단, CSRF는 **요청 쓰기** 공격. 단순 폼 POST는 CORS 없이 도달 → **SameSite·CSRF 토큰·Origin 검사** |
| **CORS vs 인증·인가** | CORS는 **브라우저 정책**일 뿐 — 서버는 **인증(세션·JWT, Day 24)·인가(내 주문만)** 를 따로 해야 한다. **curl·모바일 앱·공격자는 CORS를 무시** |
| **CORS vs XSS** | 같은 출처에서 실행되는 XSS는 **CORS를 아예 거치지 않는다** — CSP·인코딩·검증의 영역 |
| **WebSocket도 CORS?** | **아니다** — 핸드셰이크의 `Origin`을 **서버가 직접 검사**해야 한다(Day 23) |
| **`<script>`·`<img>`도 CORS?** | CORS는 fetch·XHR 같은 **요청을 읽는 API**의 규칙 — 로드는 되고 내용을 못 읽는 것(SOP). `crossorigin` 속성은 오류 상세 정보·CORS 모드용 |
| **`Vary: Origin`** | "이 응답은 Origin에 따라 다르다"는 캐시 지시 — 없으면 CDN이 **다른 출처의 허가 헤더**를 재사용 |
| **로컬에선 되는데 배포만 실패** | `localhost:3000`만 허용 목록에 있었거나, `http`/`https`·끝 슬래시·포트가 달랐을 가능성 — **응답의 Origin과 목록을 문자열로 대조** |
| **401/403인데 CORS 에러로 보임** | 게이트웨이·WAF·프록시가 **오류 응답에 CORS 헤더를 안 붙여** 진짜 원인이 가려진 것 — Network 탭 Status·본문 확인 |
| **로드밸런서(ALB)가 CORS를 해 주나** | **안 해 준다** — 앱·Nginx가 처리. API Gateway HTTP API는 내장, REST API는 `OPTIONS` 목 통합 필요 |

---

## 핵심 용어 정리

| 용어 | 뜻 (한 줄) |
|---|---|
| **Origin(출처)** | `scheme://host:port` 3요소 — 하나라도 다르면 다른 출처(RFC 6454) |
| **Same-Origin Policy (SOP)** | 한 출처 스크립트가 다른 출처의 응답·DOM·저장소를 **읽지 못하게** 하는 브라우저 기본 보안 통제 |
| **Cross-Origin** | 프로토콜·도메인·포트 중 하나라도 달라 다른 출처인 상태 |
| **Same-Site** | 등록 도메인(eTLD+1)이 같아 **사이트** 기준으로 같은 것 — 쿠키 `SameSite`가 이 기준 |
| **Origin 헤더** | 브라우저가 요청에 자동으로 붙이는 출처 표시 — 클라이언트·공격자는 위조 가능 |
| **`Origin: null`** | sandbox iframe·`file://`·`data:` 등에서 오는 불투명 출처 — **허용 목록에 넣으면 위험** |
| **CORS** | 서버가 **응답 헤더**로 특정 출처에 응답 읽기를 허가하는 표준(RFC 6454·Fetch) |
| **`Access-Control-Allow-Origin`** | 허용할 출처 **하나** 또는 `*` — 여러 개 나열 불가 |
| **`Access-Control-Allow-Credentials`** | `true`면 쿠키·Authorization을 실은 응답을 허용. `*`과 함께면 브라우저가 거부 |
| **`Access-Control-Allow-Methods`** | Preflight에서 허용할 HTTP 메서드 목록 |
| **`Access-Control-Allow-Headers`** | Preflight에서 허용할 요청 헤더 목록 — `Authorization`은 명시 필요(`*` 미포함) |
| **`Access-Control-Expose-Headers`** | JS가 읽을 수 있게 공개할 응답 헤더 목록 |
| **`Access-Control-Max-Age`** | Preflight 결과를 브라우저가 캐시할 초 |
| **`Vary: Origin`** | 응답이 Origin별로 다르다고 캐시에 알리는 헤더 — CDN 혼선 방지 |
| **Simple Request(단순 요청)** | `GET/HEAD/POST` + 안전한 Content-Type + 안전 헤더 — Preflight 없이 전송 |
| **Preflight(사전 요청)** | `OPTIONS`로 본 요청 전에 허락을 묻는 절차 — `Access-Control-Request-Method/Headers` 헤더가 실림. 인증 정보 없음 |
| **Credentials mode** | `fetch(..., {credentials: "include"})`·XHR `withCredentials` — 교차 출처에 쿠키·인증 헤더를 싣는 설정(fetch 기본은 `same-origin`) |
| **반사형 Origin(echo)** | 요청 Origin을 검증 없이 그대로 `ACAO`에 돌려주는 설정 — **아무 사이트나 허용**하는 대표 취약점 |
| **화이트리스트(Allowlist)** | 허가된 출처만 정확히 나열하는 **최소 권한** 방식 — CORS 설정의 기본 |
| **CSRF** | 다른 사이트에서 유저의 쿠키를 이용해 요청을 **보내게** 하는 공격 — CORS가 막지 못함, `SameSite`·CSRF 토큰·Origin 검사로 방어 |
| **CSWSH** | WebSocket 핸드셰이크에 유저 쿠키가 실려 다른 사이트가 연결을 여는 것 — 서버가 Origin 검증 |
| **XSS** | 같은 출처에서 스크립트를 실행해 **CORS를 우회**하는 공격 — CSP·출력 인코딩으로 방어 |
| **Idempotency-Key** | 같은 요청이 여러 번 와도 한 번만 처리하게 하는 키 — CORS 실패 후 재시도 **중복 결제** 방지 |
| **BFF·경로 기반 동일 출처 배포** | `shop.game.com/`과 `shop.game.com/api/*`를 같은 출처로 묶어 **CORS가 필요 없게** 만드는 구성 |
| **API Gateway HTTP API CORS** | `CorsConfiguration` 내장(AllowOrigins·AllowCredentials·MaxAgeSeconds). REST API는 `OPTIONS` 목 통합 직접 구성 |
| **Nginx `add_header ... always`** | 오류 응답에도 CORS 헤더를 붙이는 설정 — 없으면 원인이 CORS 오류로 가려짐 |

---

## 확인 문제

> **Q. CORS 설정에서 편의상 모든 도메인(`*`)을 허용해 두면, 게임 웹 상점의 로그인·결제 API가 더 안전하게 보호된다. (O / X)**

<details>
<summary>정답과 해설 보기 (먼저 O/X를 정한 뒤 펼쳐 보세요)</summary>

> **정답: X**
> ① **`*`는 "보호"가 아니라 "전부 허용"입니다.** `Access-Control-Allow-Origin: *`은 어느 사이트든 그 응답을 읽게 열어 주는 설정입니다. CORS는 원래 **출처별 최소 권한 허가**를 하려고 있는 장치인데, `*`는 그 목적과 정반대입니다.
> ② **로그인·결제 API에서 `*` + `Allow-Credentials: true`는 아예 성립하지 않습니다.** 명세상 자격 증명(쿠키)을 싣는 요청에는 `ACAO`에 `*`을 쓸 수 없어 브라우저가 응답을 거부합니다 — "안전해서"가 아니라 **동작하지 않아서** 실패하고, 이 함정을 피하려고 **요청 Origin을 그대로 돌려주는 반사형(echo)** 으로 바꾸면 이번엔 **아무 사이트나 로그인한 유저의 주문·주소를 읽을 수 있는** 진짜 취약점이 됩니다.
> ③ **CORS는 인증·인가 자체가 아닙니다.** 브라우저 밖(`curl`, 모바일 앱, 공격 스크립트)은 CORS를 무시하고, 같은 출처의 XSS도 CORS를 거치지 않습니다. 로그인·결제 보호는 **세션·JWT 인증(Day 24), 내 주문만 다루는 인가, `SameSite`·CSRF 토큰, 레이트 리밋·WAF**가 맡습니다.
> ④ **올바른 설정은 화이트리스트 최소 권한**입니다 — `https://shop.game.com`(필요 시 어드민·스테이징)만 정확히 허용, `Allow-Credentials: true`는 필요한 API에만, 메서드·헤더를 최소로, `Vary: Origin`으로 캐시를 분리. 가능하면 상점과 API를 **같은 출처(`shop.game.com/api/*`)** 로 배포해 CORS를 아예 쓰지 않게 하는 것이 가장 안전합니다.

</details>

## 오늘의 3줄 정리

1. **출처(Origin)는 프로토콜 + 도메인 + 포트 3요소**다 — `https://shop.game.com`과 `https://api.game.com`은 같은 `game.com`이어도 **서브도메인이 달라 다른 출처**다(같은 사이트·다른 출처). SOP는 이 기준으로 **다른 출처의 응답·DOM을 브라우저가 못 읽게 막는 기본 통제**(사옥 출입 통제)이고, **요청을 보내는 것(CSRF)·인증·XSS·비브라우저 클라이언트**는 막지 못한다.
2. **CORS는 서버가 응답 헤더 `Access-Control-Allow-Origin`으로 특정 출처에만 응답 읽기를 허가하는 예외**다. `JSON`·`Authorization`·`PUT/DELETE` 같은 요청은 **`OPTIONS` Preflight**(인증 정보 없음)를 먼저 거치고, 쿠키를 실으면 `Allow-Credentials: true`와 정확한 Origin이 필요하다(`*`은 불가).
3. **운영·보안의 핵심은 화이트리스트 최소 권한** — `*`·**반사형 Origin**·`null`·`*.game.com` 와일드카드는 위험하고, **`Vary: Origin`**·오류 응답에도 헤더·`OPTIONS` 인증 예외·**재시도 멱등 키**가 필요하다. 장애는 **Network 탭의 Origin·OPTIONS·응답 헤더·실제 Status**로 진단하고, 상점과 API를 같은 출처로 묶으면 CORS를 아예 없앨 수 있다.

---

## 다음에 이어서 볼 것

- **실습(로컬)**: `shop.local`·`api.local`을 `hosts`로 나눠 두 개의 다른 출처를 만들고, 간단한 Node/Flask API에 브라우저 fetch로 CORS 성공·실패를 재현
- **Network 탭 실습**: `OPTIONS` Preflight 캐시(`Max-Age`) 동작, `credentials: "include"`로 쿠키가 실리는지, 401 응답에 CORS 헤더가 없을 때 콘솔 문구 확인
- **같은 출처 배포** 경험 — CloudFront 경로(`/api/*`)로 상점과 API를 묶었을 때 Network 탭에 Preflight가 사라지는지
- **웹 보안 헤더** — **CSP(Content-Security-Policy)** · `X-Frame-Options`/`frame-ancestors` · **HSTS** — SOP·CORS와 함께 브라우저 보안의 나머지 절반
- **OAuth 2.0 · OpenID Connect** — 소셜 로그인·게임 계정 연동, 토큰·리디렉트 URI와 CORS의 관계
- **CSRF 방어 심화** — `SameSite` 쿠키(Day 24)와 CSRF 토큰, `Origin` 검사의 역할 분담
- 그 밖에 아직 안 본 주제: **스토리지(S3)**, **CI/CD**, **Python/Bash 자동화**, **로그·모니터링**

---

## 내가 이해한 비유

> **여기는 내가 직접 채우는 칸입니다.** 오늘 배운 **출처(Origin) 3요소 · SOP · CORS · Preflight · Allow-Credentials · 반사형 Origin · 화이트리스트**를 **내 말로** 비유해 적어 보세요.
>
> - **출처(Origin) 3요소** 를 **"______"** 로 한 줄. (건물 주소만이 아니라 출입구·층·호실까지 같아야 같은 사무실)
> - **SOP(Same-Origin Policy)** 를 **"______"** 로 한 줄. (사옥 출입 통제 — 다른 회사 사람은 사원증이 있어도 서류를 못 봄)
> - **CORS(`Access-Control-Allow-Origin`)** 를 **"______"** 로 한 줄. (경비실에 이름을 올려 준 손님만 출입 허가증을 받음)
> - **Preflight(`OPTIONS`) 사전 요청** 을 **"______"** 로 한 줄. (큰 짐을 들고 들어가기 전에 경비실에 먼저 "이거 반입해도 돼요?" 전화)
> - **Preflight에 쿠키가 안 실림** 을 **"______"** 로 한 줄. (전화로 묻는 단계에선 신분증을 아직 안 보여줌 — 그래서 "신분증부터 대세요"라고 하면 아예 대답을 못 들음)
> - **`Allow-Credentials: true`** 를 **"______"** 로 한 줄. (회원증을 함께 제시해야만 열리는 출입문)
> - **`*` + credentials** 를 **"______"** 로 한 줄. ("누구나 오세요"라고 써 놓고 회원증은 확인 불가 — 규칙 자체가 성립 안 해 문이 안 열림)
> - **반사형 Origin(echo)** 을 **"______"** 로 한 줄. (누가 "누구세요?" 물으면 무조건 "아, 네 들어오세요"라고 답하는 경비)
> - **화이트리스트 최소 권한** 을 **"______"** 로 한 줄. (초대 명단에 이름이 있는 사람만 들어오는 파티)
> - **CORS ≠ 인증** 을 **"______"** 로 한 줄. (경비는 '어느 회사 사람이 오는가'를 보는 것이지 '그 사람이 본인인지'를 확인하는 게 아님)
> - **서버 로그엔 성공, 브라우저엔 실패** 를 **"______"** 로 한 줄. (택배는 현관까지 왔는데 문 앞 규칙 때문에 내가 못 받은 것 — 두 번 시키면 두 번 결제)
> - **같은 출처 배포(`shop.game.com/api`)** 를 **"______"** 로 한 줄. (가게와 창고를 같은 건물에 둬서 출입증이 아예 필요 없게)
>
> _(아직 비어 있음 — 직접 작성)_
