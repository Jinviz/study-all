# 인증/인가 아키텍처 핵심 포인트

리서치 기준일: 2026-04-05

## 1. 먼저 세 가지를 분리해야 한다

Next.js 공식 문서도 인증 흐름을 `authentication`, `session management`, `authorization` 세 단계로 나눈다.

- authentication: 사용자가 누구인지 확인
- session management: 그 확인 결과를 여러 요청에 걸쳐 유지
- authorization: 어떤 route, data, action에 접근 가능한지 결정

실무 해석:

- 로그인 구현과 권한 설계를 한 덩어리로 다루면 경계가 흐려진다.
- auth 아키텍처 리뷰는 "누가 로그인했는가"보다 "어디서 세션을 확인하고 어디서 권한을 판단하는가"를 먼저 봐야 한다.

## 2. 세션 전략은 cookie-backed JWT와 database session으로 나눠 본다

Auth.js 공식 문서는 session 전략을 JWT session과 database session 두 가지로 나눈다.

### JWT session

- 기본값으로 쓰기 쉽고 데이터베이스가 없어도 된다.
- `HttpOnly` cookie에 저장하고, 서버 비밀키로 보호할 수 있다.
- 서버 roundtrip 없이 빠르게 optimistic check를 하기 좋다.

단점:

- 만료 전 강제 폐기가 어렵다.
- payload가 매 요청마다 전송된다.
- 동시 로그인 제한, 전체 로그아웃, 강제 세션 무효화는 별도 장치가 필요하다.

### Database session

- cookie에는 opaque session ID만 두고 실제 상태는 서버가 소유한다.
- 강제 로그아웃, 동시 기기 제한, 마지막 활동 기록 같은 운영 기능에 유리하다.
- secure authorization check와 감사를 붙이기 쉽다.

단점:

- DB 조회 비용이 든다.
- edge/runtime 호환성이 라이브러리마다 다를 수 있다.

판단 기준:

- 내부 SaaS, admin, B2B처럼 revoke, audit, device management가 중요하면 database session 쪽이 맞다.
- content/product app처럼 빠른 배포와 단순한 운영이 우선이고, 세션 폐기 요구가 약하면 JWT cookie session이 실용적이다.
- 실제로는 `optimistic cookie check + secure DB validation` 조합이 가장 무난하다.

## 3. bearer token은 "소지자 권한"이라 저장 위치를 보수적으로 잡아야 한다

RFC 6750은 bearer token을 "소지한 누구나 쓸 수 있는 토큰"으로 정의하고, 저장과 전송 모두에서 유출 방지가 필요하다고 명시한다. TLS도 필수다.

실무 해석:

- access token은 짧게, refresh/session token은 더 엄격하게 다룬다.
- 브라우저 앱의 기본값은 `Authorization` header에 장기 토큰을 JS로 붙이는 구조보다 `HttpOnly` cookie 기반 세션이 안전하다.
- 브라우저 JavaScript가 읽을 필요가 없는 토큰은 cookie에 두고, 클라이언트 저장소에는 두지 않는 편이 맞다.

권장:

- access token: 짧은 TTL, 최소 scope
- refresh token 또는 session ID: `HttpOnly` + `Secure` + `SameSite`
- 서버 간 통신용 토큰과 브라우저 세션 토큰을 분리

## 4. 토큰 payload는 최소화하고 opaque ID를 우선한다

Next.js 공식 문서는 세션 payload에 사용자 ID, role 같은 최소 식별자만 넣고, 전화번호/이메일/결제정보/비밀번호 같은 민감 정보를 넣지 말라고 권장한다. OWASP도 session ID 값은 의미 없는 식별자여야 하고, 의미와 권한 정보는 서버 저장소에 두라고 권장한다.

운영 원칙:

- cookie 안에는 최소 식별자 또는 opaque session ID만 둔다.
- display name, team, entitlements, billing state 같은 자주 변하는 속성은 DB/DAL에서 읽는다.
- JWT를 쓰더라도 "권한 전체 스냅샷"을 길게 싣지 않는다.

추가 원칙:

- privilege change(로그인 직후, role 변경, 권한 상승, 비밀번호 변경) 후에는 session ID 또는 session token을 재발급한다.
- JWT를 쓸 때는 `exp`, `aud`, `iss`, `sub`, 필요 시 `jti` 같은 검증 기준을 명시적으로 정한다.

## 5. cookie가 기본 세션 운반 수단이고, Web Storage는 기본값이 아니다

Next.js 공식 문서는 세션 cookie에 `HttpOnly`, `Secure`, `SameSite`, `Expires/Max-Age`, `Path`를 권장한다. Auth.js도 `HttpOnly` cookie를 기본 세션 저장 위치로 설명한다. OWASP는 `localStorage` 데이터가 세션 간 지속되고 디스크에 평문에 가깝게 남을 수 있다고 지적한다.

정리:

- 브라우저 앱 세션 기본값: cookie
- 기본 옵션: `HttpOnly`, `Secure`, `SameSite=Lax` 또는 더 엄격한 값, 명시적 만료
- `localStorage`/`sessionStorage`: 브라우저가 자동 전송하지 않는 client-side state 저장소이지, 기본 auth token 저장소가 아니다

예외:

- 외부 API 호출 때문에 클라이언트 JS가 access token을 직접 써야 하면 TTL을 매우 짧게 하고, refresh는 서버 경계 뒤에 둔다.
- 가능하면 BFF 또는 Route Handler가 대신 upstream token을 붙여 호출한다.

## 6. 인가는 role 체크보다 "요청마다 정책 평가"가 먼저다

Next.js 공식 문서는 optimistic authorization check와 secure authorization check를 구분한다. OWASP Authorization Cheat Sheet는 deny-by-default, least privilege, validate permissions on every request를 권장한다.

실무 해석:

- UI에서 버튼을 숨기는 것은 optimistic check다.
- 실제 data read/write, export, delete, admin action은 secure check다.
- secure check는 매 요청마다 다시 평가해야 한다.

권장 모델:

- coarse-grained route gate: role 기반으로 빠르게 pre-filter
- fine-grained resource auth: ownership, tenant, team, plan, relationship, state 기반으로 결정

즉:

- RBAC만으로 시작할 수는 있다.
- 하지만 domain object 접근은 ABAC/ReBAC 요소가 빨리 필요해진다.
- `user.role === 'admin'`만으로 끝내지 말고, `viewer can act on resource?` 함수를 두는 편이 오래 버틴다.

## 7. App Router에서는 Proxy보다 DAL이 진짜 경계다

2026-03-31 기준 Next.js 16.2.2 문서는 기존 Middleware를 `Proxy`로 명확히 재정의했고, "다른 방법이 없을 때만 의존하라"는 방향을 분명히 한다. 또한 auth 가이드는 Proxy를 optimistic check 용도로만 권장하고, 보안 검사의 대부분은 data source 가까이에서 수행하라고 명시한다.

역할 분리:

- Proxy: 빠른 redirect, protected/public route pre-filter, static shared route 보호
- DAL: secure session validation, resource ownership 확인, DTO 최소화
- Route Handler / Server Action: public endpoint처럼 재검증

운영 원칙:

- Proxy에서는 cookie만 읽고, 매 요청 DB hit는 피한다.
- 진짜 권한 판정은 DAL에서 한다.
- static route가 사용자 간에 공유될 수 있으면 Proxy가 필요할 수 있다.

## 8. RSC 환경에서는 layout를 auth source of truth로 두면 안 된다

Next.js auth 가이드는 partial rendering 때문에 layout는 navigation마다 재렌더되지 않으므로 layout check를 auth 보장으로 믿지 말라고 명시한다.

권장 배치:

- page component: route-level gate
- leaf server component: 위젯/버튼 단위 gate
- DAL: data-level gate

피해야 할 패턴:

- layout에서 `return null` 하고 끝내기
- client context의 session 값만 믿고 서버 권한 체크 생략
- page-level check 한 번으로 Server Action과 Route Handler까지 안전하다고 가정하기

## 9. Server Actions와 Route Handlers는 항상 public endpoint처럼 본다

Next.js 공식 문서는 Server Action이 direct POST로 호출될 수 있고, Route Handler는 public-facing API endpoint와 같은 보안 고려를 해야 한다고 말한다. Data Security 가이드는 page-level auth check가 action 안으로 전파되지 않으므로 action 내부에서 다시 검증하라고 명시한다.

운영 원칙:

- action/route 진입마다 `verifySession()` 또는 동등한 DAL 함수를 호출
- 입력 검증과 권한 검증을 둘 다 수행
- 401(미인증)과 403(권한 부족)을 분리
- 반환값은 raw record가 아니라 필요한 최소 DTO만 보냄

## 10. 횡단 관심사는 DAL + DTO + server-only + taint 조합으로 다룬다

Next.js data security 가이드는 새 프로젝트에서 전용 DAL을 권장하고, DAL은 서버에서만 실행되며 authorization check를 수행하고, safe minimal DTO를 반환해야 한다고 명시한다. 필요하면 React taint API로 민감 값이 client로 넘어가는 실수를 한 겹 더 막을 수 있다.

실무 해석:

- auth는 feature 로직이 아니라 cross-cutting infrastructure다.
- 그래서 route마다 중복 분기하지 말고, `verifySession`, `getCurrentUser`, `canEditPost`, `getProfileDTO` 같은 진입점을 공용화하는 편이 낫다.
- secret/env/db import는 가능하면 DAL 안에만 둔다.

## 11. 추천 구조

보수적으로 시작하면 아래가 가장 안정적이다.

```text
proxy.ts
  optimistic redirect / route pre-filter only

lib/session.ts
  create/update/delete session cookie
  encrypt/decrypt token or session payload

lib/dal.ts
  verifySession()
  getCurrentUser()
  canAccessResource()

lib/dto.ts
  safe response shaping

app/**/page.tsx
  route-level auth gate

app/**/leaf.tsx
  leaf-level UI auth gate

app/actions/*.ts
  mutation entrypoint, always re-authorize

app/api/**/route.ts
  API entrypoint, always re-authorize
```

핵심은 "session check는 공유하되, authorization decision은 매 entrypoint에서 다시 평가"다.

## 12. 아키텍처 리뷰 체크리스트

- [ ] authentication, session management, authorization 책임이 분리되어 있는가
- [ ] 세션 전략(JWT vs DB)이 revoke/audit/device 제한 요구와 맞는가
- [ ] cookie payload가 최소 식별자 또는 opaque ID 수준으로 제한되는가
- [ ] session/token이 `HttpOnly`, `Secure`, `SameSite` cookie로 관리되는가
- [ ] privilege change 이후 session/token을 재발급하는가
- [ ] Proxy가 redirect/pre-filter만 담당하고 secure check를 대신하지 않는가
- [ ] DAL이 `server-only`로 분리되고 authorization logic이 중앙화되어 있는가
- [ ] layout auth check에 의존하지 않고 page/leaf/action/route에서 재검증하는가
- [ ] Server Action과 Route Handler가 public endpoint처럼 입력/권한을 다시 검증하는가
- [ ] DTO가 최소 데이터만 반환하고 raw record를 client에 직접 넘기지 않는가
- [ ] UI 숨김과 실제 권한 검증을 혼동하지 않는가
- [ ] RBAC만으로 부족한 resource ownership/tenant/team 관계를 따로 모델링했는가

## 짧은 결론

인증/인가 아키텍처의 핵심은 로그인 성공 자체가 아니라 "어디서 세션을 확인하고, 어디서 권한을 다시 평가하느냐"다. App Router에서는 Proxy를 optimistic pre-filter로만 두고, 실제 보안 경계는 DAL, Server Actions, Route Handlers, 그리고 data source 가까운 authorization 함수에 두는 구조가 가장 안정적이다.

## sources

- https://nextjs.org/docs/app/guides/authentication
- https://nextjs.org/docs/app/guides/data-security
- https://nextjs.org/docs/app/api-reference/file-conventions/proxy
- https://authjs.dev/concepts/session-strategies
- https://authjs.dev/guides/role-based-access-control
- https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- https://www.rfc-editor.org/rfc/rfc6750
- https://www.rfc-editor.org/rfc/rfc7519
