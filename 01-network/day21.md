# Day 21 · SSL/TLS 인증서 · CA(인증기관) · 체인과 Let's Encrypt 자동 갱신 (PKI · 만료 장애) (2026-12-25)

**한 줄 요약:** TLS **인증서(X.509)** 는 "서버 공개키 + 도메인(SAN) + 유효기간 + 발급 CA의 서명"을 담은 **신분증**이고, 이 신분증을 믿을 수 있는 이유는 **클라이언트가 미리 신뢰하는 Root CA → Intermediate CA → Leaf(서버 인증서)** 로 이어지는 **서명의 사슬(체인)** 을 검증할 수 있기 때문입니다(Day 20의 전자서명이 그대로 재료).
무료 **Let's Encrypt**는 **ACME 프로토콜**(HTTP-01 / DNS-01)로 도메인 소유를 증명해 **90일 인증서**를 내주고 **`certbot`이 자동 갱신**, **AWS ACM**은 ALB·CloudFront에 붙여 쓰는 **198일 인증서를 만료 45일 전에 자동 갱신**(2026년 기준)합니다.
실무에서 인증서 장애는 거의 네 가지 — **만료 · 중간 인증서 누락 · 도메인 불일치 · 사설/자체서명 신뢰 실패** — 이고, 그래서 **만료 30/14/7일 알람 + 자동 갱신 + `fullchain.pem`** 이 기본기입니다.

---

## 문제 — "어제까지 되던 로그인이 오늘 아침 전부 거부돼요"

- 같은 아침, 네 팀에서 네 가지 인증서 신고가 들어왔습니다.

```text
[결제 API]   "브라우저에서 '연결이 비공개로 설정되어 있지 않습니다' — NET::ERR_CERT_DATE_INVALID가 뜨고 결제 페이지가 안 열려요."
[게임 클라이언트] "PC 브라우저는 접속되는데 게임 클라이언트·curl만 'unable to verify the first certificate'로 실패해요."
[신규 서버]   "pay.game.example.com 서브도메인을 새로 열었는데 'ERR_CERT_COMMON_NAME_INVALID'라며 접속이 막혀요."
[테스트 서버] "개발 서버 https://test.game.internal 에 자체서명 경고가 떠서, 클라이언트에서 인증서 검증을 꺼 두었어요."
```

- 겉으로는 다 "HTTPS가 안 돼요"지만 원인은 갈립니다.
  - **만료** → 인증서 `notAfter`가 지났거나 자동 갱신·reload가 실패 → **재발급·교체 + 만료 알람**.
  - **중간 인증서 누락** → 서버가 Leaf만 보내고 Intermediate를 빼먹음(`cert.pem` 대신 `fullchain.pem`을 써야 함) → **체인 불완전**.
  - **도메인 불일치** → 인증서 SAN에 그 호스트 이름이 없음(신규 서브도메인·SNI 기본 인증서·IP로 접속) → **SAN 확인·재발급**.
  - **사설/자체서명** → 클라이언트의 신뢰 저장소에 그 CA가 없음 → **공인 CA 인증서로 교체**(검증 끄기는 해답이 아님).

| 증상 (브라우저/클라이언트) | 먼저 하는 확인 | 원인 감각 |
|---|---|---|
| `ERR_CERT_DATE_INVALID` · `certificate has expired` | `notAfter`(만료일), 서버 시계, ACM·certbot 갱신 로그 | **만료**(또는 `notBefore` 미래·클라이언트 시계 오류) → 재발급·자동 갱신 |
| `unable to verify the first certificate` (OpenSSL 21) | `openssl s_client -showcerts`로 **서버가 보낸 체인 길이** 확인 | **중간 인증서 누락** → `fullchain.pem`·체인 포함 배포 |
| `ERR_CERT_COMMON_NAME_INVALID` · `no alternative certificate subject name matches` | `-ext subjectAltName`로 **SAN 목록**과 접속 호스트 비교, SNI | **도메인 불일치** → SAN 추가 재발급 / 와일드카드 커버 범위 / ALB SNI |
| `ERR_CERT_AUTHORITY_INVALID` · `self-signed certificate` · `unable to get local issuer certificate` (20) | Issuer가 누구인지, 클라이언트 신뢰 저장소에 그 루트가 있는지 | **사설 CA·자체서명** → 공인 CA 인증서, 내부용이면 기기에 사설 루트 등록 |
| `ERR_CERT_REVOKED` · `certificate revoked` | CRL/OCSP, 최근 키 유출·오발급 여부 | **폐기된 인증서** → 새 인증서로 교체 |
| `ERR_SSL_VERSION_OR_CIPHER_MISMATCH` · `ERR_SSL_PROTOCOL_ERROR` | 리스너에 인증서가 붙었는지, TLS 정책·버전, SNI | **핸드셰이크 실패**(인증서 문제 이전 단계) |

- 오늘의 목표는 **"인증서 안에 무엇이 들어 있고(X.509), 누가 어떻게 서명했길래 믿는지(CA 체인·PKI), 무료 인증서는 어떻게 사람 손 없이 90일마다 갈아 끼우는지(ACME·Let's Encrypt·ACM), 그리고 만료·누락·불일치·자체서명 장애를 어디서 어떻게 잡는지"** 를 설명할 수 있게 되는 것입니다.

---

## PKI란 — 인증서를 발급·검증·폐기하는 신뢰 시스템

- **PKI(Public Key Infrastructure, 공개키 기반 구조)** 는 "**이 공개키가 정말 이 도메인(또는 이 조직)의 것**"이라고 제3자가 보증해 주는 시스템입니다. Day 20에서 비대칭키의 약점은 "**이 공개키가 진짜 그 서버 것인가?**"였는데, 그 답이 **인증서 + CA의 전자서명**입니다.
- 구성 요소

| 요소 | 하는 일 |
|---|---|
| **CA (Certification Authority, 인증기관)** | 도메인·조직을 확인하고 **인증서에 자기 개인키로 서명**해 발급. 폐기(CRL)도 발행 |
| **RA (Registration Authority)** | 신원·도메인 소유 검증을 대행. 요즘 DV(도메인 검증) CA는 검증까지 자동(ACME) |
| **Root Store (신뢰 저장소 / Trust Anchor)** | 브라우저·OS·런타임이 **미리 믿기로 약속한 Root CA 목록**. 검증의 출발점 |
| **인증서 저장소 · CRL** | 발급·폐기 기록. 인증서의 CDP URL로 CRL을 찾음 |
| **CT (Certificate Transparency)** | 공개 인증서가 모두 기록되는 공개 로그. 오발급을 발견·감사. SCT로 증빙 |
| **ACME** | 인증서 발급·갱신을 **자동화하는 프로토콜**(Let's Encrypt 등) |

### DV · OV · EV — "검증 수준"이지 "암호화 강도"가 아니다

| 종류 | 무엇을 확인 | 누가 발급 | 인증서에 남는 것 |
|---|---|---|---|
| **DV (Domain Validation)** | **도메인 통제권**만 (HTTP-01·DNS-01 등) | Let's Encrypt, AWS ACM, 대부분의 무료·저가 CA | 도메인만. **대부분의 웹·게임 서비스가 이것** |
| **OV (Organization Validation)** | 조직의 실존(사업자·법인 정보)까지 | 상용 CA | Subject에 **O(조직명)** |
| **EV (Extended Validation)** | 엄격한 심사(법인 실체·권한) | 상용 CA | EV 정책 OID. **브라우저 주소창의 회사명 표시는 2019년 이후 폐지** |

- **중요:** DV·OV·EV 모두 **암호화 알고리즘과 키 길이는 같을 수 있습니다.** "EV라서 더 강하게 암호화된다"는 틀린 말이고, 차이는 **누구를 얼마나 검증했나(신뢰 수준)** 와 **보증·지원·수명**입니다. 오늘 확인 문제의 핵심입니다.
- 인증서에 박히는 정책 번호: DV `2.23.140.1.2.1`, OV `2.23.140.1.2.2`, EV `2.23.140.1.2.3` (CA/Browser Forum OID).

---

## 인증서(X.509) 들여다보기 — 한 장에 무엇이 들어 있나

- TLS 서버 인증서는 **X.509 v3** 표준을 따릅니다. `openssl x509 -text`로 열어 보면 대략 이렇게 생겼습니다(예: Let's Encrypt 90일 ECDSA 인증서).

```text
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number: 05:8a:3f:...                 ← CA가 겹치지 않게 붙이는 번호 (CRL의 등록번호)
        Signature Algorithm: ecdsa-with-SHA384      ← 어떤 알고리즘으로 서명했나
        Issuer: CN=YE1, O=Let's Encrypt, C=US       ← 나를 서명해 준 상위 CA
        Validity
            Not Before: Dec 25 00:00:00 2026 GMT
            Not After : Mar 24 23:59:59 2027 GMT    ← 90일 뒤 만료
        Subject: CN=api.game.example.com             ← 사람이 읽는 이름 (표시용)
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey (prime256v1)
                04:6b:...                           ← 서버 공개키 (개인키는 서버에만)
        X509v3 extensions:
            X509v3 Subject Alternative Name:        ★ 호스트 검증은 여기(SAN)를 본다
                DNS:api.game.example.com, DNS:admin.game.example.com
            X509v3 Basic Constraints: critical
                CA:FALSE                            ← 서버 인증서는 CA가 아니다
            X509v3 Key Usage: critical
                Digital Signature                   ← ECDSA 키는 핸드셰이크 '서명' 용도
            X509v3 Extended Key Usage:
                TLS Web Server Authentication       ← '서버 인증서'라는 용도 표시
            X509v3 Authority Key Identifier:        ← 나를 서명한 중간 CA의 키 식별자
                1D:...
            X509v3 Subject Key Identifier: 6F:...   ← 내 공개키 식별자
            X509v3 CRL Distribution Points:
                URI:http://ye1.c.lencr.org/17.crl   ← 폐기 목록(CRL)을 받는 곳
            X509v3 Certificate Policies:
                Policy: 2.23.140.1.2.1              ← DV(도메인 검증) 정책
    Signature Algorithm: ecdsa-with-SHA384
        30:45:02:21:00:...                          ← Issuer(YE1)의 개인키로 만든 서명
```

### X.509 핵심 필드 — 이 필드가 장애 메시지와 1:1로 연결된다

| 필드 | 뜻 | 장애에서 하는 일 |
|---|---|---|
| **Version / Serial Number** | v3 표준, CA 고유 일련번호 | 폐기(CRL) 확인은 **일련번호**로 한다 |
| **Signature Algorithm** | 발급 CA가 서명한 알고리즘(ecdsa-with-SHA384, sha256WithRSA…) | 약한 알고리즘(SHA-1) 인증서는 거부 |
| **Issuer** | 발급한 CA(예: `CN=YE1, O=Let's Encrypt, C=US`) | **체인**의 위쪽을 찾는 열쇠 |
| **Validity (notBefore / notAfter)** | 유효기간 | 지나면 `ERR_CERT_DATE_INVALID` / `certificate has expired` |
| **Subject** | 인증서 주인의 이름(DN). 보통 `CN=도메인` | **표시용.** 호스트 검증에 쓰지 않는다(SAN 참고) |
| **Subject Public Key Info** | 공개키 알고리즘 + 공개키 | TLS 키 합의·서명 검증에 쓰는 재료(Day 20) |
| **Extensions: Subject Alternative Name (SAN)** | **이 인증서가 유효한 이름 목록** — `DNS:api.game.example.com`, `DNS:*.game.example.com`, `IP:...` | 브라우저·클라이언트가 **실제로 확인하는 곳**. 없으면 `ERR_CERT_COMMON_NAME_INVALID` |
| **Basic Constraints** | `CA:TRUE/FALSE`, `pathlen` | 서버 인증서는 `CA:FALSE`, 중간 CA는 `CA:TRUE` — 아니면 체인 거부 |
| **Key Usage / Extended Key Usage (EKU)** | 용도 제한. 서버 인증서는 `serverAuth`(TLS Web Server Authentication) | 클라이언트 인증서(`clientAuth`)와 구분. 용도가 틀리면 거부 |
| **SKI / AKI** | 주체·발급자 키 식별자 | Leaf ↔ Intermediate ↔ Root를 **짝지어** 체인을 만드는 연결고리 |
| **CRL Distribution Points (CDP)** | CRL 파일 주소 | 폐기 확인 |
| **Authority Information Access (AIA)** | 발급 CA 인증서(`caIssuers`)·OCSP URL | **중간 인증서가 빠졌을 때 브라우저가 직접 받아오는 주소** |
| **Certificate Policies** | DV/OV/EV 정책 OID·CPS | 검증 수준 감별 |
| **SCT (Signed Certificate Timestamp)** | CT 로그에 기록됐다는 증명(내장 또는 TLS 확장으로 전달) | Chrome은 공개 신뢰 인증서에 CT를 요구 |
| **Signature** | 위 내용 전체(TBS)에 대한 Issuer의 전자서명 | **Day 20의 전자서명**: CA 공개키로 검증 |

### CN vs SAN — "이름은 있는데 왜 도메인 불일치?"

- **옛날에는 CN(Common Name)에 도메인을 적었지만, 지금 브라우저는 CN을 호스트 검증에 쓰지 않습니다.** Chrome은 2017년부터 **SAN(Subject Alternative Name)만** 봅니다.
- 호스트 이름이 하나면 `CN`과 `SAN`이 같게 들어가지만, 여러 도메인을 한 인증서로 쓰면 **SAN 목록에 전부** 들어가야 합니다. `example.com`과 `www.example.com`을 쓰면서 SAN에 `example.com`만 있으면 `www` 접속은 **도메인 불일치**입니다.
- 그래서 오류 메시지 이름이 `ERR_CERT_COMMON_NAME_INVALID`인데 실제로는 "**CN이 아니라 SAN에 그 이름이 없다**"는 뜻입니다. (이름이 오래돼서 남은 이름)

---

## CA 신뢰 체인 — Root CA → Intermediate CA → Leaf

- 인증서 한 장은 혼자서 자기가 진짜라고 주장할 수 없습니다. **서명의 사슬**로 신뢰를 전달합니다.

```text
[ 클라이언트의 신뢰 저장소 (Trust Store) — OS·브라우저·런타임에 미리 설치 ]
   Root CA  (예: ISRG Root X1)  ─ 자체서명 · 개인키는 오프라인 HSM 보관
        │  Root의 개인키로 서명
        ▼
   Intermediate CA  (예: Let's Encrypt R12 / YE1 등)  ─ 온라인 HSM, 매일 수만 장 서명
        │  Intermediate의 개인키로 서명
        ▼
   Leaf 서버 인증서  (api.game.example.com)  ─ 서버 공개키 + SAN + 유효기간 + CA 서명
        │  여기서부터는 Day 20 하이브리드: ECDHE 세션키 합의 → AES-GCM 데이터 암호화
        ▼
   실제 HTTPS 통신
```

### 왜 중간 CA(Intermediate)를 끼워 두나

- **Root CA 개인키는 최고의 비밀**입니다. 이게 털리면 세상 모든 브라우저가 그 CA를 불신하게 됩니다. 그래서 Root는 **오프라인(HSM·에어갭)** 에 두고, 평소 서명은 **Intermediate CA**가 대신합니다.
- Intermediate는 **교체·폐기**가 가능합니다. 문제가 생기면 Intermediate만 폐기하고 새 것을 발급하면 되고, Root는 그대로입니다. 수명도 Intermediate는 몇 년, Leaf는 **90일~198일**(점점 짧아짐)로 짧게 갑니다.
- **교차 서명(Cross-sign)**: 새 Root가 오래된 기기 신뢰 저장소에 아직 없을 때, 옛 Root로 새 Root/Intermediate를 한 번 더 서명해 호환성을 넓힙니다. Let's Encrypt가 ISRG Root X1을 DST Root CA X3로 교차 서명해 쓰다가 DST 만료(2021-09-30)로 구형 Android 7.1 이하가 끊긴 사건이 대표적입니다.
- **Let's Encrypt의 실제 체인(2026년)**: Root `ISRG Root X1`(RSA 4096) · `ISRG Root X2`(ECDSA P-384) 아래 **활성 중간 CA YE1/YE2(ECDSA)·YR1/YR2(RSA)** 가 발급을 맡고, 2024~2025년에 쓰던 R10/R11·E5/E6 → R12/R13·E7/E8 세대는 은퇴했습니다. **중간 CA도 몇 해마다 이름과 키가 바뀝니다** — 코드에 특정 중간 CA를 고정(pinning)하면 그날 끊깁니다.

### 클라이언트는 체인을 어떻게 검증하나 (6단계)

1. **체인 서명**: Leaf의 Signature를 Intermediate 공개키로 검증 → Intermediate의 Signature를 Root 공개키(신뢰 저장소)로 검증. 각 CA 인증서가 `CA:TRUE`·`keyCertSign`인지도 본다.
2. **유효기간**: Leaf·Intermediate **각각** `notBefore ≤ 지금 ≤ notAfter`. 중간 CA 하나가 만료돼도 전체가 실패한다.
3. **호스트 이름**: 접속한 이름(SNI·URL)이 Leaf의 **SAN**과 일치하는가. 와일드카드는 한 라벨만 덮는다.
4. **용도**: EKU에 `serverAuth`가 있는가(서버 인증서냐).
5. **폐기 여부**: CRL·OCSP로 폐기되지 않았나(브라우저는 soft-fail·자체 목록을 섞음 — 아래 절).
6. **(공개 인증서)** CT 로그 기록(SCT) — Chrome 정책.

- **서버가 보내는 것**: Leaf + Intermediate(**fullchain**). Root는 보내지 않습니다 — 클라이언트가 이미 저장소에 갖고 있으니까요. 브라우저는 AIA(`caIssuers`)로 빠진 중간 인증서를 대신 받아오는 기능이 있지만, **curl·Java·Node·모바일 SDK는 대개 그 기능이 없습니다.** 그래서 "브라우저는 되는데 게임 클라이언트만 안 된다"가 자주 납니다.
- **누가 무엇을 신뢰하나 — 저장소가 다르면 결과도 다르다**

| 환경 | 신뢰 저장소 | 비고 |
|---|---|---|
| Chrome / Edge | Windows·macOS는 OS 저장소 + Chrome Root Store 정책 | Chrome 자체 루트 프로그램으로 정책 관리 |
| Firefox | **자체 NSS 저장소** | OS와 별개 — "파이어폭스에서만 경고"가 가능 |
| Safari / iOS | Apple 저장소 | 앱은 ATS, 사용자가 설치한 CA는 별도 신뢰 설정 필요 |
| Android | 시스템 저장소(`/system/etc/security/cacerts`) | **Android 7+ 앱은 기본적으로 사용자 설치 CA를 신뢰하지 않음** (앱의 `networkSecurityConfig` 필요) |
| Linux `curl`·OpenSSL | `/etc/ssl/certs/ca-certificates.crt` (Debian 계열) 등 | `ca-certificates` 패키지로 갱신 |
| Python `requests` | `certifi` 번들 | pip 패키지에 들어 있는 별도 목록 |
| Java / Android JVM | `$JAVA_HOME/lib/security/cacerts` | `keytool -list -cacerts` |
| 게임 클라이언트(Unity/Unreal/SDK) | OS 저장소 또는 **자체 번들** | SDK마다 다름 · AIA 미지원이 흔함 · 번들이 오래될 수 있음 |

---

## 인증서 장애 4대 패턴 — 에러 코드로 원인 좁히기

### 1) 만료 — `ERR_CERT_DATE_INVALID` · `certificate has expired`

- `notAfter`가 지났습니다. 서버도 네트워크도 정상인데 **HTTPS만 전부 거부**됩니다. 가장 흔하고, 가장 부끄러운 장애입니다.
- 같은 에러가 나는 경우가 더 있습니다: **`notBefore`가 미래**(방금 발급한 인증서인데 서버·클라이언트 **시계가 틀림**), 또는 **클라이언트 PC 날짜 오류**. 서버 시계(`timedatectl`)와 클라이언트 시계를 함께 봅니다.
- 흔한 원인: **자동 갱신 실패**(DNS 검증 레코드 삭제·계정 문제), **갱신은 됐는데 reload 누락** — 프로세스가 메모리에 **옛 인증서를 물고 있음**, ACM 인증서가 어느 리소스에도 연결돼 있지 않음(in use 아님), **imported 인증서는 ACM이 자동 갱신하지 않음**.
- OpenSSL: `verify error:num=10:certificate has expired` / `certificate is not yet valid`(9). curl: `SSL certificate problem: certificate has expired`.

### 2) 중간 인증서 누락 — `unable to verify the first certificate`

- 서버가 **Leaf만 보내고 Intermediate를 안 보내서** 클라이언트가 체인을 Root까지 못 잇습니다. OpenSSL `verify error 21: unable to verify the first certificate`. Java는 `unable to find valid certification path to requested target`, Node.js는 `UNABLE_TO_VERIFY_LEAF_SIGNATURE`.
- **가장 흔한 원인: Nginx 설정에 `cert.pem`(Leaf만)을 넣은 것.** Let's Encrypt는 `/etc/letsencrypt/live/<도메인>/` 에 `cert.pem`(Leaf) · `chain.pem`(중간) · **`fullchain.pem`(Leaf+중간)** · `privkey.pem`을 두는데, `ssl_certificate`에는 **`fullchain.pem`** 을 넣어야 합니다.
- 왜 "브라우저는 되는데 게임 클라이언트만"인가: **Chrome·Safari는 AIA에 적힌 URL로 중간 인증서를 직접 받아오지만**, curl·Java·Go·OkHttp·Unity/Unreal SDK는 대개 받아오지 않습니다. 그래서 **비브라우저 클라이언트**로 확인하는 습관이 중요합니다.
- 로드밸런서·CDN(ALB·CloudFront)은 ACM 인증서의 체인을 알아서 붙여 주지만, **Nginx·Apache·IIS에 직접 설치**하는 순간부터는 운영자가 책임집니다.

### 3) 도메인 불일치 — `ERR_CERT_COMMON_NAME_INVALID`

- 접속한 호스트 이름이 **SAN 목록에 없습니다**. OpenSSL `verify error 62: hostname mismatch`, curl `SSL: no alternative certificate subject name matches target host name`.
- 흔한 원인:
  - **신규 서브도메인**을 열었는데 인증서 SAN에 추가·재발급을 안 함 (`pay.game.example.com` 오픈).
  - **와일드카드 커버 범위 착각** — `*.game.example.com`은 `api.game.example.com`은 덮지만 `game.example.com`(apex)과 `a.b.game.example.com`(2단계)은 못 덮음.
  - **SNI가 없는 구형 클라이언트**가 ALB의 **기본(default) 인증서**를 받아 버림(다른 도메인 인증서).
  - **IP 주소·내부 이름**으로 접속(`https://10.0.1.5/`, `https://api.game.internal/`) — SAN에 IP·내부 도메인이 없음.

### 4) 사설 CA · 자체서명 — `ERR_CERT_AUTHORITY_INVALID` · `self-signed certificate`

- 인증서를 서명한 CA가 **클라이언트의 신뢰 저장소에 없습니다**. OpenSSL `verify error 18 self-signed certificate` / `19 self-signed certificate in certificate chain` / `20 unable to get local issuer certificate`. (20은 "중간이 아니라 **루트/발급 CA 자체를 모른다**"는 쪽이고, 21은 "**중간이 빠져서 첫 인증서부터 못 잇는다**"는 쪽 — 헷갈리기 쉬움)
- 게임 서버에서 흔한 모습: **개발·테스트 서버에 자체서명 인증서** → 모바일 클라이언트 TLS 검증 실패 → 누군가 클라이언트 코드에서 **인증서 검증을 꺼 버림**(`trustAllCerts`, `hostnameVerifier return true`). 이건 해결이 아니라 **MITM·피싱에 영구히 열어 주는 것**입니다.
- 올바른 방향: 외부에 공개하는 서버는 **공인 CA 인증서**(Let's Encrypt·ACM). 내부 서비스·mTLS는 **사설 CA(ACM Private CA·Vault PKI 등)** 로 발급하되, **클라이언트 기기의 신뢰 저장소에 사설 루트를 등록**(Android는 `network_security_config.xml`의 debug-overrides/trust-anchors, iOS는 ATS 예외+프로파일)합니다.
- 참고 에러: `ERR_SSL_VERSION_OR_CIPHER_MISMATCH` — 인증서 이전 단계의 **TLS 버전·암호 불일치**, 443 리스너에 인증서 미연결, SNI 없는 핸드셰이크. `ERR_CERT_REVOKED` — 폐기된 인증서.

---

## Let's Encrypt와 ACME — 90일 인증서를 "사람 손 없이" 발급·갱신

- **Let's Encrypt**는 무료·자동화를 전제로 만든 공개 CA입니다. 핵심은 **ACME(Automatic Certificate Management Environment, RFC 8555)** 프로토콜 — 클라이언트가 CA와 대화해 **도메인 통제권을 증명하고 인증서를 자동으로 받아 갱신**합니다.

### ACME 흐름 — "주문 → 챌린지 → 발급"

```text
[ACME 클라이언트 (certbot 등)]                              [ACME 서버 (Let's Encrypt)]
   1. 계정 키(account key)로 계정 등록 ─────────────────────────▶
   2. 주문(Order): 발급받을 이름 목록(api.game.example.com, …) ───▶
   3. ◀── 인증(Authorization) + 챌린지(HTTP-01 / DNS-01 / TLS-ALPN-01)
   4. 클라이언트가 챌린지에 응답 (웹서버에 토큰 파일 / DNS TXT 레코드 / 443 ALPN)
   5. CA가 여러 네트워크 위치에서 검증 ───────────────────────────▶ "이 도메인 네 거 맞네"
   6. CSR 보내기(finalize) → ◀── 인증서(Leaf + Intermediate 체인) 발급
   7. 60일 뒤(수명의 2/3) 또는 ARI 신호를 받으면 2번부터 반복 → 갱신
```

- **ACME 챌린지 3종 — 무엇으로 '내 도메인'을 증명하나**

| | **HTTP-01** | **DNS-01** | **TLS-ALPN-01** |
|---|---|---|---|
| 증명 방법 | `http://<도메인>/.well-known/acme-challenge/<토큰>`으로 **토큰 문자열을 응답** | `_acme-challenge.<도메인>` **TXT 레코드**에 해시 값 게시 | 443 포트에서 `acme-tls/1` 프로토콜·특수 인증서의 `acmeIdentifier` 확장으로 응답 |
| 필요한 것 | **80 포트가 인터넷에서 열려 있어야**(HTTPS로 리다이렉트는 따라감) | **DNS 레코드를 수정할 권한**(DNS API) | 443 포트 열림, 프록시가 ALPN을 이해해야 |
| 와일드카드(`*.example.com`) | **불가** | **가능** (`_acme-challenge.example.com` TXT) | 불가 |
| 내부망·방화벽 뒤 서버 | 어려움 | **가능** (인터넷에 안 열려도 됨) | 어려움 |
| 자동화 | 웹서버 루트에 파일 쓰기(`--webroot`) | Route53·Cloudflare API 플러그인(`certbot-dns-route53` 등) | 드묾 |
| 흔한 실패 | 방화벽·WAF가 `/.well-known/` 차단, 도메인이 다른 서버를 가리킴 | TXT **전파 지연**(TTL)·CNAME 미설정·레코드 오타 | LB가 443을 가로채 ALPN 응답 불가 |

- **DNS-01의 값**은 `Base64url(SHA-256(keyAuthorization))`이고, 와일드카드는 `*.game.example.com`을 요청해도 `_acme-challenge.game.example.com`에 TXT를 넣습니다. DNS 제공자 API로 자동화하면 **서버가 인터넷에 열려 있지 않아도** 갱신됩니다.
- **CAA 레코드**: `example.com. CAA 0 issue "letsencrypt.org"` 처럼 **이 도메인의 인증서를 발급해도 되는 CA를 DNS로 제한**합니다. `issuewild`로 와일드카드 발급 CA를 따로 지정할 수 있고, 허용 안 된 CA는 발급에 실패합니다 — 오발급을 막는 안전장치(ACM을 쓰면 `"amazon.com"`도 함께 허용해야 함).

### 90일 유효기간과 갱신 — "짧게 자주, 자동으로"

- Let's Encrypt가 처음부터 90일을 고른 이유: **자동화를 강제**하면서 사람 손으로도 가능한 길이. **`certbot`은 만료 30일 전부터 갱신**하고, 공식 권장은 **수명의 약 2/3 시점(90일이면 60일째)** 에 갱신하는 것입니다.
- **ARI(ACME Renewal Info)** — CA가 "이 인증서는 지금 갱신하는 게 좋다"고 알려 주는 신호. 최신 certbot 등은 ARI를 지원해 시점을 하드코딩하지 않아도 됩니다(ARI 갱신은 rate limit에서도 예외).
- **`certbot` 명령 감각**

```bash
sudo certbot --nginx -d api.game.example.com -d admin.game.example.com   # 첫 발급 + nginx 설정 반영
sudo certbot certificates                # 인증서·만료일 확인
sudo certbot renew --dry-run             # 갱신 리허설 (staging 사용)
sudo certbot renew                       # 실제 갱신 — 보통 systemd timer(certbot.timer)가 하루 2번 실행
# /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh 안에:
systemctl reload nginx                   # ★ 갱신 후 프로세스에 새 인증서를 물려주는 reload
```

- 파일 구성: `/etc/letsencrypt/live/<도메인>/` — `cert.pem`(Leaf) · `chain.pem`(Intermediate) · **`fullchain.pem`(Leaf+Intermediate, Nginx `ssl_certificate`에 이걸 쓴다)** · `privkey.pem`(개인키, 600).
- **Rate limit(2026년 기준, 수시로 바뀜)**: 같은 등록 도메인당 **주 7일 50장**, 같은 이름 집합당 **5장**, 계정당 **3시간 300 주문**, 같은 이름 검증 실패 **1시간 5회**, **인증서 한 장에 이름 100개**(프로필에 따라 25개). 디버깅은 반드시 **staging 환경**(`--dry-run`/`--test-cert`)에서 합니다. `staging`에서 성공해도 실제 발급은 안 되고, 프로덕션 한도를 아낍니다.

### 2026년 지금, 인증서 수명은 줄어드는 중

- **CA/Browser Forum Ballot SC-081v3** 로 공개 TLS 인증서의 최대 수명이 단계적으로 줄어듭니다 — **2026-03-15부터 200일**(이미 적용 중) → **2027-03-15부터 100일** → **2029-03-15부터 47일**. 도메인 검증 재사용 기간도 함께 줄어듭니다.
- **Let's Encrypt(2026-12 기준)**: 기본 `classic` 프로필은 **90일**, 선택제 `tlsserver`는 **45일**, `shortlived`는 **약 6일(160시간)**. **2027-02-10부터 기본이 64일**, 2028-02-16부터 45일로 내려갑니다.
- **AWS ACM**: 2026-02-18부터 새로 발급·갱신되는 공개 인증서의 수명이 **395일 → 198일**로 줄었습니다(200일 상한 대응). 2027-03-15부터 100일 미만.
- **왜 이렇게 하나**: 키 유출·오발급의 **피해 기간을 줄이기** 위해서고, **폐기(CRL/OCSP)가 믿을 수 없다**는 현실 때문입니다. 반대로 말하면 **"수동으로 1년에 한 번 갈면 된다"는 시대가 끝나가는 중** — 자동 갱신이 없으면 반드시 만료 장애가 납니다.

### Let's Encrypt(certbot) vs AWS ACM — 어디에 붙이느냐의 차이

| | **Let's Encrypt + certbot** | **AWS ACM 공개 인증서** |
|---|---|---|
| 비용 | 무료 | **ALB·CloudFront·API Gateway 등 AWS 통합 서비스에 붙이면 무료**. 내보내기용 **exportable 공개 인증서는 유료** (2026년 기준 $7/FQDN, 와일드카드 $79) |
| 수명 | 90일 (2027-02부터 64일 → 2028년 45일) | **198일** (이전 395일 인증서는 유효기간 끝까지, 갱신 시 198일로) |
| 갱신 | certbot 타이머 + **reload 훅** | ACM이 만료 **45일 전** 자동 갱신·자동 배포 (395일 인증서는 60일 전). **reload 불필요** |
| 검증 | HTTP-01 / DNS-01 | **DNS 검증(CNAME) 권장** · 이메일 검증 |
| 설치 | EC2·온프렘 Nginx에 직접 (`fullchain.pem`) | ACM에 연결된 **ALB·CloudFront·API Gateway**에서만 사용. **개인키를 꺼낼 수 없음**(exportable 제외) |
| 갱신 실패 알림 | 내가 모니터링을 붙여야 함 | **Health·EventBridge 이벤트**(만료 30·15·7·3·1일 전) → SNS·Slack 연결 |
| 함정 | reload 누락, `cert.pem` 사용, rate limit | **imported 인증서는 자동 갱신 안 됨**, DNS CNAME 삭제, 리소스에 미연결, **CloudFront는 us-east-1 인증서만** |

- **ACM 자동 갱신 3조건**: ① DNS 검증이면 **CNAME 레코드가 계속 살아 있어야**, ② 인증서가 **AWS 리소스에 연결(in use)** 돼 있어야, ③ **가져온(imported) 인증서는 해당 없음**(직접 다시 올려야 함).
- **리전 함정**: ALB는 **ALB와 같은 리전**의 ACM 인증서, CloudFront는 **버지니아(us-east-1)** ACM 인증서만 붙습니다. API Gateway는 엣지 최적화면 us-east-1, 리전이면 같은 리전.
- ACM도 ACME 발급을 일부 지원하지만, 그렇게 ACME로 발급한 인증서는 **ACM 관리형 갱신 대상이 아닙니다** — ACME 클라이언트가 갱신합니다.
- ACM 공개 인증서의 개인키를 직접 꺼내야 하면(EC2 Nginx, 온프렘): (a) certbot, (b) ACM **exportable 공개 인증서**(유료, 키를 export하지만 배포·reload는 내 몫), (c) 사내용이면 **ACM Private CA**.

---

## 와일드카드 vs SAN — "어디까지 덮나"를 설계하기

```text
인증서 SAN: DNS:game.example.com, DNS:*.game.example.com, DNS:pay.game.example.com

*.game.example.com 이 덮는 것        ✅ kr.game.example.com  ✅ api.game.example.com
*.game.example.com 이 못 덮는 것      ❌ game.example.com(apex)  ❌ a.b.game.example.com(두 라벨)  ❌ other.example.com
```

| | **와일드카드 (`*.game.example.com`)** | **SAN 다중 이름 (`api.game.example.com, pay.game.example.com, ...`)** |
|---|---|---|
| 커버 범위 | **정확히 한 라벨** 아래 전체 | **적어 둔 이름만** (최대 Let's Encrypt 100개, `tlsserver` 프로필 25개) |
| apex(`game.example.com`) | **별도로 SAN에 추가해야** | 넣으면 됨 |
| 발급 검증 | **DNS-01만 가능** | HTTP-01·DNS-01 모두 |
| 관리 | 새 서브도메인을 **재발급 없이** 바로 덮음 | 새 이름마다 인증서 재발급·배포 |
| 위험 | 인증서 하나·키 하나가 **모든 서브도메인을 대표** → 유출·교체 시 전면 영향. 여러 팀이 공유하면 소유자가 모호 | 이름별로 맞춤. 실수로 SAN에서 빠진 이름은 곧 **도메인 불일치** |
| 게임 도메인 예 | `*.dev.game.example.com` 로 개발/스테이징 서브도메인 전체 | 운영은 `game.example.com` + `*.game.example.com` + `pay.game.example.com` 처럼 **apex+와일드카드+예외** 조합 |
| SNI | ALB 하나에 도메인별 인증서를 여러 장 붙이고, 클라이언트가 보낸 **SNI**로 골라 준다. SNI 없는 클라이언트는 **기본 인증서** → 불일치 | 같음 |

- **CN은 표시용, 검증은 SAN.** SAN에는 DNS 이름뿐 아니라 **IP 주소**(Let's Encrypt는 2026년 1월부터 IP 인증서도 제공)도 넣을 수 있습니다.
- **SNI(Server Name Indication)**: TLS ClientHello에 "나는 이 도메인에 접속한다"를 담는 확장. 한 IP·ALB에 여러 인증서를 쓰는 근거입니다(Day 7). 반대로 도메인 없이 IP로 접속하거나 아주 오래된 클라이언트는 SNI를 안 보내 기본 인증서를 받습니다.
- **운영 규칙**: 새 서브도메인을 만드는 배포 체크리스트에 "**인증서 SAN/와일드카드가 이 이름을 덮는가**"를 넣습니다. 와일드카드를 쓰면 이 실수가 줄지만, 와일드카드 하나를 모든 환경·팀이 공유하지 말고 **용도·환경별로 나눕니다**.

---

## 폐기(Revocation) — CRL · OCSP · OCSP Stapling

- **폐기**는 유효기간이 남았어도 인증서를 무효로 만드는 것입니다(개인키 유출, CA 오발급, 도메인 소유권 상실). 만료(`notAfter` 지남)와는 다른 개념입니다.
- 브라우저·클라이언트는 "이 인증서가 아직 유효한가"를 **폐기 정보**로 확인합니다.

| | **CRL (Certificate Revocation List)** | **OCSP (Online Certificate Status Protocol)** |
|---|---|---|
| 무엇 | CA가 **주기적으로 서명해 발행하는 폐기 목록 파일** (일련번호 나열) | 인증서 하나에 대해 **CA 응답자에게 실시간 질의** → good / revoked / unknown |
| 위치 | 인증서의 **CDP(CRL Distribution Points)** URL | 인증서의 **AIA** URL |
| 장점 | 파일 하나, **프라이버시 좋음**(CA가 누가 봤는지 모름) | 실시간성, 목록이 커지지 않음 |
| 단점 | 목록이 커지고 갱신 주기 지연(실시간 아님), 다운로드 비용 | **질의 지연·CA에 방문 기록 노출**, 응답자 장애·DDoS, **soft-fail** |
| **OCSP Stapling** | — | 서버가 미리 OCSP 응답을 받아 **TLS 핸드셰이크에 첨부** → 브라우저는 CA에 직접 안 묻는다(프라이버시·속도 개선). Nginx `ssl_stapling on;`. 인증서에 **Must-Staple** 확장으로 강제하기도 |
| 2026년 현실 | **Let's Encrypt는 2025-05 OCSP URL 제거, 2025-08-06 OCSP 응답자 종료 → CRL만 발행** | Chrome은 자체 **CRLSets**, Firefox는 **CRLite** 등 자체 집계 데이터 사용. 많은 브라우저가 OCSP 타임아웃을 **통과(soft-fail)** 로 처리 |

- **핵심 감각**: 폐기 확인은 **완벽하지 않습니다**(soft-fail·목록 지연). 그래서 업계는 ① 수명을 **짧게**(6일~45일, 7일 이하 short-lived 인증서는 폐기 정보를 생략할 수 있음) ② 자동화로 **끊임없이 교체** ③ **CT 모니터링**(crt.sh에서 내 도메인 발급 감시)으로 오발급을 빨리 발견 — 쪽으로 갑니다.
- 사설 CA·mTLS에서는 게이트웨이(Nginx `ssl_crl`, Envoy)가 클라이언트 인증서의 CRL을 확인하고, 가능하면 수명을 하루 이하로 자동 갱신합니다(SPIFFE/SPIRE 같은 방식).
- **ACM**: 콘솔·CLI(`aws acm revoke-certificate`)로 폐기 — 전파는 전 세계적이고 **되돌릴 수 없습니다**. 폐기 후에는 새 인증서로 교체해야 합니다.

---

## 게임 인프라 · 보안 실무 관점

### 1) 만료 알람은 30 / 14 / 7일 전 3단계

- 왜 이 숫자인가: Let's Encrypt 90일 인증서는 **만료 30일 전부터** 갱신이 가능하고 certbot도 그때부터 갱신합니다. ACM 198일 인증서는 **만료 45일 전**에 자동 갱신을 시도합니다. 즉 **"오늘 만료 30일 전 알람이 울렸다"는 것은 자동 갱신이 이미 한 번 실패했다는 뜻** → 손으로 고칠 준비를 시작할 시점입니다.

| D-day | 단계 | 하는 일 |
|---|---|---|
| **30일** | Warning | 갱신 로그(certbot `/var/log/letsencrypt/`)·ACM 갱신 이벤트 확인, DNS CNAME 유지 여부, `certbot renew --dry-run`, 인증서가 어느 리소스에 붙었는지 확인 |
| **14일** | Escalation | 팀 공지·온콜 전달. 수동 재발급·교체 절차 준비(새 ACM 인증서 리스너 연결, Nginx fullchain 교체 스크립트) |
| **7일** | Critical / Incident | **당일 교체 실행**. 재발급이 막히면 임시 도메인·긴급 CA 발급 등 대안. 롤백 계획도 준비 |

- **어디서 보나 — 반드시 "밖에서 실제 도메인·SNI로"** 확인합니다. 서버 안의 파일만 보면 로드밸런서 뒤에 있는데 LB 인증서와 다른 서버 인증서를 보고 착각할 수 있습니다.
  - **ACM**: 자동 갱신이 실패하면 **Health·EventBridge 이벤트**가 만료 **30·15·7·3·1일 전**에 옵니다 → EventBridge → SNS → 슬랙·온콜로 연결.
  - **Prometheus `blackbox_exporter`**: `probe_ssl_earliest_cert_expiry` 지표로 `(만료시각 - now) / 86400 < 30` 경고, `< 14` 심각, `< 7` 긴급.
  - **스크립트 한 줄**:

```bash
echo | openssl s_client -connect api.game.example.com:443 -servername api.game.example.com 2>/dev/null \
  | openssl x509 -noout -enddate -subject -ext subjectAltName
```

- 알람 대상은 공인 엔드포인트만이 아닙니다: **내부 서비스 mTLS 인증서, 사설 CA의 중간 인증서, 코드·패치 서명 인증서, 클라이언트에 피닝해 둔 값**까지 인벤토리로 관리합니다.

### 2) ALB · CloudFront TLS 종료와 ACM 자동 갱신 (Day 7·8·12·13 연계)

- **ALB**: 443 리스너에 ACM 인증서(같은 리전) + TLS 1.2/1.3 보안 정책, 80은 443으로 301. 도메인별 인증서를 여러 장 붙이면 **SNI**로 골라 줍니다. ACM이 갱신하면 **리스너에 자동 반영**(다운타임·reload 없음).
- **CloudFront**: **us-east-1** ACM 인증서. 엣지에서 TLS를 종료하고, 오리진(ALB·S3/OAC)까지 HTTPS로 다시 감쌀 수 있습니다(Origin Protocol Policy HTTPS only). 패치 파일·에셋(Day 12)과 같은 엣지에서 인증서를 관리합니다.
- **ACM 자동 갱신은 "연결돼 있어야" 돈다** — 인증서를 만들고 ALB·CloudFront·API Gateway 어디에도 붙이지 않으면 in use가 아니어서 자동 갱신 대상이 아닙니다. DNS 검증 **CNAME을 지우지 마세요**(Route53이면 자동 생성된 레코드를 그대로 둠). **imported 인증서는 자동 갱신이 없습니다** — 만료 알람을 반드시 따로 겁니다.
- **ACM 인증서는 키를 꺼낼 수 없습니다**(exportable 공개 인증서 제외) → EC2 Nginx에 직접 설치 불가. ALB 뒤 Nginx라면 인증서는 ALB 것 하나만 관리하면 됩니다(Day 13).
- **ALB → EC2 구간**은 평문이 흔합니다(Day 13) — 보안 그룹으로 **ALB에서만** 들어오게 하고, 결제·규제 구간은 재암호화합니다. 재암호화하면 EC2 쪽 인증서(도메인 일치)가 또 필요합니다 — "내부 구간이라 인증서 이름이 달라도 되겠지" 하면 여기서 도메인 불일치가 납니다.
- **오래된 게임 클라이언트 호환**: TLS 1.0/1.1만 쓰는 클라이언트는 ALB·CloudFront의 최소 TLS 정책을 올리는 순간 `ERR_SSL_VERSION_OR_CIPHER_MISMATCH`로 전원 접속 불가. 정책 상향은 **클라이언트 최소 버전 강제와 같은 릴리스**로 묶습니다.

### 3) 도메인 설계 · 클라이언트 피닝 — 인증서가 "게임 클라이언트를 죽이는" 경우

- **피닝(Certificate Pinning)**: 모바일 게임 SDK가 특정 인증서(또는 공개키/중간 CA)의 해시를 고정해 두고 그것만 신뢰하는 것. MITM에 강하지만, **인증서가 갱신될 때마다 구버전 앱이 전부 접속 불가**가 될 수 있습니다.
  - Let's Encrypt는 **90일마다 리프가 바뀌고 중간 CA도 몇 해마다 교체**됩니다(2024~2025년 R10/R11·E5/E6 → R12/R13·E7/E8, 2026년 YE1/YR1 세대). 리프나 특정 중간 CA를 고정한 앱은 갱신·교체 시점에 끊깁니다.
  - 원칙: **고정은 리프 인증서에 하지 않는다.** 꼭 필요하면 **루트/상위 CA의 SPKI(공개키) 해시 + 백업 핀 2개**로 하고, 교체 일정을 앱 릴리스 일정과 함께 관리합니다. 가능하면 피닝 없이 **OS 신뢰 저장소의 표준 TLS 검증**에 맡기고, 그게 부족하면 앱 무결성·서버 측 방어를 함께 씁니다.
  - 갱신 자동화가 있는 인증서(ACM·certbot·ARI)일수록 **피닝이 자동 갱신의 적**입니다.
- **CT 모니터링**: crt.sh의 `example.com` 발급 알림 등으로 **내가 모르는 인증서가 내 도메인으로 발급됐는지** 감시합니다. CAA 레코드로 발급 가능 CA를 제한합니다.
- **멀티 리전·멀티 도메인**: 리전별 도메인(`kr.game.example.com`, `na.game.example.com`)을 와일드카드 하나 또는 SAN 한 장으로 관리할지 정합니다. 와일드카드는 새 리전 도메인 추가가 자유롭지만, **리전별 인증서 분리**가 장애·키 유출 격리에 유리합니다.
- **게임 서버의 UDP 실시간 트래픽**(Day 4·13)은 보통 TLS를 쓰지 않지만, 로그인·결제·상점·패치(Core HTTP)는 전부 인증서 위에 있습니다 — **인증서 만료 = 로그인 불가 = 서비스 전체 정지**입니다.

### 4) 장애 대응 4단계 — "오늘 아침부터 로그인 전부 실패"

| 순서 | 할 일 | 보는 법 |
|:---:|---|---|
| 1 | **증상 분류** — 누가 실패하나(브라우저/모바일 앱/서버 간), 에러 메시지가 4패턴 중 어디인가 | 브라우저 메시지, curl·앱 로그(`unable to verify the first certificate`, `certificate has expired`, `hostname mismatch`), OpenSSL verify code |
| 2 | **원인 확인** — 만료일·SAN·체인·Issuer, ACM 갱신 이벤트, certbot 로그, DNS CNAME, 최근 배포·도메인 변경 | `openssl s_client -connect 호스트:443 -servername 호스트 -showcerts`, `x509 -noout -dates -ext subjectAltName`, `/var/log/letsencrypt/` |
| 3 | **즉시 조치** — 만료 → 긴급 재발급·교체 + reload / 중간 누락 → `fullchain.pem` 배포 / 도메인 → SAN 추가 재발급(임시로 기존 도메인 사용) / 자체서명 → 공인 CA 인증서 교체 | **클라이언트 검증 끄기는 절대 금지**. 교체 후 **밖에서**(curl·앱) 다시 확인 |
| 4 | **재발 방지** — 30/14/7일 알람, 자동 갱신·reload 훅, DNS CNAME 보존, 배포 체크리스트(SAN·fullchain·리전), 피닝 정책 재검토, CT·CAA | "인증서도 모니터링 대상" 체크리스트에 넣기 |

### 5) 직접 확인해 볼 명령 감각

```bash
# 1) 서버가 보내는 체인을 그대로 본다 (Leaf + Intermediate가 다 오나?) — SNI 꼭 지정
openssl s_client -connect api.game.example.com:443 -servername api.game.example.com -showcerts </dev/null

# 2) 만료일·SAN·Issuer만 빠르게 뽑기
echo | openssl s_client -connect api.game.example.com:443 -servername api.game.example.com 2>/dev/null \
  | openssl x509 -noout -dates -issuer -subject -ext subjectAltName

# 3) 파일 인증서 열어 보기 (체인 전체를 텍스트로)
openssl x509 -in /etc/letsencrypt/live/api.game.example.com/fullchain.pem -noout -text | less

# 4) 호스트 이름 검증까지 포함해 검증 (실패하면 error code·메시지 확인)
openssl s_client -connect api.game.example.com:443 -servername api.game.example.com -verify_hostname api.game.example.com </dev/null

# 5) curl로 자세히 (+ OCSP stapling 상태 보기)
curl -vI https://api.game.example.com/
curl --cert-status -I https://api.game.example.com/

# 6) certbot 상태·리허설
sudo certbot certificates
sudo certbot renew --dry-run

# 7) (참고) ACM CLI
aws acm list-certificates
aws acm describe-certificate --certificate-arn <arn>   # Status·RenewalEligibility·NotAfter
```

- 실습 예정(로컬 노트북): `openssl s_client -showcerts`로 체인이 2장 이상 오는지 확인, 잘못된 `cert.pem` 설정 vs `fullchain.pem` 비교, 만료된 테스트 도메인(`expired.badssl.com`)·잘못된 이름(`wrong.host.badssl.com`)·자체서명(`self-signed.badssl.com`)으로 4패턴 에러를 직접 보기, `certbot --dry-run`.
- **(부록) 흔한 함정 모음**: Nginx에 `cert.pem`(중간 누락) · 와일드카드가 apex·2단계를 못 덮음 · CloudFront에 다른 리전 ACM · imported 인증서 자동 갱신 기대 · DNS CNAME 삭제 · 갱신 후 reload 누락 · 서버·클라이언트 시계 틀림 · 새 서브도메인 SAN 누락 · 자체서명에 클라이언트 검증 끄기 · 와일드카드 하나로 전 서비스 공유 · SNI 없는 클라이언트가 기본 인증서 받음 · 특정 리프/중간 CA 피닝.

---

## 자주 헷갈리는 구분

| 헷갈리는 것 | 이렇게 정리 |
|---|---|
| **인증서 vs 개인키** | 인증서 = **공개키 + 도메인(SAN) + 유효기간 + CA 서명**(공개 가능) / 개인키 = 서버만 가진 비밀. **인증서 안에 개인키는 없다** |
| **인증서가 데이터를 암호화하나?** | 아니다. 인증서는 **신원 확인 + 키 합의·서명 재료**이고, 실제 데이터는 **세션키(대칭키)** 로 암호화(Day 20) |
| **CA vs RA** | CA = 검증·**서명 발급·폐기** / RA = 신원·도메인 **검증 대행**(요즘 DV는 ACME로 자동) |
| **Root / Intermediate / Leaf** | Root = 오프라인 신뢰의 시작점(저장소에 내장) / Intermediate = 평소 서명하는 중간 CA(교체 가능) / Leaf = 서버 인증서 |
| **서버는 무엇을 보내나** | **Leaf + Intermediate(fullchain)**. Root는 이미 클라이언트 저장소에 있어 안 보낸다 |
| **CN vs SAN** | 호스트 검증은 **SAN만** 본다. CN은 표시용(Chrome은 무시). `ERR_CERT_COMMON_NAME_INVALID`의 실제 원인은 SAN |
| **와일드카드가 덮는 범위** | **한 라벨만**. `*.game.example.com`은 `api.game.example.com`은 덮고 `game.example.com`(apex)·`a.b.game.example.com`은 못 덮는다. 와일드카드는 **DNS-01만** 가능 |
| **SAN vs 와일드카드** | SAN은 인증서의 **이름 목록 필드**. 와일드카드는 그 SAN 안에 `*.` 형태로 들어가는 **항목** |
| **DV vs OV vs EV** | **검증 수준** 차이(도메인만 / 조직까지 / 엄격 심사). **암호화 강도는 무관**. EV 표시는 브라우저 UI에서 사라졌다 |
| **무료 vs 유료 인증서 (★오늘 퀴즈)** | 암호화 강도는 **키 길이·알고리즘·TLS 버전·암호 모음**이 결정 — 가격과 무관. 차이는 **검증 수준·보증·지원·수명·운영 자동화**. 무료의 진짜 위험은 보안 약화가 아니라 **갱신 누락(만료)** |
| **`unable to verify the first certificate`(21) vs `unable to get local issuer certificate`(20)** | 21 = **중간 인증서가 빠져** 첫 인증서부터 체인을 못 잇음(`fullchain.pem`) / 20 = 서명한 **루트·CA 자체를 클라이언트가 모름**(사설·자체서명·저장소 미설치) |
| **브라우저는 되는데 앱만 실패** | 브라우저는 **AIA로 중간 인증서를 받아오지만** curl·Java·모바일 SDK는 대개 안 받아온다 → 중간 누락·구식 신뢰 저장소 의심 |
| **ERR_CERT_DATE_INVALID = 만료만?** | 만료뿐 아니라 **`notBefore` 미래(시계 오류)** 에서도 나온다. 서버·클라이언트 시계 둘 다 확인 |
| **HTTP-01 vs DNS-01** | HTTP-01 = **80 포트**에 토큰 파일 응답 / DNS-01 = **`_acme-challenge` TXT** 수정. **와일드카드·내부 서버는 DNS-01** |
| **DNS-01은 A 레코드?** | 아니다. **TXT 레코드**(`_acme-challenge.<도메인>`). CNAME으로 다른 곳에 위임할 수도 있다 |
| **CAA 레코드** | "이 도메인 인증서는 **이 CA만 발급 가능**"을 DNS로 제한하는 레코드(오발급 방지). 발급에 필수는 아니지만 강력한 잠금장치 |
| **만료 vs 폐기** | 만료 = `notAfter` 지남(누구나 안다) / 폐기 = 유효기간 중이라도 **키 유출·오발급으로 무효화** |
| **CRL vs OCSP** | CRL = CA가 주기적으로 발행하는 **폐기 목록 파일**(프라이버시 좋음·실시간 아님) / OCSP = 인증서 하나별 **실시간 질의**(지연·프라이버시·soft-fail) |
| **OCSP Stapling** | 서버가 미리 OCSP 응답을 받아 **TLS 핸드셰이크에 첨부** — 브라우저가 CA에 직접 안 묻는다. Must-Staple 확장으로 강제 |
| **OCSP soft-fail** | OCSP 응답이 없거나 타임아웃이면 **그냥 통과**시키는 브라우저 동작 → 폐기가 보장되지 않는다 |
| **Let's Encrypt의 OCSP (2026)** | 2025-05 OCSP URL 제거, 2025-08-06 응답자 종료 → **CRL만**. 브라우저는 자체 CRLSets·CRLite 등 사용 |
| **인증서 수명 (2026년 기준)** | Let's Encrypt 기본 **90일**(2027-02부터 64일→2028년 45일, 6일 프로필 선택 가능) / ACM 공개 **198일**(이전 395일) / 산업 상한 **200일**(2026-03 적용) → 100일(2027) → 47일(2029) |
| **ACM 자동 갱신 vs imported** | ACM이 만든 공개 인증서는 **연결(in use) + DNS CNAME 유지** 시 만료 45일 전 자동 갱신 / **가져온(imported) 인증서는 자동 갱신 없음** |
| **ACM 무료 vs exportable** | ALB·CloudFront·API Gateway에 붙이는 ACM 공개 인증서는 **무료**(키 꺼내기 불가) / 키를 꺼내 EC2·온프렘에 쓰려면 **exportable 공개 인증서(유료)** 또는 certbot |
| **ACM 인증서 리전** | ALB는 **ALB와 같은 리전** / CloudFront는 **us-east-1** |
| **`fullchain.pem` vs `cert.pem`** | `cert.pem`은 Leaf만(중간 누락 사고의 주범) / **`fullchain.pem` = Leaf + Intermediate** — Nginx `ssl_certificate`는 fullchain |
| **갱신과 reload** | 인증서 파일이 바뀌어도 **프로세스가 다시 읽지 않으면(old cert를 메모리에 물고 있으면)** 계속 만료된 인증서를 내민다 → deploy hook으로 `systemctl reload nginx` |
| **피닝이 왜 위험** | 90일 리프·몇 해마다 바뀌는 중간 CA를 고정하면 갱신 순간 **구버전 앱 전원 접속 불가**. 루트/SPKI+백업 핀으로, 아니면 피닝 안 함 |
| **사설 CA = 나쁜 것?** | 내부 서비스·mTLS에는 정상적인 방법. 단 **클라이언트가 그 루트를 신뢰**해야 하고(기기 등록), 외부 공개 서버는 공인 CA |
| **HTTPS 자물쇠 = 사이트 안전?** | 아니다. 인증서는 **신원 확인과 암호화**까지. 서버 해킹·XSS·피싱은 별개(Day 7) |

---

## 핵심 용어 정리

| 용어 | 뜻 (한 줄) |
|---|---|
| **TLS 인증서 (X.509 v3)** | 서버 공개키·도메인(SAN)·유효기간·발급 CA 서명을 담은 **신분증**. 표준 X.509 v3 |
| **PKI** | 인증서를 발급·배포·검증·폐기하는 **공개키 기반 신뢰 시스템** |
| **CA (인증기관)** | 인증서에 **자기 개인키로 서명**해 발급하고 폐기 목록을 내는 기관 (예: Let's Encrypt, Amazon Trust Services) |
| **RA** | 신원·도메인 소유 검증을 대행하는 기관. DV에서는 ACME가 자동 |
| **DV / OV / EV** | 도메인만 검증 / 조직까지 검증 / 엄격 심사. **암호화 강도와 무관**, 검증 수준 차이 |
| **Root CA** | 신뢰의 시작점. **자체서명** 인증서, 개인키는 오프라인 보관, OS·브라우저 **신뢰 저장소에 내장** |
| **Intermediate CA (중간 CA)** | Root가 서명한 중간 기관. 평소 **Leaf를 서명**하고 교체·폐기가 가능. 예: Let's Encrypt R12·YE1 |
| **Leaf (서버 인증서)** | 실제 서버에 설치하는 인증서. `CA:FALSE`, EKU `serverAuth` |
| **Trust Store (신뢰 저장소)** | 클라이언트가 미리 믿기로 한 Root 목록. OS·브라우저·Java·Python마다 **별개** |
| **Chain of Trust (인증서 체인)** | Root → Intermediate → Leaf로 이어지는 **서명 사슬**과 그 검증 |
| **Self-signed (자체서명)** | Issuer = Subject인 자기 서명 인증서. 신뢰 저장소에 없으면 `ERR_CERT_AUTHORITY_INVALID` |
| **CSR (Certificate Signing Request)** | 공개키와 이름 목록을 담아 **CA에 제출하는 서명 요청서** |
| **SAN (Subject Alternative Name)** | 인증서가 유효한 **이름 목록**(DNS·IP). 브라우저가 실제로 검증하는 필드 |
| **CN (Common Name)** | Subject의 표시용 이름. 호스트 검증에는 쓰지 않음(Chrome 무시) |
| **Issuer / Subject** | 발급한 CA / 인증서 주인. 체인을 잇는 열쇠 / 표시 정보 |
| **Validity (notBefore / notAfter)** | 유효기간 시작·끝. 벗어나면 `ERR_CERT_DATE_INVALID` |
| **Serial Number** | CA 고유 일련번호. **폐기(CRL) 확인의 기준** |
| **SPKI** | Subject Public Key Info = 공개키 알고리즘 + 공개키. 피닝은 보통 SPKI 해시에 한다 |
| **EKU (Extended Key Usage)** | 용도 제한. 서버 인증서는 `serverAuth`, 클라이언트 인증서는 `clientAuth` |
| **Basic Constraints** | `CA:TRUE/FALSE`, `pathlen` — CA 인증서인지 아닌지 |
| **AKI / SKI** | Authority/Subject Key Identifier — Leaf·Intermediate·Root를 **짝지어 주는** 식별자 |
| **CDP (CRL Distribution Points)** | 인증서에 적힌 **CRL 파일 주소** |
| **AIA (Authority Information Access)** | 인증서에 적힌 **발급 CA 인증서·OCSP 주소**. 브라우저가 빠진 중간 인증서를 여기서 받기도 |
| **SCT / CT (Certificate Transparency)** | 공개 로그에 인증서가 기록됐다는 증명과 그 공개 로그 시스템. 오발급 감사·모니터링 |
| **ACME** | 인증서 발급·갱신 자동화 프로토콜(RFC 8555). Let's Encrypt 등이 사용 |
| **HTTP-01** | `.well-known/acme-challenge/<토큰>`을 **80 포트**로 응답해 도메인 소유 증명. 와일드카드 불가 |
| **DNS-01** | `_acme-challenge.<도메인>` **TXT** 레코드로 증명. **와일드카드 가능**, 내부 서버 가능 |
| **TLS-ALPN-01** | **443 포트**·`acme-tls/1` 프로토콜로 증명 |
| **`_acme-challenge`** | DNS-01이 쓰는 TXT 레코드 이름. 와일드카드도 같은 이름(apex 기준) |
| **CAA** | "이 도메인은 이 CA만 발급 가능"을 선언하는 DNS 레코드 |
| **Let's Encrypt** | 무료·자동화 공개 CA. 기본 90일(2027-02부터 64일), 6일·45일 프로필 선택 가능 |
| **certbot** | 대표 ACME 클라이언트. `certbot.timer`가 하루 2번 `renew` 시도, deploy hook으로 reload |
| **`fullchain.pem`** | Leaf + Intermediate 묶음. **Nginx `ssl_certificate`에 넣는 파일** |
| **ARI (ACME Renewal Info)** | CA가 알려 주는 **갱신 시점 신호**. 시점 하드코딩을 대신 |
| **Rate limit** | Let's Encrypt 발급 한도(예: 등록 도메인당 주 7일 50장, 같은 이름 집합 주 5장, 실패 시간당 5회, 이름 100개/장) |
| **SC-081v3** | CA/B Forum의 수명 단축 일정 — **200일(2026-03) → 100일(2027-03) → 47일(2029-03)** |
| **Short-lived 인증서** | 수명이 매우 짧은(7일 이하) 인증서. 폐기 정보를 생략할 수 있어 폐기 불완전성을 보완 |
| **AWS ACM** | AWS 관리형 인증서. 공개 인증서 **198일**(2026-02~), 만료 45일 전 자동 갱신, 통합 서비스에 무료 |
| **ACM DNS 검증** | ACM이 준 **CNAME을 DNS에 유지**하면 자동 재검증·자동 갱신(지우면 갱신 실패) |
| **ACM Imported 인증서** | 외부에서 가져온 인증서. **ACM이 자동 갱신하지 않음** — 수동 재등록 |
| **ACM Exportable 공개 인증서** | 키를 꺼내 EC2·온프렘에 쓸 수 있는 **유료** 공개 인증서($7/FQDN·$79/와일드카드) |
| **ACM Private CA** | 사내·내부 도메인용 **사설 인증서**를 발급하는 유료 CA 서비스 |
| **와일드카드 인증서** | `*.example.com` — **한 라벨** 아래 전체. apex·2단계는 못 덮음, DNS-01 필요 |
| **SNI** | ClientHello에 접속 도메인을 담는 TLS 확장. 한 IP·ALB에 여러 인증서를 고르게 함 |
| **CRL** | CA가 서명해 주기적으로 내는 **폐기 목록 파일** |
| **OCSP** | 인증서 하나의 폐기 상태를 실시간 질의하는 프로토콜 |
| **OCSP Stapling / Must-Staple** | 서버가 OCSP 응답을 미리 받아 핸드셰이크에 첨부 / 그 첨부를 강제하는 인증서 확장 |
| **CRLSets / CRLite** | Chrome·Firefox가 쓰는 자체 집계 폐기 정보 |
| **키 피닝 (Pinning)** | 특정 인증서·공개키(SPKI)를 클라이언트에 고정해 그것만 신뢰. 갱신·교체 시 구버전 앱이 끊길 수 있음 |
| **`ERR_CERT_DATE_INVALID`** | 만료·`notBefore` 미래·시계 오류. `certificate has expired` |
| **`unable to verify the first certificate`** | 중간 인증서 누락으로 체인이 끊김(OpenSSL 21). `fullchain.pem` 확인 |
| **`ERR_CERT_COMMON_NAME_INVALID`** | SAN에 접속 호스트가 없음(도메인 불일치) |
| **`ERR_CERT_AUTHORITY_INVALID`** | 서명한 CA를 클라이언트가 모름(사설·자체서명·저장소 미설치) |

---

## 확인 문제

> **Q. Let's Encrypt 같은 무료 인증서는 유료 인증서보다 암호화 강도가 약해서 결제·로그인 페이지에 쓰면 보안이 크게 떨어진다. (O / X)**

<details>
<summary>정답과 해설 보기 (먼저 O/X를 정한 뒤 펼쳐 보세요)</summary>

> **정답: X**
> ① **암호화 강도는 인증서 가격이 아니라 키 길이·키 종류(RSA 2048/4096, ECDSA P-256/P-384)·TLS 버전(1.2/1.3)·암호 모음(AES-GCM·ChaCha20)** 이 결정합니다. Let's Encrypt도 RSA 2048·ECDSA P-256 키와 TLS 1.3을 쓰며, 결제·로그인 페이지용 유료 DV 인증서와 **암호학적으로 같은 수준**입니다. 실제 협상되는 암호 스위트는 인증서가 아니라 **서버 설정**(ALB 보안 정책, Nginx `ssl_protocols`·`ssl_ciphers`)이 정합니다.
> ② 무료/유료의 차이는 주로 **검증 수준(DV vs OV/EV)** — 도메인만 확인하냐 조직까지 확인하냐 — 그리고 **보증(Warranty)·지원(SLA)·유효기간·자동 갱신(90일 → 2027년 64일)·도메인/와일드카드 제한·폐기 대응** 같은 **운영·계약 측면**입니다. DV 인증서의 신원 보증이 약한 것은 사실이지만, 그것은 "암호화가 약하다"와 다릅니다(그리고 EV 표시도 브라우저 UI에서 사라졌습니다).
> ③ 무료 90일 인증서의 실질적인 위험은 "보안 저하"가 아니라 **갱신을 자동화하지 않으면 만료 장애**입니다 — 그래서 Let's Encrypt는 ACME·certbot·ARI 같은 **자동 갱신**을 전제로 수명을 짧게 잡았습니다. 무료라고 만료 알람·갱신 모니터링을 빼면 안 됩니다.
> ④ 결제·로그인 페이지 보안은 인증서 등급이 아니라 **TLS 버전·암호 정책, HSTS, 세션·토큰 처리, 비밀번호 해시(Salt + Argon2id), 입력 검증, WAF·Rate Limit** 등 전체 통제의 합입니다(Day 7·14·20).
> ⑤ 규제·계약이 OV/EV 인증서를 별도로 요구하는 경우는 있을 수 있지만, 그건 "암호화 강도" 때문이 아니라 **조직 신원 보증 요건**입니다. → 이 문장은 **X**.

</details>

## 오늘의 3줄 정리

1. **인증서(X.509)는 신분증** — 서버 공개키(SPKI) + **SAN(호스트 검증은 SAN만)** + 유효기간 + Issuer의 전자서명. **PKI + CA 체인(Root → Intermediate → Leaf)** 으로 "이 공개키가 정말 그 도메인의 것"을 증명하고, 서버는 **Leaf + Intermediate(`fullchain`)만** 보낸다. 무료·유료의 차이는 **검증 수준(DV/OV/EV)·보증·지원·수명**이지 **암호화 강도가 아니다**.
2. **장애 4패턴 = 만료(`ERR_CERT_DATE_INVALID`) · 중간 인증서 누락(`unable to verify the first certificate`, 브라우저는 AIA로 가려질 수 있음) · 도메인 불일치(`ERR_CERT_COMMON_NAME_INVALID`, SAN·와일드카드는 한 라벨) · 사설/자체서명(`self-signed`·`ERR_CERT_AUTHORITY_INVALID`)**. 클라이언트 검증 끄기 대신 공인 CA 인증서·신뢰 저장소로 해결.
3. **Let's Encrypt는 ACME(HTTP-01 / DNS-01 — 와일드카드·내부망은 DNS-01)로 90일 인증서를 `certbot`·ARI로 자동 갱신(reload 훅 필수)**, **AWS ACM은 ALB·CloudFront(us-east-1)에 붙인 198일 인증서를 만료 45일 전 자동 갱신**(imported는 자동 갱신 없음). 수명은 **200일(2026) → 100일(2027) → 47일(2029)** 로 줄어드는 중이고, **만료 30/14/7일 알람**과 **CRL/OCSP·stapling**(Let's Encrypt는 2025년 OCSP 종료) 감각을 갖추면 인증서 장애는 거의 막을 수 있습니다.

---

## 다음에 이어서 볼 것

- **TLS 1.3 · QUIC(HTTP/3) 심화** — 1-RTT·0-RTT, 세션 재개, ALPN, UDP 기반 TLS(게임 실시간 트래픽)
- **mTLS와 내부 PKI** — 서비스 간 상호 인증, SPIFFE/SPIRE, ACM Private CA·HashiCorp Vault PKI, Kubernetes `cert-manager`
- **Certificate Transparency·CAA·DANE** — CT 로그(crt.sh) 모니터링, CAA 레코드 운영, DANE(TLSA)
- **키 피닝 설계** — SPKI 핀·백업 핀, 앱 버전 강제와 교체 일정, 모바일 네트워크 보안 설정(Android `networkSecurityConfig`·iOS ATS)
- **ACM Practical** — CloudFront(us-east-1) + ALB + Route53 DNS 검증, ACM 이벤트 → EventBridge → SNS 자동화, exportable 공개 인증서
- **스토리지(S3)** — 객체 스토리지·버킷 정책·멀티파트 업로드
- **모니터링(CloudWatch 지표·알람)** — 인증서 만료(`probe_ssl_earliest_cert_expiry`)·ACM 갱신 이벤트를 알림으로
- **실습 예정(로컬 노트북)** — `openssl s_client -showcerts`로 체인 확인, `cert.pem` vs `fullchain.pem` 비교, badssl.com의 만료·호스트 불일치·자체서명 사이트로 4패턴 에러 보기, `certbot --dry-run`, `curl --cert-status`로 stapling 확인
- 그 밖에 아직 안 본 주제: **스토리지(S3)**, **모니터링(CloudWatch 지표·알람)**

---

## 내가 이해한 비유

> **여기는 내가 직접 채우는 칸입니다.** 오늘 배운 **인증서 · CA 체인 · ACME 자동 갱신 · 만료 장애**를 **내 말로** 비유해 적어 보세요.
>
> - **인증서(X.509)** 를 **"______"** 에 비유해 보세요. (공개키 + 도메인(SAN) + 유효기간 + CA 서명이 들어 있는 신분증)
> - **CA 신뢰 체인(Root → Intermediate → Leaf)** 을 **"______"** 로 한 줄. (미리 믿기로 한 뿌리 기관이 중간 발급소를, 중간 발급소가 내 신분증을 서명)
> - **중간 인증서 누락**을 **"______"** 로 한 줄. (신분증은 있는데 발급 경로를 증명하는 연결 고리가 빠짐 — 브라우저만 알아서 채워 온다)
> - **도메인 불일치**를 **"______"** 로 한 줄. (신분증의 SAN 목록에 그 이름이 없음, 와일드카드는 한 칸만 덮음)
> - **HTTP-01 vs DNS-01** 을 **"______"** 로 한 줄. (80 포트에 토큰을 꽂아 보이기 vs DNS TXT에 표식 남기기 — 와일드카드·내부망은 DNS-01)
> - **Let's Encrypt 90일 + 자동 갱신**을 **"______"** 로 한 줄. (수명이 짧은 대신 certbot·ARI가 만료 전에 미리 갈아 끼운다, reload까지)
> - **ACM 자동 갱신(198일, 45일 전)과 imported 인증서**를 **"______"** 로 한 줄. (ACM이 만든 것만 관리형 자동 갱신, 가져온 것은 내가 직접)
> - **와일드카드 vs SAN** 을 **"______"** 로 한 줄. (한 라벨 전체 vs 적어 둔 이름만)
> - **CRL · OCSP** 를 **"______"** 로 한 줄. (폐기자 명단 파일 / 한 명씩 전화로 확인, stapling은 서버가 미리 받아 둔 답)
> - **만료 30 / 14 / 7일 알람**을 **"______"** 로 한 줄. (30일은 이미 자동 갱신이 한 번 실패했다는 신호)
>
> _(아직 비어 있음 — 직접 작성)_
