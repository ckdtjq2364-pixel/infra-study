# Day 12 · CDN(Content Delivery Network)과 엣지 캐싱 · 게임 패치 배포와 Origin 보호 (2026-12-16)

**한 줄 요약:** 패치 날 수만 명이 같은 5GB 파일을 받으려 하면 **오리진 한 대**가 모든 부하를 받아 터집니다.
**CDN**은 그 파일의 **사본을 전 세계 엣지(Edge Location)에 미리 두고**, 유저는 **가장 가까운 사본**에서 받게 합니다 —
오리진은 **한 번만** 그 파일을 내보내면 됩니다. 캐시는 **사본**이라 핵심은 **신선도(캐시가 최신인가)** 이고,
그 신선도를 관리하는 도구가 **TTL**과 **캐시 무효화(Invalidation)**, 그리고 더 안전한 **파일명 버저닝**입니다.
반대로 **로그인·결제처럼 유저마다 다른 동적 API는 절대 캐싱하지 않습니다**(`Cache-Control: no-store`).

---

## 문제 — 패치 날, 오리진 한 대가 전부를 받으려 하면

- 게임에 **5GB 패치**가 나왔고, 점심 무렵 동시에 **5만 명**이 런처를 켰다고 해 봅시다.
  한 명 한 명은 그냥 다운로드지만, 오리진 입장에서는 **같은 파일을 5만 번 내보내야** 합니다.

| 계산 | 값 |
|---|---:|
| 총 전송량 = 5GB × 50,000 | **250 TB** |
| 1시간 안에 다 받는다고 할 때 필요한 대역폭 = 250 TB ÷ 3,600초 | **약 555 Gbps** |
| 1 Gbps 링크 하나가 1시간에 보낼 수 있는 양 (꽉 채워도) | 약 450 GB |
| 그 링크로 250 TB를 보내려면 | **약 555시간 ≈ 23일** |

- 숫자만 봐도 **오리진 서버를 아무리 좋은 걸 써도 한 대로는 불가능**하다는 게 보입니다.
  그래서 흔히 **"S3에 올렸으니까 되겠지"** 하고 S3 URL을 런처에 그대로 박는데, S3도 **리전 하나의 오리진**이고
  **데이터 전송량(egress) 요금**이 그대로 붙습니다. 게다가 파일이 **퍼블릭**이면 누구나 내려받을 수 있습니다.

```text
[한국 유저 3만]  [일본 유저 1만]  [미국 유저 1만]
       └───────────────┼───────────────┘
                       ▼  모두 인터넷을 가로질러 같은 곳으로
              ┌──────────────────────┐
              │ Origin (S3 / EC2)    │  ← 5GB를 5만 번 다시 내보내야 함
              │ egress 1 Gbps        │  ← 병목이자, 장애 나면 전 세계 정지
              └──────────────────────┘
```

### 오리진 직접 배포의 네 가지 한계

| 한계 | 무슨 일이 벌어지나 | 체감 |
|---|---|---|
| **대역폭 폭주** | 패치 직후 동시 다운로드가 오리진 한 곳에 몰림 | 다운로드가 느려지고, 타임아웃·재시도가 다시 폭주를 키움(악순환) |
| **레이턴시** | 한국 유저도 미국 리전 오리진까지 **왕복 150ms 안팎**을 오감 | TCP는 왕복 시간이 길수록 속도가 잘 안 오름(작은 창으로 시작해 천천히 늘어남) |
| **단일 장애점(SPOF)** | 오리진·리전 하나가 죽으면 **전 세계 유저가 패치 불가** | "로그인은 되는데 업데이트가 안 돼요" |
| **공격 표면** | 오리진 IP가 드러나면 **DDoS·핫링크(무단 다운로드)** 의 직접 표적 | 대역폭 고갈 공격 한 번에 서비스 전체가 흔들림 |

- 반대로 **CDN을 앞에 두면** 오리진이 보는 요청은 **캐시에 없는 것(Miss)뿐**입니다. 히트율이 95%면 오리진 부하는 **20분의 1**로 줄어듭니다.
- 이 그림은 Day 8의 **로드밸런서**와도 다릅니다. ALB는 **내 리전 안에서 서버 여러 대에 요청을 나눠 주는 것**이고,
  CDN은 **유저 가까이에 있는 별도의 캐시 서버들이 대신 응답하는 것**입니다.

---

## CDN이란 — 오리진의 사본을 유저 가까이에 둔다

- **CDN(Content Delivery Network)** 은 전 세계에 흩어진 **캐시 서버들의 네트워크**입니다.
  유저의 요청을 **가장 가까운 거점(Edge Location / PoP, Point of Presence)** 이 대신 받아서,
  자기 캐시에 있으면 **바로 응답**하고, 없으면 **오리진에서 받아와 저장한 뒤** 응답합니다.
- DNS와 연결해서 봅시다(Day 6). `cdn.game.example.com`이 **CDN 도메인을 가리키는 CNAME**으로 등록되어 있으면,
  유저는 평소처럼 도메인으로 접속하지만 실제로는 **가장 가까운 엣지**에 닿습니다.

```text
                        ┌─────────────── CDN (예: CloudFront) ───────────────┐
[서울 유저] ── 수 ms ──▶│ Edge (ICN)  ── Hit! ──▶ 캐시에서 즉시 응답          │
[도쿄 유저] ── 수십 ms ─▶│ Edge (TYO)  ── Hit! ──▶ 캐시에서 즉시 응답          │
[LA 유저]  ── 수십 ms ─▶│ Edge (LAX)  ── Miss ──▶ 오리진에서 받아 저장 후 응답 │
                        └──────────────────────────┬─────────────────────────┘
                                                   ▼  (Miss일 때만)
                                        ┌──────────────────────┐
                                        │ Origin (S3 버킷 등)   │  ← 한 번만 내보내면 됨
                                        └──────────────────────┘
```

- **엣지(Edge Location)** 는 도시 단위의 거점이고, 그 안에 **서버들이 여러 대** 있습니다.
  AWS CloudFront는 전 세계에 **수백 개의 엣지 거점**을 두고 있고, 국내에도 서울 등 여러 곳이 있습니다.
  어느 엣지가 응답했는지는 응답 헤더 **`x-amz-cf-pop: ICN50-P1`** 같은 값으로 확인할 수 있습니다(`ICN` = 서울).
- **엣지가 유저를 찾는 원리**는 보통 **애니캐스트(Anycast)** 와 DNS 응답입니다. 같은 IP를 여러 거점이 함께 광고해서
  **네트워크상 가장 가까운 거점**이 먼저 받습니다.
- **TLS도 엣지에서 끝납니다.** 유저는 엣지와 HTTPS로 연결하고(Day 7), 엣지는 오리진까지 다시 HTTPS 연결을 엽니다.
  인증서는 엣지에 배포되므로 유저는 **거리와 상관없이 TLS 핸드셰이크가 빠릅니다**.
- 엣지와 오리진 사이에는 **리전 캐시 계층**이 하나 더 있을 수 있습니다. AWS에서는 이것을 **Origin Shield**라고 부릅니다(아래에서 자세히).

### CDN이 잘하는 것 / 못하는 것

| 잘하는 것 | 이유 |
|---|---|
| **정적 파일 대량 배포** — 패치, 런처, 이미지, 사운드, 동영상 | 같은 내용을 많은 유저에게 → 캐시 히트율이 높음 |
| **지연 감소** | 물리적 거리가 줄어 왕복 시간이 짧아짐 |
| **오리진 부하·비용 감소** | 오리진은 Miss만 처리 → 서버·egress 대폭 절감 |
| **DDoS 1차 흡수** | 대용량 공격 트래픽이 엣지에서 끊기고 오리진에는 닿지 않음 |
| **API 가속(동적)** | 캐시는 안 하더라도, 엣지→오리진 구간을 **AWS 백본**으로 달려 우회 경로가 빨라짐 |

| 잘 못하는 것 | 이유 |
|---|---|
| **실시간 게임 트래픽(UDP)** | CDN은 **HTTP(S) 요청-응답**에 맞춰진 구조. 게임 세션은 UDP·지속 연결이라 CDN이 아니라 **NLB/게임 서버 직접**(Day 4·8) |
| **유저별 맞춤 응답 캐싱** | 로그인·결제·인벤토리는 유저마다 달라 캐시하면 **다른 유저 데이터가 섞이는 사고** |
| **자주 바뀌는 작은 데이터** | TTL을 짧게 하면 캐시 효과가 없고, 길게 하면 낡은 값이 나감 |

---

## Cache Hit vs Cache Miss — 요청 한 번의 여정

- 캐시의 동작은 딱 세 가지입니다. **Hit(캐시에 있음)**, **Miss(없음 → 오리진에서 받아 저장)**, **만료(있지만 TTL이 지남 → 다시 확인)**.

```text
1) 첫 요청 — Cache Miss
   클라이언트 ──GET /assets/patch_1.2.zip──▶ Edge
   Edge: 캐시에 없음 ──▶ Origin(S3)에서 받아옴 ──▶ 캐시에 저장(TTL 시작) ──▶ 클라이언트
   응답 헤더:  x-cache: Miss from cloudfront   age: 0

2) 두 번째 요청 — Cache Hit
   클라이언트 ──GET /assets/patch_1.2.zip──▶ Edge
   Edge: 캐시에 있고 TTL 남음 ──▶ Origin에 묻지 않고 바로 응답
   응답 헤더:  x-cache: Hit from cloudfront    age: 37

3) TTL 만료 후 — 재검증
   Edge: 캐시는 있지만 만료 ──▶ Origin에 "바뀐 것 있나?" 확인(ETag → 304면 그대로, 바뀌었으면 새로 받음)
   응답 헤더:  x-cache: RefreshHit from cloudfront   age: 0
```

| 상태 | 엣지가 하는 일 | 오리진 요청 | 응답 헤더(`x-cache`) |
|---|---|---|---|
| **Miss** | 오리진에서 받아 캐시에 저장 | **있음** | `Miss from cloudfront` |
| **Hit** | 캐시에서 바로 응답 | 없음 | `Hit from cloudfront` |
| **RefreshHit** | 만료된 캐시를 오리진에 재검증하고 재사용 | **조건부 요청(304 가능)** | `RefreshHit from cloudfront` |
| **Error** | 오리진 오류·타임아웃 등 | 있음(실패) | `Error from cloudfront` |

### 무엇이 "같은 캐시"인가 — 캐시 키(Cache Key)

- 엣지는 아무 요청이나 같은 것으로 치지 않습니다. **캐시 키**가 같아야 같은 사본으로 봅니다.
  기본은 **호스트 + 경로(+ 설정에 따라 쿼리스트링·헤더·쿠키)** 입니다.
- 그래서 **`?v=1` 같은 쿼리스트링이 캐시 키에 포함되면** 같은 파일이라도 **다른 캐시 항목**이 됩니다.
  반대로 쿼리스트링을 캐시 키에서 빼면, `?utm_source=...`처럼 **의미 없는 파라미터가 붙어도 같은 사본**으로 처리됩니다.
- **쿠키·인증 헤더를 캐시 키에 넣으면** 유저마다 캐시가 갈라져 히트율이 0에 가까워집니다.
  그래서 정적 파일 경로에는 **쿠키를 넘기지 않고**, API 경로에는 **캐시를 끄는** 식으로 **경로별로 정책을 나눕니다**(아래 실무 파트).

### 히트율(Cache Hit Ratio)이 곧 돈과 안정성

| 히트율 | 오리진이 받는 요청 | 의미 |
|---:|---:|---|
| 90% | 10% | 나쁘지 않지만 아직 오리진 부하가 큼 |
| 95% | 5% | 일반적인 정적 에셋 목표 |
| 99% | 1% | 대형 패치 파일 — 거의 아무도 오리진에 안 감 |

- 히트율은 CloudFront 콘솔의 지표(지표 **CacheHitRate**)와 로그(액세스 로그의 `x-edge-result-type`)로 봅니다.
- **히트율을 높이는 방법**: 파일을 작게 쪼개지 않기, **쿼리스트링·쿠키를 캐시 키에서 빼기**, TTL을 길게, **해시/버전 파일명** 쓰기.

---

## TTL과 Cache Invalidation — 캐시는 "사본"이라 신선도가 문제다

- 캐시의 사본은 **오리진의 파일을 복사한 것**입니다. 오리진에서 파일을 바꿔도, 엣지가 아직 예전 사본을 들고 있으면 **유저는 예전 파일**을 받습니다.
- 이 "얼마나 들고 있을지"를 정하는 게 **TTL(Time To Live)** 이고, 원하는 시점에 **강제로 버리는 것**이 **캐시 무효화(Invalidation)** 입니다.

### TTL은 어디서 오나 — Cache-Control

- 엣지는 오리진이 보내는 **`Cache-Control` 응답 헤더의 `max-age`** 를 보고 TTL을 정합니다.
  (CloudFront에는 별도로 **Minimum / Default / Maximum TTL** 설정이 있어서, 그 범위 안에서 `max-age`를 따릅니다.
  기본값은 Default **24시간**, Maximum **1년**이고, 오리진이 아무 헤더도 안 주면 Default TTL이 적용됩니다.)

| 응답 헤더 | 뜻 |
|---|---|
| `Cache-Control: public, max-age=31536000, immutable` | 누구나(공용 캐시) **1년** 저장. `immutable` = "내용 절대 안 바뀜" → 브라우저 재검증도 안 함 |
| `Cache-Control: public, max-age=60` | 공용 캐시에 **60초** |
| `Cache-Control: no-cache` | 저장은 할 수 있지만 **쓸 때마다 오리진에 재검증** |
| `Cache-Control: no-store` | **아무 데도 저장 금지** (브라우저·프록시·CDN 모두) |
| `Expires: Wed, 16 Dec 2026 12:00:00 GMT` | 옛날 방식의 만료 시각. `Cache-Control`이 있으면 그쪽이 우선 |

- **Day 6의 DNS TTL과 이름이 같지만 다른 것**입니다. DNS TTL은 "**이름 → IP** 매핑을 얼마나 믿을까", CDN TTL은 "**파일 사본**을 얼마나 들고 있을까"입니다. 둘 다 "오래된 정보를 얼마나 참을까"라는 같은 고민이지만 대상이 다릅니다.

### 자산별 TTL 감각

| 자산 | TTL | 이유 |
|---|---|---|
| **해시·버전이 들어간 패치 파일** (`patch_1.2.3f9a.zip`) | 1년 + `immutable` | 파일명이 바뀌면 새 URL이라 무효화 필요 없음 |
| **런처 최신 버전 매니페스트** (`latest.json`) | 30~60초 | "지금 최신이 뭔지"는 빨리 바뀌어야 함 |
| 공지·이벤트 배너 이미지 | 수 분~수 시간 | 조금 늦어도 서비스에 문제없음 |
| 랭킹·서버 상태(동적) | 캐시 안 함 또는 수 초 | 자주 바뀜 |
| **로그인·결제·인벤토리 API** | **캐시 안 함** (`no-store`) | 유저별·돈·개인정보 — 사본이 나가면 사고 |

- 핵심은 **"비싸고 안 바뀌는 파일은 길게, 작고 자주 바뀌는 파일은 짧게, 유저별 응답은 0"** 입니다.

### Cache Invalidation — "지금 당장 버려라"

- CloudFront에서는 **무효화 요청**으로 특정 경로의 캐시를 버릴 수 있습니다.

```bash
# 특정 파일 하나
aws cloudfront create-invalidation --distribution-id EXXXXXXXXXXXX --paths "/assets/patch_1.2.zip"

# 폴더 전체(와일드카드)
aws cloudfront create-invalidation --distribution-id EXXXXXXXXXXXX --paths "/assets/*"

# 전부 (정말 긴급할 때만)
aws cloudfront create-invalidation --distribution-id EXXXXXXXXXXXX --paths "/*"
```

- **"무효화했으니 즉시 반영"이 아닙니다.** 무효화는 **전 세계 엣지에 전파되는 데 수 초~수 분**이 걸리고, 진행 중인 요청은 예전 사본을 받을 수 있습니다.
- **비용:** 계정당 **월 1,000개 경로까지 무료**, 초과하면 경로당 소액이 과금됩니다(와일드카드 한 줄도 1경로).
- **가장 큰 위험은 폭주(thundering herd)** 입니다. 잘못된 패치를 올려 `/*`로 무효화하면, **모든 엣지의 캐시가 한꺼번에 비어서** 다음 요청들이 전부 오리진으로 몰립니다.
  원래 캐시가 막아 주던 부하가 **무효화 직후 오리진에 그대로 쏟아지는 것**입니다.
- 그래서 **평상시 배포 수단으로 무효화를 쓰면 안 됩니다.** 무효화는 **잘못 올린 파일을 긴급히 내릴 때** 쓰는 비상 버튼입니다.

### 더 나은 방법 — 파일명 버저닝(캐시 버스팅)

- **파일 내용이 바뀌면 파일 이름(URL)도 바꿉니다.** 예: `patch_1.2.zip` → `patch_1.2.3f9a.zip` 또는 `patch_1.2.<내용해시>.zip`.
- 새 파일은 **새 URL**이라 엣지에 캐시가 없고, 첫 요청이 오리진에서 받아간 뒤 다음 유저부터 Hit입니다.
  예전 URL의 캐시는 그냥 만료돼 사라집니다. **무효화도, 전파 대기도, 폭주도 없습니다.**
- 작은 **매니페스트(버전 안내 파일)** 만 TTL을 짧게 두고, 그 안에 **최신 패치 파일 이름**을 적어 둡니다.

```json
// https://cdn.game.example.com/manifest/latest.json  (TTL 30~60초)
{
  "version": "1.2",
  "patch": "https://cdn.game.example.com/assets/patch_1.2.3f9a.zip",
  "sha256": "3f9a…",
  "size": 5368709120
}
```

- 런처는 이 작은 파일만 짧게 확인하고, 큰 파일은 **바뀌지 않는 URL에서 1년 캐시**로 받습니다.
  → **"작은 안내문만 자주 바뀌고, 큰 파일은 절대 안 바뀐다"** 가 CDN 배포의 기본형입니다.

| | **Cache Invalidation (무효화)** | **파일명 버저닝 (기본 권장)** |
|---|---|---|
| 방법 | 기존 URL의 캐시를 강제로 버림 | 내용이 바뀌면 새 파일명(해시)으로 올림 |
| 반영 시간 | 수 초~수 분(전파 대기) | 매니페스트 TTL(수십 초) 뒤 **즉시** |
| 비용 | 월 1,000경로 초과 시 과금 | 없음(저장소만 조금 더 씀) |
| 캐시 효율 | 무효화 직후 **Miss 폭주** | 새 파일만 받고 기존 Hit 유지 |
| 쓰는 곳 | **잘못 올린 파일 긴급 회수** 등 비상시 | **평상시 모든 배포** |

---

## 게임 인프라 실무 — 패치·런처·에셋은 CloudFront + S3 + OAC

- 게임 인프라에서 CDN의 대표 구성은 **CloudFront(엣지) + S3(오리진) + OAC(오리진 비공개 접근)** 입니다.
  여기에 **동적 API 경로**는 같은 도메인 아래 두더라도 **캐시를 끄고 ALB로** 보냅니다.

```text
[게임 런처 · 유저]
   │ HTTPS
   ▼
Route 53 : cdn.game.example.com ──CNAME──▶ dxxxx.cloudfront.net
   │
   ▼
┌──────────────────── CloudFront ──────────────────────────────┐
│ Edge Location (ICN · TYO · LAX …)  — TLS 여기서 종료          │
│   /assets/*  → 캐시 O (TTL 길게)                              │
│   /manifest/*→ 캐시 O (짧게)                                   │
│   /api/*     → 캐시 X → 그대로 오리진으로                       │
└──────┬───────────────────────────────────────┬───────────────┘
       │ assets (Miss일 때만)                   │ api (항상)
       ▼                                       ▼
┌ Origin Shield (리전 1곳) ┐            ┌ ALB ─▶ login / payment / 매칭
│  여러 엣지의 Miss를 합침  │            │  (Day 8: L7 분산)
│  오리진 앞 마지막 캐시    │            └
└──────┬──────────────────┘
       ▼
┌ S3 버킷 (프라이빗) ────────────────────────────┐
│  Block Public Access : ON (4개 모두)            │
│  Bucket policy: cloudfront.amazonaws.com 의      │
│  이 배포(distribution)만 s3:GetObject 허용 (OAC) │
└──────────────────────────────────────────────┘
```

### 경로별 Behavior — 한 도메인, 다른 정책

| 경로 패턴 | 오리진 | 캐시 | TTL·헤더 | 이유 |
|---|---|---|---|---|
| `/assets/*`, `*.zip`, `*.pak` | S3 (OAC) | **O** | `max-age=31536000, immutable` | 큰 정적 파일, 해시 파일명이라 안 바뀜 |
| `/manifest/*.json` | S3 (OAC) | **O** | `max-age=30~60` | 최신 버전 안내 — 빨리 반영돼야 |
| `/api/*` | ALB → 로그인·결제·매칭 | **X** | `Cache-Control: no-store` | 유저별·돈·개인정보, 섞이면 사고 |
| `/dlc/*` (유료·비공개) | S3 (OAC) | **O** + **Signed URL/Cookie** | 길게 | 구매자·테스터만 받게 |

- CloudFront에서는 경로 패턴마다 **Behavior**를 따로 두고, 각각 **캐시 정책(Cache Policy)** 을 붙입니다.
  AWS가 제공하는 관리형 정책으로 `CachingOptimized`(정적 캐시), **`CachingDisabled`**(캐시 끔)가 있어 실수를 줄여 줍니다.
- `/api/*` Behavior는 캐시를 끄는 것에 더해 **Authorization 헤더·쿠키·쿼리스트링을 모두 오리진으로 전달**해야 합니다(관리형 `AllViewer` 등).

### OAC — S3 버킷을 인터넷에서 닫고 CloudFront로만 열기

- **OAC(Origin Access Control)** 는 CloudFront가 S3에 접근할 때 **서명된 요청(SigV4)** 으로 보내고, S3는 **그 CloudFront 배포만** 허용하는 방식입니다.
  예전 방식 **OAI(Origin Access Identity)** 의 후속으로, 지금은 **OAC가 권장**입니다(OAI는 S3의 GET/HEAD만 지원, SSE-KMS 암호화 파일 불가 등 제약).
- 버킷은 **퍼블릭에서 완전히 닫고** (Block Public Access 4개 ON), 버킷 정책으로 **특정 배포만** 허용합니다.

```json
{
  "Effect": "Allow",
  "Principal": { "Service": "cloudfront.amazonaws.com" },
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::game-patch-bucket/assets/*",
  "Condition": {
    "StringEquals": {
      "AWS:SourceArn": "arn:aws:cloudfront::111122223333:distribution/EXXXXXXXXXXXX"
    }
  }
}
```

- 이 구조의 효과: ① S3 URL을 알아도 **직접 다운로드 불가**, ② CloudFront를 통해서만 유통되므로 **캐시·WAF·로그·요금**이 한 곳에서 관리됩니다.
- S3에 **SSE-KMS** 암호화를 쓴다면 버킷 정책에 CloudFront가 키를 복호화할 수 있는 `kms:Decrypt` 허용이 추가로 필요합니다.
- **주의:** S3 **웹사이트 엔드포인트**는 OAC를 지원하지 않습니다. 오리진은 반드시 **S3 REST API 엔드포인트**(예: `game-patch-bucket.s3.ap-northeast-2.amazonaws.com`)로 지정합니다.

### Origin Shield — 엣지와 오리진 사이의 마지막 캐시

- 엣지가 수백 개면 **Miss도 수백 군데에서 동시에** 날 수 있습니다. 퍼블릭하지 않은 큰 파일(예: `latest.json`, 희귀 언어팩)은 Miss가 잦아서 **오리진이 엣지 수만큼 같은 파일을 다시 내보내는** 일이 생깁니다.
- **Origin Shield**는 그 사이에 **리전에 하나 더 둔 캐시 계층**입니다.
  - 모든 엣지의 Miss가 **Origin Shield 한 곳**에 모이고, 여기서 한 번만 오리진에 요청합니다. → **오리진 요청 수가 크게 줄어듦**
  - 여러 엣지에서 동시에 들어온 같은 요청을 **하나로 합쳐 주는(request collapsing)** 범위가 전 세계로 넓어짐 → 패치 직후 **thundering herd 완화**
  - 선정한 리전이 오리진에 가장 가깝거나 백본상 유리하면 **전체 지연도 줄어듦**
- 설정은 배포당 **리전 1곳**을 고르고 켜는 식이며, 켜면 **요청당 추가 요금**이 붙습니다.
  "오리진이 자주 긁히는 큰 배포"에 쓰면 비용 대비 효과가 큽니다.

### DDoS 1차 흡수 — 공격이 오리진에 닿지 않게

| 계층 | 공격 예 | CDN 앞단에서 어떻게 막나 |
|---|---|---|
| L3/L4 (대역폭 고갈) | SYN flood, UDP 증폭 | 엣지에서 대용량 트래픽을 **흡수·차단**. 오리진 IP는 드러나지 않음 |
| L7 (HTTP 요청 폭주) | 특정 URL에 요청 몰아치기 | **WAF**의 **속도 기반 규칙(rate-based rule)** 으로 IP·요청 수 제한, 봇 차단 |
| 핫링크(무단 유통) | 다른 사이트가 우리 URL을 퍼감 | **Signed URL/Cookie**·Referer 검사·WAF 규칙 |
| 캐시 우회 공격 | `?rand=1`을 붙여 매번 Miss 유도 | 쿼리스트링을 **캐시 키에서 제외**하거나 WAF로 차단 |
| 비용 공격(이코노믹 DoS) | 요청을 끝없이 보내 **CDN 요금**을 키움 | WAF·rate limit·Shield Advanced, 비정상 급증 알림 |

- **AWS Shield Standard**는 모든 AWS 계정에 **추가 요금 없이 자동 포함**되어 L3/L4 DDoS를 방어합니다(CloudFront·Route 53·ALB에 적용). L7은 **AWS WAF**를 함께 붙이는 게 보통입니다.
- CDN을 쓰면 **오리진의 IP가 밖에 안 드러나는 것** 자체가 큰 방어입니다. 오리진 SG 인바운드는 **CloudFront의 IP 대역(또는 CloudFront VPC 오리진/ALB 보안 그룹)** 에서만 받도록 좁힙니다.
  (오리진이 ALB라면 **ALB Security Group을 CloudFront의 `com.amazonaws.global.cloudfront.origin-facing` 관리형 접두사 목록**만 허용하는 방식이 깔끔합니다.)

### 동적 API(로그인·결제)는 캐싱 금지 — 헤더로 못 박는다

- **유저마다 응답이 다른 API**가 캐시에 걸리면, **A 유저의 로그인 토큰·잔액·인벤토리가 B 유저에게** 돌아가는 최악의 사고가 됩니다.
- 그래서 API 응답에는 **"이건 절대 저장하지 마라"** 를 **서버가 직접** 헤더로 말하고, **CDN 쪽에서도 캐시를 끕니다(이중 방어)**.

| 헤더 | 뜻 | 어디에 쓸까 |
|---|---|---|
| **`Cache-Control: no-store`** | **어떤 캐시에도 저장하지 마라** | 로그인 토큰, 결제, 세션, 개인정보 응답 |
| `Cache-Control: private, no-cache` | 공용 캐시는 쓰지 말고, 쓸 때마다 재검증 | 유저별 마이페이지 |
| `Cache-Control: no-store` + `Pragma: no-cache` | 아주 오래된 프록시까지 고려 | 옛 계층이 끼어 있는 환경 |
| `Set-Cookie`가 있는 응답 | 기본적으로 공용 캐시하면 안 됨 | 로그인 응답 등 |

- CloudFront에서 API Behavior에 **캐시 정책 `CachingDisabled`** 를 붙이면, `Cache-Control`을 깜빡해도 CDN이 응답을 저장하지 않습니다.
- 반대로 **결제 완료 페이지**처럼 헤더가 빠지기 쉬운 경로는 **체크리스트로 점검**합니다: "이 응답에 `no-store`가 붙었나?"
- **CDN을 거치는 동적 API의 장점은 "캐싱"이 아니라 "가속"** 입니다. 유저→엣지는 가깝고, 엣지→오리진은 **AWS 백본**을 타서 우회 경로보다 빠르고 안정적입니다.

### 알아 두면 좋은 두 가지 — Signed URL과 Range 요청

- **Signed URL / Signed Cookie** — 비공개 에셋(클로즈드 베타, 사전 예약 구매자, 유료 DLC)을 **CloudFront가 발급한 서명**으로만 받게 합니다.
  서명에는 **만료 시각·IP·경로**를 묶을 수 있어서, 링크가 퍼져도 시간·조건이 지나면 무효입니다. S3 원본 URL은 비공개라 직접 접근은 막힙니다.
- **Range 요청** — 5GB 패치를 3GB까지 받다가 끊겼을 때, 처음부터 다시 받지 않고 **이어받기** 하려면 `Range` 요청이 필요합니다.
  CloudFront와 S3는 **`Range: bytes=3145728000-`** 요청을 지원하고 **`206 Partial Content`** 로 응답합니다. 런처가 이어받기를 구현해 두면 패치 날 재시도 트래픽이 크게 줄어듭니다.
  (작은 조각으로 나눠 병렬 다운로드하는 런처라면 **조각 수만큼 요청 수가 늘어** CDN 요청 요금도 고려해야 합니다.)

---

## 직접 확인해 볼 만한 명령 — curl로 `X-Cache` · `Age` · `Cache-Control` 읽기

- 아래는 직접 운영 중인 CDN(또는 아무 CloudFront 배포)에 대해 **터미널에서 헤더를 읽어 보는 연습**입니다. (값은 예시)

```bash
# 1) 도메인이 CDN을 가리키는지 — Day 6 DNS와 연결
dig +short cdn.example.com
# d111111abcdef8.cloudfront.net.

# 2) 첫 요청: HEAD(-I) 대신 GET으로 헤더만 보기 (-D - : 헤더를 stdout, -o /dev/null : 본문 버림)
curl -s -D - -o /dev/null https://cdn.example.com/assets/patch_1.2.zip
```

```text
HTTP/2 200
content-type: application/zip
content-length: 5368709120
cache-control: public, max-age=31536000, immutable
x-amz-cf-pop: ICN50-P1
x-amz-cf-id: 9Q0vX8…==
age: 0
x-cache: Miss from cloudfront
via: 1.1 0123456789abcdef.cloudfront.net (CloudFront)
```

```bash
# 3) 바로 한 번 더 요청 → 이번엔 Hit이어야 함
curl -s -D - -o /dev/null https://cdn.example.com/assets/patch_1.2.zip | grep -iE 'HTTP/|x-cache|age|x-amz-cf-pop|cache-control'
```

```text
HTTP/2 200
cache-control: public, max-age=31536000, immutable
x-amz-cf-pop: ICN50-P1
age: 42
x-cache: Hit from cloudfront
```

```bash
# 4) 이어받기(Range) 요청 확인 — 206 Partial Content가 오면 OK
curl -s -D - -o /dev/null -r 0-1048575 https://cdn.example.com/assets/patch_1.2.zip | head -5
# HTTP/2 206
# content-range: bytes 0-1048575/5368709120

# 5) API 경로는 캐시가 꺼져 있는지 확인 (GET 가능한 헬스 체크 등으로)
curl -s -D - -o /dev/null https://cdn.example.com/api/health | grep -iE 'HTTP/|cache-control|x-cache'

# 6) 무효화 상태 보기 (실행이 아니라 조회)
aws cloudfront list-invalidations --distribution-id EXXXXXXXXXXXX
```

| 헤더 | 읽는 법 |
|---|---|
| **`x-cache`** | `Hit from cloudfront` = 엣지 캐시에서 응답 / `Miss from cloudfront` = 오리진에서 받아옴 / `RefreshHit` = 만료 후 재검증 / `Error` = 오리진 오류 |
| **`age`** | 이 사본이 엣지에 저장된 뒤 **지난 초**. TTL이 31,536,000초라면 **남은 시간 = 31,536,000 − age** |
| **`x-amz-cf-pop`** | 응답한 엣지 거점 코드. `ICN` = 서울. VPN을 켜고 다른 지역으로 나가면 코드가 바뀜 |
| **`cache-control`** | 오리진이 정한 **TTL·공개 범위**. 여기가 `no-store`면 캐시 금지, `max-age=…`면 그 초만큼 |
| **`via`** | `…cloudfront.net (CloudFront)` — CDN을 거쳤다는 표시 |
| **`x-amz-cf-id`** | 요청 추적 ID. AWS 지원 문의나 로그 검색에 씀 |

- **`curl -I`(HEAD)만 쓰지 말고 GET으로 확인하세요.** HEAD는 본문이 없어서 캐시 동작이 GET과 다르게 보일 수 있습니다.
  `curl -s -D - -o /dev/null` 이 **응답 헤더를 보면서 본문만 버리는** 가장 깔끔한 방법입니다.
- **같은 파일을 두 번 요청**해서 `Miss → Hit`가 되는지, **`age`가 늘어나는지**, **TTL이 지난 뒤 다시 요청**하면 `RefreshHit`(또는 `Miss`)가 되는지 보면 TTL을 몸으로 이해할 수 있습니다.
- 로컬에서 이 헤더들을 **직접 만들어 보고 싶다면**, 아무 정적 웹서버(Nginx 등)에 `add_header Cache-Control "public, max-age=60";`를 넣어 응답 헤더를 바꿔 가며 `curl -D -`로 확인하는 것만으로도 절반은 익힙니다.

---

## 헷갈리기 쉬운 구분 — CDN · ALB · DNS TTL · 브라우저 캐시

| | **CDN (CloudFront)** | **ALB (Day 8)** | **DNS (Day 6)** | **브라우저 캐시** |
|---|---|---|---|---|
| 어디에 있나 | 유저 가까운 **엣지** | 내 VPC 앞단 | 이름 해석 서버 | **유저 기기 안** |
| 무엇을 하나 | 응답 **사본을 대신 제공** | 요청을 **서버 여러 대에 분배** | 도메인 → IP | 응답 사본을 **기기에 저장** |
| 캐시 여부 | **O** (정적) / 경로별 | **X** (캐시 없음) | 이름 매핑만 | **O** |
| TTL의 뜻 | 엣지가 사본을 들고 있는 시간 | 없음 | 그 IP를 얼마나 믿을지 | 브라우저가 사본을 들고 있는 시간 |
| 지연을 줄이는 원리 | **거리**를 줄임 | **부하**를 나눔 | 조회를 생략 | **요청 자체를 안 보냄** |
| 몇 번째 요청이 빠른가 | 엣지 Hit부터 | 항상 같음 | 두 번째 조회부터 | 사본 있으면 항상 |

- 하나의 요청이 **브라우저 캐시 → (없으면) CDN 엣지 → (없으면) 오리진(ALB 뒤 서버)** 순서로 내려간다고 기억하면 됩니다.
  그래서 **`Cache-Control` 헤더 하나가 브라우저와 CDN 양쪽의 TTL을 동시에 정합니다**.

---

## 확인 문제

> **Q. 패치 파일을 올린 뒤 내용을 살짝 고치면서 `patch_1.2.zip`이라는 같은 이름을 계속 덮어쓰고, 매번 CloudFront `/*` 무효화를 걸고 있다. 이 방법은 괜찮을까? → X**
> ① 같은 URL을 덮어쓰면 엣지에는 **예전 사본**이 남아 있어서, 무효화가 전 세계에 전파되기 전까지 유저가 **예전 파일**을 받습니다.
> ② `/*` 무효화는 **모든 엣지의 캐시를 한꺼번에 비워서**, 직후 요청이 **전부 오리진으로 몰립니다**(thundering herd) — 패치 날 가장 피해야 할 상황입니다.
> ③ 무효화는 월 1,000경로 이후 과금도 붙습니다.
> 올바른 방법은 **파일명에 버전·해시를 붙여 새 URL로 올리고**(`patch_1.2.3f9a.zip`), **작은 `manifest/latest.json`만 TTL 30~60초**로 두는 것입니다.
> 큰 파일은 `Cache-Control: public, max-age=31536000, immutable`로 **1년 캐시**해 두고, 무효화는 **잘못 올린 파일을 긴급히 내릴 때만** 씁니다.
> 참고로 ① **로그인·결제 같은 동적 API**는 절대 캐싱하지 말고 **`Cache-Control: no-store`** 와 CloudFront **`CachingDisabled`** 로 이중 차단합니다.
> ② 오리진 S3는 **퍼블릭 차단 + OAC**로 CloudFront만 접근하게 하고, 엣지에서 **DDoS·핫링크를 1차로 흡수**합니다.
> ③ 실시간 게임 세션(UDP)은 CDN이 아니라 **NLB·게임 서버**가 담당합니다.

## 오늘의 3줄 정리

1. 오리진 한 대로 패치를 직접 배포하면 **대역폭 폭주·레이턴시·SPOF·DDoS 표적**이 한꺼번에 옵니다.
   **CDN**은 전 세계 **엣지(Edge Location)** 에 사본을 두고, 유저는 **가장 가까운 엣지에서 Hit면 바로** 받으며
   오리진은 **Miss된 것만** 처리합니다(히트율 95% → 오리진 부하 1/20).
2. 캐시는 사본이라 **신선도**가 핵심입니다. **TTL(`Cache-Control: max-age`)** 로 사본 수명을 정하고,
   평상시에는 **파일명 버저닝(해시 URL) + 짧은 TTL의 매니페스트**로 배포하며, **Invalidation(무효화)** 은
   전파 지연·과금·**Miss 폭주**가 있어 **긴급용**으로만 씁니다.
3. 게임 인프라에서는 **CloudFront + S3 + OAC**(버킷 비공개, CloudFront만 접근)에 **Origin Shield**로 오리진 Miss를 합치고,
   **WAF·Shield로 DDoS를 엣지에서 1차 흡수**합니다. **로그인·결제 등 동적 API는 `Cache-Control: no-store`로 캐싱 금지**,
   비공개 에셋은 **Signed URL/Cookie**, 큰 패치는 **Range 이어받기**를 씁니다.

---

## 다음에 이어서 볼 것

- **CloudFront 핸즈온** — S3(퍼블릭 차단) + OAC 배포를 직접 만들고, `curl -D -`로 `Miss → Hit`, `age`, `x-amz-cf-pop` 확인하기
- **Cache Policy 실전** — `CachingOptimized` vs `CachingDisabled`, 캐시 키에서 쿼리스트링·쿠키 빼기, `Vary` 헤더
- **HTTP 캐싱 자세히** — `ETag` / `If-None-Match` / `304 Not Modified` 재검증 흐름, `stale-while-revalidate`
- **Signed URL / Signed Cookie** — 만료·IP 제한, CloudFront 키 그룹 운영
- **AWS WAF** — 속도 기반 규칙, 관리형 규칙 그룹, 봇 컨트롤
- **멀티 CDN·장애 조치** — Route 53 헬스 체크 기반 장애 조치, 멀티 오리진(Origin Group)
- **다른 CDN** — Cloudflare, Akamai, Fastly의 특징 비교(Anycast·엣지 컴퓨트)
- **AWS 서비스 핸즈온(`04-aws/`)** — Day 10 VPC 3계층 + Day 8 ALB + 오늘의 CloudFront를 한 그림으로 연결
- 그 밖에 아직 안 본 주제: **DHCP**, **스토리지(S3 스토리지 클래스·라이프사이클)**, **모니터링(CloudWatch 지표·알람)**

---

## 내가 이해한 비유

> **여기는 내가 직접 채우는 칸입니다.** 오늘 배운 CDN · 엣지 캐싱 · TTL · 파일명 버저닝을 **내 말로** 비유해 적어 보세요.
>
> - CDN을 **오리진과 유저 사이의 ______** 에 빗대어 써 보세요. ("오리진은 ______이고, 엣지는 ______")
> - Cache Hit / Miss를 **"______가 있으면 바로, 없으면 ______"** 형태로 써 보세요.
> - TTL과 Invalidation을 **"유통기한"** 과 **"______"** 로 비교해 보세요.
> - 파일명 버저닝이 무효화보다 나은 이유를 **한 줄**로 적어 보세요.
> - 로그인·결제 API에 `no-store`를 붙이는 이유를 **내 말로 한 줄**로 적어 두면 면접에서 그대로 쓸 수 있습니다.
>
> _(아직 비어 있음 — 직접 작성)_
