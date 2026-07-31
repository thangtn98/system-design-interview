# Thiết kế hệ thống Authentication & Authorization chuẩn Production
## Cho hệ sinh thái Java / Spring Boot Microservices quy mô lớn

> **Định dạng:** System Design Interview level Senior / Staff / Principal
> **Ngôn ngữ triển khai:** Java 21, Spring Boot 3.3+, Spring Security 6.3+
> **Đối tượng đọc:** Kỹ sư đang học system design + kỹ sư đang xây dựng production

---

## Mục lục

| # | Nội dung |
|---|---|
| 1 | Executive Summary |
| 2 | Clarifying Questions |
| 3 | Functional & Non-Functional Requirements |
| 4 | Core Concepts (OAuth2, OIDC, JWT, PKCE, JWKS, RBAC, ABAC, mTLS, Policy Engine) |
| 5 | Authentication vs Authorization trong Microservices |
| 6 | Architecture Options + Trade-off |
| 7 | Final Architecture + Diagram |
| 8 | Login/Token Flows cho từng loại client |
| 9 | Token Strategy |
| 10 | JWT Validation trong Spring Boot (code) |
| 11 | Authorization Model (RBAC/ABAC/ReBAC/Policy) |
| 12 | Permission Design |
| 13 | Policy Engine / Authorization Service |
| 14 | API Gateway Responsibilities |
| 15 | Service-level Authorization |
| 16 | Service-to-Service Auth |
| 17 | Multi-tenant Design |
| 18 | Session / Logout / Revocation |
| 19 | Security Hardening |
| 20 | Spring Boot Implementation Details |
| 21 | Data Model |
| 22 | API Design |
| 23 | Caching Strategy |
| 24 | Consistency khi Role/Permission thay đổi |
| 25 | Scalability & Performance Estimation |
| 26 | Failure Scenarios |
| 27 | Observability / Audit / Compliance |
| 28 | Migration Plan |
| 29 | Common Mistakes & Anti-patterns |
| 30 | Final Recommended Summary |
| 31 | Interview-style Answer (45–60 phút) |
| 32 | Follow-up Questions + Câu trả lời mẫu |

---

# 1. Executive Summary

## 1.1. Bài toán

Chúng ta có một hệ sinh thái microservices Java/Spring Boot phục vụ **4 nhóm client** rất khác nhau về mô hình bảo mật:

| Client | Đặc điểm bảo mật | Rủi ro chính |
|---|---|---|
| **Web App** (SPA/SSR) | Chạy trong browser, chịu XSS, có CSRF | Token bị đánh cắp qua XSS |
| **Mobile App** (iOS/Android) | Public client, không giữ được secret, sống lâu | Reverse engineering, token theft trên máy root |
| **Admin Portal** | Quyền cực cao, ít user, nội bộ | Account takeover → thiệt hại toàn hệ thống |
| **Partner API** | Machine-to-machine, không có "user" | Leak credential, abuse, tenant crossing |
| **Service-to-Service** | Nội bộ, độ trễ cực thấp, fan-out lớn | Lateral movement, confused deputy |

Một thiết kế "một cỡ vừa tất cả" (one-size-fits-all) sẽ **hoặc là không an toàn cho web/mobile, hoặc là quá chậm cho service-to-service**. Đó là lý do phần lớn thiết kế "dùng JWT + Spring Security" thất bại khi lên production.

## 1.2. Kiến trúc đề xuất (tóm tắt trong 12 dòng)

1. **Một IdP trung tâm duy nhất** (Keycloak self-hosted, hoặc Auth0/Okta/Cognito nếu muốn managed) làm **Authorization Server** theo chuẩn OAuth 2.1 + OIDC.
2. **Web App dùng BFF (Backend-For-Frontend) pattern**: browser giữ **cookie session `HttpOnly` + `Secure` + `SameSite=Lax`**, **KHÔNG bao giờ giữ JWT trong localStorage**. BFF giữ token thật.
3. **Mobile dùng Authorization Code + PKCE**, refresh token **rotation + reuse detection**, token gắn thiết bị bằng **DPoP** (RFC 9449).
4. **Partner API dùng `client_credentials` + mTLS-bound token** (RFC 8705), không dùng static API key.
5. **Edge (API Gateway)** làm: TLS termination, xác thực token (coarse-grained), rate limit, chuẩn hoá identity, chặn header giả mạo, tracing. Gateway **KHÔNG** làm business authorization.
6. **Token pattern "Phantom Token"**: bên ngoài phát **opaque token** (hoặc reference token), gateway đổi sang **JWT nội bộ ngắn hạn** để service downstream verify offline. Vừa có tính thu hồi tức thì, vừa có hiệu năng.
7. **Access token TTL ngắn (5–15 phút)**, ký bằng **RS256/PS256 hoặc ES256**, phân phối public key qua **JWKS** với **key rotation** có overlap.
8. **Authorization phân tầng**: Gateway (coarse) → Service (`@PreAuthorize`, scope/role) → Domain (ownership, tenant, ABAC) → Data (row-level filter).
9. **Policy Engine**: **OPA (Rego)** hoặc **Cedar** chạy **sidecar/embedded** cho ABAC; **OpenFGA (Zanzibar)** cho ReBAC (sharing, hierarchy) nếu domain cần.
10. **Service-to-service**: **mTLS bằng SPIFFE/SPIRE hoặc service mesh** làm lớp danh tính workload; **OAuth2 Token Exchange (RFC 8693)** cho luồng "on-behalf-of" user.
11. **Multi-tenant**: `tenant_id` là **claim bắt buộc**, được ép ở gateway, kiểm tra lại ở service, và ép xuống tận **row-level security / Hibernate filter**.
12. **Revocation**: kết hợp **TTL ngắn + `token_version` (epoch) per-user trong Redis + back-channel logout** thay vì blacklist toàn bộ token.

## 1.3. Ba quyết định kiến trúc quan trọng nhất

| Quyết định | Lựa chọn | Lý do một câu |
|---|---|---|
| Token ở edge | **Opaque/reference token cho browser & mobile**, JWT nội bộ | Thu hồi tức thì + không lộ claim ra client |
| Nơi ra quyết định authorization | **Phân tầng, PDP embedded ở service** | Gateway không biết business context; PDP tập trung là SPOF + latency |
| Danh tính service | **mTLS workload identity (SPIFFE)** làm nền, JWT chỉ mang user context | mTLS chống lateral movement; JWT một mình không chứng minh được "ai gọi" |

---

# 2. Clarifying Questions

> Trong interview, **hỏi trước khi vẽ** là tín hiệu Senior rõ nhất. Dưới đây là bộ câu hỏi nên hỏi, kèm **giả định mặc định** tôi sẽ dùng nếu không có câu trả lời.

## 2.1. Về quy mô & tải

| # | Câu hỏi | Giả định mặc định |
|---|---|---|
| Q1 | Bao nhiêu user đăng ký / DAU / MAU? | 10M đăng ký, 1M DAU |
| Q2 | Peak RPS ở edge? Fan-out nội bộ trung bình? | 20k RPS edge, fan-out 3× → 60k RPS nội bộ |
| Q3 | Bao nhiêu microservices? Tăng trưởng? | ~120 services, +30/năm |
| Q4 | Bao nhiêu tenant? Tenant lớn nhất chiếm bao nhiêu %? | 5.000 tenant, tenant lớn nhất 15% traffic |
| Q5 | Số partner API client? Tần suất gọi? | 300 partner, 2k RPS tổng |

## 2.2. Về nghiệp vụ & bảo mật

| # | Câu hỏi | Giả định |
|---|---|---|
| Q6 | Ngành nghề? Có chịu PCI-DSS / HIPAA / GDPR / PSD2? | Fintech-like: GDPR + SOC2, có yêu cầu audit trail 7 năm |
| Q7 | Có cần MFA? Bắt buộc cho ai? | MFA bắt buộc cho admin & giao dịch tiền; optional cho user |
| Q8 | Có cần **step-up authentication** (xác thực lại cho hành động nhạy cảm)? | Có — dùng `acr`/`amr` claim |
| Q9 | Có SSO doanh nghiệp (SAML/OIDC federation) cho khách hàng B2B? | Có, cần hỗ trợ IdP-per-tenant |
| Q10 | Có social login (Google/Apple/Facebook)? | Có |
| Q11 | Yêu cầu revocation: bao lâu thì token bị thu hồi phải chết? | ≤ 30 giây cho admin, ≤ 5 phút cho user |
| Q12 | Có yêu cầu "đăng xuất khỏi mọi thiết bị"? | Có |
| Q13 | Có delegation/impersonation (support đăng nhập hộ user)? | Có, phải audit đầy đủ |
| Q14 | Model chia sẻ tài nguyên: chỉ theo role, hay có sharing kiểu Google Drive? | Có sharing → cần ReBAC |

## 2.3. Về vận hành & ràng buộc

| # | Câu hỏi | Giả định |
|---|---|---|
| Q15 | Đã có IdP chưa? Legacy auth là gì? | Có legacy session-based monolith cần migrate |
| Q16 | Build-vs-buy: được dùng SaaS (Auth0/Okta) hay phải self-host (data residency)? | Self-host Keycloak (yêu cầu data residency VN/EU) |
| Q17 | Có service mesh (Istio/Linkerd) chưa? | Chưa, nhưng roadmap có |
| Q18 | Deploy trên K8s? Multi-region? | K8s, 2 region active-active |
| Q19 | SLA của hệ thống auth? | 99.99% (≈52 phút downtime/năm) |
| Q20 | Team size & năng lực vận hành Keycloak/OPA? | 1 platform-security team 5 người |
| Q21 | Ngân sách latency cho auth trong mỗi request? | p99 ≤ 5ms overhead ở service, ≤ 15ms ở edge |
| Q22 | Có client third-party bên ngoài dùng OAuth của mình (như "Login with Us")? | Chưa, nhưng thiết kế phải mở đường |

> **Talking point:** Câu hỏi giá trị nhất trong nhóm này là **Q11 + Q14**. Q11 quyết định JWT vs opaque token. Q14 quyết định có cần ReBAC/Zanzibar hay RBAC là đủ. Hai câu này thay đổi kiến trúc nhiều nhất.

---

# 3. Functional & Non-Functional Requirements

## 3.1. Functional Requirements

### FR-A. Authentication
- **FR-A1**: Đăng nhập username/password với password hashing chuẩn (Argon2id/bcrypt cost ≥ 12).
- **FR-A2**: Social login (Google, Apple, Facebook) qua OIDC federation.
- **FR-A3**: Enterprise SSO per-tenant (SAML 2.0 / OIDC) — tenant A dùng Azure AD, tenant B dùng Okta.
- **FR-A4**: MFA: TOTP, WebAuthn/Passkey, SMS OTP (fallback).
- **FR-A5**: Step-up authentication cho hành động nhạy cảm (chuyển tiền, đổi email).
- **FR-A6**: Remember-me / long-lived session cho mobile (refresh token 30–90 ngày).
- **FR-A7**: Đăng xuất: local logout, global logout (mọi thiết bị), back-channel logout tới các RP.
- **FR-A8**: Quản lý phiên: user xem & thu hồi từng thiết bị.
- **FR-A9**: Account recovery an toàn (email/SMS + rate limit + audit).

### FR-B. Authorization
- **FR-B1**: RBAC: role hệ thống + role theo tenant.
- **FR-B2**: Fine-grained permission (`order:read`, `order:refund`).
- **FR-B3**: Ownership check: user chỉ đọc order của chính mình.
- **FR-B4**: Tenant isolation tuyệt đối: không được đọc dữ liệu tenant khác **trong mọi trường hợp**.
- **FR-B5**: ABAC: điều kiện theo thuộc tính (số tiền, giờ, quốc gia, mức rủi ro thiết bị).
- **FR-B6**: ReBAC: chia sẻ tài nguyên (owner → editor → viewer), kế thừa theo folder/org tree.
- **FR-B7**: Delegated access: partner app hành động thay mặt user với scope giới hạn (consent).
- **FR-B8**: Impersonation cho support, có audit và giới hạn thời gian.
- **FR-B9**: Field-level & row-level authorization (ẩn cột `salary` với role thường).

### FR-C. Client & Integration
- **FR-C1**: Web SPA + SSR.
- **FR-C2**: Mobile native (iOS/Android).
- **FR-C3**: Admin portal (mạng nội bộ / VPN / IP allowlist).
- **FR-C4**: Partner API (M2M).
- **FR-C5**: Service-to-service nội bộ.
- **FR-C6**: Webhook outbound có ký (HMAC/mTLS).

### FR-D. Administration
- **FR-D1**: CRUD role/permission/policy qua Admin API.
- **FR-D2**: Audit log bất biến cho mọi thay đổi quyền.
- **FR-D3**: Access review / recertification định kỳ.
- **FR-D4**: Break-glass account (emergency access) có cảnh báo tức thì.

## 3.2. Non-Functional Requirements

| NFR | Mục tiêu | Cách đo |
|---|---|---|
| **Latency – token validation** | p50 ≤ 0.3ms, p99 ≤ 2ms (offline JWT verify tại service) | Micrometer timer `auth.jwt.verify` |
| **Latency – authorization decision** | p99 ≤ 3ms (PDP embedded/sidecar + cache) | `authz.decision.duration` |
| **Latency – login flow** | p95 ≤ 800ms end-to-end | RUM + synthetic |
| **Throughput** | 60k RPS verify nội bộ, 1.5k RPS token issuance peak | Load test |
| **Availability** | IdP 99.99%; **data plane phải survive IdP downtime** | Chaos test tắt IdP |
| **Revocation latency** | ≤ 30s (admin), ≤ 5 phút (user) | Test tự động |
| **Scalability** | Linear scale; thêm service không tăng tải IdP tuyến tính | Không introspection per-request |
| **Security** | Không bao giờ có "fail-open"; deny-by-default | Test bắt buộc |
| **Auditability** | 100% quyết định deny nhạy cảm được ghi log; giữ 7 năm | Log pipeline |
| **Compliance** | GDPR (right-to-erasure, data minimization), SOC2 | DPIA |
| **Portability** | Không lock-in một IdP: dùng chuẩn OIDC, tránh API riêng | ADR |
| **Developer experience** | Thêm endpoint mới chỉ cần 1 annotation | Starter library nội bộ |

## 3.3. Explicit Non-Goals (phạm vi loại trừ)

- Không tự viết Authorization Server từ đầu (dùng Keycloak / Spring Authorization Server).
- Không tự implement thuật toán crypto.
- Không hỗ trợ OAuth2 Implicit Flow và Resource Owner Password Credentials (đã bị OAuth 2.1 loại bỏ).

---

# 4. Core Concepts — Giải thích từ gốc

> Phần này dành cho người học. Nếu bạn đã nắm, có thể nhảy tới mục 6.

## 4.1. OAuth 2.0 — Framework **ủy quyền** (Authorization), KHÔNG phải authentication

**Vấn đề gốc OAuth giải quyết:** "Làm sao để app A truy cập dữ liệu của tôi trên hệ thống B **mà không đưa password của tôi cho A**?"

Trước OAuth, cách làm là "password anti-pattern": bạn đưa mật khẩu Gmail cho một app để nó đọc danh bạ. Cực kỳ tệ.

### 4 vai trò (roles)

```
┌──────────────┐   1. Tôi muốn app đọc dữ liệu   ┌──────────────────────┐
│Resource Owner│ ───────────────────────────────>│   Client (App)       │
│  (End User)  │                                  │  web/mobile/partner  │
└──────────────┘                                  └──────────┬───────────┘
                                                             │ 2. Xin token
                                                             v
                                              ┌──────────────────────────┐
                                              │ Authorization Server (AS)│
                                              │   = IdP = Keycloak       │
                                              └──────────┬───────────────┘
                                                         │ 3. Cấp Access Token
                                                         v
                                              ┌──────────────────────────┐
                                              │   Resource Server (RS)   │
                                              │   = Microservice của bạn │
                                              └──────────────────────────┘
```

| Vai trò | Trong hệ thống của chúng ta |
|---|---|
| **Resource Owner** | End user / admin |
| **Client** | Web BFF, Mobile app, Admin SPA, Partner app, Service khác |
| **Authorization Server** | Keycloak |
| **Resource Server** | 120 Spring Boot microservices |

### Grant Types (cách lấy token) — bảng quyết định

| Grant Type | Dùng khi nào | Còn dùng được? | Ghi chú |
|---|---|---|---|
| **Authorization Code + PKCE** | Web, Mobile, SPA, Admin | ✅ **Mặc định cho mọi user-facing** | Chuẩn duy nhất được khuyến nghị OAuth 2.1 |
| **Client Credentials** | Machine-to-machine, partner, service | ✅ | Không có user context |
| **Refresh Token** | Gia hạn access token | ✅ (bắt buộc rotation cho public client) | |
| **Device Authorization Grant** | Smart TV, CLI, IoT | ✅ | RFC 8628 |
| **Token Exchange** | Service A gọi B thay mặt user | ✅ | RFC 8693 |
| **Implicit** | (SPA cũ) | ❌ **BỎ** | Token lộ trong URL fragment, không refresh an toàn |
| **Resource Owner Password (ROPC)** | (app tự làm form login) | ❌ **BỎ** | App thấy password → phá vỡ mục đích OAuth, không hỗ trợ MFA |

> **Interview talking point:** Nếu ai đó nói "dùng password grant cho mobile app của mình vì tiện", đó là red flag. ROPC làm mất khả năng thêm MFA, social login, và bắt app xử lý password.

## 4.2. OpenID Connect (OIDC) — Lớp **xác thực** trên OAuth2

OAuth2 trả lời: *"App này được phép làm gì?"*
OIDC trả lời: *"Người dùng này **là ai**?"*

OIDC = OAuth2 + `id_token` (JWT) + `/userinfo` endpoint + discovery document.

**Discovery document** (cực quan trọng cho ops):
```
GET https://idp.example.com/realms/prod/.well-known/openid-configuration
```
Trả về:
```json
{
  "issuer": "https://idp.example.com/realms/prod",
  "authorization_endpoint": ".../protocol/openid-connect/auth",
  "token_endpoint": ".../protocol/openid-connect/token",
  "jwks_uri": ".../protocol/openid-connect/certs",
  "introspection_endpoint": ".../protocol/openid-connect/token/introspect",
  "end_session_endpoint": ".../protocol/openid-connect/logout",
  "id_token_signing_alg_values_supported": ["RS256","ES256"],
  "code_challenge_methods_supported": ["S256"]
}
```

**Ba loại token của OIDC — đừng nhầm lẫn:**

| Token | Dành cho ai đọc | Mục đích | Gửi kèm API call? |
|---|---|---|---|
| **ID Token** | **Client** (app) | Chứng minh user đã đăng nhập, chứa profile | ❌ **KHÔNG BAO GIỜ** |
| **Access Token** | **Resource Server** | Cấp quyền gọi API | ✅ Có (`Authorization: Bearer`) |
| **Refresh Token** | **Authorization Server** | Đổi lấy access token mới | ❌ Chỉ gửi tới token endpoint |

> **Lỗi kinh điển #1 trong thực tế:** Dùng `id_token` làm access token gửi tới API. `id_token` có `aud` = client_id, không phải API. Nếu API chấp nhận nó, bất kỳ client nào cũng có thể tái sử dụng token của client khác → **token confusion attack**.

## 4.3. JWT (JSON Web Token) — Token tự chứa

```
eyJhbGciOiJSUzI1NiIsImtpZCI6ImFiYzEyMyIsInR5cCI6IkpXVCJ9   <- Header (base64url)
.
eyJzdWIiOiJ1c2VyLTEyMyIsImlzcyI6Imh0dHBzOi8vaWRwLi4uIn0     <- Payload (base64url)
.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c                 <- Signature
```

**Quan trọng:** Payload chỉ là **base64url encode, KHÔNG mã hoá**. Ai có token đều đọc được nội dung. → **Không bao giờ để PII nhạy cảm (CCCD, số thẻ, địa chỉ) trong JWT.**

### Anatomy của header
```json
{
  "alg": "RS256",       // thuật toán ký
  "kid": "abc123",      // key id -> tra trong JWKS
  "typ": "at+jwt"       // RFC 9068: phân biệt access token với id token
}
```

### Claims chuẩn (RFC 7519) — phải validate hết

| Claim | Ý nghĩa | Bắt buộc validate? |
|---|---|---|
| `iss` | Issuer — ai phát hành | ✅ Phải khớp chính xác |
| `sub` | Subject — user id | ✅ |
| `aud` | Audience — token này dành cho API nào | ✅ **Rất hay bị bỏ sót** |
| `exp` | Expiration | ✅ |
| `nbf` | Not before | ✅ |
| `iat` | Issued at | ✅ (dùng cho token_version) |
| `jti` | JWT ID — unique | ✅ (dùng cho revocation/replay) |

### Thuật toán ký — bảng so sánh

| Alg | Loại | Verify speed | Sign speed | Kích thước sig | Khuyến nghị |
|---|---|---|---|---|---|
| **HS256** | Symmetric (HMAC) | Rất nhanh | Rất nhanh | 32B | ❌ Không dùng cho multi-service: mọi service phải có secret = mọi service có thể **phát hành** token |
| **RS256** | RSA-2048 | **Nhanh** (~30k ops/s/core) | Chậm (~1k ops/s) | 256B | ✅ Mặc định, tương thích rộng nhất |
| **PS256** | RSA-PSS | Tương đương RS256 | Tương đương | 256B | ✅ Tốt hơn RS256 về mặt lý thuyết (probabilistic padding) |
| **ES256** | ECDSA P-256 | Chậm hơn (~10k ops/s) | Nhanh (~15k ops/s) | 64B | ✅ Token nhỏ hơn, tốt cho mobile |
| **EdDSA** | Ed25519 | Nhanh | Nhanh | 64B | ✅ Tốt nhất về mặt kỹ thuật, nhưng hỗ trợ thư viện còn hạn chế |

> **Nhận xét Staff-level:** Với hệ thống của chúng ta, **verify nhiều hơn sign hàng chục nghìn lần** (1 lần ký, N lần verify bởi N service). Vì vậy **RS256/PS256 tối ưu hơn ES256** — RSA verify nhanh, sign chậm; ECDSA thì ngược lại. Đây là trade-off ít người để ý.

### Bảng so sánh **JWT vs Opaque Token** (quyết định kiến trúc lớn)

| Tiêu chí | JWT (self-contained) | Opaque / Reference token |
|---|---|---|
| **Validate** | Offline, chỉ cần public key | Phải gọi introspection tới IdP |
| **Latency** | ~0.05ms | ~2–20ms + network |
| **Tải lên IdP** | 0 (chỉ tải JWKS định kỳ) | **N × RPS** → IdP thành bottleneck |
| **Revocation tức thì** | ❌ Khó — token sống tới `exp` | ✅ Dễ — xoá khỏi store |
| **Lộ thông tin** | ✅ Client đọc được payload | ❌ Client không đọc được gì |
| **Kích thước** | 800B – 4KB (có thể vượt header limit!) | 32–64 byte |
| **Phụ thuộc IdP lúc runtime** | Thấp (survive IdP down) | Cao (IdP down = toàn hệ thống down) |
| **Phù hợp cho** | **Nội bộ, service-to-service** | **Bên ngoài, browser, mobile** |

> **Kết luận:** Không phải "chọn một". Dùng **cả hai** theo pattern **Phantom Token**: opaque ra ngoài, JWT vào trong. Chi tiết ở mục 9.

## 4.4. PKCE (Proof Key for Code Exchange) — RFC 7636

**Vấn đề PKCE giải quyết:** Với public client (mobile/SPA) không giữ được `client_secret`, kẻ tấn công có thể **chặn authorization code** (qua custom URL scheme bị app độc hại đăng ký trùng) rồi đổi lấy token.

**Cách hoạt động:**

```
1. Client tạo ngẫu nhiên:  code_verifier = random 43-128 ký tự
2. Tính:                   code_challenge = BASE64URL(SHA256(code_verifier))
3. /authorize?code_challenge=<challenge>&code_challenge_method=S256
4. IdP lưu challenge cùng với authorization code
5. Client gọi /token với code + code_verifier (bản gốc)
6. IdP kiểm tra: SHA256(code_verifier) == challenge đã lưu?
   -> Kẻ tấn công có code nhưng KHÔNG có verifier -> đổi token thất bại
```

```java
// Tạo PKCE pair (minh hoạ - thực tế thư viện AppAuth làm sẵn)
SecureRandom random = new SecureRandom();
byte[] bytes = new byte[64];
random.nextBytes(bytes);
String codeVerifier = Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);

MessageDigest md = MessageDigest.getInstance("SHA-256");
byte[] digest = md.digest(codeVerifier.getBytes(StandardCharsets.US_ASCII));
String codeChallenge = Base64.getUrlEncoder().withoutPadding().encodeToString(digest);
```

> **OAuth 2.1 bắt buộc PKCE cho MỌI client**, kể cả confidential client. Lý do: PKCE cũng chống được **authorization code injection** ngay cả khi có client_secret.

## 4.5. JWKS (JSON Web Key Set) — Phân phối public key

Resource Server cần public key để verify chữ ký. Hard-code key vào config là ác mộng vận hành (rotation = redeploy 120 services). JWKS giải quyết bằng cách publish key qua HTTP:

```
GET https://idp.example.com/realms/prod/protocol/openid-connect/certs
```
```json
{
  "keys": [
    { "kid": "key-2026-07", "kty": "RSA", "alg": "RS256", "use": "sig",
      "n": "0vx7agoebGcQ...", "e": "AQAB" },
    { "kid": "key-2026-04", "kty": "RSA", "alg": "RS256", "use": "sig",
      "n": "mN8kd93Jd0s...", "e": "AQAB" }
  ]
}
```

**Cơ chế:** Token header có `kid` → Resource Server tra `kid` trong JWKS cache → dùng key tương ứng verify.

**Quy tắc production về JWKS:**
1. **Cache JWKS** trong bộ nhớ (TTL 5–15 phút). Không fetch mỗi request.
2. **Chống thundering herd**: khi gặp `kid` lạ, chỉ cho phép refetch tối đa 1 lần / 30 giây (rate-limited refresh).
3. **Không tin `jku`/`x5u` header trong token** — đây là lỗ hổng SSRF/key injection kinh điển. Luôn dùng JWKS URI cấu hình sẵn.
4. **Fallback**: giữ bản JWKS cuối cùng trên đĩa; nếu IdP down, vẫn verify được.

## 4.6. RBAC — Role-Based Access Control

**Mô hình:** `User → Role → Permission → Resource`

```
Alice ──> ROLE_ORDER_MANAGER ──> order:read, order:update, order:refund
Bob   ──> ROLE_SUPPORT       ──> order:read, ticket:*
```

| Ưu điểm | Nhược điểm |
|---|---|
| Đơn giản, dễ hiểu, dễ audit | **Role explosion**: cần "manager của chi nhánh Hà Nội" → tạo role mới |
| Cache tốt, kiểm tra O(1) | Không biểu diễn được điều kiện động (số tiền, giờ) |
| Chuẩn công nghiệp, mọi tool hỗ trợ | Không biểu diễn được quan hệ (ownership, sharing) |

**Quy tắc thực chiến:** RBAC giải quyết ~70% nhu cầu. Đừng bỏ nó — hãy **bổ sung** ABAC/ReBAC cho 30% còn lại.

## 4.7. ABAC — Attribute-Based Access Control

**Mô hình:** Quyết định = f(subject attrs, resource attrs, action, environment attrs)

```
ALLOW  IF  subject.department == resource.department
      AND  subject.clearanceLevel >= resource.classification
      AND  environment.time BETWEEN 08:00 AND 18:00
      AND  environment.ipCountry == "VN"
      AND  action == "read"
```

| Ưu điểm | Nhược điểm |
|---|---|
| Cực kỳ linh hoạt, biểu đạt được rule phức tạp | Khó audit: "ai truy cập được X?" trở thành bài toán khó |
| Không bị role explosion | Cần **PIP** (Policy Information Point) để lấy attribute → latency |
| Policy tách khỏi code | Dễ viết policy sai mà không biết |

## 4.8. ReBAC — Relationship-Based Access Control (Google Zanzibar)

**Mô hình:** Quyền suy ra từ **đồ thị quan hệ**.

```
document:budget-2026#owner@user:alice
document:budget-2026#parent@folder:finance
folder:finance#viewer@group:finance-team#member
group:finance-team#member@user:bob

Câu hỏi: bob có thể xem document:budget-2026 không?
-> Duyệt đồ thị: document -> parent folder -> viewer group -> member bob -> ALLOW
```

Dùng khi domain có **chia sẻ tài nguyên, phân cấp, nhóm lồng nhau** (Google Drive, GitHub, Notion, Figma).

| Ưu điểm | Nhược điểm |
|---|---|
| Biểu diễn tự nhiên sharing & hierarchy | Cần hệ thống riêng (OpenFGA/SpiceDB) |
| Trả lời được "list mọi resource X xem được" | Consistency phức tạp (Zanzibar dùng "zookies") |
| Scale tốt (Zanzibar phục vụ Google) | Team phải học mô hình mới |

## 4.9. So sánh 3 mô hình

| Tiêu chí | RBAC | ABAC | ReBAC |
|---|---|---|---|
| **Câu hỏi trả lời** | "User có role gì?" | "Điều kiện có thoả?" | "Có đường đi trong graph?" |
| **Độ phức tạp** | Thấp | Trung bình–Cao | Cao |
| **Audit "ai xem được X"** | Dễ | **Rất khó** | Dễ (reverse lookup) |
| **Latency** | ~0 (trong token) | 1–5ms (cần attrs) | 2–20ms (graph traversal) |
| **Chi phí vận hành** | Thấp | Trung bình | Cao (hệ thống riêng) |
| **Ví dụ điển hình** | Admin portal | Giới hạn giao dịch theo số tiền | Chia sẻ tài liệu |
| **Khi nào dùng** | Luôn luôn (nền tảng) | Rule động, compliance | Sharing/hierarchy |

> **Khuyến nghị:** Bắt đầu bằng **RBAC + ownership check**. Thêm **ABAC** khi có rule động. Chỉ thêm **ReBAC** khi thực sự có sharing graph — đừng over-engineer.

## 4.10. mTLS (Mutual TLS)

TLS thường: **client verify server**. mTLS: **cả hai verify lẫn nhau** bằng certificate.

```
     Client                                    Server
       │──── ClientHello ──────────────────────>│
       │<─── ServerHello + Server Cert ─────────│
       │<─── CertificateRequest ────────────────│   <-- điểm khác biệt
       │──── Client Cert + CertVerify ─────────>│
       │<─── Finished ─────────────────────────>│
       │        [Cả hai đã xác thực nhau]        │
```

**Tại sao cần mTLS khi đã có JWT?**

| Câu hỏi | JWT trả lời được? | mTLS trả lời được? |
|---|---|---|
| User này là ai? | ✅ | ❌ |
| **Workload nào đang gọi tôi?** | ❌ (JWT có thể bị copy) | ✅ |
| Kênh truyền có bị nghe lén? | ❌ | ✅ |
| Nếu attacker vào được pod A, có gọi được service B? | ✅ có thể (copy token) | ❌ (cần private key trong TEE/memory + cert ngắn hạn) |

> **Nguyên tắc:** JWT = **user identity**. mTLS = **workload identity**. Hai lớp khác nhau, **bổ sung** cho nhau, không thay thế.

**SPIFFE/SPIRE** chuẩn hoá workload identity: mỗi workload có một **SVID** (SPIFFE Verifiable Identity Document) dạng `spiffe://prod.company.com/ns/payments/sa/payment-service`, cert xoay vòng tự động mỗi ~1 giờ.

## 4.11. Policy Engine & Mô hình XACML (PEP/PDP/PIP/PAP)

```
        ┌──────────────────────────────────────────────────┐
        │                    PAP                            │
        │  Policy Administration Point (nơi viết policy)   │
        │  Git repo chứa .rego / .cedar → CI/CD             │
        └────────────────────┬─────────────────────────────┘
                             │ publish (bundle)
                             v
┌──────────┐  request   ┌─────────┐   query attrs   ┌──────────┐
│   PEP    │──────────> │   PDP   │ ──────────────> │   PIP    │
│ (trong   │ <──────────│(OPA/    │ <────────────── │(user svc,│
│  service)│  ALLOW/DENY│ Cedar)  │                 │ Redis DB)│
└──────────┘            └─────────┘                 └──────────┘
```

| Thành phần | Vai trò | Hiện thực trong hệ thống |
|---|---|---|
| **PEP** — Policy Enforcement Point | Chặn request, hỏi PDP, thi hành quyết định | Spring Security filter / `@PreAuthorize` |
| **PDP** — Policy Decision Point | Đánh giá policy, trả ALLOW/DENY | OPA sidecar / Cedar embedded |
| **PIP** — Policy Information Point | Cung cấp attribute cần cho quyết định | User service, Redis cache, JWT claims |
| **PAP** — Policy Administration Point | Nơi tác giả viết & quản lý policy | Git + CI/CD + OPA bundle server |

> **Điểm mấu chốt:** Tách PDP khỏi code giúp **thay đổi policy mà không deploy lại service**. Đó là lợi ích lớn nhất, quan trọng hơn cả tính "linh hoạt".

---

# 5. Authentication vs Authorization trong Microservices

## 5.1. Phân biệt cơ bản

| | **Authentication (AuthN)** | **Authorization (AuthZ)** |
|---|---|---|
| **Câu hỏi** | *Bạn là ai?* | *Bạn được phép làm gì?* |
| **Xảy ra khi nào** | **Một lần** khi đăng nhập | **Mỗi request**, thậm chí nhiều lần/request |
| **Kết quả** | Identity (`sub`, `tenant_id`, `amr`) | Decision (ALLOW / DENY) |
| **HTTP status khi fail** | **401 Unauthorized** (tên gọi sai lịch sử — thực ra là "unauthenticated") | **403 Forbidden** |
| **Ai chịu trách nhiệm** | IdP (Keycloak) + Gateway | **Service sở hữu dữ liệu** |
| **Thay đổi tần suất** | Hiếm | Thường xuyên (role thay đổi) |
| **Cache được?** | Có (session/token) | Có nhưng nguy hiểm — cần invalidation tốt |
| **Có thể tập trung hoá?** | ✅ **Nên tập trung** | ⚠️ **Chỉ tập trung phần policy, không tập trung enforcement** |

> **Câu chốt cho interview:** *"Authentication nên tập trung hoá tuyệt đối — một IdP duy nhất. Authorization thì ngược lại: policy có thể tập trung, nhưng **enforcement phải phân tán về service sở hữu dữ liệu**, vì chỉ service đó mới biết đủ context nghiệp vụ."*

## 5.2. Vì sao trong microservices lại khó?

### Khó khăn 1: Identity propagation
Request đi qua Gateway → Order Service → Payment Service → Ledger Service. Ledger cần biết **user nào** khởi tạo. Nếu chỉ dùng mTLS, Ledger chỉ biết "Payment Service gọi tôi" — mất user context.

### Khó khăn 2: Confused Deputy Problem
```
User (không có quyền refund)
  ──> Order Service (CÓ quyền gọi Payment Service)
       ──> Payment Service: "Order Service bảo refund, mà Order Service được phép"
            ──> ❌ Refund thành công dù user không có quyền!
```
**Giải pháp:** Downstream phải nhận **cả** service identity **và** user context, và kiểm tra **quyền của user**, không chỉ quyền của service.

### Khó khăn 3: Không service nào biết đủ
- Gateway biết token nhưng không biết "order này thuộc về ai".
- Order Service biết ownership nhưng không biết "user này có bị suspend không".
- → Cần phân tầng, mỗi tầng làm đúng phần mình biết.

### Khó khăn 4: Tính nhất quán khi quyền thay đổi
Admin thu hồi quyền của Alice lúc 10:00:00. Access token của Alice sống tới 10:12:00. Trong 12 phút đó Alice vẫn dùng được quyền cũ. → Cần chiến lược revocation (mục 24).

## 5.3. Mô hình phân tầng authorization (rất quan trọng)

```
┌───────────────────────────────────────────────────────────────────────┐
│ TẦNG 0 — NETWORK / EDGE                                               │
│ WAF, DDoS, IP allowlist (admin portal), mTLS termination              │
│ Câu hỏi: "Request này có nên tới được hệ thống không?"                │
├───────────────────────────────────────────────────────────────────────┤
│ TẦNG 1 — GATEWAY (Coarse-grained AuthN + AuthZ)                       │
│ • Verify chữ ký token, iss/aud/exp                                    │
│ • Kiểm tra scope tối thiểu cho route (vd: /api/orders cần scope order)│
│ • Rate limit theo subject                                             │
│ • Xoá mọi header identity giả mạo từ client                           │
│ Câu hỏi: "Token có hợp lệ và có quyền chạm tới nhóm API này không?"    │
├───────────────────────────────────────────────────────────────────────┤
│ TẦNG 2 — SERVICE (Endpoint-level AuthZ)                               │
│ • @PreAuthorize("hasAuthority('order:refund')")                       │
│ • Kiểm tra tenant_id khớp                                             │
│ Câu hỏi: "User này có được gọi method này không?"                     │
├───────────────────────────────────────────────────────────────────────┤
│ TẦNG 3 — DOMAIN (Object-level AuthZ)                                  │
│ • Ownership: order.userId == principal.userId                         │
│ • ABAC: amount <= principal.refundLimit                               │
│ • ReBAC: user có quan hệ 'editor' với document này                    │
│ Câu hỏi: "User này có được tác động lên ĐỐI TƯỢNG CỤ THỂ này không?"  │
├───────────────────────────────────────────────────────────────────────┤
│ TẦNG 4 — DATA (Row/Field-level AuthZ)                                 │
│ • Hibernate @Filter tenant_id                                         │
│ • Postgres Row-Level Security                                         │
│ • Field masking (@JsonView theo role)                                 │
│ Câu hỏi: "Ngay cả khi query sai, DB có trả nhầm dữ liệu không?"       │
└───────────────────────────────────────────────────────────────────────┘
```

> **Nguyên tắc Defense in Depth:** Tầng 4 tồn tại để **cứu** khi lập trình viên quên tầng 3. Nếu chỉ có một tầng, một dòng code sai = data breach.

## 5.4. Ba nguyên tắc bất di bất dịch

1. **Deny by default.** Mọi endpoint mới mặc định bị chặn cho tới khi khai báo quyền. Cấu hình Spring Security: `.anyRequest().denyAll()` ở cuối chuỗi.
2. **Never trust the client.** Không bao giờ tin `X-User-Id` từ client. Gateway phải **strip** mọi header identity đến từ bên ngoài.
3. **Fail closed.** Nếu PDP down, JWKS không tải được, Redis lỗi → **DENY**, không phải ALLOW. (Ngoại lệ có kiểm soát: xem mục 26.)

---

# 6. Architecture Options + Trade-off

Tôi đánh giá 5 phương án thực tế. Mỗi phương án đều **có công ty lớn đang dùng** — không có phương án nào "sai tuyệt đối", chỉ có phù hợp hay không.

## Option A — Mỗi service tự xác thực (Distributed Session / DB lookup)

```
Client ──> Service A ──> Session Store (Redis/DB) ──> lookup user + roles
       ──> Service B ──> Session Store
       ──> Service C ──> Session Store
```

| Ưu | Nhược |
|---|---|
| Revocation tức thì (xoá session) | **Session store = SPOF + bottleneck** (60k RPS lookup) |
| Đơn giản với monolith | Mỗi service phải nhúng logic auth → code trùng lặp, dễ lệch |
| Không cần crypto | Latency cộng dồn ở mọi hop |
| | Không hỗ trợ được third-party client / OAuth |

**Verdict:** ❌ Không phù hợp cho 120 services. Chỉ dùng cho monolith hoặc <5 services.

## Option B — JWT stateless thuần (Gateway verify + forward nguyên token)

```
Client ──JWT──> Gateway (verify) ──JWT──> Service A ──JWT──> Service B
```

| Ưu | Nhược |
|---|---|
| Không state, scale ngang hoàn hảo | **Revocation gần như bất khả thi** |
| Latency thấp nhất | Token lộ claim ra client (browser đọc được) |
| IdP down vẫn chạy | Token to (nếu nhồi permission) → vượt header limit |
| Đơn giản để triển khai | Token bị đánh cắp qua XSS thì attacker dùng tới `exp` |

**Verdict:** ⚠️ Tốt cho **nội bộ**, rủi ro cho **browser-facing**. Đây là phương án bị lạm dụng nhiều nhất.

## Option C — Opaque token bên ngoài + Introspection ở Gateway

```
Client ──opaque──> Gateway ──introspect──> IdP
                     │
                     └──(forward opaque hoặc header)──> Services
```

| Ưu | Nhược |
|---|---|
| Revocation tức thì | **Mỗi request = 1 call tới IdP** → IdP là bottleneck cứng |
| Client không đọc được gì | Nếu IdP down → toàn bộ hệ thống down |
| Token nhỏ | Latency +2–20ms mỗi request |

**Cải tiến bắt buộc:** cache kết quả introspection ở Gateway (TTL 30–60s) → giảm 95%+ tải IdP, đổi lại revocation trễ ≤ TTL.

**Verdict:** ✅ Tốt cho edge, ❌ không được forward opaque token xuống 120 services.

## Option D — **Phantom Token / Token Handler** (Hybrid — KHUYẾN NGHỊ)

```
Browser/Mobile ──opaque token──> Gateway
                                   │ 1. introspect (cached 30s) HOẶC exchange
                                   │ 2. nhận JWT nội bộ ngắn hạn (TTL 60s)
                                   v
                         Services ──JWT──> Services (verify offline)
```

| Ưu | Nhược |
|---|---|
| ✅ Revocation tức thì ở edge | Gateway phức tạp hơn |
| ✅ Không lộ claim ra client | Cần cache tốt để tránh tải IdP |
| ✅ Nội bộ verify offline, 0.05ms | Thêm một khái niệm cho team học |
| ✅ Token nội bộ TTL cực ngắn (60s) → blast radius nhỏ | |
| ✅ Có thể enrich claim ở gateway (tenant, device risk) | |

**Verdict:** ✅✅ **Phương án chọn.** Đây là pattern được Curity, Netflix, và nhiều fintech dùng.

## Option E — Service Mesh + External Authorization (Istio `ext_authz` + OPA)

```
Client ──> Gateway ──> [Envoy sidecar] ──ext_authz──> [OPA sidecar] ──> App container
```

| Ưu | Nhược |
|---|---|
| Auth tách hoàn toàn khỏi code app | Vận hành mesh rất nặng (team 5 người khó) |
| Đồng nhất cho cả non-Java service | Sidecar tăng latency ~1–3ms/hop |
| mTLS tự động toàn bộ | Debug khó ("tại sao 403?" trở thành cuộc điều tra) |
| Policy update không cần deploy | Sidecar không biết business context (chỉ thấy HTTP) |

**Verdict:** ✅ Bổ sung tốt cho **mTLS + coarse authz**, ❌ **không thay thế** được authorization tầng domain.

## 6.1. Bảng so sánh tổng hợp

| Tiêu chí | A: Session | B: JWT thuần | C: Opaque+Introspect | **D: Phantom** | E: Mesh |
|---|---|---|---|---|---|
| Latency nội bộ | ❌ Cao | ✅ Rất thấp | ❌ Cao | ✅ Rất thấp | 🟡 Trung bình |
| Revocation | ✅ Tức thì | ❌ Kém | ✅ Tức thì | ✅ Tức thì | 🟡 Tuỳ |
| Chịu được IdP down | ❌ | ✅ | ❌ | 🟡 (cache) | 🟡 |
| Bảo mật browser | 🟡 | ❌ | ✅ | ✅ | 🟡 |
| Scale với 120 services | ❌ | ✅ | ❌ | ✅ | ✅ |
| Độ phức tạp vận hành | Thấp | Thấp | Trung bình | **Trung bình** | **Rất cao** |
| Hỗ trợ third-party client | ❌ | ✅ | ✅ | ✅ | ✅ |
| **Điểm tổng** | 3/10 | 6/10 | 5/10 | **9/10** | 7/10 |

## 6.2. Quyết định cuối (ADR tóm tắt)

> **ADR-001:** Chọn **Option D (Phantom Token)** làm nền, **bổ sung Option E** (mTLS qua SPIFFE hoặc mesh) cho lớp workload identity, và **PDP embedded/sidecar** cho ABAC.
>
> **Lý do:** Cân bằng tốt nhất giữa revocation latency (yêu cầu ≤30s cho admin) và throughput nội bộ (60k RPS), đồng thời không đưa IdP vào critical path của mọi request nội bộ.
>
> **Chấp nhận đánh đổi:** Gateway phức tạp hơn và trở thành component quan trọng cần HA cao.

---

# 7. Final Architecture

## 7.1. ASCII Diagram (toàn cảnh)

```
                    INTERNET
                        │
        ┌───────────────┴────────────────┐
        │      CDN / WAF / DDoS          │
        └───────────────┬────────────────┘
                        │
   ┌────────────────────┼─────────────────────┬──────────────────┐
   │                    │                     │                  │
┌──v────────┐    ┌──────v──────┐      ┌───────v──────┐   ┌───────v────────┐
│ Web SPA   │    │ Mobile App  │      │ Admin Portal │   │ Partner Server │
│(browser)  │    │(iOS/Android)│      │ (SPA + VPN)  │   │  (M2M, mTLS)   │
└──┬────────┘    └──────┬──────┘      └───────┬──────┘   └───────┬────────┘
   │ cookie             │ opaque AT           │ cookie           │ mTLS +
   │ HttpOnly           │ + DPoP              │ HttpOnly         │ client_credentials
   │                    │                     │                  │
┌──v────────┐           │              ┌──────v──────┐           │
│  BFF      │           │              │  Admin BFF  │           │
│(Spring    │           │              │             │           │
│ Boot)     │           │              └──────┬──────┘           │
└──┬────────┘           │                     │                  │
   │                    │                     │                  │
   └────────────┬───────┴─────────────────────┴──────────────────┘
                │
    ┌───────────v─────────────────────────────────────────────┐
    │              API GATEWAY (Spring Cloud Gateway)          │
    │  ┌────────────────────────────────────────────────────┐ │
    │  │ 1. Strip untrusted headers (X-User-*, X-Tenant-*)  │ │
    │  │ 2. Token introspection (cache 30s) HOẶC JWT verify │ │
    │  │ 3. Phantom token exchange -> internal JWT (TTL 60s)│ │
    │  │ 4. Coarse scope check theo route                   │ │
    │  │ 5. Rate limit theo sub / client_id / tenant        │ │
    │  │ 6. Inject trace-id, tenant-id, correlation-id      │ │
    │  └────────────────────────────────────────────────────┘ │
    └───────┬────────────────────────────────────┬────────────┘
            │ internal JWT (RS256, 60s)          │
            │ + mTLS                             │
   ┌────────v────────┐  ┌──────────────┐  ┌──────v──────────┐
   │ Order Service   │  │ User Service │  │ Payment Service │
   │ ┌─────────────┐ │  │              │  │ ┌─────────────┐ │
   │ │ Spring Sec  │ │  │              │  │ │ Spring Sec  │ │
   │ │ ResourceSrv │ │  │              │  │ │ ResourceSrv │ │
   │ ├─────────────┤ │  │              │  │ ├─────────────┤ │
   │ │ PEP         │ │  │              │  │ │ PEP         │ │
   │ │ @PreAuthorize│ │  │              │  │ │             │ │
   │ ├─────────────┤ │  │              │  │ ├─────────────┤ │
   │ │ OPA sidecar │<┼──┼── bundle ────┼──┼>│ OPA sidecar │ │
   │ │ (PDP)       │ │  │              │  │ │ (PDP)       │ │
   │ └─────────────┘ │  │              │  │ └─────────────┘ │
   └────────┬────────┘  └──────┬───────┘  └──────┬──────────┘
            │                  │                  │
            └──── mTLS + Token Exchange (RFC 8693) ┘
            │
   ┌────────v──────────────────────────────────────────────────┐
   │  Postgres (Row-Level Security, tenant_id NOT NULL)        │
   └───────────────────────────────────────────────────────────┘

  ═══════════════ CONTROL PLANE ═══════════════════════════════
   ┌──────────────────┐   ┌──────────────┐   ┌───────────────┐
   │ Keycloak (IdP)   │   │ Redis Cluster│   │ OpenFGA       │
   │ - OIDC/OAuth2    │   │ - session    │   │ (ReBAC store) │
   │ - Realm/tenant   │   │ - token_ver  │   │               │
   │ - MFA, federation│   │ - deny-list  │   └───────────────┘
   │ - JWKS           │   │ - introspect │
   └────────┬─────────┘   │   cache      │   ┌───────────────┐
            │             └──────────────┘   │ OPA Bundle    │
   ┌────────v─────────┐   ┌──────────────┐   │ Server (Git)  │
   │ Postgres (IdP DB)│   │ SPIRE Server │   └───────────────┘
   └──────────────────┘   │ (workload ID)│
                          └──────────────┘
   ┌──────────────────────────────────────────────────────────┐
   │ Observability: OTel -> Tempo/Jaeger, Prometheus, Loki     │
   │ Audit: Kafka -> S3 (WORM, 7 năm) + SIEM                   │
   └──────────────────────────────────────────────────────────┘
```

## 7.2. Mermaid Diagram (component view)

```mermaid
graph TB
    subgraph Clients
        WEB[Web SPA]
        MOB[Mobile App]
        ADM[Admin Portal]
        PTN[Partner Server]
    end

    subgraph Edge
        WAF[CDN / WAF]
        BFF[BFF - Token Handler]
        GW[API Gateway<br/>Spring Cloud Gateway]
    end

    subgraph ControlPlane[Control Plane]
        IDP[(Keycloak IdP<br/>OAuth2 / OIDC)]
        REDIS[(Redis Cluster<br/>session, token_version)]
        FGA[(OpenFGA<br/>ReBAC)]
        BUNDLE[OPA Bundle Server]
        SPIRE[(SPIRE Server<br/>workload identity)]
    end

    subgraph DataPlane[Data Plane - Microservices]
        ORD[Order Service<br/>+ OPA sidecar]
        USR[User Service]
        PAY[Payment Service<br/>+ OPA sidecar]
        LED[Ledger Service]
    end

    DB[(PostgreSQL<br/>Row-Level Security)]
    AUDIT[[Kafka - Audit Stream]]

    WEB -->|HttpOnly cookie| BFF
    ADM -->|HttpOnly cookie + MFA| BFF
    MOB -->|opaque AT + DPoP| WAF
    PTN -->|mTLS + client_credentials| WAF

    BFF --> WAF
    WAF --> GW

    GW -->|introspect / exchange| IDP
    GW -->|cache lookup| REDIS
    GW -->|internal JWT 60s + mTLS| ORD
    GW -->|internal JWT 60s + mTLS| USR
    GW -->|internal JWT 60s + mTLS| PAY

    ORD -->|Token Exchange RFC8693| IDP
    ORD -->|mTLS + on-behalf-of JWT| PAY
    PAY -->|mTLS| LED

    ORD --> FGA
    BUNDLE -.policy bundle.-> ORD
    BUNDLE -.policy bundle.-> PAY
    SPIRE -.SVID cert 1h.-> ORD
    SPIRE -.SVID cert 1h.-> PAY

    ORD --> DB
    PAY --> DB
    ORD --> AUDIT
    PAY --> AUDIT
    IDP --> AUDIT
```

## 7.3. Bảng trách nhiệm từng component

| Component | Trách nhiệm | KHÔNG chịu trách nhiệm |
|---|---|---|
| **CDN/WAF** | DDoS, bot, OWASP rules, geo-block | Business logic |
| **BFF** | Giữ token, đổi cookie↔token, CSRF, session | Authorization nghiệp vụ |
| **API Gateway** | Verify token, coarse scope, rate limit, header hygiene | Ownership, ABAC |
| **Keycloak** | AuthN, MFA, federation, token issuance, JWKS | Fine-grained AuthZ nghiệp vụ |
| **Microservice** | AuthZ nghiệp vụ, tenant check, ownership | Password, MFA |
| **OPA/Cedar** | Đánh giá policy ABAC | Lưu trữ identity |
| **OpenFGA** | Quan hệ ReBAC | Authentication |
| **SPIRE** | Workload identity, cert rotation | User identity |
| **Redis** | Session, token_version, cache | Nguồn sự thật về quyền |
| **PostgreSQL** | Nguồn sự thật (role, permission, tenant), RLS | — |

---

# 8. Login & Token Flows chi tiết

## 8.1. Web App — BFF Pattern (Authorization Code + PKCE)

> **Tại sao BFF?** Trong browser, **mọi nơi lưu token đều có thể bị XSS đọc được** (localStorage, sessionStorage, memory qua JS injection). Cách duy nhất an toàn là **không để token trong browser**. BFF giữ token, browser chỉ có cookie `HttpOnly` — JavaScript không đọc được.

### Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser SPA
    participant BFF as BFF Spring Boot
    participant IDP as Keycloak
    participant GW as API Gateway
    participant SVC as Order Service

    B->>BFF: "GET /bff/login"
    BFF->>BFF: "Create state, nonce, code_verifier<br>Save to server-side session"
    BFF-->>B: "302 Redirect to IDP authorize<br>client_id, redirect_uri, scope, state, nonce, code_challenge"

    B->>IDP: "GET /authorize"
    IDP-->>B: "Login page and MFA if needed"
    B->>IDP: "POST credentials and OTP"
    IDP-->>B: "302 Redirect to BFF callback with code and state"

    B->>BFF: "GET /callback with code and state"
    BFF->>BFF: "Validate state against session"
    BFF->>IDP: "POST /token<br>authorization_code, code_verifier, client_secret"
    IDP-->>BFF: "id_token, access_token, refresh_token"

    BFF->>BFF: "Verify id_token<br>signature, issuer, audience, nonce, expiry<br>Store AT and RT in Redis session<br>Do not return tokens to browser"
    BFF-->>B: "Set-Cookie SESSION opaque<br>HttpOnly, Secure, SameSite Lax, Path /"

    Note over B,BFF: "From now browser only uses cookie"

    B->>BFF: "GET /bff/api/orders with cookie and X-CSRF-Token"
    BFF->>BFF: "Validate CSRF token<br>Get access_token from session"
    BFF->>GW: "GET /api/orders with Bearer access_token"
    GW->>GW: "Verify or introspect token<br>Create internal JWT"
    GW->>SVC: "GET /orders with internal JWT and mTLS"
    SVC-->>GW: "200 orders"
    GW-->>BFF: "200 OK"
    BFF-->>B: "200 JSON without token"
```

### Từng bước chi tiết + lý do bảo mật

| Bước | Hành động | Chống được tấn công gì |
|---|---|---|
| 2 | `state` ngẫu nhiên ≥128 bit lưu server-side | **CSRF trên authorization endpoint** |
| 2 | `nonce` ngẫu nhiên, kiểm tra trong `id_token` | **Token replay** |
| 2 | `code_challenge = S256(verifier)` | **Authorization code interception & injection** |
| 3 | `redirect_uri` phải **khớp tuyệt đối** (exact match) trong IdP | **Open redirect / token exfiltration** |
| 12 | Cookie `HttpOnly` | **XSS đọc token** |
| 12 | Cookie `Secure` | **Sniffing trên HTTP** |
| 12 | Cookie `SameSite=Lax` | **CSRF** |
| 14 | CSRF token riêng (double-submit hoặc synchronizer) | CSRF cho request không phải GET |

### Code BFF (Spring Boot 3 — `oauth2Client` + session)

```java
@Configuration
@EnableWebSecurity
public class BffSecurityConfig {

    @Bean
    SecurityFilterChain bffChain(HttpSecurity http,
                                 ClientRegistrationRepository repo) throws Exception {
        // Resolver này ép PKCE cho MỌI client, kể cả confidential client
        var authzResolver = new DefaultOAuth2AuthorizationRequestResolver(
                repo, "/oauth2/authorization");
        authzResolver.setAuthorizationRequestCustomizer(
                OAuth2AuthorizationRequestCustomizers.withPkce());

        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/bff/public/**", "/actuator/health").permitAll()
                .anyRequest().authenticated())     // deny-by-default
            .oauth2Login(oauth -> oauth
                .authorizationEndpoint(e -> e.authorizationRequestResolver(authzResolver))
                .userInfoEndpoint(u -> u.oidcUserService(oidcUserService()))
                .defaultSuccessUrl("/", true))
            .logout(logout -> logout
                .logoutSuccessHandler(oidcLogoutSuccessHandler(repo))  // RP-initiated logout
                .deleteCookies("SESSION")
                .invalidateHttpSession(true))
            .csrf(csrf -> csrf
                // Cookie chứa CSRF token KHÔNG HttpOnly để JS đọc và gửi lại qua header
                .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
                .csrfTokenRequestHandler(new SpaCsrfTokenRequestHandler()))
            .sessionManagement(s -> s
                .sessionFixation().newSession()      // đổi session id sau login
                .maximumSessions(5)                   // giới hạn thiết bị
                .maxSessionsPreventsLogin(false))
            .headers(h -> h
                .contentSecurityPolicy(csp -> csp.policyDirectives(
                    "default-src 'self'; script-src 'self'; object-src 'none'; " +
                    "frame-ancestors 'none'; base-uri 'self'"))
                .httpStrictTransportSecurity(hsts -> hsts
                    .includeSubDomains(true).maxAgeInSeconds(31536000)));
        return http.build();
    }

    /** RP-Initiated Logout: đăng xuất cả ở IdP, không chỉ ở BFF. */
    private LogoutSuccessHandler oidcLogoutSuccessHandler(ClientRegistrationRepository repo) {
        var handler = new OidcClientInitiatedLogoutSuccessHandler(repo);
        handler.setPostLogoutRedirectUri("{baseUrl}/logged-out");
        return handler;
    }

    @Bean
    OAuth2AuthorizedClientManager authorizedClientManager(
            ClientRegistrationRepository repo,
            OAuth2AuthorizedClientRepository clients) {
        var provider = OAuth2AuthorizedClientProviderBuilder.builder()
                .authorizationCode()
                .refreshToken(b -> b.clockSkew(Duration.ofSeconds(30)))
                .build();
        var manager = new DefaultOAuth2AuthorizedClientManager(repo, clients);
        manager.setAuthorizedClientProvider(provider);
        return manager;
    }
}
```

**Giải thích code:**
- `withPkce()`: bật PKCE ở phía Spring — Spring tự sinh `code_verifier`, lưu trong `HttpSession`, và gửi `code_challenge`.
- `CookieCsrfTokenRepository.withHttpOnlyFalse()`: SPA cần đọc cookie `XSRF-TOKEN` bằng JS để đặt vào header `X-XSRF-TOKEN`. Đây là **double-submit cookie**. Session cookie vẫn `HttpOnly`.
- `sessionFixation().newSession()`: chống **session fixation attack** — attacker ép victim dùng session id do attacker biết trước.
- `maximumSessions(5)`: giới hạn số thiết bị đăng nhập đồng thời.
- `OidcClientInitiatedLogoutSuccessHandler`: gọi `end_session_endpoint` của Keycloak để **thực sự** đăng xuất, không chỉ xoá cookie local (nếu chỉ xoá cookie, user bấm login lại sẽ vào thẳng vì IdP session còn sống → user tưởng chưa logout).

### Proxy từ BFF tới Gateway (đính token)

```java
@Component
@RequiredArgsConstructor
public class BffApiProxyFilter implements Filter {

    private final OAuth2AuthorizedClientManager clientManager;
    private final RestClient restClient;   // trỏ tới API Gateway

    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
            throws IOException, ServletException {
        HttpServletRequest request = (HttpServletRequest) req;
        if (!request.getRequestURI().startsWith("/bff/api/")) {
            chain.doFilter(req, res);
            return;
        }
        var auth = SecurityContextHolder.getContext().getAuthentication();
        var authorizeRequest = OAuth2AuthorizeRequest
                .withClientRegistrationId("keycloak")
                .principal(auth)
                .build();
        // Manager tự refresh access token nếu sắp hết hạn -> browser không bao giờ thấy RT
        OAuth2AuthorizedClient client = clientManager.authorize(authorizeRequest);
        String accessToken = client.getAccessToken().getTokenValue();

        String downstreamPath = request.getRequestURI().replaceFirst("/bff/api", "/api");
        var response = restClient.method(HttpMethod.valueOf(request.getMethod()))
                .uri(downstreamPath)
                .header(HttpHeaders.AUTHORIZATION, "Bearer " + accessToken)
                .header("X-Correlation-Id", MDC.get("correlationId"))
                .body(request.getInputStream().readAllBytes())
                .retrieve()
                .toEntity(byte[].class);

        ((HttpServletResponse) res).setStatus(response.getStatusCode().value());
        res.getOutputStream().write(response.getBody());
    }
}
```

**Điểm quan trọng:** `clientManager.authorize()` tự động dùng refresh token khi access token gần hết hạn. Browser **không bao giờ** biết đến sự tồn tại của refresh token.

## 8.2. Mobile App — Authorization Code + PKCE + DPoP

Mobile là **public client**: không thể giữ `client_secret` (APK/IPA bị decompile). Vì vậy PKCE là bắt buộc.

```mermaid
sequenceDiagram
    autonumber
    participant App as Mobile App
    participant Tab as System Browser<br/>(ASWebAuthSession/Custom Tab)
    participant IDP as Keycloak
    participant KS as Keystore/Keychain
    participant GW as API Gateway

    App->>App: Sinh code_verifier + state
    App->>KS: Sinh cặp khoá DPoP (P-256) trong Secure Enclave
    App->>Tab: Mở /authorize?...&code_challenge=S256
    Note over Tab: KHÔNG dùng WebView!<br/>WebView cho phép app đọc credential
    Tab->>IDP: Login + MFA / Biometric
    IDP-->>Tab: 302 com.app://callback?code=xxx
    Tab-->>App: Deep link trả code
    App->>IDP: POST /token (code, code_verifier)<br/>Header: DPoP: <JWT ký bằng khoá riêng>
    IDP->>IDP: Verify PKCE + gắn token với jkt (thumbprint khoá công khai)
    IDP-->>App: access_token (token_type=DPoP), refresh_token, id_token
    App->>KS: Lưu refresh_token vào Keychain/Keystore<br/>(hardware-backed, requireUserAuth)

    App->>GW: GET /api/orders<br/>Authorization: DPoP <at><br/>DPoP: <proof JWT chứa htm,htu,iat,ath>
    GW->>GW: Verify proof: khớp jkt trong AT?<br/>htu khớp URL? iat trong 60s? jti chưa dùng?
    GW-->>App: 200
```

### Tại sao cần DPoP (RFC 9449)?

| | Bearer token thường | DPoP-bound token |
|---|---|---|
| Attacker copy được token | ✅ Dùng được ngay | ❌ Không có private key → không tạo được proof |
| Yêu cầu | Không | Client phải có cặp khoá |
| Chống được | — | **Token theft, token replay** |

**Cấu trúc DPoP proof JWT:**
```json
// header
{ "typ": "dpop+jwt", "alg": "ES256", "jwk": { "kty":"EC","crv":"P-256","x":"...","y":"..." } }
// payload
{
  "jti": "e1j3V_bK",                       // unique -> chống replay
  "htm": "GET",                            // HTTP method
  "htu": "https://api.example.com/orders", // HTTP URI
  "iat": 1769884800,
  "ath": "fUHyO2r2Z3DZ53EsNrWBb0..."       // SHA256 của access token
}
```
Access token chứa `cnf.jkt` = SHA256 thumbprint của public key. Server kiểm tra `jkt` trong AT khớp với `jwk` trong proof.

### Checklist bảo mật mobile

| Yêu cầu | Chi tiết |
|---|---|
| ✅ Dùng `ASWebAuthenticationSession` (iOS) / `Chrome Custom Tabs` (Android) | **Tuyệt đối không WebView** — WebView cho phép app đọc password người dùng nhập |
| ✅ Redirect URI: **Universal Link / App Link** (HTTPS) thay vì custom scheme | Custom scheme có thể bị app khác đăng ký trùng → **hijack** |
| ✅ Refresh token trong Keychain/Keystore hardware-backed | Chống đọc trên máy root/jailbreak |
| ✅ Refresh token **rotation + reuse detection** | Nếu RT cũ bị dùng lại → thu hồi cả family |
| ✅ Certificate pinning (pin tới intermediate CA, không pin leaf) | Chống MITM; pin leaf gây outage khi đổi cert |
| ✅ Không log token, không đặt token trong URL | |
| ✅ Kiểm tra jailbreak/root → hạ cấp quyền hoặc yêu cầu step-up | |

## 8.3. Admin Portal — Bảo mật cao nhất

Admin có quyền huỷ hoại toàn hệ thống → áp dụng lớp bảo vệ dày nhất.

```
┌──────────────────────────────────────────────────────────────────┐
│ Admin Portal — Defense in Depth                                  │
├──────────────────────────────────────────────────────────────────┤
│ L1  Network:  VPN bắt buộc HOẶC IP allowlist + mTLS device cert  │
│ L2  AuthN:    OIDC + WebAuthn/Passkey BẮT BUỘC (phishing-proof)  │
│               KHÔNG dùng SMS OTP (SIM swap)                       │
│ L3  Session:  TTL 15 phút, idle timeout 5 phút, absolute 8 giờ   │
│ L4  Token:    access_token TTL 5 phút, không refresh im lặng     │
│ L5  Step-up:  Hành động phá huỷ (xoá tenant, đổi quyền) yêu cầu  │
│               xác thực lại (acr=high, max_age=300)                │
│ L6  Approval: Hành động cực nhạy cảm cần 2 người duyệt (4-eyes)  │
│ L7  Audit:    100% hành động ghi log bất biến + cảnh báo realtime │
│ L8  Realm:    Realm Keycloak RIÊNG cho admin (tách hoàn toàn      │
│               khỏi realm user — không dùng chung account)         │
└──────────────────────────────────────────────────────────────────┘
```

### Step-up authentication — code

```java
@RestController
@RequestMapping("/admin/tenants")
public class TenantAdminController {

    /**
     * Xoá tenant = hành động phá huỷ.
     * Yêu cầu: quyền tenant:delete + đã xác thực mạnh trong vòng 5 phút.
     */
    @DeleteMapping("/{tenantId}")
    @PreAuthorize("hasAuthority('tenant:delete') and @stepUp.recentStrongAuth(authentication, 300)")
    public ResponseEntity<Void> deleteTenant(@PathVariable String tenantId,
                                             @RequestHeader("X-Approval-Ticket") String ticket) {
        approvalService.verifyFourEyes(ticket, tenantId);  // cần người thứ 2 duyệt
        tenantService.softDelete(tenantId);
        return ResponseEntity.noContent().build();
    }
}

@Component("stepUp")
public class StepUpAuthorizer {

    private static final Set<String> STRONG_AMR = Set.of("hwk", "swk", "mfa", "otp", "pop");

    /**
     * Kiểm tra ACR (Authentication Context Class Reference) và AMR
     * (Authentication Methods References) trong token.
     * auth_time là thời điểm user THỰC SỰ nhập credential,
     * khác iat (thời điểm token được phát) — refresh token không làm mới auth_time.
     */
    public boolean recentStrongAuth(Authentication authentication, long maxAgeSeconds) {
        if (!(authentication instanceof JwtAuthenticationToken jwtAuth)) return false;
        Jwt jwt = jwtAuth.getToken();

        String acr = jwt.getClaimAsString("acr");
        if (!"high".equals(acr) && !"urn:mace:incommon:iap:silver".equals(acr)) {
            List<String> amr = jwt.getClaimAsStringList("amr");
            if (amr == null || amr.stream().noneMatch(STRONG_AMR::contains)) {
                throw new StepUpRequiredException("acr=high");   // -> 401 + WWW-Authenticate
            }
        }
        Instant authTime = Optional.ofNullable(jwt.getClaim("auth_time"))
                .map(v -> Instant.ofEpochSecond(((Number) v).longValue()))
                .orElseThrow(() -> new StepUpRequiredException("auth_time missing"));

        if (authTime.isBefore(Instant.now().minusSeconds(maxAgeSeconds))) {
            throw new StepUpRequiredException("max_age=" + maxAgeSeconds);
        }
        return true;
    }
}

/**
 * Trả về 401 với WWW-Authenticate chuẩn RFC 9470 (OAuth Step-up Challenge)
 * để client biết phải làm gì -> redirect tới IdP với acr_values=high&max_age=0
 */
@RestControllerAdvice
public class StepUpExceptionHandler {
    @ExceptionHandler(StepUpRequiredException.class)
    public ResponseEntity<ProblemDetail> handle(StepUpRequiredException ex) {
        var pd = ProblemDetail.forStatus(HttpStatus.UNAUTHORIZED);
        pd.setTitle("Step-up authentication required");
        pd.setDetail(ex.getMessage());
        return ResponseEntity.status(401)
                .header(HttpHeaders.WWW_AUTHENTICATE,
                    "Bearer error=\"insufficient_user_authentication\", " +
                    "error_description=\"Strong authentication required\", " +
                    "acr_values=\"high\", max_age=\"300\"")
                .body(pd);
    }
}
```

**Giải thích:** `auth_time` là claim then chốt mà nhiều người bỏ qua. Khi client dùng refresh token, `iat` mới nhưng `auth_time` **giữ nguyên** — nhờ vậy ta biết user thực sự nhập credential từ bao giờ.

## 8.4. Partner API — Client Credentials + mTLS

```mermaid
sequenceDiagram
    autonumber
    participant P as Partner Server
    participant IDP as Keycloak
    participant GW as API Gateway
    participant SVC as Service

    Note over P,IDP: Onboarding (một lần): partner gửi CSR,<br/>ta ký cert hoặc đăng ký cert của họ vào client config
    P->>IDP: POST /token (mTLS handshake bằng client cert)<br/>grant_type=client_credentials<br/>scope=partner.orders.read partner.orders.create
    IDP->>IDP: Xác thực bằng cert (tls_client_auth)<br/>KHÔNG dùng client_secret
    IDP-->>P: access_token với cnf.x5t#S256 = thumbprint cert<br/>expires_in=900
    P->>GW: GET /partner/v1/orders (mTLS + Bearer)
    GW->>GW: 1. Cert của TLS connection khớp cnf.x5t#S256? (RFC 8705)<br/>2. scope hợp lệ cho route?<br/>3. rate limit theo client_id<br/>4. IP allowlist theo partner
    GW->>SVC: internal JWT (act=partner:acme, tenant=acme)
    SVC->>SVC: Ép filter tenant_id = 'acme'
    SVC-->>GW: 200 (chỉ dữ liệu của acme)
```

### Vì sao **không** dùng static API key?

| | API Key tĩnh | OAuth2 client_credentials + mTLS |
|---|---|---|
| Hết hạn | Không (sống mãi tới khi thu hồi thủ công) | Token 15 phút |
| Phạm vi quyền | Toàn phần hoặc thô | Scope chi tiết |
| Rotation | Đau đớn, downtime | Tự động (cert rotation) |
| Nếu leak trong log | Thảm hoạ vĩnh viễn | Chỉ 15 phút, và cần cả private key |
| Audit | Kém | Đầy đủ (client_id, scope, jti) |
| Chuẩn hoá | Không | RFC 6749 + RFC 8705 |

### Cấu hình rate limit per-partner ở Gateway

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: partner-orders
          uri: lb://order-service
          predicates:
            - Path=/partner/v1/orders/**
          filters:
            - name: RequestRateLimiter
              args:
                key-resolver: "#{@partnerClientKeyResolver}"
                redis-rate-limiter.replenishRate: 100      # 100 req/s ổn định
                redis-rate-limiter.burstCapacity: 300      # cho phép burst 300
                redis-rate-limiter.requestedTokens: 1
            - name: CircuitBreaker
              args:
                name: partnerOrders
                fallbackUri: forward:/fallback/partner
```

```java
@Bean
KeyResolver partnerClientKeyResolver() {
    return exchange -> ReactiveSecurityContextHolder.getContext()
        .map(ctx -> (JwtAuthenticationToken) ctx.getAuthentication())
        .map(auth -> auth.getToken().getClaimAsString("client_id"))
        .defaultIfEmpty("anonymous");
}
```

## 8.5. Service-to-Service — 3 mô hình

### Mô hình 1: mTLS thuần (không có user context)

Dùng cho: batch job, cron, replication, health check.

```
Order Service ──[mTLS: spiffe://prod/ns/order/sa/order-svc]──> Inventory Service
Inventory kiểm tra: "SPIFFE ID này có trong allowlist gọi tôi không?"
```

### Mô hình 2: Client Credentials (service có identity riêng)

```java
// Service tự lấy token cho chính mình
@Bean
OAuth2AuthorizedClientManager serviceClientManager(
        ClientRegistrationRepository repo,
        OAuth2AuthorizedClientService service) {
    var provider = OAuth2AuthorizedClientProviderBuilder.builder()
            .clientCredentials(c -> c.clockSkew(Duration.ofSeconds(60)))
            .build();
    var manager = new AuthorizedClientServiceOAuth2AuthorizedClientManager(repo, service);
    manager.setAuthorizedClientProvider(provider);
    return manager;
}
```

### Mô hình 3: Token Exchange / On-Behalf-Of (RFC 8693) — **quan trọng nhất**

Giải quyết **Confused Deputy**: Payment Service cần biết **user** nào đứng sau, không chỉ "Order Service gọi tôi".

```mermaid
sequenceDiagram
    autonumber
    participant GW as Gateway
    participant ORD as Order Service
    participant IDP as Keycloak
    participant PAY as Payment Service

    GW->>ORD: POST /orders/123/refund<br/>Bearer <user JWT: sub=alice, scope=order.write>
    ORD->>ORD: Kiểm tra alice có quyền order:refund + ownership
    ORD->>IDP: POST /token<br/>grant_type=urn:ietf:params:oauth:grant-type:token-exchange<br/>subject_token=<user JWT><br/>subject_token_type=access_token<br/>audience=payment-service<br/>scope=payment.refund<br/>(client auth = mTLS của order-service)
    IDP->>IDP: Kiểm tra:<br/>- order-service được phép exchange? <br/>- alice có scope payment.refund?<br/>- downscoping: chỉ cấp scope nhỏ hơn hoặc bằng
    IDP-->>ORD: access_token mới:<br/>sub=alice (user gốc giữ nguyên)<br/>act={sub: "order-service"} (actor claim)<br/>aud=payment-service<br/>scope=payment.refund<br/>exp=+120s
    ORD->>PAY: POST /payments/refund + Bearer <exchanged token> + mTLS
    PAY->>PAY: aud khớp mình? sub=alice có quyền? act được ghi audit
    PAY-->>ORD: 200
```

**Token sau khi exchange:**
```json
{
  "iss": "https://idp.example.com/realms/prod",
  "sub": "alice",                          // user gốc — KHÔNG đổi
  "act": { "sub": "order-service" },       // actor: ai đang hành động thay
  "aud": "payment-service",                // CHỈ dùng được cho payment-service
  "scope": "payment.refund",               // downscoped
  "tenant_id": "acme",
  "exp": 1769884920,                       // 2 phút
  "jti": "9f3a..."
}
```

**Ba lợi ích:**
1. `aud` bị thu hẹp → token bị leak cũng chỉ dùng được cho một service.
2. `scope` bị downscope → nguyên tắc least privilege.
3. `act` claim → audit trail đầy đủ: *"alice, thông qua order-service, đã refund"*.

### Bảng chọn mô hình S2S

| Tình huống | Mô hình | Lý do |
|---|---|---|
| Cron job đồng bộ dữ liệu | mTLS thuần | Không có user |
| Service A đọc config từ Service B | mTLS + client_credentials | Không có user, cần scope |
| Request bắt nguồn từ user | **Token Exchange (OBO)** | Cần giữ user context để check quyền |
| Fan-out sâu (A→B→C→D) | Token Exchange ở mỗi hop, hoặc propagate token có `aud` là audience group | Tránh over-privileged token |
| Event-driven (Kafka) | Ký message + đính user context vào header, service consumer verify | Không có request-response |

> **Trade-off của Token Exchange:** thêm 1 round-trip tới IdP mỗi hop (~5–15ms). **Giải pháp:** cache token đã exchange theo key `(subject_jti, audience, scope)` với TTL = min(token_exp - 10s, 60s). Với fan-out nội bộ 60k RPS, cache hit rate thường >95%.

---

# 9. Token Strategy

## 9.1. Bảng tổng hợp các loại token

| Token | Format | TTL | Lưu ở đâu | Ai verify | Gửi kèm request? |
|---|---|---|---|---|---|
| **External Access Token** (web/mobile) | Opaque (reference) | 15 phút | BFF session (web) / Keychain (mobile) | Gateway (introspect + cache) | ✅ |
| **Internal Access Token** | JWT RS256 | **60–120 giây** | Chỉ trong request | Mọi service (offline) | ✅ |
| **Refresh Token** | Opaque, rotating | 30 ngày (mobile), 8 giờ (web), 30 phút (admin) | Keychain / BFF session | IdP | ❌ (chỉ tới `/token`) |
| **ID Token** | JWT | 5 phút | BFF/App memory | Client | ❌ **KHÔNG BAO GIỜ** |
| **Partner Access Token** | JWT, mTLS-bound | 15 phút | Bộ nhớ partner | Gateway + Service | ✅ |
| **Exchanged Token (OBO)** | JWT | 120 giây | Cache nội bộ | Service đích | ✅ |
| **Service Token** (client_credentials) | JWT | 10 phút | Bộ nhớ service | Service đích | ✅ |

## 9.2. Tại sao TTL internal token chỉ 60 giây?

```
Nguy cơ khi token bị leak (qua log, heap dump, SSRF) = TTL × mức quyền

TTL 3600s  ->  1 giờ tấn công tự do
TTL 900s   ->  15 phút
TTL 60s    ->  1 phút  <-- gần như vô dụng với attacker
```

Vì token internal do **Gateway phát** (không phải IdP), việc phát lại rất rẻ (ký RSA ~1ms, và Gateway cache theo external token). Không có lý do gì để TTL dài.

## 9.3. Thiết kế Claims — quy tắc

### Claim chuẩn (bắt buộc)
```json
{
  "iss": "https://idp.example.com/realms/prod",
  "sub": "u_01HQZX3K9P",            // ID nội bộ ổn định, KHÔNG dùng email
  "aud": ["order-service", "payment-service"],
  "exp": 1769884860,
  "iat": 1769884800,
  "nbf": 1769884800,
  "jti": "3f2a9c1e-...",
  "typ": "at+jwt"                    // RFC 9068
}
```

### Claim tuỳ chỉnh (namespace hoá để tránh xung đột)
```json
{
  "tenant_id": "t_acme",             // BẮT BUỘC — nền tảng của multi-tenancy
  "roles": ["ORDER_MANAGER", "SUPPORT"],
  "scope": "order.read order.write payment.refund",
  "token_version": 7,                // epoch để revoke — xem mục 24
  "auth_time": 1769884000,
  "acr": "high",
  "amr": ["pwd", "hwk"],
  "client_id": "web-bff",
  "act": { "sub": "order-service" }, // nếu là token exchange
  "cnf": { "jkt": "0ZcOCORZ..." },   // DPoP binding
  "sid": "s_9f2b1c"                  // session id -> back-channel logout
}
```

### Quy tắc thiết kế claim

| Quy tắc | Lý do |
|---|---|
| ❌ **Không nhồi toàn bộ permission vào token** | 200 permission × 20 ký tự = 4KB → vượt `max-http-request-header-size` (mặc định 8KB), tăng băng thông ×N |
| ✅ Đưa **role** (ít, ổn định), không đưa **permission** (nhiều, hay đổi) | Service tự map role→permission từ cache |
| ❌ **Không đưa PII** (email, phone, CCCD, địa chỉ) | JWT không mã hoá; vi phạm GDPR data minimization |
| ✅ `sub` là ID nội bộ bất biến | Email đổi được → dùng email làm `sub` sẽ vỡ toàn bộ tham chiếu |
| ✅ Luôn có `tenant_id` | Không có = không thể enforce isolation |
| ✅ Luôn có `jti` | Cần cho revocation & replay detection |
| ✅ `aud` cụ thể, không dùng `*` | Giới hạn blast radius |

### Ước lượng kích thước token

| Thành phần | Bytes |
|---|---|
| Header (alg, kid, typ) | ~90 |
| Claim chuẩn | ~220 |
| Claims tuỳ chỉnh (10 role) | ~350 |
| Chữ ký RS256 (base64) | ~344 |
| **Tổng** | **~1.0 KB** |

Nếu nhồi 200 permission: **+4KB → 5KB**. Với 60k RPS nội bộ = **300 MB/s** băng thông chỉ để chở token. Đây là lý do kỹ thuật cụ thể cho quy tắc "không nhồi permission".

## 9.4. JWKS & Key Rotation

### Chiến lược rotation có overlap (zero-downtime)

```
Thời gian ──────────────────────────────────────────────────────────>
          T0            T1              T2                T3
          │             │               │                 │
Key A:    ├─ SIGN ──────┤─ VERIFY ONLY ─┤─ VERIFY ONLY ───┤ RETIRED
Key B:                  ├─ SIGN ────────┤─ VERIFY ONLY ───┤─ VERIFY ONLY
Key C:                                  ├─ SIGN ──────────┤

JWKS trả về:  [A]      [A,B]           [A,B,C]           [B,C]

T0->T1: 90 ngày (chu kỳ ký)
T1->T2: phải > max(access_token_TTL) + JWKS_cache_TTL + buffer
        = 15 phút + 15 phút + 30 phút = ít nhất 1 giờ; thực tế đặt 7 ngày
```

**Quy tắc vàng:**
> Thời gian một key ở trạng thái "verify-only" phải **≥ TTL token dài nhất + TTL cache JWKS + buffer**. Nếu vi phạm → token hợp lệ bị từ chối → outage.

### Quy trình rotation (runbook)

```
D-7   : Sinh key mới trong HSM/Vault, thêm vào JWKS (chưa dùng để ký)
D-6   : Xác nhận tất cả service đã thấy key mới (metric jwks.keys.count)
D-0   : Chuyển active signing key sang key mới
D+0.5h: Giám sát error rate `jwt.validation.failed` — rollback nếu tăng
D+7   : Đánh dấu key cũ là verify-only (đã làm từ D-0, xác nhận lại)
D+30  : Xoá key cũ khỏi JWKS
```

**Rotation khẩn cấp (key compromise):**
```
1. Sinh key mới, publish JWKS NGAY
2. Chuyển signing sang key mới
3. XOÁ key cũ khỏi JWKS ngay lập tức (chấp nhận invalidate token đang lưu hành)
4. Force refresh JWKS ở toàn bộ service (qua config signal / restart rolling)
5. Tăng token_version toàn cục -> mọi token cũ chết
6. Post-mortem
```

## 9.5. Revocation — 4 chiến lược, dùng kết hợp

| # | Chiến lược | Latency thu hồi | Chi phí | Dùng khi |
|---|---|---|---|---|
| 1 | **TTL ngắn** | = TTL (15 phút / 60s internal) | 0 | Luôn luôn — nền tảng |
| 2 | **Token version (epoch) per-user** | ~0–30s | 1 lookup cache | User bị suspend, đổi password, đổi role |
| 3 | **Deny-list theo `jti`** | Tức thì | Redis, tốn bộ nhớ | Thu hồi 1 token cụ thể (mất thiết bị) |
| 4 | **Back-channel logout (OIDC)** | Tức thì | Cần RP đăng ký | Logout SSO đa ứng dụng |

### Token Version (epoch) — cơ chế hiệu quả nhất

```
1. Mỗi user có counter `token_version` trong DB + Redis, khởi tạo = 1
2. Token phát ra chứa claim "token_version": 7
3. Khi cần thu hồi TẤT CẢ token của user (logout all, đổi password,
   thu hồi role, suspend): INCR token_version -> 8
4. Service verify: token.token_version >= cache.token_version(user)?
   -> 7 < 8 -> REJECT
```

**Ưu điểm so với blacklist:** chỉ lưu **1 số nguyên/user** thay vì N token. Với 10M user × 8 byte = **80MB** thay vì hàng trăm GB.

**Nhược điểm:** cần 1 lookup mỗi request. **Giải pháp:** cache in-process (Caffeine, TTL 30s) + Redis Pub/Sub invalidation → hit rate >99.9%, latency ~0.001ms.

### Deny-list `jti` — chỉ dùng cho token cụ thể

```java
// Chỉ lưu tới exp, tự hết hạn -> không phình vô hạn
redis.setex("revoked:jti:" + jti, ttlSeconds(exp), "1");
```
Với TTL 15 phút và 1.5k token/s bị thu hồi (kịch bản xấu nhất): 15×60×1500 = 1.35M entry × ~100 byte = **135MB**. Chấp nhận được.

## 9.6. Logout — 4 mức độ

```
┌──────────────────────────────────────────────────────────────────────┐
│ MỨC 1 — Local logout (yếu nhất)                                      │
│ Xoá cookie/token ở client. IdP session VẪN SỐNG.                     │
│ Hệ quả: bấm "Login" lại -> vào thẳng, user tưởng chưa logout.        │
│ ❌ KHÔNG ĐỦ                                                           │
├──────────────────────────────────────────────────────────────────────┤
│ MỨC 2 — RP-Initiated Logout (OIDC)                                   │
│ Redirect tới end_session_endpoint?id_token_hint=<idt>                │
│   &post_logout_redirect_uri=...                                       │
│ -> Huỷ IdP session. ✅ Bắt buộc tối thiểu                             │
├──────────────────────────────────────────────────────────────────────┤
│ MỨC 3 — Back-Channel Logout (OIDC Back-Channel Logout 1.0)           │
│ IdP POST logout_token (JWT chứa sid + events) tới                     │
│ backchannel_logout_uri của TỪNG RP đã đăng ký.                        │
│ -> Mọi ứng dụng SSO cùng logout. ✅ Cần cho SSO đa app                │
├──────────────────────────────────────────────────────────────────────┤
│ MỨC 4 — Global logout (mọi thiết bị)                                 │
│ INCR token_version + xoá mọi refresh token + back-channel logout      │
│ -> Toàn bộ access token chết trong ≤30s.  ✅ Cần cho "đăng xuất mọi   │
│    thiết bị" và khi phát hiện xâm nhập                                │
└──────────────────────────────────────────────────────────────────────┘
```

### Endpoint back-channel logout trong Spring Boot

```java
@RestController
public class BackChannelLogoutController {

    private final JwtDecoder logoutTokenDecoder;   // decoder riêng cho logout_token
    private final SessionRegistry sessionRegistry;
    private final TokenVersionService tokenVersionService;

    @PostMapping(value = "/backchannel-logout",
                 consumes = MediaType.APPLICATION_FORM_URLENCODED_VALUE)
    public ResponseEntity<Void> logout(@RequestParam("logout_token") String logoutToken) {
        Jwt jwt = logoutTokenDecoder.decode(logoutToken);

        // Theo spec: PHẢI kiểm tra events chứa đúng URN này
        Map<String, Object> events = jwt.getClaim("events");
        if (events == null || !events.containsKey(
                "http://schemas.openid.net/event/backchannel-logout")) {
            return ResponseEntity.badRequest().build();
        }
        // logout_token KHÔNG được có claim "nonce" (chống nhầm với id_token)
        if (jwt.hasClaim("nonce")) {
            return ResponseEntity.badRequest().build();
        }
        String sid = jwt.getClaimAsString("sid");
        String sub = jwt.getSubject();

        if (sid != null) sessionRegistry.invalidateBySid(sid);
        if (sub != null) tokenVersionService.increment(sub);   // giết mọi access token

        return ResponseEntity.ok().build();   // 200 + Cache-Control: no-store
    }
}
```

---

# 10. JWT Validation trong Java / Spring Boot

## 10.1. Dependency

```xml
<dependencies>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
  </dependency>
  <dependency>
    <groupId>com.github.ben-manes.caffeine</groupId>
    <artifactId>caffeine</artifactId>
  </dependency>
</dependencies>
```

## 10.2. Cấu hình Resource Server đầy đủ

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity(prePostEnabled = true)   // bật @PreAuthorize / @PostAuthorize
public class ResourceServerConfig {

    @Bean
    SecurityFilterChain filterChain(HttpSecurity http,
                                    JwtAuthenticationConverter converter,
                                    JwtDecoder decoder) throws Exception {
        http
            // API stateless -> tắt session, tắt CSRF (không dùng cookie)
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .csrf(AbstractHttpConfigurer::disable)
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))

            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health/**", "/actuator/prometheus").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/public/**").permitAll()
                .requestMatchers("/api/**").authenticated()
                // ⚠️ DÒNG QUAN TRỌNG NHẤT: deny-by-default cho mọi thứ chưa khai báo
                .anyRequest().denyAll())

            .oauth2ResourceServer(oauth -> oauth
                .jwt(jwt -> jwt
                    .decoder(decoder)
                    .jwtAuthenticationConverter(converter))
                .authenticationEntryPoint(problemDetailEntryPoint())   // 401 chuẩn RFC 9457
                .accessDeniedHandler(problemDetailAccessDeniedHandler())) // 403

            .exceptionHandling(e -> e
                .authenticationEntryPoint(problemDetailEntryPoint()))

            .headers(h -> h
                .frameOptions(FrameOptionsConfig::deny)
                .contentTypeOptions(Customizer.withDefaults())
                .referrerPolicy(r -> r.policy(
                    ReferrerPolicy.STRICT_ORIGIN_WHEN_CROSS_ORIGIN))
                .httpStrictTransportSecurity(hsts ->
                    hsts.includeSubDomains(true).maxAgeInSeconds(31_536_000))
                .permissionsPolicy(p -> p.policy("geolocation=(), camera=(), microphone=()")));

        return http.build();
    }

    @Bean
    CorsConfigurationSource corsConfigurationSource() {
        var config = new CorsConfiguration();
        // ❌ KHÔNG BAO GIỜ dùng "*" khi allowCredentials=true
        config.setAllowedOrigins(List.of("https://app.example.com",
                                         "https://admin.example.com"));
        config.setAllowedMethods(List.of("GET","POST","PUT","PATCH","DELETE"));
        config.setAllowedHeaders(List.of("Authorization","Content-Type","X-XSRF-TOKEN"));
        config.setAllowCredentials(true);
        config.setMaxAge(3600L);
        var source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", config);
        return source;
    }
}
```

**Giải thích các điểm then chốt:**

| Dòng | Vì sao quan trọng |
|---|---|
| `SessionCreationPolicy.STATELESS` | Không tạo `JSESSIONID`. Nếu quên, mỗi request tạo 1 session → memory leak + có thể bị session fixation |
| `csrf().disable()` | Chỉ an toàn khi **thực sự stateless** (không dùng cookie auth). Nếu dùng cookie → **PHẢI bật CSRF** |
| `.anyRequest().denyAll()` | **Fail-safe**: endpoint mới quên khai báo sẽ bị chặn thay vì mở toang |
| `@EnableMethodSecurity` | Cho phép `@PreAuthorize`. Lưu ý: annotation này chỉ hoạt động qua Spring proxy — **gọi nội bộ (self-invocation) sẽ bị bỏ qua** |
| CORS không `*` | Với `allowCredentials=true`, `*` bị browser từ chối và cũng là lỗ hổng |

## 10.3. JwtDecoder tuỳ chỉnh với đầy đủ validator

```java
@Configuration
public class JwtDecoderConfig {

    @Value("${security.oauth2.issuer-uri}")   private String issuerUri;
    @Value("${security.oauth2.jwks-uri}")     private String jwksUri;
    @Value("${spring.application.name}")      private String serviceName;

    @Bean
    JwtDecoder jwtDecoder(TokenVersionService tokenVersionService,
                          MeterRegistry meterRegistry) {

        NimbusJwtDecoder decoder = NimbusJwtDecoder
            .withJwkSetUri(jwksUri)
            // ⚠️ WHITELIST thuật toán -> chống algorithm confusion (alg=none, HS256)
            .jwsAlgorithms(algs -> { algs.add(SignatureAlgorithm.RS256);
                                     algs.add(SignatureAlgorithm.PS256); })
            .jwtProcessorCustomizer(processor -> {
                // Cache JWKS: 15 phút TTL, refresh trước 5 phút, rate-limit chống thundering herd
                var jwkSource = JWKSourceBuilder
                        .create(toUrl(jwksUri))
                        .cache(Duration.ofMinutes(15).toMillis(),
                               Duration.ofMinutes(5).toMillis())
                        .rateLimited(Duration.ofSeconds(30).toMillis())
                        .retrying(true)
                        .outageTolerant(Duration.ofHours(24).toMillis()) // IdP down vẫn verify được
                        .build();
                processor.setJWSKeySelector(
                    new JWSVerificationKeySelector<>(
                        Set.of(JWSAlgorithm.RS256, JWSAlgorithm.PS256), jwkSource));
            })
            .build();

        decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(
            // 1. exp/nbf với clock skew nhỏ (mặc định Spring là 60s — quá rộng)
            new JwtTimestampValidator(Duration.ofSeconds(15)),
            // 2. issuer phải khớp TUYỆT ĐỐI
            new JwtIssuerValidator(issuerUri),
            // 3. audience — RẤT hay bị quên
            new AudienceValidator(serviceName),
            // 4. token type (RFC 9068) — chặn id_token bị dùng làm access token
            new TokenTypeValidator("at+jwt", "JWT"),
            // 5. tenant_id bắt buộc tồn tại
            new RequiredClaimsValidator("tenant_id", "token_version", "jti"),
            // 6. token_version — revocation
            new TokenVersionValidator(tokenVersionService),
            // 7. deny-list jti
            new JtiDenyListValidator(tokenVersionService)
        ));

        return new InstrumentedJwtDecoder(decoder, meterRegistry);
    }
}
```

### Validator 3 — Audience (quan trọng nhất, hay bị bỏ)

```java
public class AudienceValidator implements OAuth2TokenValidator<Jwt> {

    private static final OAuth2Error ERROR = new OAuth2Error(
            OAuth2ErrorCodes.INVALID_TOKEN,
            "Token audience does not include this resource server", null);

    private final String expectedAudience;

    public AudienceValidator(String expectedAudience) {
        this.expectedAudience = expectedAudience;
    }

    @Override
    public OAuth2TokenValidatorResult validate(Jwt jwt) {
        List<String> aud = jwt.getAudience();
        if (aud == null || !aud.contains(expectedAudience)) {
            return OAuth2TokenValidatorResult.failure(ERROR);
        }
        return OAuth2TokenValidatorResult.success();
    }
}
```

> **Vì sao quan trọng:** Không kiểm tra `aud`, thì token phát cho `analytics-service` (một service ít nhạy cảm, dễ bị xâm nhập) có thể dùng để gọi `payment-service`. Đây là lỗ hổng **token confusion / privilege escalation** rất phổ biến và rất khó phát hiện.

### Validator 6 — Token Version (revocation)

```java
@Component
@RequiredArgsConstructor
public class TokenVersionService {

    private final StringRedisTemplate redis;
    private final MeterRegistry meterRegistry;

    /** L1 cache in-process: tránh gọi Redis mỗi request. */
    private final Cache<String, Long> localCache = Caffeine.newBuilder()
            .maximumSize(200_000)
            .expireAfterWrite(Duration.ofSeconds(30))   // trade-off: revocation trễ ≤30s
            .recordStats()
            .build();

    private static final String KEY_PREFIX = "authz:tokenver:";

    public long currentVersion(String userId) {
        return localCache.get(userId, this::loadFromRedis);
    }

    private long loadFromRedis(String userId) {
        String v = redis.opsForValue().get(KEY_PREFIX + userId);
        if (v == null) return 1L;                 // chưa từng revoke
        return Long.parseLong(v);
    }

    /** Gọi khi: logout-all, đổi password, đổi role, suspend account. */
    public void increment(String userId) {
        Long newVersion = redis.opsForValue().increment(KEY_PREFIX + userId);
        redis.expire(KEY_PREFIX + userId, Duration.ofDays(90));
        // Phát tín hiệu để MỌI instance xoá L1 cache ngay -> revocation ~<1s
        redis.convertAndSend("authz:invalidate", userId);
        meterRegistry.counter("authz.token_version.incremented").increment();
    }

    /** Listener cho Redis Pub/Sub. */
    public void onInvalidate(String userId) {
        localCache.invalidate(userId);
    }
}

public class TokenVersionValidator implements OAuth2TokenValidator<Jwt> {
    private final TokenVersionService service;

    public TokenVersionValidator(TokenVersionService service) { this.service = service; }

    @Override
    public OAuth2TokenValidatorResult validate(Jwt jwt) {
        Long tokenVer = jwt.getClaim("token_version");
        if (tokenVer == null) {
            return fail("missing token_version");
        }
        long current = service.currentVersion(jwt.getSubject());
        if (tokenVer < current) {
            return fail("token revoked (version " + tokenVer + " < " + current + ")");
        }
        return OAuth2TokenValidatorResult.success();
    }
}
```

**Cấu hình Pub/Sub listener:**

```java
@Configuration
public class RedisInvalidationConfig {

    @Bean
    RedisMessageListenerContainer listenerContainer(RedisConnectionFactory cf,
                                                    TokenVersionService svc) {
        var container = new RedisMessageListenerContainer();
        container.setConnectionFactory(cf);
        container.addMessageListener(
            (message, pattern) -> svc.onInvalidate(new String(message.getBody())),
            new ChannelTopic("authz:invalidate"));
        return container;
    }
}
```

## 10.4. JwtAuthenticationConverter — map claim thành authorities

```java
@Configuration
public class AuthoritiesConfig {

    @Bean
    JwtAuthenticationConverter jwtAuthenticationConverter(
            PermissionResolver permissionResolver) {

        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setPrincipalClaimName("sub");
        converter.setJwtGrantedAuthoritiesConverter(jwt -> {
            Set<GrantedAuthority> authorities = new HashSet<>();

            // 1. scope -> SCOPE_xxx (dùng cho coarse check)
            String scope = jwt.getClaimAsString("scope");
            if (scope != null) {
                Arrays.stream(scope.split(" "))
                      .filter(StringUtils::hasText)
                      .map(s -> new SimpleGrantedAuthority("SCOPE_" + s))
                      .forEach(authorities::add);
            }

            // 2. roles -> ROLE_xxx
            List<String> roles = jwt.getClaimAsStringList("roles");
            if (roles != null) {
                roles.stream()
                     .map(r -> new SimpleGrantedAuthority("ROLE_" + r))
                     .forEach(authorities::add);
            }

            // 3. Mở rộng role -> permission từ CACHE (không nằm trong token!)
            //    Đây là điểm mấu chốt giúp token nhỏ mà vẫn fine-grained.
            String tenantId = jwt.getClaimAsString("tenant_id");
            permissionResolver.resolve(tenantId, roles).stream()
                     .map(SimpleGrantedAuthority::new)   // vd: "order:refund"
                     .forEach(authorities::add);

            return authorities;
        });
        return converter;
    }
}

@Component
@RequiredArgsConstructor
public class PermissionResolver {

    private final PermissionRepository repository;   // nguồn sự thật: Postgres
    private final StringRedisTemplate redis;

    private final Cache<String, Set<String>> l1 = Caffeine.newBuilder()
            .maximumSize(50_000)
            .expireAfterWrite(Duration.ofMinutes(5))
            .refreshAfterWrite(Duration.ofMinutes(1))   // refresh nền, không block
            .build();

    public Set<String> resolve(String tenantId, List<String> roles) {
        if (roles == null || roles.isEmpty()) return Set.of();
        return roles.stream()
                .flatMap(role -> l1.get(cacheKey(tenantId, role),
                                        k -> loadPermissions(tenantId, role)).stream())
                .collect(Collectors.toSet());
    }

    private Set<String> loadPermissions(String tenantId, String role) {
        // L2: Redis (chia sẻ giữa các instance)
        String redisKey = "authz:perm:" + tenantId + ":" + role;
        Set<String> cached = redis.opsForSet().members(redisKey);
        if (cached != null && !cached.isEmpty()) return cached;

        // L3: Database
        Set<String> perms = repository.findPermissionsByRole(tenantId, role);
        if (!perms.isEmpty()) {
            redis.opsForSet().add(redisKey, perms.toArray(String[]::new));
            redis.expire(redisKey, Duration.ofMinutes(30));
        }
        return perms;
    }

    private String cacheKey(String tenantId, String role) { return tenantId + "|" + role; }
}
```

**Tại sao thiết kế này quan trọng:**
- Token chỉ chứa **role** (~5 chuỗi ngắn) → token 1KB thay vì 5KB.
- Permission được mở rộng **tại service**, từ cache 3 tầng → latency ~0.001ms (L1 hit).
- Thay đổi permission của role có hiệu lực sau ≤ 5 phút (hoặc tức thì nếu invalidate qua Pub/Sub) — **không cần user login lại**.

## 10.5. Instrumentation & Observability cho decoder

```java
@RequiredArgsConstructor
public class InstrumentedJwtDecoder implements JwtDecoder {

    private final JwtDecoder delegate;
    private final MeterRegistry meterRegistry;

    @Override
    public Jwt decode(String token) throws JwtException {
        Timer.Sample sample = Timer.start(meterRegistry);
        String outcome = "success";
        String reason = "none";
        try {
            return delegate.decode(token);
        } catch (JwtValidationException e) {
            outcome = "invalid";
            reason = classify(e);   // expired / bad_audience / revoked / bad_issuer
            throw e;
        } catch (JwtException e) {
            outcome = "error";
            reason = "signature_or_parse";
            throw e;
        } finally {
            sample.stop(Timer.builder("auth.jwt.verify")
                    .tag("outcome", outcome)
                    .tag("reason", reason)
                    .publishPercentiles(0.5, 0.95, 0.99)
                    .register(meterRegistry));
        }
    }

    private String classify(JwtValidationException e) {
        return e.getErrors().stream().findFirst()
                .map(OAuth2Error::getDescription)
                .map(d -> d.contains("audience") ? "bad_audience"
                        : d.contains("revoked")  ? "revoked"
                        : d.contains("expired") || d.contains("exp") ? "expired"
                        : d.contains("iss")      ? "bad_issuer"
                        : "other")
                .orElse("other");
    }
}
```

> **Vì sao cần:** Khi rotation key sai, bạn cần biết **ngay** rằng `reason=signature_or_parse` đang tăng vọt. Không có metric này, bạn sẽ debug mù trong sự cố.

## 10.6. Test (bắt buộc — auth không test là auth không tồn tại)

```java
@WebMvcTest(OrderController.class)
@Import(ResourceServerConfig.class)
class OrderControllerSecurityTest {

    @Autowired MockMvc mvc;
    @MockBean OrderService orderService;

    @Test
    void khongCoToken_tra401() throws Exception {
        mvc.perform(get("/api/orders/1"))
           .andExpect(status().isUnauthorized());
    }

    @Test
    void thieuPermission_tra403() throws Exception {
        mvc.perform(get("/api/orders/1")
                .with(jwt().authorities(new SimpleGrantedAuthority("order:read"))
                           .jwt(j -> j.claim("tenant_id", "t1"))))
           .andExpect(status().isOk());

        mvc.perform(post("/api/orders/1/refund")
                .with(jwt().authorities(new SimpleGrantedAuthority("order:read"))
                           .jwt(j -> j.claim("tenant_id", "t1"))))
           .andExpect(status().isForbidden());     // cần order:refund
    }

    @Test
    void tokenSaiAudience_tra401() throws Exception {
        // Test này bắt lỗi cấu hình audience — rất hay bị bỏ sót
        String foreignToken = TestTokens.signed(j -> j.audience(List.of("other-service")));
        mvc.perform(get("/api/orders/1").header("Authorization", "Bearer " + foreignToken))
           .andExpect(status().isUnauthorized());
    }

    /**
     * Test "kiểm kê endpoint": mọi endpoint public phải nằm trong allowlist đã duyệt.
     * Đây là lưới an toàn chống việc vô tình mở endpoint.
     */
    @Test
    void moiEndpointPhaiDuocBaoVe(@Autowired RequestMappingHandlerMapping mapping) {
        Set<String> approvedPublic = Set.of("/actuator/health", "/api/public/config");
        mapping.getHandlerMethods().forEach((info, method) -> {
            boolean isPublic = method.hasMethodAnnotation(PublicEndpoint.class);
            if (isPublic) {
                assertThat(approvedPublic)
                    .as("Endpoint public mới phải được security review: " + info)
                    .containsAnyElementsOf(info.getPathPatternsCondition()
                        .getPatternValues());
            }
        });
    }
}
```

---

# 11. Authorization Model

## 11.1. Mô hình lai (Hybrid) đề xuất

```
                    ┌────────────────────────────────────┐
                    │      AUTHORIZATION DECISION        │
                    └──────────────┬─────────────────────┘
                                   │
     ┌──────────────┬──────────────┼──────────────┬──────────────┐
     v              v              v              v              v
┌─────────┐   ┌──────────┐   ┌──────────┐  ┌──────────┐   ┌───────────┐
│ TENANT  │   │  RBAC    │   │OWNERSHIP │  │  ABAC    │   │  ReBAC    │
│ (gate)  │   │(coarse)  │   │ (object) │  │(condition)│  │(relations)│
├─────────┤   ├──────────┤   ├──────────┤  ├──────────┤   ├───────────┤
│tenant_id│   │role ->   │   │res.owner │  │amount<=X │   │graph path │
│ khớp?   │   │permission│   │ ==user?  │  │time,geo, │   │owner->     │
│         │   │          │   │          │  │risk score│   │editor->view│
└────┬────┘   └────┬─────┘   └────┬─────┘  └────┬─────┘   └─────┬─────┘
     │             │              │             │               │
     └─── AND ─────┴──── AND ─────┴──── AND ────┴──── AND ──────┘
                                   │
                            ALLOW nếu TẤT CẢ pass
                            (deny-by-default, AND không phải OR)
```

> **Nguyên tắc:** các tầng nối bằng **AND**, không phải OR. Một tầng deny = deny toàn bộ. Đây là *defense in depth*.

## 11.2. Thứ tự kiểm tra (tối ưu latency)

```
1. tenant_id khớp?          <- rẻ nhất (so sánh chuỗi), loại bỏ 99% tấn công
2. Có permission cần thiết?  <- rẻ (set lookup trong memory)
3. Ownership?               <- cần 1 DB read (thường đã load object rồi)
4. ABAC condition?          <- cần attribute, có thể phải gọi PIP
5. ReBAC graph?             <- đắt nhất, gọi OpenFGA
```

**Fail fast:** kiểm tra rẻ trước → phần lớn request bị từ chối trước khi chạm DB.

## 11.3. Ví dụ cụ thể cho từng tầng

### Tenant-level

```java
@Aspect
@Component
public class TenantGuardAspect {

    /**
     * Chặn mọi truy cập cross-tenant ở tầng aspect.
     * Đây là lớp bảo vệ thứ 2 (lớp 1 ở Gateway, lớp 3 ở DB RLS).
     */
    @Before("@annotation(TenantScoped) && args(.., @TenantId String tenantId)")
    public void checkTenant(String tenantId) {
        String tokenTenant = TenantContext.current();
        if (!Objects.equals(tokenTenant, tenantId)) {
            auditService.logCrossTenantAttempt(tokenTenant, tenantId);
            // Trả 404 chứ KHÔNG phải 403 -> không tiết lộ resource tồn tại
            throw new ResourceNotFoundException();
        }
    }
}
```

> **Chi tiết tinh tế:** trả **404** thay vì **403** khi cross-tenant. 403 nói với attacker "resource này tồn tại nhưng bạn không có quyền" → **information leak**. Đây là điểm ăn điểm trong interview.

### RBAC-level

```java
@PreAuthorize("hasAuthority('order:refund')")
public RefundResult refund(String orderId, Money amount) { ... }
```

### Ownership-level (dùng `@PostAuthorize` cẩn thận)

```java
// ✅ ĐÚNG: kiểm tra sau khi load, dùng cho GET đơn lẻ
@PostAuthorize("returnObject.customerId == authentication.name " +
               "or hasAuthority('order:read:any')")
public Order getOrder(String orderId) {
    return repository.findById(orderId).orElseThrow();
}

// ❌ SAI: @PostAuthorize trên method trả về List -> load hết rồi lọc
//    -> tốn tài nguyên + có thể timing attack
// ✅ ĐÚNG: đẩy điều kiện xuống query
public Page<Order> listOrders(Pageable p) {
    return repository.findByTenantIdAndCustomerId(
        TenantContext.current(), currentUserId(), p);
}
```

> **Cảnh báo về `@PostAuthorize`:** nó chạy **sau khi** method thực thi. Nếu method có side effect (ghi DB, gửi mail), side effect đã xảy ra rồi mới bị từ chối. **Chỉ dùng `@PostAuthorize` cho method read-only.**

### ABAC-level

```java
@PreAuthorize("hasAuthority('payment:refund')")
public RefundResult refund(RefundRequest req) {
    AuthzDecision d = pdp.evaluate(AuthzRequest.builder()
        .subject(SubjectAttrs.fromSecurityContext())
        .action("payment:refund")
        .resource(ResourceAttrs.of("payment", req.paymentId(),
                                    Map.of("amount", req.amount(),
                                           "currency", req.currency(),
                                           "merchantId", req.merchantId())))
        .environment(EnvAttrs.of(Map.of("ip", RequestContext.ip(),
                                        "country", RequestContext.geoCountry(),
                                        "time", Instant.now(),
                                        "deviceRisk", RequestContext.riskScore())))
        .build());
    if (!d.allowed()) {
        throw new AccessDeniedException(d.reason());
    }
    return doRefund(req);
}
```

### ReBAC-level (OpenFGA)

```java
public Document getDocument(String docId) {
    boolean allowed = fgaClient.check(CheckRequest.builder()
            .user("user:" + currentUserId())
            .relation("viewer")
            .object("document:" + docId)
            .build());
    if (!allowed) throw new ResourceNotFoundException();
    return repository.findById(docId).orElseThrow();
}

// Liệt kê: dùng ListObjects thay vì check từng cái (tránh N+1)
public List<Document> listAccessibleDocuments() {
    List<String> ids = fgaClient.listObjects("user:" + currentUserId(),
                                             "viewer", "document");
    return repository.findAllById(ids);
}
```

---

# 12. Permission Design

## 12.1. Quy ước đặt tên

```
<domain>:<resource>:<action>[:<qualifier>]

Ví dụ:
  order:order:read              -> đọc order
  order:order:read:any          -> đọc order của BẤT KỲ ai (quyền cao)
  order:order:refund            -> hoàn tiền
  payment:transaction:read      -> đọc giao dịch
  iam:user:impersonate          -> đăng nhập hộ
  admin:tenant:delete           -> xoá tenant
```

| Nguyên tắc | Giải thích |
|---|---|
| **Dùng danh từ số ít cho resource** | `order` không phải `orders` — nhất quán |
| **Action là động từ chuẩn hoá** | `read, list, create, update, delete, approve, export` |
| **Qualifier phân biệt phạm vi** | `:own` (mặc định, có thể bỏ), `:any` (mọi resource trong tenant), `:global` (xuyên tenant — chỉ platform admin) |
| **Không dùng wildcard trong DB** | Lưu permission cụ thể; wildcard chỉ dùng ở tầng gán role và được expand khi load |
| **Permission là bất biến** | Không đổi tên permission đã phát hành; deprecate rồi tạo mới |

## 12.2. Scope (OAuth) vs Permission (nội bộ) — phân biệt rõ

| | **Scope** | **Permission** |
|---|---|---|
| **Ai định nghĩa** | Client đăng ký & user consent | Admin hệ thống |
| **Ngữ nghĩa** | *"Client này được phép yêu cầu gì thay mặt user"* | *"User này được phép làm gì"* |
| **Độ mịn** | Thô (`orders.read`) | Mịn (`order:order:refund`) |
| **Nằm ở đâu** | Trong token (claim `scope`) | Trong cache/DB, expand từ role |
| **Số lượng** | 10–30 | 200–2000 |
| **Quyết định cuối** | **Phép giao (AND)**: `effective = scope ∩ permission` | |

```
Quyền hiệu lực = Scope của client  AND  Permission của user

Ví dụ:
  Alice có permission: order:refund
  Mobile app xin scope: orders.read (không xin orders.write)
  -> Alice KHÔNG thể refund qua mobile app
  -> Alice CÓ THỂ refund qua admin portal (scope orders.write)
```

> **Đây là khái niệm mà nhiều engineer nhầm lẫn.** Scope giới hạn **client**, permission giới hạn **user**. Cả hai phải thoả.

## 12.3. Chống Role Explosion

**Vấn đề:** `ORDER_MANAGER_HANOI`, `ORDER_MANAGER_HCM`, `ORDER_MANAGER_DANANG`... → 500 role.

**Giải pháp: tách "role" và "scope of role" (scoped role assignment)**

```sql
-- Thay vì tạo role mới cho mỗi vùng:
user_role_assignment (
  user_id, role_id,
  scope_type,     -- 'GLOBAL' | 'TENANT' | 'ORG_UNIT' | 'RESOURCE'
  scope_id        -- vd: 'branch:hanoi'
)

-- Alice là ORDER_MANAGER nhưng chỉ ở chi nhánh Hà Nội:
INSERT INTO user_role_assignment VALUES
  ('alice', 'ORDER_MANAGER', 'ORG_UNIT', 'branch:hanoi');
```

Khi kiểm tra: `hasPermission('order:refund') AND order.branchId IN userScopes('ORDER_MANAGER')`.

Kết quả: **1 role × N scope** thay vì **N role**.

## 12.4. Ma trận Role → Permission (ví dụ)

| Permission | CUSTOMER | SUPPORT | ORDER_MGR | FINANCE | TENANT_ADMIN | PLATFORM_ADMIN |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| `order:read` (own) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `order:read:any` | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `order:create` | ✅ | ❌ | ✅ | ❌ | ✅ | ✅ |
| `order:cancel` | ✅ (own, <1h) | ✅ | ✅ | ❌ | ✅ | ✅ |
| `order:refund` | ❌ | ❌ | ✅ (≤10M) | ✅ (∞) | ✅ | ✅ |
| `payment:read:any` | ❌ | ✅ (masked) | ✅ | ✅ | ✅ | ✅ |
| `user:read:any` | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ |
| `user:impersonate` | ❌ | ✅ (audit+consent) | ❌ | ❌ | ❌ | ✅ |
| `role:assign` | ❌ | ❌ | ❌ | ❌ | ✅ (trong tenant) | ✅ |
| `tenant:delete` | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (4-eyes) |
| `audit:read` | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ |

> Ô có điều kiện (`≤10M`, `<1h`, `masked`) chính là chỗ **ABAC** vào cuộc — RBAC thuần không biểu diễn được.

---

# 13. Policy Engine / Authorization Service

## 13.1. So sánh các lựa chọn

| Tiêu chí | **OPA (Rego)** | **Cedar (AWS)** | **OpenFGA / SpiceDB** | **Keycloak Authz** | **Casbin** | **Tự viết** |
|---|---|---|---|---|---|---|
| Mô hình | ABAC/policy tổng quát | ABAC + RBAC | ReBAC (Zanzibar) | RBAC+ABAC | RBAC/ABAC | Tuỳ |
| Ngôn ngữ | Rego (datalog) | Cedar DSL | Tuple + schema | UI/JSON | Model conf | Java |
| Learning curve | **Cao** | Trung bình | Trung bình | Thấp | Thấp | — |
| Deploy | Sidecar / lib (WASM) | Java lib **embedded** | Service riêng | Trong Keycloak | Java lib | — |
| Latency | ~0.3–1ms (sidecar) | **~0.05ms (in-proc)** | 2–20ms | 5–30ms | ~0.05ms | ~0 |
| Phân tích tĩnh policy | Hạn chế | ✅ **Có (verified)** | N/A | ❌ | ❌ | ❌ |
| "List resources user X xem được" | ❌ Khó | 🟡 (partial eval) | ✅ **Native** | ❌ | ❌ | Tuỳ |
| Hệ sinh thái | ✅ Rất lớn (CNCF) | Đang phát triển | Đang phát triển | Có sẵn | Vừa | — |
| Vận hành | Trung bình | **Thấp (embedded)** | Cao (service+DB) | Thấp | Rất thấp | Cao |
| Khuyến nghị | ✅ ABAC phức tạp, đa ngôn ngữ | ✅ **Java-only, muốn đơn giản** | ✅ Chỉ khi cần ReBAC | 🟡 MVP nhỏ | 🟡 App đơn | ❌ |

## 13.2. Khuyến nghị theo giai đoạn

```
Giai đoạn 1 (0-6 tháng, <20 services):
  RBAC trong code + Spring Security @PreAuthorize + ownership check
  -> Đơn giản, nhanh, đủ dùng. ĐỪNG over-engineer.

Giai đoạn 2 (6-18 tháng, 20-60 services):
  + Cedar embedded (Java lib) hoặc OPA sidecar cho ABAC
  + Policy trong Git, deploy qua bundle
  -> Tách policy khỏi code, thay đổi không cần deploy

Giai đoạn 3 (18+ tháng, sharing/hierarchy xuất hiện):
  + OpenFGA cho ReBAC
  -> Chỉ khi domain THỰC SỰ cần sharing graph
```

## 13.3. Ví dụ policy Rego (OPA)

```rego
package authz.payment

import rego.v1

default allow := false
default reason := "no matching policy"

# --- Quy tắc 1: Tenant isolation (điều kiện tiên quyết) ---
tenant_ok if {
    input.subject.tenant_id == input.resource.tenant_id
}

# --- Quy tắc 2: Refund trong hạn mức của role ---
allow if {
    tenant_ok
    input.action == "payment:refund"
    "ORDER_MANAGER" in input.subject.roles
    input.resource.amount <= 10000000          # 10 triệu VND
    not high_risk
}

allow if {
    tenant_ok
    input.action == "payment:refund"
    "FINANCE" in input.subject.roles           # Finance không giới hạn
    not high_risk
}

# --- Quy tắc 3: Điều kiện rủi ro (ABAC môi trường) ---
high_risk if {
    input.environment.device_risk_score > 70
}
high_risk if {
    input.environment.country != input.subject.usual_country
    input.resource.amount > 5000000
}
high_risk if {
    # Ngoài giờ làm việc + số tiền lớn
    hour := time.clock([time.parse_rfc3339_ns(input.environment.time), "Asia/Ho_Chi_Minh"])[0]
    not (hour >= 8 and hour < 18)
    input.resource.amount > 20000000
}

# --- Quy tắc 4: Chặn tuyệt đối (deny thắng allow) ---
deny contains msg if {
    input.subject.account_status == "SUSPENDED"
    msg := "account suspended"
}
deny contains msg if {
    input.subject.tenant_status == "FROZEN"
    msg := "tenant frozen"
}

# --- Quyết định cuối ---
decision := {
    "allow": allow,
    "deny_reasons": deny,
    "final": allow and count(deny) == 0,
}
```

**Giải thích:** OPA đánh giá **tất cả** rule `allow` — chỉ cần một cái đúng là `allow=true` (OR). Ngược lại, `deny` là một **set**; ta thiết kế `final = allow AND count(deny)==0` để deny luôn thắng. Đây là pattern chuẩn.

## 13.4. Client PDP trong Spring Boot (có cache + fail-closed)

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class OpaPolicyDecisionPoint implements PolicyDecisionPoint {

    private final RestClient opaClient;   // http://localhost:8181 (sidecar)
    private final MeterRegistry meterRegistry;

    /**
     * Cache quyết định. Key phải chứa MỌI attribute ảnh hưởng quyết định,
     * nếu không sẽ trả sai quyết định (lỗi bảo mật nghiêm trọng).
     * TTL ngắn vì attribute (risk score, thời gian) thay đổi nhanh.
     */
    private final Cache<DecisionKey, AuthzDecision> cache = Caffeine.newBuilder()
            .maximumSize(100_000)
            .expireAfterWrite(Duration.ofSeconds(10))
            .recordStats()
            .build();

    @Override
    public AuthzDecision evaluate(AuthzRequest request) {
        DecisionKey key = DecisionKey.from(request);
        AuthzDecision cached = cache.getIfPresent(key);
        if (cached != null) {
            meterRegistry.counter("authz.pdp.cache", "result", "hit").increment();
            return cached;
        }
        meterRegistry.counter("authz.pdp.cache", "result", "miss").increment();

        Timer.Sample sample = Timer.start(meterRegistry);
        try {
            OpaResponse response = opaClient.post()
                    .uri("/v1/data/authz/{domain}/decision", request.domain())
                    .body(Map.of("input", request.toInput()))
                    .retrieve()
                    .body(OpaResponse.class);

            AuthzDecision decision = AuthzDecision.of(
                    response.result().finalAllow(),
                    response.result().denyReasons());
            cache.put(key, decision);
            return decision;

        } catch (RestClientException e) {
            // ⚠️ FAIL CLOSED. Không bao giờ allow khi PDP lỗi.
            log.error("PDP unavailable, denying request action={} resource={}",
                      request.action(), request.resourceId(), e);
            meterRegistry.counter("authz.pdp.error").increment();
            return AuthzDecision.deny("policy engine unavailable");
        } finally {
            sample.stop(meterRegistry.timer("authz.pdp.duration"));
        }
    }

    /** Batch check: tránh N+1 khi cần lọc danh sách. */
    @Override
    public Map<String, AuthzDecision> evaluateBatch(List<AuthzRequest> requests) {
        var batchResponse = opaClient.post()
                .uri("/v1/data/authz/batch")
                .body(Map.of("input", Map.of("requests",
                        requests.stream().map(AuthzRequest::toInput).toList())))
                .retrieve()
                .body(OpaBatchResponse.class);
        return batchResponse.toDecisionMap();
    }
}

/** Key cache — record tự sinh equals/hashCode chính xác. */
record DecisionKey(String subjectId, String tenantId, Set<String> roles,
                   String action, String resourceType, String resourceId,
                   long amountBucket, String countryCode) {

    static DecisionKey from(AuthzRequest r) {
        return new DecisionKey(
            r.subject().id(), r.subject().tenantId(), r.subject().roles(),
            r.action(), r.resource().type(), r.resource().id(),
            // Bucket hoá số tiền để tăng cache hit mà KHÔNG làm sai quyết định:
            // chỉ hợp lệ nếu policy so sánh theo ngưỡng cố định.
            bucket(r.resource().amount()),
            r.environment().country());
    }

    private static long bucket(long amount) {
        // Ngưỡng policy: 5M, 10M, 20M -> bucket theo các ngưỡng đó
        if (amount <= 5_000_000)  return 0;
        if (amount <= 10_000_000) return 1;
        if (amount <= 20_000_000) return 2;
        return 3;
    }
}
```

> **Cảnh báo cực quan trọng về cache key:** nếu quên một attribute trong key (ví dụ quên `tenantId`), bạn sẽ trả quyết định của tenant A cho tenant B → **data breach**. Hãy viết test property-based: sinh ngẫu nhiên 2 request khác nhau bất kỳ, khẳng định `DecisionKey` khác nhau nếu bất kỳ input nào ảnh hưởng policy khác nhau.

## 13.5. Triển khai OPA sidecar

```yaml
# Deployment K8s — OPA chạy cùng pod, giao tiếp qua localhost (không qua network)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
spec:
  template:
    spec:
      containers:
        - name: app
          image: registry/payment-service:1.42.0
          env:
            - name: OPA_URL
              value: "http://127.0.0.1:8181"

        - name: opa
          image: openpolicyagent/opa:0.68.0-static
          args:
            - "run"
            - "--server"
            - "--addr=127.0.0.1:8181"          # CHỈ localhost, không expose ra ngoài
            - "--diagnostic-addr=0.0.0.0:8282" # health/metrics
            - "--set=decision_logs.console=false"
            - "--set=services.bundles.url=https://opa-bundles.internal"
            - "--set=bundles.authz.resource=bundles/authz.tar.gz"
            - "--set=bundles.authz.polling.min_delay_seconds=30"
            - "--set=bundles.authz.polling.max_delay_seconds=60"
            - "--set=bundles.authz.signing.keyid=bundle-signing-key"  # policy được KÝ
          resources:
            requests: { cpu: 50m,  memory: 64Mi }
            limits:   { cpu: 500m, memory: 256Mi }
          readinessProbe:
            httpGet: { path: /health?bundle=true, port: 8282 }
```

**Điểm quan trọng:**
- OPA bind `127.0.0.1` → không service nào khác gọi được.
- **Bundle được ký số** → chống ai đó đẩy policy độc hại.
- `readinessProbe` với `?bundle=true` → pod không nhận traffic cho tới khi policy đã load. **Không có bước này, pod mới khởi động sẽ deny mọi request.**

---

# 14. API Gateway Responsibilities

## 14.1. Bảng phân định rõ ràng

| ✅ Gateway **PHẢI** làm | ❌ Gateway **KHÔNG ĐƯỢC** làm |
|---|---|
| TLS termination, HSTS | Business authorization (ownership, ABAC) |
| **Strip mọi header identity từ client** | Truy vấn database nghiệp vụ |
| Xác thực token (chữ ký, iss, aud, exp) | Biết về mô hình dữ liệu của service |
| Introspection + cache (opaque token) | Aggregation phức tạp (đó là việc của BFF) |
| Phantom token exchange → internal JWT | Transform payload theo business rule |
| Coarse-grained scope check theo route | Lưu state phiên người dùng |
| Rate limiting (theo IP, sub, client_id, tenant) | Retry logic phức tạp có side effect |
| Request size limit, timeout | |
| Correlation ID / trace propagation | |
| Circuit breaker, load balancing | |
| Audit log truy cập ở edge | |

> **Nguyên tắc:** Gateway là **"lính gác cổng"**, không phải **"quan toà"**. Nó kiểm tra giấy tờ hợp lệ, không xét xử vụ án.

## 14.2. Cấu hình Spring Cloud Gateway

```yaml
spring:
  cloud:
    gateway:
      default-filters:
        # ⚠️ QUAN TRỌNG NHẤT: xoá mọi header identity đến từ client
        - name: RemoveRequestHeader
          args: { name: X-User-Id }
        - name: RemoveRequestHeader
          args: { name: X-Tenant-Id }
        - name: RemoveRequestHeader
          args: { name: X-Roles }
        - name: RemoveRequestHeader
          args: { name: X-Internal-Token }
        - name: RemoveRequestHeader
          args: { name: X-Forwarded-User }
        - RequestSize=1MB
        - name: Retry
          args:
            retries: 2
            methods: GET          # CHỈ retry method idempotent
            series: SERVER_ERROR

      routes:
        - id: order-service
          uri: lb://order-service
          predicates:
            - Path=/api/orders/**
          filters:
            - name: RequestRateLimiter
              args:
                key-resolver: "#{@subjectKeyResolver}"
                redis-rate-limiter.replenishRate: 50
                redis-rate-limiter.burstCapacity: 100
            - name: CircuitBreaker
              args:
                name: orderService
                fallbackUri: forward:/fallback

        - id: admin-api
          uri: lb://admin-service
          predicates:
            - Path=/api/admin/**
          filters:
            # Route admin yêu cầu scope riêng, kiểm tra ngay ở edge
            - name: RequireScope
              args: { scope: "admin.access" }

  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://idp.example.com/realms/prod
          jwk-set-uri: https://idp.example.com/realms/prod/protocol/openid-connect/certs

server:
  max-http-request-header-size: 16KB   # JWT có thể lớn
  forward-headers-strategy: native
```

## 14.3. Filter Phantom Token (đổi external → internal JWT)

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE + 100)
@RequiredArgsConstructor
@Slf4j
public class PhantomTokenFilter implements GlobalFilter {

    private final TokenIntrospectionService introspection;
    private final InternalTokenMinter minter;
    private final MeterRegistry meterRegistry;

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String authz = exchange.getRequest().getHeaders().getFirst(HttpHeaders.AUTHORIZATION);
        if (authz == null || !authz.startsWith("Bearer ")) {
            return chain.filter(exchange);   // route public
        }
        String externalToken = authz.substring(7);

        return introspection.introspect(externalToken)
            .flatMap(intro -> {
                if (!intro.active()) {
                    return unauthorized(exchange, "token_inactive");
                }
                // Phát internal JWT: TTL 60s, aud = service đích của route
                String targetAudience = resolveAudience(exchange);
                String internalJwt = minter.mint(InternalTokenClaims.builder()
                        .subject(intro.sub())
                        .tenantId(intro.tenantId())
                        .roles(intro.roles())
                        .scopes(intro.scopes())
                        .tokenVersion(intro.tokenVersion())
                        .clientId(intro.clientId())
                        .sessionId(intro.sid())
                        .authTime(intro.authTime())
                        .acr(intro.acr())
                        .audience(List.of(targetAudience))
                        .ttl(Duration.ofSeconds(60))
                        .build());

                ServerHttpRequest mutated = exchange.getRequest().mutate()
                        .header(HttpHeaders.AUTHORIZATION, "Bearer " + internalJwt)
                        .header("X-Correlation-Id", correlationId(exchange))
                        .build();
                return chain.filter(exchange.mutate().request(mutated).build());
            })
            .onErrorResume(e -> {
                log.error("Introspection failed", e);
                meterRegistry.counter("gateway.introspection.error").increment();
                return unauthorized(exchange, "introspection_failed");  // fail closed
            });
    }
}

@Service
@RequiredArgsConstructor
public class TokenIntrospectionService {

    private final WebClient idpClient;
    private final ReactiveStringRedisTemplate redis;

    /**
     * Cache kết quả introspection.
     * Key = SHA-256(token) — KHÔNG BAO GIỜ lưu token thô làm key Redis
     * (Redis có thể bị dump, và key hiện trong SLOWLOG/MONITOR).
     */
    public Mono<IntrospectionResult> introspect(String token) {
        String key = "gw:intro:" + DigestUtils.sha256Hex(token);
        return redis.opsForValue().get(key)
            .map(this::deserialize)
            .switchIfEmpty(Mono.defer(() -> callIdp(token)
                .flatMap(result -> {
                    if (!result.active()) {
                        // Cache negative ngắn hơn -> chống brute force nhưng vẫn giảm tải
                        return redis.opsForValue()
                            .set(key, serialize(result), Duration.ofSeconds(5))
                            .thenReturn(result);
                    }
                    // TTL cache = min(30s, thời gian còn lại của token)
                    long remaining = result.exp() - Instant.now().getEpochSecond();
                    Duration ttl = Duration.ofSeconds(Math.max(1, Math.min(30, remaining)));
                    return redis.opsForValue().set(key, serialize(result), ttl)
                                .thenReturn(result);
                })));
    }
}
```

**Phân tích trade-off của cache introspection:**

| TTL cache | Tải lên IdP (20k RPS edge) | Revocation latency |
|---|---|---|
| 0 (không cache) | 20.000 RPS | 0s |
| 5s | ~400 RPS (giả sử 5 req/user/5s) | ≤5s |
| **30s** | **~70 RPS** | **≤30s** ✅ đạt SLO |
| 300s | ~7 RPS | ≤5 phút ❌ vi phạm SLO admin |

→ Chọn **30s**, giảm **99.6%** tải IdP mà vẫn đạt SLO thu hồi 30s.

## 14.4. Coarse scope check ở Gateway

```java
@Component
public class RequireScopeGatewayFilterFactory
        extends AbstractGatewayFilterFactory<RequireScopeGatewayFilterFactory.Config> {

    public RequireScopeGatewayFilterFactory() { super(Config.class); }

    @Override
    public GatewayFilter apply(Config config) {
        return (exchange, chain) -> ReactiveSecurityContextHolder.getContext()
            .map(ctx -> (JwtAuthenticationToken) ctx.getAuthentication())
            .flatMap(auth -> {
                Set<String> scopes = Set.of(
                    Optional.ofNullable(auth.getToken().getClaimAsString("scope"))
                            .orElse("").split(" "));
                if (!scopes.contains(config.getScope())) {
                    exchange.getResponse().setStatusCode(HttpStatus.FORBIDDEN);
                    return exchange.getResponse().setComplete();
                }
                return chain.filter(exchange);
            })
            .switchIfEmpty(Mono.defer(() -> {
                exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
                return exchange.getResponse().setComplete();
            }));
    }

    @Data public static class Config { private String scope; }
}
```

---

# 15. Service-Level Authorization

## 15.1. Ba tầng trong một service

```java
@RestController
@RequestMapping("/api/orders")
@RequiredArgsConstructor
public class OrderController {

    private final OrderService orderService;

    // TẦNG 1: Endpoint-level — permission thô
    @GetMapping("/{orderId}")
    @PreAuthorize("hasAuthority('order:read')")
    public OrderDto get(@PathVariable String orderId) {
        return orderService.getOrder(orderId);   // ownership check bên trong
    }

    // TẦNG 1 + điều kiện tham số
    @PostMapping("/{orderId}/refund")
    @PreAuthorize("hasAuthority('order:refund')")
    public RefundDto refund(@PathVariable String orderId,
                            @Valid @RequestBody RefundRequest req) {
        return orderService.refund(orderId, req);  // ABAC bên trong
    }

    // Dùng PermissionEvaluator cho object-level ngay tại controller
    @DeleteMapping("/{orderId}")
    @PreAuthorize("hasPermission(#orderId, 'Order', 'delete')")
    public void delete(@PathVariable String orderId) {
        orderService.delete(orderId);
    }
}

@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository repository;
    private final PolicyDecisionPoint pdp;
    private final AuditService audit;

    // TẦNG 2: Object-level — ownership
    @Transactional(readOnly = true)
    public OrderDto getOrder(String orderId) {
        // Query đã tự ép tenant nhờ Hibernate filter (tầng 3)
        Order order = repository.findById(orderId)
                .orElseThrow(ResourceNotFoundException::new);

        AuthenticatedUser user = SecurityUtils.currentUser();
        boolean isOwner = order.getCustomerId().equals(user.id());
        boolean canReadAny = user.hasAuthority("order:read:any");

        if (!isOwner && !canReadAny) {
            audit.logDenied("order:read", orderId, "not_owner");
            throw new ResourceNotFoundException();   // 404, không phải 403
        }
        return OrderMapper.toDto(order, user);       // field masking theo role
    }

    // TẦNG 2 + ABAC
    @Transactional
    public RefundDto refund(String orderId, RefundRequest req) {
        Order order = repository.findById(orderId).orElseThrow(ResourceNotFoundException::new);

        AuthzDecision decision = pdp.evaluate(AuthzRequest.builder()
            .subject(SubjectAttrs.current())
            .action("payment:refund")
            .resource(ResourceAttrs.of("order", orderId, Map.of(
                "amount", req.amount(),
                "tenant_id", order.getTenantId(),
                "created_at", order.getCreatedAt(),
                "status", order.getStatus())))
            .environment(EnvAttrs.current())
            .build());

        if (!decision.allowed()) {
            audit.logDenied("payment:refund", orderId, decision.reason());
            throw new AccessDeniedException(decision.reason());
        }
        audit.logAllowed("payment:refund", orderId, req.amount());
        return doRefund(order, req);
    }
}
```

## 15.2. Custom PermissionEvaluator

```java
@Component
@RequiredArgsConstructor
public class DomainPermissionEvaluator implements PermissionEvaluator {

    private final Map<String, ObjectAuthorizer<?>> authorizers;  // key = targetType

    @Override
    public boolean hasPermission(Authentication auth, Object targetDomainObject,
                                 Object permission) {
        if (targetDomainObject == null) return false;
        String type = targetDomainObject.getClass().getSimpleName();
        return evaluate(auth, type, targetDomainObject, permission.toString());
    }

    @Override
    public boolean hasPermission(Authentication auth, Serializable targetId,
                                 String targetType, Object permission) {
        ObjectAuthorizer<?> authorizer = authorizers.get(targetType);
        if (authorizer == null) {
            // ⚠️ FAIL CLOSED: không có authorizer -> deny, không phải allow
            log.error("No authorizer registered for type {}", targetType);
            return false;
        }
        Object target = authorizer.load(targetId.toString());
        return evaluate(auth, targetType, target, permission.toString());
    }
}

@Component
@RequiredArgsConstructor
public class OrderAuthorizer implements ObjectAuthorizer<Order> {

    private final OrderRepository repository;

    @Override public String type() { return "Order"; }

    @Override public Order load(String id) {
        return repository.findById(id).orElse(null);
    }

    @Override
    public boolean authorize(AuthenticatedUser user, Order order, String action) {
        if (order == null) return false;
        // 1. Tenant (bắt buộc, luôn đầu tiên)
        if (!Objects.equals(user.tenantId(), order.getTenantId())) return false;

        return switch (action) {
            case "read"   -> order.getCustomerId().equals(user.id())
                             || user.hasAuthority("order:read:any");
            case "update" -> order.getCustomerId().equals(user.id())
                             && order.getStatus() == OrderStatus.DRAFT;
            case "delete" -> user.hasAuthority("order:delete")
                             && order.getStatus() != OrderStatus.SHIPPED;
            case "refund" -> user.hasAuthority("order:refund")
                             && order.getStatus() == OrderStatus.PAID;
            default       -> false;   // deny-by-default cho action lạ
        };
    }
}
```

## 15.3. Row-level & Field-level

### Row-level bằng Hibernate Filter

```java
@Entity
@Table(name = "orders")
@FilterDef(name = "tenantFilter",
           parameters = @ParamDef(name = "tenantId", type = String.class))
@Filter(name = "tenantFilter", condition = "tenant_id = :tenantId")
public class Order {
    @Id private String id;
    @Column(name = "tenant_id", nullable = false, updatable = false)
    private String tenantId;
    // ...
}

@Component
@RequiredArgsConstructor
public class TenantFilterInterceptor implements HandlerInterceptor {

    private final EntityManager entityManager;

    @Override
    public boolean preHandle(HttpServletRequest req, HttpServletResponse res, Object h) {
        String tenantId = TenantContext.current();
        if (tenantId == null) {
            throw new IllegalStateException("No tenant in context");  // fail closed
        }
        entityManager.unwrap(Session.class)
                .enableFilter("tenantFilter")
                .setParameter("tenantId", tenantId);
        return true;
    }
}
```

### Row-level bằng PostgreSQL RLS (mạnh hơn — DB tự ép)

```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
ALTER TABLE orders FORCE ROW LEVEL SECURITY;   -- áp dụng cả cho table owner

CREATE POLICY tenant_isolation ON orders
  USING (tenant_id = current_setting('app.current_tenant', true));

-- Ứng dụng set biến này ở đầu mỗi transaction:
-- SET LOCAL app.current_tenant = 't_acme';
```

```java
@Component
public class TenantConnectionPreparer implements ConnectionPreparer {
    @Override
    public void prepare(Connection connection) throws SQLException {
        String tenantId = TenantContext.current();
        try (PreparedStatement ps =
                 connection.prepareStatement("SELECT set_config('app.current_tenant', ?, true)")) {
            ps.setString(1, tenantId);
            ps.execute();
        }
    }
}
```

> **Vì sao RLS mạnh hơn Hibernate filter:** Hibernate filter chỉ áp dụng khi đi qua Hibernate. Native query, JDBC template, hoặc một lập trình viên viết `createNativeQuery("SELECT * FROM orders")` sẽ **bỏ qua** filter. RLS được ép ở tầng DB → **không thể lách**.

### Field-level masking

```java
public class OrderMapper {

    public static OrderDto toDto(Order order, AuthenticatedUser user) {
        OrderDto.OrderDtoBuilder b = OrderDto.builder()
                .id(order.getId())
                .status(order.getStatus())
                .totalAmount(order.getTotalAmount());

        // Số thẻ: chỉ role có quyền mới thấy đầy đủ (thực tế: KHÔNG lưu PAN, chỉ token)
        if (user.hasAuthority("payment:pan:read")) {
            b.maskedCard(order.getMaskedCard());
        }
        // Thông tin nội bộ: chỉ nhân viên
        if (user.hasAuthority("order:internal:read")) {
            b.internalNotes(order.getInternalNotes())
             .riskScore(order.getRiskScore());
        }
        return b.build();
    }
}
```

---

# 16. Service-to-Service Authentication (chi tiết)

## 16.1. Ma trận quyết định

| Kịch bản | mTLS | Client Credentials | Token Exchange | Ghi chú |
|---|:---:|:---:|:---:|---|
| Health check, metrics scrape | ✅ | ❌ | ❌ | Không cần token |
| Cron job / batch | ✅ | ✅ | ❌ | Service identity đủ |
| Đọc config/reference data | ✅ | ✅ | ❌ | |
| **Request bắt nguồn từ user** | ✅ | ❌ | ✅ | **Bắt buộc giữ user context** |
| Fan-out sâu >2 hop | ✅ | ❌ | ✅ | Exchange ở mỗi hop nhạy cảm |
| Kafka consumer xử lý event của user | ✅ | ✅ | 🟡 | Đính user context vào event header, ký HMAC |
| Gọi ra ngoài (partner webhook) | ✅ | ✅ | ❌ | Ký payload |

## 16.2. mTLS với SPIFFE/SPIRE

```
┌───────────────────────────────────────────────────────────────┐
│  SPIRE Server (root of trust)                                 │
│  - Phát SVID (X.509 cert) cho từng workload                   │
│  - Cert TTL ngắn: 1 giờ, tự động rotate                       │
└──────────────────────┬────────────────────────────────────────┘
                       │ attestation (K8s SA, node identity)
        ┌──────────────┴──────────────┐
        v                             v
┌───────────────────┐         ┌───────────────────┐
│ SPIRE Agent       │         │ SPIRE Agent       │
│ (DaemonSet)       │         │ (DaemonSet)       │
└────────┬──────────┘         └─────────┬─────────┘
         │ Workload API (UDS)           │
         v                              v
┌────────────────────┐         ┌────────────────────┐
│ order-service      │  mTLS   │ payment-service    │
│ SVID:              │<───────>│ SVID:              │
│ spiffe://prod/ns/  │         │ spiffe://prod/ns/  │
│ order/sa/order-svc │         │ pay/sa/payment-svc │
└────────────────────┘         └────────────────────┘
```

**Điểm mạnh:** cert TTL **1 giờ** và **không bao giờ chạm đĩa** (chỉ trong memory qua Workload API). Attacker lấy được cert cũng chỉ dùng được ≤1 giờ, và phải ở trong pod.

```java
@Configuration
public class MtlsClientConfig {

    /** RestClient dùng SVID để gọi service khác. */
    @Bean
    RestClient paymentServiceClient(X509Source x509Source) {
        SSLContext sslContext = SSLContexts.custom()
                .loadKeyMaterial(x509Source.getKeyManager(), null)
                .loadTrustMaterial(x509Source.getTrustManager())
                .build();

        var connectionManager = PoolingHttpClientConnectionManagerBuilder.create()
                .setSSLSocketFactory(new SSLConnectionSocketFactory(sslContext))
                .setMaxConnTotal(200)
                .setMaxConnPerRoute(100)
                .build();

        var httpClient = HttpClients.custom()
                .setConnectionManager(connectionManager)
                .evictExpiredConnections()
                .build();

        return RestClient.builder()
                .baseUrl("https://payment-service.pay.svc.cluster.local")
                .requestFactory(new HttpComponentsClientHttpRequestFactory(httpClient))
                .build();
    }
}

/** Server: kiểm tra SPIFFE ID của caller. */
@Component
public class SpiffeAuthorizationFilter extends OncePerRequestFilter {

    private static final Set<String> ALLOWED_CALLERS = Set.of(
        "spiffe://prod.company.com/ns/order/sa/order-service",
        "spiffe://prod.company.com/ns/refund/sa/refund-service");

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res,
                                    FilterChain chain) throws ServletException, IOException {
        X509Certificate[] certs =
            (X509Certificate[]) req.getAttribute("jakarta.servlet.request.X509Certificate");
        if (certs == null || certs.length == 0) {
            res.sendError(401, "client certificate required");
            return;
        }
        String spiffeId = extractSpiffeId(certs[0]);   // đọc từ SAN URI
        if (!ALLOWED_CALLERS.contains(spiffeId)) {
            log.warn("Rejected caller spiffeId={}", spiffeId);
            res.sendError(403, "caller not allowed");
            return;
        }
        CallerContext.set(spiffeId);
        try { chain.doFilter(req, res); } finally { CallerContext.clear(); }
    }
}
```

## 16.3. Token Exchange Client (có cache)

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class TokenExchangeService {

    private static final String GRANT_TYPE =
        "urn:ietf:params:oauth:grant-type:token-exchange";
    private static final String TOKEN_TYPE_ACCESS =
        "urn:ietf:params:oauth:token-type:access_token";

    private final RestClient idpClient;      // dùng mTLS để xác thực client

    /**
     * Cache theo (jti gốc, audience, scope).
     * Dùng jti chứ KHÔNG dùng token thô làm key -> tránh lưu token trong bộ nhớ cache key.
     */
    private final Cache<ExchangeKey, CachedToken> cache = Caffeine.newBuilder()
            .maximumSize(50_000)
            .expireAfter(new Expiry<ExchangeKey, CachedToken>() {
                public long expireAfterCreate(ExchangeKey k, CachedToken v, long now) {
                    // Hết hạn sớm hơn token 10s để tránh dùng token sắp chết
                    long ttl = Duration.between(Instant.now(), v.expiresAt())
                                       .minusSeconds(10).toNanos();
                    return Math.max(0, ttl);
                }
                public long expireAfterUpdate(ExchangeKey k, CachedToken v, long now, long d) { return d; }
                public long expireAfterRead(ExchangeKey k, CachedToken v, long now, long d)   { return d; }
            })
            .build();

    public String exchangeFor(String audience, String scope) {
        Jwt current = ((JwtAuthenticationToken) SecurityContextHolder.getContext()
                .getAuthentication()).getToken();
        ExchangeKey key = new ExchangeKey(current.getId(), audience, scope);

        CachedToken cached = cache.getIfPresent(key);
        if (cached != null) return cached.token();

        var form = new LinkedMultiValueMap<String, String>();
        form.add("grant_type", GRANT_TYPE);
        form.add("subject_token", current.getTokenValue());
        form.add("subject_token_type", TOKEN_TYPE_ACCESS);
        form.add("audience", audience);
        form.add("scope", scope);
        form.add("requested_token_type", TOKEN_TYPE_ACCESS);

        TokenResponse resp = idpClient.post()
                .uri("/protocol/openid-connect/token")
                .contentType(MediaType.APPLICATION_FORM_URLENCODED)
                .body(form)
                .retrieve()
                .body(TokenResponse.class);

        var token = new CachedToken(resp.accessToken(),
                Instant.now().plusSeconds(resp.expiresIn()));
        cache.put(key, token);
        return token.token();
    }
}

record ExchangeKey(String subjectJti, String audience, String scope) {}
record CachedToken(String token, Instant expiresAt) {}
```

## 16.4. Propagate qua Kafka (event-driven)

```java
@Component
public class SecurityContextKafkaProducer {

    public void publish(String topic, DomainEvent event) {
        Jwt jwt = SecurityUtils.currentJwt();
        ProducerRecord<String, DomainEvent> record =
            new ProducerRecord<>(topic, event.aggregateId(), event);

        // Đính user context vào header — KHÔNG đính access token (nó sẽ hết hạn)
        record.headers()
            .add("x-actor-sub", jwt.getSubject().getBytes(UTF_8))
            .add("x-tenant-id", jwt.getClaimAsString("tenant_id").getBytes(UTF_8))
            .add("x-correlation-id", MDC.get("correlationId").getBytes(UTF_8))
            .add("x-actor-roles", String.join(",",
                 jwt.getClaimAsStringList("roles")).getBytes(UTF_8));

        // Ký header bằng HMAC key nội bộ -> consumer verify tính toàn vẹn
        record.headers().add("x-signature", signHeaders(record.headers()));
        kafkaTemplate.send(record);
    }
}
```

> **Quan trọng:** Với event-driven, **không đính access token** vào message vì message có thể nằm trong queue hàng giờ. Thay vào đó đính **actor context** đã được ký. Consumer **phải kiểm tra lại quyền** dựa trên context này tại thời điểm xử lý (quyền có thể đã bị thu hồi).

---

# 17. Multi-Tenant Design

## 17.1. Ba mô hình isolation

| Mô hình | Mô tả | Isolation | Chi phí | Phù hợp |
|---|---|---|---|---|
| **Shared DB, shared schema** (`tenant_id` column) | Một bảng chứa mọi tenant | 🟡 Phụ thuộc code + RLS | Thấp nhất | SMB, nhiều tenant nhỏ |
| **Shared DB, schema riêng** | Mỗi tenant 1 schema | ✅ Tốt | Trung bình | Trung bình (<1000 tenant) |
| **DB riêng mỗi tenant** | Hoàn toàn tách biệt | ✅✅ Tốt nhất | Cao | Enterprise, compliance nghiêm ngặt |

**Đề xuất: hybrid** — mặc định shared schema + RLS; tenant enterprise trả tiền được cấp DB riêng.

## 17.2. Mô hình Keycloak cho multi-tenant

| Cách | Mô tả | Ưu | Nhược |
|---|---|---|---|
| **Realm riêng mỗi tenant** | 5000 realm | Isolation tuyệt đối, IdP federation riêng | ❌ Keycloak chậm nghiêm trọng >500 realm; quản lý ác mộng |
| **Một realm + `tenant_id` attribute** | 1 realm, user có attribute | ✅ Scale tốt, đơn giản | Cần cẩn thận khi map claim |
| **Realm theo nhóm (sharding)** | 1 realm / 100 tenant | Cân bằng | Phức tạp routing |
| **Organizations feature (KC 26+)** | Native multi-tenancy | ✅ Chuẩn, hỗ trợ IdP-per-org | Tính năng còn mới |

> **Khuyến nghị:** **Một realm + Organizations** (Keycloak 26+) hoặc **một realm + tenant attribute**. Realm-per-tenant là anti-pattern kinh điển ở quy mô lớn.

## 17.3. Tenant resolution — 4 cách

```
1. Subdomain:   acme.app.example.com          -> tenant = acme
2. Path:        /api/t/{tenantId}/orders      -> rõ ràng nhưng xấu URL
3. Header:      X-Tenant-Id: acme             -> ❌ KHÔNG BAO GIỜ tin từ client
4. Token claim: tenant_id trong JWT           -> ✅ NGUỒN SỰ THẬT DUY NHẤT
```

**Quy tắc:** Subdomain/path chỉ dùng để **routing**. Quyền truy cập **luôn** dựa trên `tenant_id` trong token. Nếu hai cái mâu thuẫn → **từ chối và cảnh báo bảo mật**.

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE + 10)
@RequiredArgsConstructor
public class TenantContextFilter extends OncePerRequestFilter {

    private final SecurityAlertService alertService;

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res,
                                    FilterChain chain) throws ServletException, IOException {
        var auth = SecurityContextHolder.getContext().getAuthentication();
        if (!(auth instanceof JwtAuthenticationToken jwtAuth)) {
            chain.doFilter(req, res);
            return;
        }
        String tokenTenant = jwtAuth.getToken().getClaimAsString("tenant_id");
        if (tokenTenant == null) {
            res.sendError(401, "missing tenant claim");
            return;
        }
        // Nếu URL có tenant, PHẢI khớp token
        String pathTenant = extractTenantFromPath(req.getRequestURI());
        if (pathTenant != null && !pathTenant.equals(tokenTenant)) {
            // Đây là dấu hiệu tấn công rõ ràng -> alert ngay
            alertService.raiseCritical("CROSS_TENANT_ATTEMPT", Map.of(
                "tokenTenant", tokenTenant,
                "pathTenant", pathTenant,
                "sub", jwtAuth.getName(),
                "ip", req.getRemoteAddr()));
            res.sendError(404);      // 404 không tiết lộ gì
            return;
        }
        TenantContext.set(tokenTenant);
        try {
            MDC.put("tenantId", tokenTenant);
            chain.doFilter(req, res);
        } finally {
            TenantContext.clear();
            MDC.remove("tenantId");
        }
    }
}

/**
 * TenantContext dùng ThreadLocal.
 * ⚠️ Với @Async / CompletableFuture / virtual thread pool, PHẢI propagate thủ công
 *    (dùng ContextPropagation của Micrometer hoặc TaskDecorator).
 */
public final class TenantContext {
    private static final ThreadLocal<String> CURRENT = new ThreadLocal<>();
    public static void set(String t)  { CURRENT.set(t); }
    public static String current()    {
        String t = CURRENT.get();
        if (t == null) throw new IllegalStateException("Tenant context not set");
        return t;
    }
    public static void clear()        { CURRENT.remove(); }
}
```

```java
/** Propagate tenant context sang thread pool. */
@Configuration
public class AsyncConfig {
    @Bean
    TaskDecorator tenantAwareTaskDecorator() {
        return runnable -> {
            String tenant = TenantContext.currentOrNull();
            Map<String, String> mdc = MDC.getCopyOfContextMap();
            var securityContext = SecurityContextHolder.getContext();
            return () -> {
                try {
                    if (tenant != null) TenantContext.set(tenant);
                    if (mdc != null) MDC.setContextMap(mdc);
                    SecurityContextHolder.setContext(securityContext);
                    runnable.run();
                } finally {
                    TenantContext.clear();
                    MDC.clear();
                    SecurityContextHolder.clearContext();
                }
            };
        };
    }
}
```

## 17.4. Checklist chống rò rỉ cross-tenant

| # | Kiểm soát | Tầng |
|---|---|---|
| 1 | `tenant_id` là claim bắt buộc, validate ở decoder | Token |
| 2 | Gateway strip header `X-Tenant-Id` từ client | Edge |
| 3 | Filter so khớp path tenant vs token tenant | Service |
| 4 | Mọi entity có `tenant_id NOT NULL` | Data model |
| 5 | Hibernate filter tự động | ORM |
| 6 | PostgreSQL RLS `FORCE` | Database |
| 7 | Cache key **luôn** có tenant prefix | Cache |
| 8 | Kafka topic/message có tenant, consumer verify | Messaging |
| 9 | Test tự động: tenant A không đọc được data tenant B (chạy trên mọi endpoint) | CI |
| 10 | Alert realtime khi có cross-tenant attempt | Monitoring |

```java
/** Test bảo mật chạy trên MỌI endpoint — chạy trong CI. */
@SpringBootTest
class CrossTenantIsolationTest {

    @ParameterizedTest
    @MethodSource("allGetEndpoints")
    void tenantA_khongDocDuocDuLieuCuaTenantB(String endpointTemplate) {
        String resourceIdOfB = fixtures.createResource("tenant-B");
        String uri = endpointTemplate.replace("{id}", resourceIdOfB);

        mvc.perform(get(uri).with(jwtFor("user-of-tenant-A", "tenant-A")))
           .andExpect(status().isNotFound());   // 404, không phải 200, không phải 403
    }
}
```

---

# 18. Session, Logout & Revocation (tổng hợp)

## 18.1. Bảng chiến lược session theo client

| Client | Cơ chế | Access TTL | Refresh TTL | Idle timeout | Absolute max |
|---|---|---|---|---|---|
| **Web (BFF)** | Server-side session + cookie | 15 phút | 8 giờ | 30 phút | 12 giờ |
| **Mobile** | Refresh token rotation | 15 phút | 30 ngày (sliding) | — | 90 ngày |
| **Admin** | Server-side session | 5 phút | 30 phút | 5 phút | 8 giờ |
| **Partner M2M** | Không session | 15 phút | Không có RT | — | — |
| **Internal S2S** | Không session | 60–120 giây | Không có | — | — |

## 18.2. Refresh Token Rotation + Reuse Detection

```
Phát RT1 (family F, gen 1)
   │
   ├─ Dùng RT1 -> phát AT2 + RT2 (family F, gen 2), đánh dấu RT1 "đã dùng"
   │     │
   │     ├─ Dùng RT2 -> phát AT3 + RT3 (gen 3)
   │     │
   │     └─ ⚠️ Ai đó dùng lại RT1 (đã dùng rồi!)
   │            -> PHÁT HIỆN TOKEN THEFT
   │            -> Thu hồi TOÀN BỘ family F
   │            -> Buộc user đăng nhập lại
   │            -> Gửi cảnh báo bảo mật cho user
```

**Vì sao hiệu quả:** Nếu attacker đánh cắp RT và dùng nó, user hợp pháp cũng sẽ dùng RT của mình → một trong hai sẽ tạo "reuse" → hệ thống phát hiện và cắt cả hai. Attacker không thể tồn tại âm thầm.

```java
@Service
@RequiredArgsConstructor
public class RefreshTokenService {

    private final RefreshTokenRepository repository;
    private final SecurityAlertService alerts;
    private final TokenVersionService tokenVersions;

    @Transactional
    public TokenPair rotate(String presentedToken) {
        String hash = hash(presentedToken);   // ⚠️ Chỉ lưu HASH, không lưu token thô
        RefreshToken stored = repository.findByTokenHash(hash)
                .orElseThrow(() -> new InvalidTokenException("unknown refresh token"));

        if (stored.isUsed()) {
            // 🚨 REUSE DETECTED
            repository.revokeFamily(stored.getFamilyId());
            tokenVersions.increment(stored.getUserId());
            alerts.raiseCritical("REFRESH_TOKEN_REUSE", Map.of(
                    "userId", stored.getUserId(),
                    "familyId", stored.getFamilyId(),
                    "ip", RequestContext.ip(),
                    "userAgent", RequestContext.userAgent()));
            throw new InvalidTokenException("token reuse detected");
        }
        if (stored.isRevoked() || stored.getExpiresAt().isBefore(Instant.now())) {
            throw new InvalidTokenException("token expired or revoked");
        }

        stored.markUsed();
        String newToken = generateSecureToken();   // 256-bit từ SecureRandom
        RefreshToken next = RefreshToken.builder()
                .tokenHash(hash(newToken))
                .familyId(stored.getFamilyId())    // giữ nguyên family
                .generation(stored.getGeneration() + 1)
                .userId(stored.getUserId())
                .deviceId(stored.getDeviceId())
                .expiresAt(Instant.now().plus(Duration.ofDays(30)))
                .build();
        repository.save(next);

        return new TokenPair(issueAccessToken(stored.getUserId()), newToken);
    }

    private String hash(String token) {
        // SHA-256 đủ (token đã có 256 bit entropy, không cần bcrypt/argon2)
        return HexFormat.of().formatHex(
            MessageDigest.getInstance("SHA-256").digest(token.getBytes(UTF_8)));
    }
}
```

## 18.3. Ma trận sự kiện → hành động thu hồi

| Sự kiện | INCR token_version | Xoá refresh token | Back-channel logout | Alert |
|---|:---:|:---:|:---:|:---:|
| User logout (1 thiết bị) | ❌ | ✅ (thiết bị đó) | ✅ | ❌ |
| User logout tất cả thiết bị | ✅ | ✅ (tất cả) | ✅ | ❌ |
| Đổi mật khẩu | ✅ | ✅ (trừ phiên hiện tại) | ✅ | 🟡 email thông báo |
| Admin thu hồi role | ✅ | ❌ | ❌ | ✅ audit |
| Suspend / khoá tài khoản | ✅ | ✅ | ✅ | ✅ |
| Phát hiện refresh token reuse | ✅ | ✅ (cả family) | ✅ | 🚨 critical |
| Xoá tài khoản (GDPR) | ✅ | ✅ | ✅ | ✅ |
| Key compromise | ✅ toàn cục | ✅ toàn bộ | ✅ | 🚨 critical |
| MFA bị reset | ✅ | ✅ | ✅ | ✅ |

---

# 19. Security Hardening

## 19.1. Top 15 kiểm soát bắt buộc

| # | Kiểm soát | Chống tấn công gì | Cách kiểm chứng |
|---|---|---|---|
| 1 | **Whitelist thuật toán ký** (`RS256`, `PS256`) | `alg=none`, HS256/RS256 confusion | Gửi token `alg:none` → phải 401 |
| 2 | **Validate `aud` bắt buộc** | Token confusion, privilege escalation | Test cross-service token |
| 3 | **Không dùng `jku`/`x5u` từ token** | SSRF + key injection | Code review + static analysis |
| 4 | **Clock skew ≤ 30s** | Token hết hạn vẫn dùng được | Config review |
| 5 | **Cookie `HttpOnly` + `Secure` + `SameSite`** | XSS token theft, CSRF | Kiểm tra header response |
| 6 | **CSP nghiêm ngặt, không `unsafe-inline`** | XSS | CSP evaluator |
| 7 | **PKCE bắt buộc mọi client** | Code interception/injection | IdP config |
| 8 | **`redirect_uri` exact match, không wildcard** | Open redirect, token exfil | IdP config audit |
| 9 | **Rate limit + account lockout luỹ tiến** | Brute force, credential stuffing | Load test |
| 10 | **Constant-time comparison cho secret** | Timing attack | Dùng `MessageDigest.isEqual` |
| 11 | **Không log token/secret** | Leak qua log aggregation | Log scanner trong CI |
| 12 | **Secret trong Vault/KMS, không trong ENV/Git** | Secret sprawl | `gitleaks` trong CI |
| 13 | **HSTS + TLS 1.3, disable TLS<1.2** | Downgrade attack | SSL Labs A+ |
| 14 | **Deny-by-default mọi tầng** | Endpoint quên bảo vệ | Test kiểm kê endpoint |
| 15 | **Dependency scanning + SBOM** | CVE trong thư viện | Trivy/Snyk trong CI |

## 19.2. Algorithm Confusion — lỗ hổng kinh điển

```java
// ❌ NGUY HIỂM: chấp nhận mọi thuật toán
NimbusJwtDecoder.withJwkSetUri(uri).build();
// -> Attacker có thể ký token bằng HS256 dùng chính PUBLIC KEY (công khai!)
//    làm HMAC secret. Nếu thư viện chọn thuật toán theo header 'alg',
//    nó sẽ verify HMAC bằng public key -> HỢP LỆ!

// ✅ AN TOÀN: whitelist rõ ràng
NimbusJwtDecoder.withJwkSetUri(uri)
    .jwsAlgorithms(algs -> { algs.add(SignatureAlgorithm.RS256);
                             algs.add(SignatureAlgorithm.PS256); })
    .build();
```

> Spring Security phiên bản mới đã an toàn hơn (chỉ chấp nhận `RS256` mặc định với JWKS), nhưng **luôn khai báo tường minh** — bạn không muốn phụ thuộc vào mặc định của thư viện cho vấn đề sống còn này.

## 19.3. Password & Credential

```java
@Bean
PasswordEncoder passwordEncoder() {
    // DelegatingPasswordEncoder cho phép nâng cấp thuật toán dần dần
    Map<String, PasswordEncoder> encoders = new HashMap<>();
    // Argon2id: m=19MiB(19456KB), t=2, p=1 theo OWASP 2024
    encoders.put("argon2", new Argon2PasswordEncoder(16, 32, 1, 19456, 2));
    encoders.put("bcrypt", new BCryptPasswordEncoder(12));

    var encoder = new DelegatingPasswordEncoder("argon2", encoders);
    encoder.setDefaultPasswordEncoderForMatches(new BCryptPasswordEncoder(12));
    return encoder;
}
```

**Chính sách mật khẩu (theo NIST SP 800-63B, không theo quan niệm cũ):**

| ✅ Nên | ❌ Không nên |
|---|---|
| Tối thiểu 12 ký tự | Bắt buộc ký tự đặc biệt (làm user chọn `Password1!`) |
| Kiểm tra với danh sách mật khẩu bị lộ (HIBP k-anonymity API) | Ép đổi mật khẩu định kỳ (khiến user chọn mật khẩu yếu dần) |
| Cho phép mọi ký tự Unicode, độ dài tới 64+ | Giới hạn độ dài tối đa thấp (<64) |
| Khuyến khích password manager (không chặn paste) | Câu hỏi bảo mật (`tên chó đầu tiên?`) |
| Rate limit + lockout luỹ tiến | Hiển thị "sai mật khẩu" vs "sai username" khác nhau |

## 19.4. Chống Enumeration & Timing Attack

```java
@Service
public class AuthenticationService {

    // Hash giả để so sánh khi user không tồn tại -> thời gian phản hồi đồng đều
    private static final String DUMMY_HASH =
        "$argon2id$v=19$m=19456,t=2,p=1$c29tZXNhbHQ$dummy...";

    public AuthResult authenticate(String username, String password) {
        Optional<User> userOpt = repository.findByUsername(username);

        // LUÔN thực hiện hash, kể cả khi user không tồn tại
        String storedHash = userOpt.map(User::getPasswordHash).orElse(DUMMY_HASH);
        boolean matches = passwordEncoder.matches(password, storedHash);

        if (userOpt.isEmpty() || !matches) {
            rateLimiter.recordFailure(username, RequestContext.ip());
            // Thông báo GIỐNG NHAU cho mọi trường hợp thất bại
            throw new BadCredentialsException("Invalid username or password");
        }
        ...
    }
}
```

## 19.5. Rate Limiting nhiều tầng

```
Tầng 1 — WAF/CDN:        1000 req/phút / IP        (chống DDoS thô)
Tầng 2 — Gateway/IP:     300 req/phút / IP         (chống scraping)
Tầng 3 — Gateway/user:   600 req/phút / sub        (chống abuse tài khoản)
Tầng 4 — Login endpoint: 5 lần thất bại / 15 phút / (username + IP)
                         + backoff luỹ tiến: 1s, 2s, 4s, 8s, 30s, 5 phút
Tầng 5 — Token endpoint: 20 req/phút / client_id
Tầng 6 — Partner:        theo hợp đồng SLA từng partner
```

> **Chi tiết quan trọng:** Rate limit login theo **`(username, IP)`** chứ không chỉ IP. Chỉ theo IP → **credential stuffing** từ botnet 10.000 IP vẫn lọt. Chỉ theo username → attacker khoá tài khoản người khác (**DoS on account**).

## 19.6. Security Headers đầy đủ

```java
http.headers(h -> h
    .contentSecurityPolicy(csp -> csp.policyDirectives(String.join("; ",
        "default-src 'self'",
        "script-src 'self' 'nonce-{NONCE}'",     // nonce thay vì unsafe-inline
        "style-src 'self' 'nonce-{NONCE}'",
        "img-src 'self' data: https://cdn.example.com",
        "connect-src 'self' https://api.example.com",
        "font-src 'self'",
        "object-src 'none'",
        "base-uri 'self'",
        "form-action 'self'",
        "frame-ancestors 'none'",
        "upgrade-insecure-requests")))
    .httpStrictTransportSecurity(hsts -> hsts
        .includeSubDomains(true).preload(true).maxAgeInSeconds(63072000))
    .frameOptions(FrameOptionsConfig::deny)
    .contentTypeOptions(Customizer.withDefaults())     // X-Content-Type-Options: nosniff
    .referrerPolicy(r -> r.policy(ReferrerPolicy.NO_REFERRER))
    .crossOriginOpenerPolicy(c -> c.policy(SAME_ORIGIN))
    .crossOriginEmbedderPolicy(c -> c.policy(REQUIRE_CORP))
    .permissionsPolicy(p -> p.policy("geolocation=(), camera=(), microphone=(), payment=()")));
```

---

# 20. Java / Spring Boot Implementation Details

## 20.1. Cấu trúc module (shared starter library)

```
platform-security/
├── security-core/                  # POJO, không phụ thuộc Spring Web
│   ├── AuthenticatedUser.java
│   ├── TenantContext.java
│   ├── AuthzRequest / AuthzDecision
│   └── SecurityUtils.java
│
├── security-resource-server-starter/    # Auto-config cho microservice thường
│   ├── ResourceServerAutoConfiguration.java
│   ├── JwtDecoderFactory.java
│   ├── validators/ (Audience, TokenVersion, TenantRequired, TokenType)
│   ├── TenantContextFilter.java
│   ├── DomainPermissionEvaluator.java
│   └── META-INF/spring/...AutoConfiguration.imports
│
├── security-pdp-starter/           # Client OPA/Cedar + cache
│   ├── OpaPolicyDecisionPoint.java
│   └── PdpAutoConfiguration.java
│
├── security-s2s-starter/           # mTLS RestClient + Token Exchange
│   ├── MtlsClientFactory.java
│   └── TokenExchangeService.java
│
├── security-audit-starter/         # Audit event -> Kafka
│   └── AuditAspect.java
│
└── security-test-support/          # Fixture cho test
    ├── TestTokens.java
    └── @WithMockJwtUser
```

**Lợi ích:** Một service mới chỉ cần:
```xml
<dependency>
  <groupId>com.company.platform</groupId>
  <artifactId>security-resource-server-starter</artifactId>
</dependency>
```
```yaml
platform:
  security:
    audience: order-service
    issuer-uri: https://idp.example.com/realms/prod
```
→ Xong. Không lập trình viên nào phải viết lại `JwtDecoder`. **Đây là điều quan trọng nhất về mặt tổ chức**: bảo mật nhất quán không đến từ tài liệu, nó đến từ **library**.

## 20.2. Auto-configuration

```java
@AutoConfiguration
@ConditionalOnClass(JwtDecoder.class)
@EnableConfigurationProperties(PlatformSecurityProperties.class)
@Import({ TenantContextFilter.class, DomainPermissionEvaluator.class })
public class ResourceServerAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean            // cho phép service override nếu cần
    JwtDecoder platformJwtDecoder(PlatformSecurityProperties props,
                                  TokenVersionService tokenVersionService,
                                  MeterRegistry registry) {
        return JwtDecoderFactory.create(props, tokenVersionService, registry);
    }

    @Bean
    @ConditionalOnMissingBean
    SecurityFilterChain platformSecurityChain(HttpSecurity http, ...) throws Exception {
        // Cấu hình mặc định an toàn: deny-by-default
        return DefaultSecurityChain.build(http, ...);
    }

    @Bean
    MethodSecurityExpressionHandler methodSecurityExpressionHandler(
            PermissionEvaluator evaluator) {
        var handler = new DefaultMethodSecurityExpressionHandler();
        handler.setPermissionEvaluator(evaluator);
        return handler;
    }
}
```

## 20.3. Thứ tự filter (rất quan trọng — hay sai)

```
Request
  │
  ├─> [1] SecurityContextHolderFilter
  ├─> [2] CorsFilter                        (phải TRƯỚC auth: preflight không có token)
  ├─> [3] HeaderWriterFilter
  ├─> [4] CsrfFilter                        (chỉ khi dùng cookie)
  ├─> [5] BearerTokenAuthenticationFilter   (đọc & verify JWT)
  ├─> [6] TenantContextFilter               (SAU auth: cần token đã parse)
  ├─> [7] MDCLoggingFilter
  ├─> [8] AuthorizationFilter               (authorizeHttpRequests)
  └─> Controller
        └─> @PreAuthorize (qua AOP proxy)
              └─> Service method
```

```java
// Đăng ký filter tuỳ chỉnh đúng vị trí
http.addFilterAfter(tenantContextFilter, BearerTokenAuthenticationFilter.class);
http.addFilterAfter(mdcLoggingFilter, TenantContextFilter.class);
```

> **Lỗi thường gặp:** đặt `TenantContextFilter` trước `BearerTokenAuthenticationFilter` → `SecurityContext` còn rỗng → tenant luôn null → hoặc crash, hoặc (tệ hơn) fallback về giá trị mặc định.

## 20.4. SecurityUtils tiện dụng

```java
public final class SecurityUtils {

    public static AuthenticatedUser currentUser() {
        return currentUserOptional().orElseThrow(
            () -> new IllegalStateException("No authenticated user"));
    }

    public static Optional<AuthenticatedUser> currentUserOptional() {
        var auth = SecurityContextHolder.getContext().getAuthentication();
        if (!(auth instanceof JwtAuthenticationToken jwtAuth)) return Optional.empty();
        Jwt jwt = jwtAuth.getToken();
        return Optional.of(new AuthenticatedUser(
                jwt.getSubject(),
                jwt.getClaimAsString("tenant_id"),
                Set.copyOf(Optional.ofNullable(jwt.getClaimAsStringList("roles"))
                                   .orElse(List.of())),
                jwtAuth.getAuthorities().stream()
                       .map(GrantedAuthority::getAuthority)
                       .collect(Collectors.toSet()),
                jwt.getClaimAsString("client_id"),
                jwt.getClaimAsString("sid"),
                jwt.getClaimAsString("acr")));
    }
}

public record AuthenticatedUser(String id, String tenantId, Set<String> roles,
                                Set<String> authorities, String clientId,
                                String sessionId, String acr) {
    public boolean hasAuthority(String a) { return authorities.contains(a); }
    public boolean hasRole(String r)      { return roles.contains(r); }
    public boolean isServiceAccount()     { return id.startsWith("service-account-"); }
}
```

## 20.5. Xử lý lỗi chuẩn RFC 9457 (Problem Details)

```java
@RestControllerAdvice
@Slf4j
public class SecurityExceptionHandler {

    @ExceptionHandler(AccessDeniedException.class)
    public ProblemDetail handleAccessDenied(AccessDeniedException ex,
                                            HttpServletRequest request) {
        // Log CHI TIẾT cho ops, trả về TỐI THIỂU cho client
        log.warn("Access denied: user={} tenant={} path={} reason={}",
                 SecurityUtils.currentUserOptional().map(AuthenticatedUser::id).orElse("?"),
                 TenantContext.currentOrNull(), request.getRequestURI(), ex.getMessage());

        var pd = ProblemDetail.forStatus(HttpStatus.FORBIDDEN);
        pd.setType(URI.create("https://api.example.com/problems/insufficient-permissions"));
        pd.setTitle("Insufficient permissions");
        pd.setDetail("You do not have permission to perform this action.");
        pd.setProperty("traceId", MDC.get("traceId"));   // để user báo support
        // ⚠️ KHÔNG trả về: permission nào bị thiếu, resource tồn tại hay không
        return pd;
    }

    @ExceptionHandler(ResourceNotFoundException.class)
    public ProblemDetail handleNotFound(ResourceNotFoundException ex) {
        var pd = ProblemDetail.forStatus(HttpStatus.NOT_FOUND);
        pd.setTitle("Resource not found");
        pd.setProperty("traceId", MDC.get("traceId"));
        return pd;
    }
}
```

> **Nguyên tắc thông báo lỗi:** *"Verbose in logs, terse in responses."* Chi tiết trong log giúp debug; chi tiết trong response giúp attacker.

## 20.6. Virtual Threads & Reactive — lưu ý

```java
// Java 21 virtual threads: ThreadLocal vẫn hoạt động, NHƯNG
// SecurityContextHolder mặc định dùng ThreadLocal -> OK với virtual thread
// vì mỗi request = 1 virtual thread riêng.
// ⚠️ Nhưng nếu bạn dùng ExecutorService để fan-out, phải propagate.

@Bean
ExecutorService securityAwareExecutor() {
    return ContextExecutorService.wrap(
        Executors.newVirtualThreadPerTaskExecutor(),
        ContextSnapshotFactory.builder().build()::captureAll);   // Micrometer Context Propagation
}
```

Với **WebFlux (Gateway)**, dùng `ReactiveSecurityContextHolder`, không dùng `ThreadLocal`:
```java
Mono<String> currentUserId() {
    return ReactiveSecurityContextHolder.getContext()
        .map(SecurityContext::getAuthentication)
        .map(Authentication::getName);
}
```

---

# 21. Data Model

## 21.1. Sơ đồ ERD

```
┌────────────┐       ┌──────────────────────┐       ┌─────────────┐
│  tenant    │1     *│        user          │*     *│    role     │
├────────────┤───────├──────────────────────┤───────├─────────────┤
│ id (PK)    │       │ id (PK)              │       │ id (PK)     │
│ slug       │       │ tenant_id (FK)       │       │ tenant_id   │
│ status     │       │ external_subject     │       │ code        │
│ tier       │       │ email_hash           │       │ scope_type  │
│ created_at │       │ status               │       │ is_system   │
└────────────┘       │ token_version        │       └──────┬──────┘
                     │ created_at           │              │*
                     └──────────┬───────────┘              │
                                │1                         │*
                                │                   ┌──────v────────┐
                     ┌──────────v────────┐          │role_permission│
                     │ user_role_assign  │          ├───────────────┤
                     ├───────────────────┤          │ role_id (FK)  │
                     │ user_id (FK)      │          │ perm_id (FK)  │
                     │ role_id (FK)      │          └──────┬────────┘
                     │ scope_type        │                 │*
                     │ scope_id          │                 │
                     │ granted_by        │          ┌──────v────────┐
                     │ granted_at        │          │  permission   │
                     │ expires_at        │          ├───────────────┤
                     └───────────────────┘          │ id (PK)       │
                                                    │ code          │
┌──────────────┐    ┌──────────────────┐            │ domain        │
│ api_client   │    │  refresh_token   │            │ resource      │
├──────────────┤    ├──────────────────┤            │ action        │
│ id (PK)      │    │ id (PK)          │            └───────────────┘
│ tenant_id    │    │ token_hash       │
│ client_id    │    │ family_id        │            ┌───────────────┐
│ name         │    │ generation       │            │  audit_log    │
│ cert_thumb   │    │ user_id (FK)     │            ├───────────────┤
│ scopes[]     │    │ device_id        │            │ id (PK)       │
│ ip_allowlist │    │ used_at          │            │ occurred_at   │
│ status       │    │ revoked_at       │            │ tenant_id     │
└──────────────┘    │ expires_at       │            │ actor_sub     │
                    └──────────────────┘            │ actor_on_behalf│
                                                    │ action        │
┌──────────────────────────┐                        │ resource_type │
│  relation_tuple (ReBAC)  │                        │ resource_id   │
├──────────────────────────┤                        │ decision      │
│ object_type              │                        │ reason        │
│ object_id                │                        │ ip / ua       │
│ relation                 │                        │ trace_id      │
│ subject_type             │                        │ payload_hash  │
│ subject_id               │                        └───────────────┘
│ subject_relation         │
└──────────────────────────┘
```

## 21.2. DDL PostgreSQL

```sql
-- ══════════ TENANT ══════════
CREATE TABLE tenant (
    id          TEXT PRIMARY KEY,                    -- 't_acme'
    slug        TEXT NOT NULL UNIQUE,
    status      TEXT NOT NULL DEFAULT 'ACTIVE'
                CHECK (status IN ('ACTIVE','SUSPENDED','FROZEN','DELETED')),
    tier        TEXT NOT NULL DEFAULT 'STANDARD',
    idp_config  JSONB,                               -- SSO federation riêng
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ══════════ USER ══════════
CREATE TABLE app_user (
    id                TEXT PRIMARY KEY,              -- 'u_01HQZX3K9P' (ULID)
    tenant_id         TEXT NOT NULL REFERENCES tenant(id),
    external_subject  TEXT NOT NULL,                 -- 'sub' từ IdP
    email_hash        BYTEA NOT NULL,                -- SHA-256(lower(email)) -- GDPR
    email_encrypted   BYTEA,                         -- AES-GCM, key trong KMS
    status            TEXT NOT NULL DEFAULT 'ACTIVE'
                      CHECK (status IN ('ACTIVE','SUSPENDED','LOCKED','DELETED')),
    token_version     BIGINT NOT NULL DEFAULT 1,     -- revocation epoch
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, external_subject)
);
CREATE INDEX idx_user_tenant_status ON app_user(tenant_id, status);
CREATE INDEX idx_user_email_hash    ON app_user(email_hash);

-- ══════════ PERMISSION ══════════
CREATE TABLE permission (
    id        BIGSERIAL PRIMARY KEY,
    code      TEXT NOT NULL UNIQUE,                  -- 'order:order:refund'
    domain    TEXT NOT NULL,
    resource  TEXT NOT NULL,
    action    TEXT NOT NULL,
    is_dangerous BOOLEAN NOT NULL DEFAULT false,     -- cần 4-eyes / step-up
    description  TEXT
);

-- ══════════ ROLE ══════════
CREATE TABLE role (
    id          BIGSERIAL PRIMARY KEY,
    tenant_id   TEXT REFERENCES tenant(id),          -- NULL = role hệ thống
    code        TEXT NOT NULL,                       -- 'ORDER_MANAGER'
    name        TEXT NOT NULL,
    is_system   BOOLEAN NOT NULL DEFAULT false,
    version     BIGINT NOT NULL DEFAULT 1,           -- tăng khi permission đổi
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, code)
);

CREATE TABLE role_permission (
    role_id        BIGINT NOT NULL REFERENCES role(id) ON DELETE CASCADE,
    permission_id  BIGINT NOT NULL REFERENCES permission(id),
    PRIMARY KEY (role_id, permission_id)
);

-- ══════════ ASSIGNMENT (scoped) ══════════
CREATE TABLE user_role_assignment (
    id          BIGSERIAL PRIMARY KEY,
    user_id     TEXT   NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
    role_id     BIGINT NOT NULL REFERENCES role(id),
    scope_type  TEXT   NOT NULL DEFAULT 'TENANT'
                CHECK (scope_type IN ('GLOBAL','TENANT','ORG_UNIT','RESOURCE')),
    scope_id    TEXT,                                -- 'branch:hanoi'
    granted_by  TEXT   NOT NULL,
    granted_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at  TIMESTAMPTZ,                         -- quyền tạm thời (JIT access)
    UNIQUE (user_id, role_id, scope_type, scope_id)
);
CREATE INDEX idx_ura_user ON user_role_assignment(user_id)
    WHERE expires_at IS NULL OR expires_at > now();

-- ══════════ API CLIENT (partner) ══════════
CREATE TABLE api_client (
    id              BIGSERIAL PRIMARY KEY,
    tenant_id       TEXT NOT NULL REFERENCES tenant(id),
    client_id       TEXT NOT NULL UNIQUE,
    name            TEXT NOT NULL,
    cert_thumbprint TEXT,                            -- SHA-256 của client cert
    allowed_scopes  TEXT[] NOT NULL DEFAULT '{}',
    ip_allowlist    INET[] ,
    rate_limit_rps  INT NOT NULL DEFAULT 100,
    status          TEXT NOT NULL DEFAULT 'ACTIVE',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ══════════ REFRESH TOKEN ══════════
CREATE TABLE refresh_token (
    id          BIGSERIAL PRIMARY KEY,
    token_hash  BYTEA NOT NULL UNIQUE,               -- SHA-256, KHÔNG lưu token thô
    family_id   UUID   NOT NULL,
    generation  INT    NOT NULL DEFAULT 1,
    user_id     TEXT   NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
    device_id   TEXT,
    user_agent  TEXT,
    ip_created  INET,
    used_at     TIMESTAMPTZ,                         -- NOT NULL = đã dùng
    revoked_at  TIMESTAMPTZ,
    expires_at  TIMESTAMPTZ NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_rt_family  ON refresh_token(family_id);
CREATE INDEX idx_rt_user    ON refresh_token(user_id) WHERE revoked_at IS NULL;
CREATE INDEX idx_rt_expires ON refresh_token(expires_at);   -- cho job dọn dẹp

-- ══════════ AUDIT LOG (append-only) ══════════
CREATE TABLE audit_log (
    id               BIGSERIAL PRIMARY KEY,
    occurred_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    tenant_id        TEXT,
    actor_sub        TEXT NOT NULL,
    actor_on_behalf  TEXT,                           -- act claim (token exchange)
    actor_client_id  TEXT,
    action           TEXT NOT NULL,
    resource_type    TEXT,
    resource_id      TEXT,
    decision         TEXT NOT NULL CHECK (decision IN ('ALLOW','DENY')),
    reason           TEXT,
    ip               INET,
    user_agent       TEXT,
    trace_id         TEXT,
    payload_hash     BYTEA,                          -- SHA-256 của request body
    prev_hash        BYTEA,                          -- hash chain -> chống sửa đổi
    row_hash         BYTEA NOT NULL
) PARTITION BY RANGE (occurred_at);

CREATE TABLE audit_log_2026_07 PARTITION OF audit_log
    FOR VALUES FROM ('2026-07-01') TO ('2026-08-01');

REVOKE UPDATE, DELETE ON audit_log FROM PUBLIC;      -- append-only

-- ══════════ ROW LEVEL SECURITY ══════════
ALTER TABLE app_user ENABLE ROW LEVEL SECURITY;
ALTER TABLE app_user FORCE  ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON app_user
  USING (tenant_id = current_setting('app.current_tenant', true));
```

## 21.3. Lưu ý thiết kế

| Quyết định | Lý do |
|---|---|
| `token_version BIGINT` trên user | Revocation epoch — cột quan trọng nhất cho bảo mật |
| `email_hash` + `email_encrypted` | GDPR: tìm kiếm bằng hash, hiển thị bằng giải mã có kiểm soát; xoá = xoá key |
| `expires_at` trên assignment | Hỗ trợ **JIT access** (cấp quyền 4 giờ rồi tự thu) |
| `refresh_token.token_hash` | Leak DB không leak được token |
| `audit_log` partition + hash chain | Query nhanh + chống sửa đổi (tamper evidence) |
| `role.version` | Dùng làm cache key → thay đổi role tự động invalidate cache |
| ULID cho id | Sortable theo thời gian, không lộ số lượng như auto-increment |

---

# 22. API Design

## 22.1. Authorization Service API

```yaml
# ═══════════ Decision APIs ═══════════
POST /authz/v1/check
  Request:
    { "subject":  {"id":"u_123","tenantId":"t_acme","roles":["ORDER_MGR"]},
      "action":   "order:refund",
      "resource": {"type":"order","id":"o_789","attrs":{"amount":5000000}},
      "context":  {"ip":"1.2.3.4","time":"2026-07-31T10:00:00Z"} }
  Response 200:
    { "allowed": false,
      "reason":  "amount exceeds role limit",
      "policyId":"payment.refund.limit.v3",
      "ttlSeconds": 10 }

POST /authz/v1/check-batch          # tránh N+1 khi lọc danh sách
  Request:  { "requests": [ ...tối đa 200 item... ] }
  Response: { "results": [ {"id":"req-1","allowed":true}, ... ] }

POST /authz/v1/list-objects         # ReBAC: liệt kê resource user truy cập được
  Request:  { "subject":"user:u_123", "relation":"viewer", "objectType":"document" }
  Response: { "objectIds": ["document:d1","document:d2"], "continuationToken": null }

# ═══════════ Admin APIs ═══════════
GET    /iam/v1/users/{userId}/effective-permissions?scope=tenant
POST   /iam/v1/users/{userId}/roles
       { "roleCode":"ORDER_MANAGER", "scopeType":"ORG_UNIT",
         "scopeId":"branch:hanoi", "expiresAt":"2026-08-01T00:00:00Z" }
DELETE /iam/v1/users/{userId}/roles/{assignmentId}
POST   /iam/v1/users/{userId}/revoke-sessions       # INCR token_version
GET    /iam/v1/roles?tenantId=t_acme
PUT    /iam/v1/roles/{roleId}/permissions
GET    /iam/v1/audit?actor=u_123&from=...&to=...&decision=DENY

# ═══════════ Session APIs (cho end user) ═══════════
GET    /me/v1/sessions              # liệt kê thiết bị đang đăng nhập
DELETE /me/v1/sessions/{sessionId}  # đăng xuất 1 thiết bị
DELETE /me/v1/sessions              # đăng xuất tất cả
```

## 22.2. Quy ước mã lỗi

| HTTP | Khi nào | Body |
|---|---|---|
| **401** | Không có token / token hết hạn / chữ ký sai / bị thu hồi | `WWW-Authenticate: Bearer error="invalid_token"` |
| **401** + `insufficient_user_authentication` | Cần step-up (MFA) | `acr_values="high", max_age="300"` |
| **403** | Có xác thực nhưng thiếu quyền **trên resource đã biết là tồn tại và user được biết** | ProblemDetail, không nêu chi tiết |
| **404** | Thiếu quyền trên resource mà user **không nên biết là nó tồn tại** (cross-tenant, không phải owner) | ProblemDetail |
| **429** | Vượt rate limit | `Retry-After`, `X-RateLimit-*` |
| **503** | PDP/IdP không khả dụng (fail closed) | `Retry-After` |

> **403 vs 404 — nguyên tắc quyết định:** Nếu việc biết resource tồn tại đã là thông tin nhạy cảm → **404**. Nếu user biết resource tồn tại rồi (ví dụ trong danh sách của họ) nhưng thiếu quyền cho hành động cụ thể → **403**.

---

# 23. Caching Strategy

## 23.1. Bản đồ cache

| Dữ liệu | Tầng | TTL | Invalidation | Kích thước ước tính |
|---|---|---|---|---|
| **JWKS** | L1 in-proc | 15 phút | Rate-limited refetch khi gặp `kid` lạ | ~5 KB × 120 services |
| **Introspection result** | L2 Redis | 30s (hoặc = TTL còn lại) | Tự hết hạn | 20k active tokens × 500B = 10 MB |
| **token_version** | L1 Caffeine + L2 Redis | L1: 30s | Redis Pub/Sub | 10M user × 8B = 80 MB |
| **role → permission** | L1 + L2 | L1: 5 phút, L2: 30 phút | Pub/Sub khi role đổi + `role.version` trong key | 500 role × 200 perm × 30B = 3 MB |
| **user → roles** | L1 + L2 | 5 phút | Pub/Sub khi assignment đổi | 1M active × 100B = 100 MB |
| **PDP decision** | L1 | 10s | TTL only | 100k entry × 200B = 20 MB |
| **Exchanged token** | L1 | = token TTL − 10s | TTL only | 50k × 1.5KB = 75 MB |
| **ReBAC check** | L1 | 5s | Zookie/consistency token | 50k × 100B = 5 MB |

## 23.2. Kiến trúc cache nhiều tầng

```
Request
   │
   ├─> L1: Caffeine (in-process, heap)
   │       Hit: ~50 nanosecond, hit rate ~95%
   │       Miss ↓
   ├─> L2: Redis Cluster (network)
   │       Hit: ~0.5-1ms, hit rate ~4.5%
   │       Miss ↓
   └─> L3: PostgreSQL
           ~5-20ms, 0.5% requests

Latency trung bình = 0.95×0.00005ms + 0.045×0.8ms + 0.005×10ms ≈ 0.086ms
```

## 23.3. Quy tắc thiết kế cache key (SỐNG CÒN)

```java
// ❌ SAI NGHIÊM TRỌNG: thiếu tenant -> data leak giữa tenant
String key = "perms:" + roleCode;

// ❌ SAI: thiếu version -> cache stale sau khi đổi role
String key = "perms:" + tenantId + ":" + roleCode;

// ✅ ĐÚNG: đủ tenant + version -> đổi role tự động tạo key mới
String key = "perms:v" + roleVersion + ":" + tenantId + ":" + roleCode;
```

> **Version-based cache key** là kỹ thuật mạnh nhất: khi role thay đổi, `role.version` tăng → key mới → **cache cũ tự nhiên bị bỏ qua**, không cần invalidate tường minh. Key cũ tự hết hạn theo TTL. Đây gọi là **cache versioning / cache busting**.

## 23.4. Chống Cache Stampede

```java
@Component
public class PermissionCache {

    private final AsyncLoadingCache<String, Set<String>> cache = Caffeine.newBuilder()
            .maximumSize(50_000)
            .expireAfterWrite(Duration.ofMinutes(10))
            // refreshAfterWrite: refresh NỀN, request vẫn nhận giá trị cũ -> không block
            .refreshAfterWrite(Duration.ofMinutes(2))
            .executor(Executors.newVirtualThreadPerTaskExecutor())
            .buildAsync(this::loadPermissions);

    // Caffeine tự đảm bảo: nhiều thread cùng miss 1 key -> CHỈ 1 lần load
    // -> chống thundering herd ở tầng L1
}
```

Ở tầng L2 (Redis), dùng **distributed lock** hoặc **probabilistic early expiration**:
```java
// XFetch: refresh sớm ngẫu nhiên trước khi hết hạn -> phân tán tải
boolean shouldRefresh = (System.currentTimeMillis() - lastLoadTime)
        + delta * beta * (-Math.log(ThreadLocalRandom.current().nextDouble()))
        >= ttlMillis;
```

## 23.5. Cảnh báo về cache quyết định authorization

| Nguy hiểm | Giảm thiểu |
|---|---|
| Cache key thiếu attribute → trả quyết định sai | Property-based test: 2 request khác nhau về bất kỳ input nào ảnh hưởng policy phải cho key khác nhau |
| Cache DENY quá lâu → user vừa được cấp quyền vẫn bị chặn | Cache ALLOW 10s, cache DENY 2s (bất đối xứng) |
| Cache ALLOW quá lâu → user vừa mất quyền vẫn làm được | TTL ngắn + không cache quyết định cho hành động nhạy cảm |
| Cache giữa các tenant | Prefix tenant bắt buộc, enforce bằng wrapper class |

```java
/** Không cache quyết định cho hành động nguy hiểm. */
private static final Set<String> NEVER_CACHE = Set.of(
    "payment:refund", "user:impersonate", "tenant:delete", "role:assign");

public AuthzDecision evaluate(AuthzRequest r) {
    if (NEVER_CACHE.contains(r.action())) {
        return evaluateFresh(r);      // luôn hỏi PDP
    }
    return cache.get(DecisionKey.from(r), k -> evaluateFresh(r));
}
```

---

# 24. Consistency khi Role/Permission thay đổi

## 24.1. Bài toán

```
t=0:00  Alice có role ORDER_MANAGER, được cấp access token (exp = 0:15)
t=0:03  Admin thu hồi role của Alice
t=0:03  ❓ Alice còn dùng được quyền cũ tới bao giờ?
```

Nếu không làm gì: **tới 0:15** — 12 phút "cửa sổ nguy hiểm". Với admin bị sa thải, 12 phút là quá dài.

## 24.2. Bảng chiến lược

| Chiến lược | Độ trễ | Chi phí runtime | Độ phức tạp |
|---|---|---|---|
| Chờ token hết hạn | = TTL (15 phút) | 0 | Rất thấp |
| Giảm TTL xuống 1 phút | 1 phút | Tải IdP ×15 | Thấp |
| **Token version + Pub/Sub** | **< 1 giây** | 1 cache lookup | **Trung bình** ✅ |
| Introspection mỗi request | 0 | Tải IdP rất lớn | Thấp |
| Push invalidation qua WebSocket tới service | < 1 giây | Kết nối bền | Cao |

## 24.3. Luồng đầy đủ (khuyến nghị)

```mermaid
sequenceDiagram
    autonumber
    participant A as Admin
    participant IAM as IAM Service
    participant DB as PostgreSQL
    participant R as Redis
    participant K as Kafka
    participant S1 as Service Instance 1
    participant S2 as Service Instance 2

    A->>IAM: DELETE /users/alice/roles/ORDER_MANAGER
    IAM->>DB: BEGIN<br/>DELETE assignment<br/>UPDATE app_user SET token_version = token_version+1<br/>INSERT audit_log<br/>INSERT outbox_event<br/>COMMIT
    Note over DB: Transactional Outbox<br/>-> đảm bảo không mất event
    IAM->>R: SET authz:tokenver:alice = 8 (EX 90d)
    IAM->>R: PUBLISH authz:invalidate "alice"
    R-->>S1: message "alice"
    R-->>S2: message "alice"
    S1->>S1: localCache.invalidate("alice")
    S2->>S2: localCache.invalidate("alice")

    DB->>K: Outbox relay -> topic iam.role.revoked
    K-->>S1: event (cho service cần phản ứng nghiệp vụ)

    Note over S1: Request tiếp theo của Alice:<br/>token.token_version=7 < redis=8 -> 401

    A->>IAM: (tuỳ chọn) force logout
    IAM->>IAM: xoá refresh token + back-channel logout
```

## 24.4. Vì sao cần Transactional Outbox?

```java
@Service
@RequiredArgsConstructor
public class RoleAssignmentService {

    @Transactional
    public void revokeRole(String userId, Long roleId, String actorId) {
        // 1. Thay đổi dữ liệu
        assignmentRepository.deleteByUserIdAndRoleId(userId, roleId);

        // 2. Tăng token version (cùng transaction)
        userRepository.incrementTokenVersion(userId);

        // 3. Audit (cùng transaction)
        auditRepository.save(AuditLog.of(actorId, "role:revoke", userId, "ALLOW"));

        // 4. Outbox event (cùng transaction) — KHÔNG gọi Kafka/Redis ở đây!
        outboxRepository.save(OutboxEvent.of("iam.role.revoked",
                Map.of("userId", userId, "roleId", roleId)));
    }

    // Relay chạy riêng, đọc outbox -> publish Redis + Kafka -> đánh dấu đã gửi
}
```

> **Vì sao không gọi Redis trực tiếp trong transaction?** Nếu gọi Redis thành công rồi transaction **rollback**, ta đã revoke token của user mà quyền vẫn còn trong DB → trạng thái không nhất quán. Ngược lại, nếu commit DB rồi Redis lỗi → quyền đã bị thu hồi trong DB nhưng token vẫn sống → **lỗ hổng bảo mật**. Outbox đảm bảo **at-least-once** với thứ tự đúng.

## 24.5. Bảng độ trễ thực tế đạt được

| Đường lan truyền | Độ trễ |
|---|---|
| DB commit → Redis SET | ~10ms |
| Redis PUBLISH → tất cả instance nhận | ~5–20ms |
| Instance invalidate L1 cache | ~0.01ms |
| **Tổng: quyền bị thu hồi có hiệu lực** | **~30ms** ✅ |
| Nếu Pub/Sub thất bại (fallback TTL L1) | **≤30 giây** ✅ vẫn đạt SLO |

---

# 25. Scalability & Performance Estimation

## 25.1. Giả định đầu vào

```
Registered users            : 10.000.000
DAU                         : 1.000.000
Peak concurrent users       : 150.000
Edge RPS (peak)             : 20.000
Fan-out nội bộ trung bình   : 3×  -> 60.000 RPS nội bộ
Microservices               : 120
Tenants                     : 5.000
Partner clients             : 300 (2.000 RPS)
```

## 25.2. Ước tính tải Authentication

```
LOGIN:
  1.000.000 DAU × 1,5 login/ngày = 1.500.000 login/ngày
  Trung bình  : 1.500.000 / 86.400 ≈ 17 login/s
  Peak (×10)  : ~170 login/s

TOKEN REFRESH:
  Access token TTL = 15 phút
  Phiên trung bình 2 giờ -> 8 lần refresh/phiên
  1.000.000 DAU × 1,2 phiên × 8 = 9.600.000 refresh/ngày
  Trung bình  : ~111 refresh/s
  Peak (×8)   : ~890 refresh/s

INTROSPECTION (không cache):
  = Edge RPS = 20.000/s  ❌ IdP không chịu nổi
INTROSPECTION (cache 30s ở Redis):
  Số token active peak ≈ 150.000
  Mỗi token cần introspect lại mỗi 30s -> 150.000/30 = 5.000/s
  ⚠️ Vẫn cao. Tối ưu: cache theo (token) và phần lớn token idle
  Thực tế đo được: ~300-600/s (vì chỉ token đang active mới cần)

JWT VERIFY (nội bộ):
  60.000 RPS × 1 verify = 60.000 verify/s
```

## 25.3. Chi phí CPU của crypto

```
RSA-2048 verify : ~0,03 ms/op  -> ~33.000 ops/s/core
RSA-2048 sign   : ~1,2 ms/op   -> ~830 ops/s/core
ECDSA P-256 verify: ~0,10 ms/op -> ~10.000 ops/s/core
ECDSA P-256 sign  : ~0,06 ms/op -> ~16.000 ops/s/core

TÍNH TOÁN:
  Verify nội bộ: 60.000 ops/s ÷ 33.000 ops/s/core = 1,8 core
  -> Trải trên 120 services × 4 pod = 480 pod
  -> Mỗi pod: 60.000/480 = 125 verify/s = 0,4% của 1 core
  ✅ KẾT LUẬN: JWT verify KHÔNG PHẢI bottleneck. Hoàn toàn không đáng lo.

  Sign internal token ở Gateway: 20.000 ops/s ÷ 830 ops/s/core = 24 core
  ⚠️ ĐÂY MỚI LÀ BOTTLENECK!
  -> Giải pháp:
     a) Cache internal token theo external token (TTL 55s)
        -> chỉ ký 1 lần/token/55s -> 150.000/55 ≈ 2.700 sign/s -> 3,3 core ✅
     b) Hoặc dùng ES256 để ký (16.000 sign/s/core) -> 1,3 core
     c) Hoặc dùng EdDSA (nhanh nhất)
```

> **Đây là loại phân tích phân biệt Senior với Staff:** nhận ra rằng **sign** đắt hơn **verify** ~40 lần với RSA, và bottleneck nằm ở Gateway chứ không phải service.

## 25.4. Sizing hạ tầng

| Component | Sizing | Lý do |
|---|---|---|
| **Keycloak** | 8 pod × (2 vCPU, 4GB) | Peak 890 refresh/s + 170 login/s; ~150 token req/s/pod an toàn; +50% headroom |
| **Keycloak DB** | Postgres 8 vCPU, 32GB, 2 replica | Chủ yếu read; session lưu ở Infinispan/external cache |
| **API Gateway** | 20 pod × (4 vCPU, 4GB) | 20k RPS ÷ 20 = 1k RPS/pod; ký token là phần nặng nhất |
| **Redis Cluster** | 6 node (3 master + 3 replica), 16GB each | ~10k ops/s cho introspection cache + token_version; dữ liệu ~1GB |
| **OPA sidecar** | 50m CPU, 128MB / pod | In-process, tải rất nhẹ |
| **OpenFGA** (nếu dùng) | 6 pod × (2 vCPU, 4GB) + Postgres riêng | 5k check/s |
| **IAM Service** | 6 pod × (2 vCPU, 2GB) | Admin API, tải thấp |
| **Audit pipeline** | Kafka 6 broker + S3 | ~5M event/ngày |

## 25.5. Ước tính lưu trữ

```
AUDIT LOG:
  Sự kiện ghi log: mọi DENY + mọi hành động nhạy cảm + mọi thay đổi quyền
  ≈ 5.000.000 event/ngày × 800 byte = 4 GB/ngày
  = 1,46 TB/năm  ->  7 năm = 10,2 TB
  Chiến lược: PostgreSQL partition 90 ngày (hot, ~360GB)
              -> S3 Glacier (cold, WORM) cho phần còn lại

REFRESH TOKEN:
  1.000.000 DAU × 1,5 thiết bị = 1.500.000 row × 300 byte = 450 MB
  + rotation: mỗi lần rotate tạo row mới, dọn dẹp sau expires_at
  -> job xoá hàng đêm giữ bảng ~2 GB

USER + ROLE:
  10.000.000 user × 500 byte = 5 GB
  user_role_assignment: 10M × 3 role × 150 byte = 4,5 GB
  -> Tổng IAM DB ≈ 15 GB (rất nhỏ, dễ dàng)
```

## 25.6. Ngân sách latency (p99)

```
Web request end-to-end (p99 mục tiêu: 300ms)
├─ CDN/WAF                        :   5 ms
├─ BFF (session lookup Redis)     :   2 ms
├─ Gateway
│  ├─ introspection (cache hit)   :   1 ms
│  ├─ introspection (cache miss)  :  15 ms  (5% requests)
│  ├─ mint internal JWT (cached)  : 0.1 ms
│  └─ routing + filters           :   1 ms
├─ Network Gateway -> Service     :   1 ms
├─ Service
│  ├─ JWT verify                  : 0.1 ms
│  ├─ tenant + role expansion (L1):0.01 ms
│  ├─ PDP decision (L1 hit)       : 0.05 ms
│  ├─ PDP decision (miss, sidecar):   1 ms  (10% requests)
│  └─ ownership check (DB, đã load): 0 ms
├─ Business logic + DB            : 150 ms
└─ Response
────────────────────────────────────────────
Auth overhead p99                 : ~5 ms   (1,7% tổng)  ✅ đạt NFR
```

## 25.7. Bottleneck & cách gỡ

| # | Bottleneck | Ngưỡng xuất hiện | Cách gỡ |
|---|---|---|---|
| 1 | **Ký internal JWT ở Gateway** | >5k RPS | Cache internal token; ES256/EdDSA; scale ngang gateway |
| 2 | **IdP token endpoint** | >1k token req/s | Tăng access TTL; scale Keycloak; cache introspection |
| 3 | **Redis hot key** (tenant lớn) | Tenant chiếm 15% traffic | Shard key theo `tenant:hash(user)`; client-side cache |
| 4 | **JWKS fetch storm** khi rotate | Rollout 480 pod cùng lúc | Rate-limited JWK source; jitter; stagger rollout |
| 5 | **PDP remote** (nếu không dùng sidecar) | >10k decision/s | Chuyển sang sidecar/embedded |
| 6 | **Audit write** | >10k event/s | Ghi async qua Kafka, không ghi đồng bộ vào DB |
| 7 | **Token quá lớn** | >8KB | Bỏ permission khỏi token, chỉ giữ role |
| 8 | **Keycloak realm quá nhiều** | >500 realm | Dùng 1 realm + Organizations |
| 9 | **DB connection cho RLS `set_config`** | Pool nhỏ | Dùng `SET LOCAL` trong transaction, pool đủ lớn |
| 10 | **ReBAC graph traversal sâu** | Hierarchy >5 tầng | Denormalize; cache; giới hạn độ sâu |

---

# 26. Failure Scenarios

## 26.1. Bảng phân tích sự cố

| # | Sự cố | Ảnh hưởng | Phát hiện | Giảm thiểu | Fail open/closed |
|---|---|---|---|---|---|
| 1 | **IdP (Keycloak) down hoàn toàn** | Không login mới, không refresh; **request đang có token vẫn chạy** | Health check, alert 30s | Multi-AZ, 8 pod, DB replica, access TTL đủ dài (15 phút) để chịu outage ngắn | **Closed** cho login, **degraded-open** cho request có token hợp lệ |
| 2 | **JWKS endpoint không truy cập được** | Không verify được token → toàn hệ thống 401 | Metric `jwt.verify.reason=signature` tăng vọt | `outageTolerant(24h)` — dùng key đã cache; persist JWKS ra đĩa | **Open có kiểm soát** (dùng key cũ, đã ký hợp lệ) |
| 3 | **Redis cluster down** | Mất introspection cache, mất token_version | Redis health, latency | L1 Caffeine vẫn phục vụ 30s; sau đó fallback: gọi thẳng IdP introspect (giảm throughput) | **Closed** nếu không xác định được token_version cho hành động nhạy cảm; **open** cho read thường |
| 4 | **OPA sidecar không load được bundle** | Mọi ABAC decision fail | `readinessProbe bundle=true` | Pod không nhận traffic cho tới khi bundle sẵn sàng; giữ bundle cũ nếu fetch lỗi | **Closed** |
| 5 | **Key rotation sai** (xoá key cũ quá sớm) | Token đang lưu hành bị từ chối hàng loạt | `jwt.verify.outcome=invalid` tăng đột biến | Overlap ≥ 7 ngày; runbook; canary | — |
| 6 | **Clock skew giữa IdP và service** | Token "chưa hợp lệ" hoặc "hết hạn sớm" | Metric `reason=expired` cao bất thường | NTP/chrony bắt buộc; skew 15–30s; alert khi drift >5s | — |
| 7 | **Thundering herd trên JWKS** khi deploy 480 pod | IdP quá tải | Spike request tới `/certs` | Jitter khởi động; rate-limited JWK source; CDN cache JWKS | — |
| 8 | **Cache poisoning quyết định authz** | Trả sai quyết định → data breach | Test property-based; canary diff | Cache key đầy đủ; TTL ngắn; không cache hành động nguy hiểm | — |
| 9 | **Refresh token DB đầy** | Không login được | Disk alert | Job dọn dẹp hàng đêm; partition; TTL | — |
| 10 | **Partner leak client credential** | Truy cập trái phép | Bất thường về IP/pattern | mTLS-bound token (leak secret không đủ); IP allowlist; alert | — |
| 11 | **Lập trình viên quên `@PreAuthorize`** | Endpoint mở toang | Test kiểm kê endpoint trong CI | `.anyRequest().denyAll()`; ArchUnit rule; code review | **Closed** |
| 12 | **Session fixation / hijack** | Account takeover | Bất thường IP/UA trong 1 session | Đổi session id sau login; bind session với IP prefix/UA fingerprint (mềm) | — |
| 13 | **Region failover** | Session/token không nhận ở region kia | Health check | Redis cross-region replication cho token_version; JWKS giống nhau; sticky session tối thiểu | — |
| 14 | **Kafka audit pipeline down** | Mất audit log | Consumer lag alert | Buffer local (disk WAL) + retry; **hành động nhạy cảm phải chặn nếu không audit được** | **Closed** cho hành động phải-audit |

## 26.2. Chi tiết: khi nào được phép "fail open"?

Đây là câu hỏi khó nhất trong thiết kế auth. Nguyên tắc:

```
FAIL CLOSED (mặc định) khi:
  ✓ Hành động ghi (write/delete)
  ✓ Hành động nhạy cảm (tiền, quyền, PII)
  ✓ Không xác định được identity
  ✓ Không xác định được tenant

FAIL OPEN CÓ KIỂM SOÁT (degraded mode) chỉ khi:
  ✓ Token đã được verify chữ ký thành công (identity chắc chắn)
  ✓ Chỉ là read-only
  ✓ Chỉ là kiểm tra bổ sung (token_version) bị lỗi hạ tầng
  ✓ Có alert + có thời hạn (circuit breaker tự đóng lại)
  ✓ Được ghi log rõ ràng để audit sau
```

```java
@Component
@RequiredArgsConstructor
public class ResilientTokenVersionValidator implements OAuth2TokenValidator<Jwt> {

    private final TokenVersionService service;
    private final MeterRegistry meterRegistry;
    // Circuit breaker: nếu Redis lỗi liên tục, chuyển sang degraded mode
    private final CircuitBreaker breaker;

    @Override
    public OAuth2TokenValidatorResult validate(Jwt jwt) {
        try {
            return breaker.executeSupplier(() -> doValidate(jwt));
        } catch (CallNotPermittedException e) {
            // Circuit mở -> Redis đang chết
            String method = jwt.getClaimAsString("http_method");  // set bởi filter
            boolean isRead = "GET".equals(method) || "HEAD".equals(method);

            meterRegistry.counter("authz.degraded_mode",
                    "allowed", String.valueOf(isRead)).increment();

            if (isRead) {
                // Chấp nhận rủi ro có kiểm soát: token đã verify chữ ký,
                // chỉ không kiểm tra được revocation. Chỉ cho READ.
                log.warn("DEGRADED: token_version check skipped for read, sub={}",
                         jwt.getSubject());
                return OAuth2TokenValidatorResult.success();
            }
            // Write -> DENY tuyệt đối
            return OAuth2TokenValidatorResult.failure(new OAuth2Error(
                    "service_unavailable", "Cannot verify token status", null));
        }
    }
}
```

> **Talking point mạnh:** Nói được câu này trong interview sẽ ghi điểm: *"Fail-open không phải là 'yes/no', nó là một quyết định theo từng loại hành động. Tôi fail-open cho read khi identity đã được xác thực chắc chắn bằng chữ ký, và fail-closed tuyệt đối cho mọi write. Và mọi lần degraded phải có metric + alert, vì degraded mode kéo dài chính là lỗ hổng."*

## 26.3. Chaos test bắt buộc

| Test | Kỳ vọng |
|---|---|
| Tắt Keycloak 10 phút | Request có token vẫn chạy; login trả 503 với thông báo rõ ràng |
| Chặn JWKS endpoint | Verify vẫn thành công (dùng key cache) trong 24h |
| Tắt Redis | Read vẫn chạy (degraded), write bị chặn, alert bắn |
| Tắt OPA sidecar | Endpoint dùng ABAC trả 503; endpoint chỉ RBAC vẫn chạy |
| Đẩy clock lệch 120s | Token bị từ chối, alert bắn |
| Deploy policy sai (deny all) | Canary bắt được trong <2 phút, auto-rollback |
| Rotate key mà không overlap | Test này PHẢI fail → chứng minh runbook đúng |

---

# 27. Observability, Audit & Compliance

## 27.1. Metrics cần có (Prometheus)

```
# ══ Authentication ══
auth_login_total{result="success|failure", method="password|social|sso", tenant}
auth_login_duration_seconds{quantile}
auth_mfa_challenge_total{type="totp|webauthn|sms", result}
auth_token_issued_total{grant_type, client_id}
auth_token_refresh_total{result="success|reuse_detected|expired"}

# ══ Token validation ══
auth_jwt_verify_seconds{outcome="success|invalid", reason}
auth_jwt_verify_total{outcome, reason="expired|bad_audience|revoked|signature"}
auth_jwks_refresh_total{result}
auth_jwks_keys_count                          # alert nếu = 0

# ══ Authorization ══
authz_decision_total{action, decision="allow|deny", reason, tenant}
authz_decision_seconds{engine="rbac|opa|fga"}
authz_pdp_cache_total{result="hit|miss"}
authz_degraded_mode_total{allowed}            # alert nếu > 0

# ══ Security events ══
security_cross_tenant_attempt_total{tenant}   # alert ngay khi > 0
security_token_reuse_detected_total           # alert ngay
security_rate_limit_exceeded_total{layer, key_type}
security_impersonation_total{actor, target}
security_privileged_action_total{action, actor}
```

## 27.2. Alert rules quan trọng

```yaml
groups:
- name: security-critical
  rules:
  - alert: CrossTenantAccessAttempt
    expr: increase(security_cross_tenant_attempt_total[5m]) > 0
    labels: { severity: critical, page: true }
    annotations:
      summary: "Phát hiện truy cập cross-tenant — có thể đang bị tấn công"

  - alert: RefreshTokenReuseDetected
    expr: increase(security_token_reuse_detected_total[5m]) > 3
    labels: { severity: critical, page: true }

  - alert: JwtVerificationFailureSpike
    expr: |
      rate(auth_jwt_verify_total{outcome="invalid"}[5m])
        / rate(auth_jwt_verify_total[5m]) > 0.05
    for: 2m
    labels: { severity: critical, page: true }
    annotations:
      summary: "5%+ token bị từ chối — nghi ngờ lỗi key rotation"

  - alert: JwksEmpty
    expr: auth_jwks_keys_count == 0
    labels: { severity: critical, page: true }

  - alert: AuthzDegradedMode
    expr: increase(authz_degraded_mode_total[5m]) > 0
    for: 5m
    labels: { severity: high }

  - alert: LoginFailureRateHigh
    expr: |
      rate(auth_login_total{result="failure"}[5m])
        / rate(auth_login_total[5m]) > 0.3
    for: 5m
    labels: { severity: high }
    annotations:
      summary: "Nghi ngờ credential stuffing"
```

## 27.3. Audit Log — schema & nguyên tắc

```json
{
  "eventId": "evt_01HQZX3K9P8N2M",
  "occurredAt": "2026-07-31T10:23:45.123Z",
  "eventType": "AUTHORIZATION_DECISION",
  "tenantId": "t_acme",

  "actor": {
    "subject": "u_01HQZX3K9P",
    "type": "USER",
    "clientId": "mobile-app",
    "onBehalfOf": null,
    "impersonatedBy": null,
    "roles": ["ORDER_MANAGER"],
    "sessionId": "s_9f2b1c",
    "acr": "high",
    "amr": ["pwd", "hwk"]
  },

  "action": "payment:refund",
  "resource": { "type": "payment", "id": "p_456", "attributes": { "amountBucket": "5M-10M" } },

  "decision": "DENY",
  "reason": "amount exceeds role limit",
  "policyId": "payment.refund.limit.v3",

  "context": {
    "ip": "203.0.113.45",
    "ipCountry": "VN",
    "userAgent": "MyApp/3.2.1 (iOS 18.2)",
    "deviceId": "d_abc123",
    "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
    "spanId": "00f067aa0ba902b7"
  },

  "integrity": {
    "prevHash": "a3f5...",
    "rowHash":  "b7e2..."
  }
}
```

### Nguyên tắc audit

| Nguyên tắc | Chi tiết |
|---|---|
| **Log mọi DENY** | DENY là tín hiệu tấn công quan trọng nhất |
| **Log mọi hành động nhạy cảm** (kể cả ALLOW) | Tiền, quyền, PII, impersonation |
| **KHÔNG log token, password, PII thô** | Log `payloadHash`, không log payload |
| **Append-only + hash chain** | Chống sửa đổi; audit viên verify được |
| **Ghi async qua Kafka** | Không làm chậm request; nhưng hành động phải-audit thì chặn nếu Kafka lỗi |
| **Có `traceId`** | Nối audit với distributed trace |
| **Immutable storage** (S3 Object Lock WORM) | Yêu cầu compliance |
| **Tách quyền đọc audit** | Người bị audit không được xoá/sửa audit của mình |

```java
@Aspect
@Component
@RequiredArgsConstructor
public class AuditAspect {

    private final AuditPublisher publisher;

    @Around("@annotation(auditable)")
    public Object audit(ProceedingJoinPoint pjp, Auditable auditable) throws Throwable {
        AuditEvent.Builder event = AuditEvent.builder()
                .action(auditable.action())
                .actor(SecurityUtils.currentUser())
                .resource(extractResource(pjp, auditable))
                .context(RequestContext.snapshot());
        try {
            Object result = pjp.proceed();
            publisher.publish(event.decision("ALLOW").build());
            return result;
        } catch (AccessDeniedException e) {
            publisher.publish(event.decision("DENY").reason(e.getMessage()).build());
            throw e;
        } catch (Exception e) {
            publisher.publish(event.decision("ERROR").reason(e.getClass().getSimpleName()).build());
            throw e;
        }
    }
}

// Dùng:
@Auditable(action = "payment:refund", resourceType = "payment", resourceIdParam = "paymentId")
public RefundResult refund(String paymentId, Money amount) { ... }
```

## 27.4. Compliance mapping

| Yêu cầu | Điều khoản | Cách đáp ứng |
|---|---|---|
| **GDPR — Right to erasure** | Art. 17 | Xoá `email_encrypted` + huỷ key; giữ `email_hash` + audit (legal basis: legitimate interest) |
| **GDPR — Data minimization** | Art. 5 | Không PII trong JWT; chỉ lưu `sub` |
| **GDPR — Access log** | Art. 30 | Audit log 7 năm |
| **SOC2 — Logical access** | CC6.1 | RBAC + least privilege + access review quý |
| **SOC2 — Access removal** | CC6.2 | Offboarding tự động: INCR token_version + xoá assignment |
| **SOC2 — MFA** | CC6.6 | MFA bắt buộc cho admin |
| **PCI-DSS 8.3** | | MFA cho mọi truy cập vào CDE |
| **PCI-DSS 10** | | Audit trail đầy đủ, WORM |
| **ISO 27001 A.9** | | Access control policy, review, revocation |

### Access Review tự động

```java
@Scheduled(cron = "0 0 1 1 */3 *")   // 01:00 ngày 1 mỗi quý
public void quarterlyAccessReview() {
    List<UserRoleAssignment> privileged = repository.findPrivilegedAssignments();
    Map<String, List<UserRoleAssignment>> byManager = groupByManager(privileged);

    byManager.forEach((managerId, assignments) -> {
        ReviewCampaign campaign = campaignService.create(managerId, assignments,
                Duration.ofDays(14));
        notificationService.sendReviewRequest(managerId, campaign);
    });
    // Sau 14 ngày: assignment không được xác nhận -> TỰ ĐỘNG THU HỒI
}
```

---

# 28. Migration Plan

## 28.1. Điểm xuất phát giả định

```
Hiện trạng:
  - Monolith Spring Boot với session-based auth (JSESSIONID + Spring Session Redis)
  - 15 microservices mới đã tách, dùng "shared secret HS256 JWT" tự chế
  - Không có IdP, user table trong monolith
  - Không có RBAC chuẩn: role là enum trong code
```

## 28.2. Lộ trình 6 giai đoạn (12–18 tháng)

```
Phase 0 — Foundation (tháng 1-2)
├─ Dựng Keycloak HA, cấu hình realm, JWKS, backup DR
├─ Xây platform-security starter library
├─ Thiết lập observability (metrics, audit pipeline)
└─ Không đụng vào production traffic
   ✅ Exit: Keycloak chạy, library có test coverage >90%

Phase 1 — Dual Validation (tháng 3-4)
├─ Service chấp nhận CẢ HAI: JWT cũ (HS256) và JWT mới (RS256 từ Keycloak)
├─ Chưa ai phát token mới -> không rủi ro
└─ Metric: đếm token theo loại
   ✅ Exit: 100% service deploy library mới, vẫn 100% traffic dùng token cũ

Phase 2 — Identity Migration (tháng 5-7)
├─ Import user vào Keycloak (giữ nguyên user id làm 'sub')
├─ Password: KHÔNG migrate hash được -> dùng "just-in-time migration":
│   Keycloak custom UserStorageProvider gọi legacy API để verify lần đầu,
│   verify thành công -> lưu hash mới vào Keycloak -> lần sau không gọi legacy nữa
├─ Bật MFA cho admin trước
└─ Shadow mode: login qua Keycloak nhưng vẫn phát token cũ
   ✅ Exit: 100% user có trong Keycloak, 0 lỗi đăng nhập

Phase 3 — Client Migration (tháng 8-11)
├─ Thứ tự: Admin Portal -> Web -> Mobile -> Partner
│   (Admin trước vì ít user nhất, dễ rollback, và cần bảo mật nhất)
├─ Mỗi client migrate độc lập, canary 5% -> 25% -> 50% -> 100%
├─ Mobile khó nhất: user cũ phải login lại -> cần chiến dịch truyền thông
│   Giảm đau: chấp nhận refresh token cũ 1 lần để đổi sang token mới
└─ Feature flag per client
   ✅ Exit: 100% traffic dùng token Keycloak

Phase 4 — Authorization Modernization (tháng 10-14, song song Phase 3)
├─ Trích xuất role/permission từ code -> DB
├─ Thay if(user.isAdmin()) bằng @PreAuthorize("hasAuthority(...)")
│   Cách làm: shadow mode — chạy CẢ HAI, log khi kết quả khác nhau
├─ Sau 4 tuần không có diff -> bỏ code cũ
├─ Thêm OPA cho các rule ABAC
└─ Thêm tenant_id vào mọi bảng + RLS
   ✅ Exit: 0 authorization logic hard-code

Phase 5 — Hardening & Cleanup (tháng 15-18)
├─ Bật mTLS/SPIFFE cho service-to-service
├─ Bật Token Exchange cho luồng OBO
├─ Xoá HS256 shared secret (rất quan trọng!)
├─ Chuyển sang Phantom Token ở edge
├─ Penetration test + bug bounty
└─ Xoá code legacy
   ✅ Exit: pentest report clean, không còn shared secret
```

## 28.3. Kỹ thuật Shadow Mode cho Authorization (quan trọng nhất)

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class ShadowAuthorizationDecider {

    private final LegacyAuthorizer legacy;
    private final PolicyDecisionPoint newPdp;
    private final MeterRegistry meterRegistry;

    @Value("${migration.authz.mode}")   // LEGACY | SHADOW | NEW
    private String mode;

    public boolean isAllowed(AuthzRequest request) {
        boolean legacyResult = legacy.isAllowed(request);

        if ("LEGACY".equals(mode)) return legacyResult;

        boolean newResult;
        try {
            newResult = newPdp.evaluate(request).allowed();
        } catch (Exception e) {
            meterRegistry.counter("migration.authz.new_error").increment();
            log.error("New PDP error in shadow mode", e);
            return legacyResult;    // shadow không được phép làm hỏng production
        }

        if (legacyResult != newResult) {
            // ĐÂY LÀ DỮ LIỆU VÀNG: mỗi diff là một policy viết sai
            meterRegistry.counter("migration.authz.mismatch",
                    "action", request.action(),
                    "legacy", String.valueOf(legacyResult),
                    "new", String.valueOf(newResult)).increment();
            log.warn("AUTHZ MISMATCH action={} subject={} legacy={} new={}",
                     request.action(), request.subject().id(), legacyResult, newResult);
        }
        return "NEW".equals(mode) ? newResult : legacyResult;
    }
}
```

**Tiêu chí chuyển từ SHADOW → NEW:** mismatch rate < 0,01% trong 4 tuần liên tục, và **mọi** mismatch đã được điều tra và giải thích được.

## 28.4. Rollback plan

| Phase | Rollback | Thời gian |
|---|---|---|
| 1 | Tắt validation token mới (feature flag) | < 1 phút |
| 2 | Chuyển login về legacy (DNS/flag) | < 5 phút |
| 3 | Giảm canary về 0% | < 1 phút |
| 4 | `migration.authz.mode = LEGACY` | < 1 phút (config hot-reload) |
| 5 | Tắt mTLS enforcement (permissive mode) | < 5 phút |

> **Nguyên tắc:** mọi phase phải rollback được trong **< 5 phút bằng config**, không cần redeploy.

---

# 29. Common Mistakes & Anti-patterns

## 29.1. Top 25 sai lầm (kèm hậu quả thực tế)

| # | Sai lầm | Hậu quả | Cách đúng |
|---|---|---|---|
| 1 | **Lưu JWT trong `localStorage`** | XSS = mất token = account takeover | Cookie `HttpOnly` + BFF |
| 2 | **Không validate `aud`** | Token của service A dùng được cho service B | `AudienceValidator` bắt buộc |
| 3 | **Dùng `id_token` làm access token** | Token confusion, bypass scope | Chỉ dùng `access_token` cho API |
| 4 | **Nhồi 200 permission vào JWT** | Token 5KB, vượt header limit, băng thông ×5 | Chỉ role trong token, expand ở service |
| 5 | **HS256 với shared secret cho 120 service** | Mọi service có thể **phát hành** token → 1 service bị hack = toàn bộ sụp | RS256/PS256 + JWKS |
| 6 | **Không whitelist `alg`** | `alg=none`, HS256/RS256 confusion | `.jwsAlgorithms(...)` tường minh |
| 7 | **Tin header `X-User-Id` từ client** | Ai cũng giả mạo được identity | Gateway strip header; chỉ tin token |
| 8 | **Authorization chỉ ở Gateway** | Ai vào được mạng nội bộ = full quyền | Defense in depth, service tự check |
| 9 | **Trả 403 cho resource không thuộc user** | Leak sự tồn tại của resource | Trả 404 |
| 10 | **Access token TTL 24 giờ** | Revocation vô nghĩa; token leak = 24h tấn công | 5–15 phút + refresh |
| 11 | **Refresh token không rotate** | Token bị đánh cắp dùng vĩnh viễn | Rotation + reuse detection |
| 12 | **Blacklist mọi JWT trong Redis** | Redis phình vô hạn, mất luôn lợi ích stateless | Token version (epoch) |
| 13 | **Fail open khi PDP lỗi** | Sự cố hạ tầng = mở toang hệ thống | Fail closed (trừ read có kiểm soát) |
| 14 | **Cache key thiếu `tenant_id`** | Data leak giữa tenant | Test property-based cho cache key |
| 15 | **`@PreAuthorize` trên method private / self-invocation** | Annotation bị bỏ qua âm thầm | Hiểu Spring AOP proxy; test |
| 16 | **`@PostAuthorize` trên method có side effect** | Side effect đã xảy ra rồi mới deny | Chỉ dùng cho read-only |
| 17 | **Không có `.anyRequest().denyAll()`** | Endpoint mới quên khai báo = mở | Deny-by-default + test kiểm kê |
| 18 | **`redirect_uri` có wildcard** | Token exfiltration qua open redirect | Exact match |
| 19 | **Dùng WebView cho OAuth trên mobile** | App đọc được password user | `ASWebAuthSession` / Custom Tabs |
| 20 | **Realm-per-tenant với 5000 tenant** | Keycloak sập | 1 realm + Organizations/attribute |
| 21 | **Log token vào application log** | Token leak qua log aggregation, Splunk, S3 | Log scanner trong CI; masking |
| 22 | **Rate limit login chỉ theo IP** | Credential stuffing từ botnet lọt qua | Theo `(username, IP)` + backoff |
| 23 | **Xoá key cũ khỏi JWKS ngay khi rotate** | Token đang lưu hành bị từ chối hàng loạt | Overlap ≥ TTL + cache TTL |
| 24 | **Không audit DENY** | Mất tín hiệu tấn công quan trọng nhất | Log 100% DENY |
| 25 | **Tự viết OAuth server** | Sẽ có lỗ hổng, không compliance được | Dùng Keycloak / Spring Authorization Server |

## 29.2. Anti-pattern kiến trúc

### ❌ "God Token"
```json
{ "sub":"alice", "aud":"*", "scope":"*", "permissions":[...200 items...], "exp": +86400 }
```
Một token làm mọi thứ, sống 24h. Leak = thảm hoạ.
**✅ Đúng:** token hẹp (`aud` cụ thể, scope tối thiểu, TTL ngắn), token exchange khi cần đi xa.

### ❌ "Auth Service làm mọi thứ"
Mọi service gọi `POST /auth/check` cho **mỗi** request.
→ SPOF, bottleneck, +10ms mỗi hop, và service auth phải biết business logic của 120 service.
**✅ Đúng:** policy tập trung (distribute qua bundle), **enforcement phân tán**.

### ❌ "Chỉ dùng Gateway để bảo vệ"
Coi mạng nội bộ là "trusted".
→ Vi phạm Zero Trust. Một pod bị compromise = toàn bộ.
**✅ Đúng:** mTLS + verify token ở mọi service.

### ❌ "Role là enum trong code"
```java
if (user.getRole() == Role.ADMIN) { ... }
```
→ Thêm role = deploy 120 service.
**✅ Đúng:** role/permission trong DB, code chỉ check permission code.

### ❌ "Copy-paste SecurityConfig"
120 service, 120 bản `SecurityConfig` khác nhau, 40 bản có lỗi.
**✅ Đúng:** starter library duy nhất, service chỉ khai báo config.

---

# 30. Final Recommended Summary

## 30.1. Kiến trúc chốt

```
┌─────────────────────────────────────────────────────────────────────┐
│ AUTHENTICATION                                                       │
│ • Keycloak (self-host, HA 8 pod, 1 realm + Organizations)           │
│ • Authorization Code + PKCE cho MỌI user-facing client              │
│ • Web: BFF pattern, cookie HttpOnly, không token trong browser      │
│ • Mobile: PKCE + DPoP + refresh rotation & reuse detection          │
│ • Admin: WebAuthn bắt buộc + realm/client riêng + IP allowlist      │
│ • Partner: client_credentials + mTLS-bound token (RFC 8705)         │
├─────────────────────────────────────────────────────────────────────┤
│ TOKEN                                                                │
│ • Bên ngoài: opaque/reference token, TTL 15 phút                    │
│ • Bên trong: JWT RS256, TTL 60s, aud cụ thể (Phantom Token)         │
│ • Claim: sub, tenant_id, roles, scope, token_version, acr, auth_time│
│ • KHÔNG chứa permission, KHÔNG chứa PII                             │
│ • JWKS cache 15 phút, outage-tolerant 24h, rotation overlap 30 ngày │
├─────────────────────────────────────────────────────────────────────┤
│ AUTHORIZATION (phân tầng, nối bằng AND)                             │
│ • Tầng 1 Gateway  : token valid + coarse scope + rate limit         │
│ • Tầng 2 Service  : @PreAuthorize permission + tenant check         │
│ • Tầng 3 Domain   : ownership + ABAC (OPA sidecar) + ReBAC (FGA)    │
│ • Tầng 4 Data     : Hibernate filter + PostgreSQL RLS FORCE         │
├─────────────────────────────────────────────────────────────────────┤
│ SERVICE-TO-SERVICE                                                   │
│ • mTLS qua SPIFFE/SPIRE (workload identity, cert 1h)                │
│ • Token Exchange RFC 8693 cho luồng on-behalf-of                    │
│ • Client credentials cho luồng không có user                        │
├─────────────────────────────────────────────────────────────────────┤
│ REVOCATION                                                           │
│ • TTL ngắn (nền tảng)                                               │
│ • token_version per-user + Redis Pub/Sub -> hiệu lực ~30ms          │
│ • Deny-list jti cho token đơn lẻ                                    │
│ • Back-channel logout cho SSO                                       │
├─────────────────────────────────────────────────────────────────────┤
│ VẬN HÀNH                                                             │
│ • Starter library dùng chung (bảo mật đến từ library, không từ docs)│
│ • Policy trong Git, deploy qua OPA bundle có chữ ký                 │
│ • Audit append-only, hash chain, WORM 7 năm                         │
│ • Chaos test bắt buộc mỗi quý                                       │
└─────────────────────────────────────────────────────────────────────┘
```

## 30.2. Bảng "nếu chỉ nhớ 10 điều"

| # | Điều cần nhớ |
|---|---|
| 1 | **AuthN tập trung, AuthZ enforcement phân tán.** |
| 2 | **Deny by default ở mọi tầng.** `.anyRequest().denyAll()`. |
| 3 | **Luôn validate `aud`, `iss`, `exp`, và whitelist `alg`.** |
| 4 | **Không bao giờ để token trong `localStorage`.** Dùng BFF. |
| 5 | **Token chứa role, không chứa permission.** |
| 6 | **TTL ngắn + token_version = revocation thực tế.** |
| 7 | **404 thay vì 403** khi không nên tiết lộ sự tồn tại. |
| 8 | **mTLS = workload identity, JWT = user identity.** Cần cả hai. |
| 9 | **Fail closed** cho write, degraded-open có kiểm soát cho read. |
| 10 | **Bảo mật nhất quán đến từ shared library, không từ tài liệu.** |

---

# 31. Interview-Style Answer (45–60 phút)

> Đây là kịch bản trình bày. Con số trong ngoặc là phút tích luỹ.

## Phút 0–5 — Làm rõ yêu cầu

*"Trước khi thiết kế, cho em hỏi vài câu để chốt phạm vi:*
1. *Quy mô: bao nhiêu DAU, peak RPS, bao nhiêu services?*
2. *Có bao nhiêu tenant, và mô hình isolation yêu cầu ở mức nào?*
3. *Yêu cầu revocation: khi thu hồi quyền, bao lâu thì phải có hiệu lực?*
4. *Mô hình chia sẻ tài nguyên: chỉ theo role, hay có sharing kiểu Google Drive?*
5. *Có ràng buộc compliance nào — PCI, GDPR, data residency?*

*Em sẽ giả định: 1 triệu DAU, 20k RPS ở edge, 120 services, 5000 tenant, revocation ≤30 giây cho admin, có sharing, GDPR + SOC2, self-host vì data residency.*

*Hai câu quan trọng nhất là câu 3 và 4 — câu 3 quyết định em chọn JWT hay opaque token, câu 4 quyết định có cần ReBAC hay RBAC là đủ."*

## Phút 5–10 — Phân biệt AuthN/AuthZ và khung tư duy

*"Điều đầu tiên em muốn tách bạch: authentication và authorization có tính chất vận hành ngược nhau.*

*Authentication xảy ra một lần, kết quả là identity, và nên **tập trung tuyệt đối** — một IdP duy nhất, không service nào tự xử lý password.*

*Authorization xảy ra mỗi request, kết quả là quyết định, và **enforcement phải phân tán** — vì chỉ service sở hữu dữ liệu mới biết đủ context. Policy thì có thể tập trung, nhưng enforcement thì không.*

*Từ đó em thiết kế authorization theo 4 tầng, nối bằng AND: Gateway (thô) → Service (permission) → Domain (ownership, ABAC) → Data (row-level). Tầng 4 tồn tại để cứu khi lập trình viên quên tầng 3."*

## Phút 10–18 — Kiến trúc tổng thể & lựa chọn token

*"Em vẽ kiến trúc..."* [vẽ diagram mục 7.1]

*"Quyết định lớn nhất là **token pattern**. Em đánh giá 3 lựa chọn:*

- *JWT thuần: nhanh, stateless, nhưng revocation gần như bất khả thi và client đọc được claim.*
- *Opaque + introspection: revoke tức thì, nhưng mỗi request phải gọi IdP — với 60k RPS nội bộ, IdP sẽ là bottleneck cứng và là SPOF.*
- ***Phantom Token***: *opaque ra ngoài, JWT vào trong. Gateway introspect với cache 30 giây rồi phát internal JWT TTL 60 giây.*

*Em chọn Phantom Token. Cụ thể: cache introspection 30s giảm 99.6% tải IdP (từ 20.000 xuống ~70 RPS) mà vẫn đạt SLO revocation 30 giây. Internal JWT TTL 60 giây nên nếu leak thì gần như vô dụng."*

## Phút 18–26 — Luồng đăng nhập từng client

*"Mỗi loại client có mô hình rủi ro khác nhau nên luồng khác nhau:*

***Web***: *BFF pattern. Lý do: trong browser, mọi nơi lưu token đều có thể bị XSS đọc. Cách duy nhất an toàn là không để token trong browser — BFF giữ token, browser chỉ có cookie HttpOnly + SameSite. Kèm CSRF double-submit vì đã quay lại dùng cookie.*

***Mobile***: *Authorization Code + PKCE, bắt buộc dùng system browser chứ không WebView — WebView cho phép app đọc password user nhập. Refresh token rotation với reuse detection: nếu token cũ bị dùng lại thì thu hồi cả family, vì đó là dấu hiệu token bị đánh cắp. Thêm DPoP để bind token với khoá trong Secure Enclave — attacker copy token cũng vô dụng.*

***Admin***: *WebAuthn bắt buộc, không SMS OTP vì SIM swap. Session 15 phút. Step-up authentication cho hành động phá huỷ — em check `acr` và `auth_time`, chứ không phải `iat`, vì refresh token làm mới `iat` nhưng không làm mới `auth_time`.*

***Partner***: *client_credentials + mTLS-bound token. Không dùng static API key vì key tĩnh sống mãi, leak trong log là thảm hoạ vĩnh viễn. Với mTLS-bound token, leak token vẫn vô dụng nếu không có private key.*

***Service-to-service***: *đây là phần em muốn nhấn mạnh nhất..."*

## Phút 26–33 — Service-to-service & Confused Deputy

*"Vấn đề kinh điển là **Confused Deputy**: user không có quyền refund, nhưng Order Service có quyền gọi Payment Service. Nếu Payment chỉ kiểm tra 'Order Service được phép', thì user vừa bypass được authorization.*

*Giải pháp: **OAuth2 Token Exchange, RFC 8693**. Order Service đổi token của user lấy token mới với `aud=payment-service`, scope bị thu hẹp còn `payment.refund`, `sub` vẫn là user gốc, và thêm claim `act` ghi 'order-service'. Payment Service kiểm tra quyền của **user**, không phải của service, và audit ghi được 'alice, thông qua order-service, đã refund'.*

*Song song đó, em dùng **mTLS với SPIFFE/SPIRE** cho workload identity. Điểm quan trọng: JWT trả lời 'user là ai', mTLS trả lời 'workload nào đang gọi'. Hai lớp khác nhau, bổ sung cho nhau. JWT một mình không chống được lateral movement vì token có thể copy; mTLS với cert TTL 1 giờ, không chạm đĩa, thì chống được.*

*Trade-off của token exchange là thêm round-trip. Em cache theo `(jti gốc, audience, scope)` với TTL bằng token TTL trừ 10 giây — hit rate thực tế trên 95%."*

## Phút 33–40 — Authorization model & Policy engine

*"Em dùng mô hình lai:*
- ***Tenant check*** *— rẻ nhất, chạy trước, loại bỏ 99% tấn công.*
- ***RBAC*** *— giải quyết ~70% nhu cầu, cache tốt.*
- ***Ownership*** *— object-level.*
- ***ABAC qua OPA sidecar*** *— cho rule động như hạn mức refund theo role, chặn giao dịch lớn ngoài giờ.*
- ***ReBAC qua OpenFGA*** *— chỉ khi domain thực sự có sharing graph.*

*Điểm em muốn nhấn: **token chứa role, không chứa permission**. Lý do rất cụ thể: 200 permission là thêm 4KB vào token, với 60k RPS nội bộ là 300 MB/s băng thông chỉ để chở token, và có thể vượt header limit 8KB. Thay vào đó service expand role→permission từ cache 3 tầng, latency khoảng 0.001ms khi hit L1.*

*Lợi ích phụ rất lớn: đổi permission của một role có hiệu lực trong 5 phút mà **user không cần login lại**.*

*Về policy engine, em chọn OPA sidecar chứ không phải PDP tập trung. PDP tập trung là SPOF và thêm 2–5ms network mỗi decision. Sidecar chạy trên localhost, p99 dưới 1ms. Policy được deploy qua bundle có chữ ký, nên đổi policy không cần deploy service."*

## Phút 40–48 — Revocation, scale, failure

*"**Revocation**: em không blacklist token — với 10 triệu user, blacklist phình vô hạn và mất luôn lợi ích stateless. Em dùng **token_version**: mỗi user có một counter. Cần thu hồi thì INCR. Token mang `token_version=7`, hệ thống hiện tại là 8 → reject. Chỉ 8 byte mỗi user, tổng 80MB cho 10 triệu user.*

*Để tránh gọi Redis mỗi request, em cache in-process 30 giây và invalidate qua Redis Pub/Sub. Độ trễ thực tế khi thu hồi là khoảng 30 mili giây; nếu Pub/Sub chết thì fallback về TTL 30 giây — vẫn đạt SLO.*

*Ghi chú quan trọng: việc INCR phải nằm trong cùng transaction với việc xoá role, thông qua **transactional outbox**. Nếu gọi Redis trực tiếp trong transaction rồi rollback, ta có trạng thái không nhất quán.*

***Scale**: em tính thử. JWT verify RSA-2048 khoảng 0.03ms, tức 33.000 ops/s mỗi core. 60k RPS nội bộ chỉ tốn 1.8 core trải trên 480 pod — hoàn toàn không phải bottleneck.*

*Nhưng **ký** thì khác: RSA sign chậm gấp 40 lần verify. Gateway ký 20.000 token/s sẽ cần 24 core. Đó mới là bottleneck thật. Em giải quyết bằng cache internal token theo external token với TTL 55 giây → chỉ còn khoảng 2.700 sign/s → 3.3 core.*

*Nhân tiện, đây là lý do em chọn RS256 chứ không ES256: trong hệ thống này, một lần ký ứng với hàng chục nghìn lần verify, mà RSA verify nhanh còn ECDSA thì ngược lại.*

***Failure**: câu hỏi khó nhất là fail open hay fail closed. Câu trả lời của em là: tuỳ loại hành động. Nếu Redis chết và không kiểm tra được token_version, em vẫn cho phép **read** — vì chữ ký token đã verify thành công nên identity là chắc chắn, chỉ là không biết token có bị revoke chưa. Nhưng **write thì deny tuyệt đối**. Và mọi lần vào degraded mode đều có metric và alert, vì degraded mode kéo dài chính là lỗ hổng."*

## Phút 48–55 — Migration & vận hành

*"Nếu đây là hệ thống đang chạy, em migrate theo 6 phase trong 12–18 tháng, mỗi phase rollback được dưới 5 phút bằng config.*

*Kỹ thuật quan trọng nhất là **shadow mode cho authorization**: chạy song song logic cũ và mới, log mọi lần kết quả khác nhau, nhưng vẫn dùng kết quả cũ. Mỗi diff là một policy viết sai. Chỉ chuyển sang mới khi mismatch rate dưới 0.01% trong 4 tuần và mọi diff đã được giải thích.*

*Về mặt tổ chức, điều em coi trọng nhất: **bảo mật nhất quán đến từ shared library, không đến từ tài liệu**. Em xây một starter library, service mới chỉ cần thêm dependency và 2 dòng config. Nếu để mỗi team tự viết SecurityConfig, với 120 service bạn sẽ có 120 biến thể và ít nhất 40 cái có lỗ hổng."*

## Phút 55–60 — Trade-off & những gì em sẽ làm khác

*"Tóm lại, những đánh đổi chính:*

| Em chọn | Đánh đổi chấp nhận |
|---|---|
| Phantom token | Gateway phức tạp hơn, trở thành component critical |
| OPA sidecar | Tốn ~50m CPU × 480 pod ≈ 24 core cho toàn cụm |
| token_version | Revocation trễ tối đa 30s thay vì tức thì |
| Self-host Keycloak | Gánh nặng vận hành, cần on-call |
| Token chứa role không chứa permission | Thêm một lookup cache ở service |

*Nếu quy mô nhỏ hơn — dưới 20 services, dưới 100k user — em sẽ **không** làm phức tạp thế này. Em sẽ dùng JWT thuần với TTL 5 phút, RBAC trong Spring Security, bỏ OPA, bỏ SPIFFE. Over-engineering authorization là cách nhanh nhất để làm chậm cả team mà không tăng bảo mật thật.*

*Ngược lại, nếu có yêu cầu compliance khắt khe hơn — ví dụ PCI-DSS cho môi trường CDE — em sẽ thêm HSM cho signing key, network segmentation cứng, và bắt buộc mTLS ở mọi hop."*

---

# 32. Common Follow-up Questions + Câu trả lời mẫu

### Q1. "Tại sao không dùng session thay vì JWT cho toàn bộ?"

*"Session tốt hơn JWT ở khả năng thu hồi tức thì, và với monolith em sẽ chọn session. Nhưng với 120 services và 60k RPS nội bộ, mỗi service phải lookup session store cho mỗi request — session store trở thành SPOF và bottleneck, và cộng thêm 1–2ms vào mỗi hop trong chuỗi fan-out.*

*Thực ra em dùng **cả hai**: session ở tầng browser (BFF giữ session), JWT ở tầng nội bộ. Đó chính là ý tưởng Phantom Token — lấy điểm mạnh của cả hai."*

### Q2. "Nếu token bị đánh cắp thì sao?"

*"Em có 4 lớp phòng thủ:*
1. ***Ngăn đánh cắp***: *token không nằm trong browser (BFF + cookie HttpOnly), CSP nghiêm ngặt, không log token.*
2. ***Giới hạn thời gian***: *access token 15 phút bên ngoài, 60 giây bên trong.*
3. ***Bind token với thiết bị***: *DPoP cho mobile, mTLS-bound cho partner — attacker có token nhưng không có private key thì không dùng được.*
4. ***Phát hiện & thu hồi***: *refresh token reuse detection, bất thường IP/device, và token_version cho phép giết mọi token của user trong ~30ms.*

*Điều em muốn nhấn: không có biện pháp nào đủ một mình. Bind token là mạnh nhất nhưng không phải mọi client hỗ trợ, nên phải xếp lớp."*

### Q3. "Làm sao xử lý JWT quá lớn?"

*"Có bốn cách, xếp theo thứ tự em áp dụng:*
1. ***Bỏ permission ra khỏi token***, *chỉ giữ role — thường giảm 70–80% kích thước.*
2. ***Dùng ES256 thay RS256*** *— chữ ký 64 byte thay vì 344 byte.*
3. ***Rút gọn tên claim*** *— nhưng cái này em ít làm vì hại khả năng debug.*
4. ***Chuyển hẳn sang reference token*** *— token 32 byte, tra cứu ở gateway.*

*Ngưỡng cần chú ý: `server.max-http-request-header-size` mặc định 8KB ở Tomcat, và nhiều load balancer giới hạn 8–16KB. Vượt qua là 431 hoặc 400, rất khó debug vì lỗi xảy ra trước khi vào application."*

### Q4. "OPA có phải là single point of failure không?"

*"Không, nếu triển khai đúng. Em chạy OPA **sidecar trong cùng pod**, bind vào 127.0.0.1. Nó chia sẻ vòng đời với app container — nếu OPA chết thì pod đó không healthy và bị rút khỏi load balancer. Không có 'OPA cluster' để mà chết.*

*Policy được phân phối qua bundle server, nhưng bundle server chết cũng không sao: OPA giữ bundle đã load trong memory và tiếp tục chạy, chỉ là không nhận policy mới.*

*Điều em phải cẩn thận là `readinessProbe` với `?bundle=true` — không có nó, pod mới khởi động sẽ deny mọi request trong vài giây đầu."*

### Q5. "Xử lý thế nào khi user thuộc nhiều tenant?"

*"Ba cách, tuỳ UX mong muốn:*
1. ***Token per tenant***: *user chọn tenant lúc đăng nhập, token chỉ có một `tenant_id`. Chuyển tenant = lấy token mới (dùng `tenant` như một scope, hoặc token exchange). Đây là cách em ưu tiên vì **isolation rõ ràng nhất** — không bao giờ có token 'đa tenant' để mà nhầm.*
2. ***Token đa tenant***: *claim `tenants: ["a","b"]` + header `X-Active-Tenant`. Nhanh hơn nhưng nguy hiểm: mọi chỗ đều phải kiểm tra active tenant nằm trong danh sách, quên một chỗ là leak.*
3. ***Identity riêng biệt***: *mỗi tenant một tài khoản. Đơn giản nhất, UX tệ nhất.*

*Em chọn cách 1 và làm chuyển tenant mượt bằng token exchange — user click chuyển, frontend gọi exchange, mất khoảng 50ms."*

### Q6. "Làm sao test authorization một cách toàn diện?"

*"Bốn tầng test:*
1. ***Unit***: *`@WithMockJwtUser` cho từng permission — nhanh, nhiều.*
2. ***Integration***: *test kiểm kê endpoint — với mọi endpoint đã đăng ký, gọi không token phải 401; endpoint public phải nằm trong allowlist đã được security review.*
3. ***Cross-tenant matrix***: *parameterized test chạy trên **mọi** endpoint GET, với token tenant A và resource của tenant B, khẳng định 404. Test này đã bắt được lỗi thật trong kinh nghiệm của em.*
4. ***Policy test***: *OPA có framework test riêng (`opa test`), viết test cho từng rule Rego, đo coverage.*

*Cộng thêm ArchUnit rule: mọi method public trong `@RestController` phải có annotation authorization hoặc nằm trong danh sách miễn trừ."*

### Q7. "Latency của authorization là bao nhiêu, và nó có ảnh hưởng SLA không?"

*"Với thiết kế này, overhead auth ở p99 khoảng 5ms trên tổng 300ms — tức 1.7%. Phân rã: JWT verify 0.1ms, role expansion từ L1 cache 0.01ms, PDP decision 0.05ms khi cache hit và 1ms khi miss.*

*Phần đắt nhất thực ra ở **edge**: introspection cache miss mất khoảng 15ms, nhưng chỉ xảy ra với ~5% request.*

*Điều em muốn nhấn: nếu authorization của bạn tốn 50ms, gần như chắc chắn bạn đang gọi PDP qua network hoặc query DB mỗi request. Cả hai đều sửa được bằng cache và sidecar."*

### Q8. "Nếu Keycloak sập hoàn toàn trong 1 giờ thì sao?"

*"Phân tách rõ **control plane** và **data plane**:*

***Vẫn hoạt động***: *mọi request có access token còn hạn (tối đa 15 phút), vì service verify offline bằng JWKS đã cache. Với JWKS `outageTolerant(24h)`, ngay cả không fetch được key mới vẫn verify được.*

***Không hoạt động***: *đăng nhập mới, refresh token, token exchange.*

***Diễn biến thực tế***: *15 phút đầu phần lớn user không nhận ra. Sau đó user bắt đầu bị đá ra dần khi token hết hạn.*

***Giảm thiểu***: *Keycloak multi-AZ 8 pod, DB replica với auto-failover, và quan trọng nhất là **read-only mode**: nếu DB chết nhưng Keycloak còn sống, nó vẫn có thể verify token đang có trong cache Infinispan.*

***Nếu cần 99.99% thật sự***: *deploy Keycloak active-active 2 region với DB replication, hoặc chấp nhận rằng login là 'degraded' còn API thì không."*

### Q9. "RBAC hay ABAC? Chọn cái nào?"

*"Câu hỏi này thường là bẫy — câu trả lời đúng là **cả hai**, nhưng theo thứ tự.*

*RBAC là nền tảng vì nó **audit được**: bạn trả lời được câu hỏi 'ai có quyền X' bằng một query. ABAC rất linh hoạt nhưng câu hỏi đó trở thành bài toán khó — bạn phải mô phỏng mọi tổ hợp attribute.*

*Nên em dùng RBAC làm cổng chính, ABAC làm điều kiện bổ sung. Cụ thể: `@PreAuthorize("hasAuthority('payment:refund')")` là RBAC — trả lời 'user này có được refund không'. Rồi trong method, PDP đánh giá ABAC — 'refund **số tiền này**, **vào giờ này**, **từ nước này** có được không'.*

*Về mặt tổ chức: RBAC do IAM team quản lý, ABAC policy do domain team viết và review. Tách được trách nhiệm."*

### Q10. "Làm sao debug khi user báo 'tôi bị 403 mà không hiểu tại sao'?"

*"Đây là vấn đề vận hành thật sự của authorization phức tạp, và phải thiết kế từ đầu:*

1. ***Mọi response 403 chứa `traceId`.***
2. ***Mọi DENY được ghi audit*** *với `reason` và `policyId` cụ thể — nhưng reason chỉ ở log, không ở response.*
3. ***Endpoint `/authz/v1/explain`*** *chỉ dành cho support role: đưa vào cùng input, trả về **đường đi quyết định** đầy đủ — permission nào thiếu, rule nào deny. OPA hỗ trợ điều này qua decision log và `--explain`.*
4. ***UI hiển thị*** *'Bạn không có quyền X. Mã tham chiếu: abc123' — user báo mã đó cho support.*

*Nguyên tắc: **verbose in logs, terse in responses**. Chi tiết trong response giúp attacker map quyền hệ thống."*

### Q11. "Multi-region thì token và session xử lý ra sao?"

*"JWT verify hoạt động ở mọi region vì JWKS giống nhau — đây là lợi thế lớn của token tự chứa.*

*Vấn đề nằm ở **state**:*
- *`token_version` trong Redis: cần **cross-region replication**. Em chấp nhận eventual consistency — replication lag khoảng 100–500ms, trong ngữ cảnh SLO 30 giây là không đáng kể.*
- *BFF session: dùng sticky routing theo region, hoặc Redis active-active (CRDT).*
- *Refresh token: lưu trong DB có replication, nhưng **rotation phải xử lý cẩn thận** — nếu user refresh ở region A rồi ngay lập tức refresh ở region B trước khi replicate, sẽ bị nhầm là reuse. Giải pháp: grace window 10 giây cho generation liền kề, hoặc pin refresh về home region.*

*Đây là chi tiết dễ bỏ sót và gây incident thật."*

### Q12. "Impersonation (support đăng nhập hộ user) thiết kế thế nào?"

*"Em dùng token exchange với `act` claim, không bao giờ cấp lại credential của user:*

```
Token của support sau khi impersonate:
{
  "sub": "u_customer_123",           // hành động DƯỚI danh nghĩa customer
  "act": { "sub": "u_support_456" }, // nhưng actor thật là support
  "scope": "order.read profile.read", // BỊ THU HẸP — không có write
  "exp": +900,                        // tối đa 15 phút
  "impersonation_ticket": "tkt_789"
}
```

*Kiểm soát bắt buộc:*
- *Cần **consent của user** (hoặc lý do nghiệp vụ + ticket ID được duyệt).*
- *Scope bị **downscope nghiêm ngặt** — không bao giờ cho phép hành động tài chính khi impersonate.*
- *TTL tối đa 15 phút, không refresh.*
- ***Banner hiển thị** trong UI: 'Bạn đang xem dưới danh nghĩa X'.*
- *Audit ghi cả `sub` và `act`; alert nếu tần suất bất thường.*
- *User nhận email thông báo sau khi phiên kết thúc.*

*Điểm quan trọng: `act` claim là chuẩn RFC 8693, nên audit trail có ngữ nghĩa rõ ràng thay vì tự chế."*

### Q13. "Nếu team em nhỏ, chỉ 5 người, có nên làm hết những cái này không?"

*"Không, và em nghĩ đây là câu hỏi quan trọng nhất.*

*Với team 5 người và dưới 20 services, em sẽ làm:*
- *Keycloak managed (hoặc Auth0) thay vì self-host — tiết kiệm 1 người on-call.*
- *JWT thuần với TTL 5 phút thay vì Phantom Token.*
- *RBAC trong Spring Security, **bỏ OPA hoàn toàn**.*
- *Ownership check viết tay trong service.*
- *Bỏ SPIFFE, dùng network policy của K8s.*
- *Nhưng **vẫn giữ**: deny-by-default, validate `aud`, BFF cho web, RLS cho tenant, audit DENY.*

*Danh sách 'vẫn giữ' là những thứ **rẻ mà hiệu quả cao**. Còn OPA, SPIFFE, ReBAC là những thứ **đắt về vận hành**, chỉ nên thêm khi có nhu cầu cụ thể chứng minh được.*

*Over-engineering authorization là cách nhanh nhất để làm chậm cả team mà không tăng bảo mật thật."*

### Q14. "Đo lường thế nào để biết hệ thống auth đang khoẻ?"

*"Em theo dõi 5 nhóm chỉ số:*

| Nhóm | Chỉ số | Ngưỡng |
|---|---|---|
| **Correctness** | Tỷ lệ `jwt_verify` invalid | < 1% |
| **Latency** | p99 `authz_decision_seconds` | < 3ms |
| **Availability** | IdP uptime, JWKS reachable | 99.99% |
| **Security signal** | Cross-tenant attempt, token reuse | = 0 |
| **Operational** | Số degraded-mode event, mismatch rate khi migrate | = 0 |

*Nhưng chỉ số em coi trọng nhất lại không phải metric runtime: đó là ***thời gian để thêm một endpoint mới có authorization đúng***. Nếu con số đó là 'một annotation, 2 phút' thì hệ thống khoẻ. Nếu là 'đọc 3 trang wiki rồi copy config từ service khác' thì sớm muộn cũng có lỗ hổng."*

---

## Phụ lục A — Checklist Production Readiness

```
□ Deny-by-default (.anyRequest().denyAll()) ở mọi service
□ Whitelist thuật toán JWT (RS256/PS256)
□ Validate iss, aud, exp, nbf, typ, tenant_id, token_version
□ Clock skew ≤ 30s + NTP bắt buộc
□ JWKS cache + outage tolerant + rate-limited refresh
□ Key rotation runbook + overlap ≥ 30 ngày + đã diễn tập
□ Access token TTL ≤ 15 phút (external), ≤ 120s (internal)
□ Refresh token rotation + reuse detection
□ Cookie HttpOnly + Secure + SameSite (web)
□ CSP không unsafe-inline + HSTS preload
□ PKCE bắt buộc mọi client
□ redirect_uri exact match, không wildcard
□ Rate limit: IP + (username,IP) + client_id + tenant
□ Cross-tenant test chạy trên mọi endpoint trong CI
□ Endpoint inventory test (không endpoint nào vô tình public)
□ Fail-closed cho write; degraded-open có alert cho read
□ PostgreSQL RLS FORCE trên mọi bảng có tenant_id
□ Audit append-only + hash chain + WORM 7 năm
□ Alert: cross-tenant, token reuse, verify failure spike, degraded mode
□ Chaos test: tắt IdP / Redis / OPA / JWKS
□ Secret trong Vault, gitleaks trong CI
□ Pentest + bug bounty trước khi GA
□ Runbook: key compromise, IdP outage, mass revocation
□ Access review tự động hàng quý
```

## Phụ lục B — Bảng tra cứu nhanh RFC

| RFC | Tên | Dùng ở đâu trong thiết kế |
|---|---|---|
| RFC 6749 | OAuth 2.0 Framework | Nền tảng |
| RFC 6750 | Bearer Token Usage | Header `Authorization` |
| RFC 7519 | JWT | Định dạng token |
| RFC 7517 | JWK | JWKS |
| RFC 7636 | PKCE | Web, mobile, admin |
| RFC 7662 | Token Introspection | Gateway (opaque token) |
| RFC 8414 | Authorization Server Metadata | Discovery |
| RFC 8628 | Device Authorization Grant | (dự phòng cho CLI/TV) |
| RFC 8693 | **Token Exchange** | Service-to-service OBO |
| RFC 8705 | **mTLS Client Auth & Bound Tokens** | Partner API |
| RFC 9068 | JWT Profile for Access Tokens | `typ: at+jwt` |
| RFC 9449 | **DPoP** | Mobile |
| RFC 9457 | Problem Details | Định dạng lỗi |
| RFC 9470 | OAuth Step-up Challenge | Admin step-up |
| OIDC Core 1.0 | OpenID Connect | Authentication |
| OIDC Back-Channel Logout 1.0 | | Global logout |
| OAuth 2.0 Security BCP | draft-ietf-oauth-security-topics | Toàn bộ hardening |

---

*Tài liệu này mô tả một kiến trúc tham chiếu. Mọi con số ước lượng cần được kiểm chứng bằng load test trên hạ tầng thực tế của bạn, và mọi quyết định kiến trúc cần được điều chỉnh theo quy mô, năng lực vận hành, và yêu cầu compliance cụ thể.*
