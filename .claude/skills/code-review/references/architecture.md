# Frontend Architecture Review Checklist

research/architecture/frontend/ 에서 추출한 리뷰 기준.

---

## 도메인 모델 & 매핑

### CRITICAL

- **DTO를 컴포넌트에서 직접 사용** — API 응답 구조가 UI에 직접 바인딩. 백엔드 변경이 전체 UI에 전파. → DTO → domain model → view model 매핑 레이어 분리.

### WARNING

- **변환 로직이 컴포넌트에 혼재** — 날짜 포맷, 화폐 변환, 이름 조합 등이 render 함수 안에. → mapper/formatter 레이어로 분리.
- **안정된 ID 체계 부재** — 엔티티 식별자가 일관되지 않음 (서버 ID, 클라이언트 ID, 임시 ID 혼재). → 도메인 모델에 안정된 ID 체계 정의.

---

## Feature 단위

### WARNING

- **feature = 페이지 컴포넌트만** — feature 디렉토리에 컴포넌트만 존재. loader, action, validation, navigation metadata 없음. → feature = loader + action + validation + eligibility + navigation metadata.
- **데이터 요구가 Effect로 표현** — useEffect에서 데이터 fetch. 선언적 데이터 요구 아님. → loader/query로 데이터 요구 선언.
- **route manifest 부재** — 라우팅 정보가 여러 파일에 분산. navigation metadata의 단일 소스 없음. → route manifest를 single source of truth로.

---

## 레이어 경계

### CRITICAL

- **레이어 역전** — 하위 레이어(domain, data access)가 상위 레이어(feature, UI)를 import. 의존성 방향 위반. → 의존성은 항상 위에서 아래로.

### WARNING

- **utility API 직접 참조** — 로깅, 인증, 백엔드 클라이언트를 직접 import. 교체 불가. → 주입 방식으로 교체 가능하게.
- **검증 없는 원격 UI 렌더** — 외부 소스의 UI 컴포넌트를 validation 없이 렌더. 보안 위험. → validation layer 거쳐서 렌더.

---

## 렌더 전략

### WARNING

- **렌더 전략을 페이지 단위로 결정** — 전체 페이지가 SSR 또는 CSR. 서브트리별 최적화 불가. → 렌더 전략은 서브트리 단위로 결정. SSR/CSR/Edge 조합 가능.

---

## 성능 아키텍처

### WARNING

- **성능 최적화가 사후 조치** — 기능 완성 후 성능 개선 시도. 아키텍처 변경 비용 높음. → 설계 시점에 번들 분할, 데이터 로딩 전략, 렌더 전략을 함께 결정.

---

## 모노레포 & 팀 경계

### INFO

- **패키지 경계와 팀 경계 불일치** — 여러 팀이 하나의 패키지를 공유 편집. 릴리스 단위 불명확. → 패키지 소유권 = 팀 경계 = 릴리스 단위.
- **typed contract 부재** — 패키지 간 인터페이스가 암묵적. 변경 시 깨지는 범위 예측 불가. → 패키지 간 typed contract 정의.

---

## State Management

### CRITICAL

- **Query cache를 무시한 server state 복제** — remote canonical data를 전역 store/atom/signal에 직접 복제. query cache가 source of truth가 아님. 동기화 버그와 stale data 발생. → query cache를 data-access layer의 source of truth로 두고, client state 도구는 draft/UI intent만 소유.

### WARNING

- **State batching 위반** — local로 끝날 상태를 전역 store로 올리거나, 계산 가능한 값을 별도 state로 저장. ownership 흐림과 불필요한 동기화. → 7단계 배치 계층(계산값 → local → subtree → 전역 원시적 → 전역 mutable → workflow → fine-grained reactive)을 따라 가장 작은 소유 경계에 배치.
- **Atomic/Store/Machine/Signal 선택 부적합** — 상태 성격과 도구가 불일치. 예: 단순 토글에 machine, local state에 store, workflow에 atom. → 상태 판단표에 따라 도구를 선택. atomic(독립 shared UI), store(전역 mutable contract), machine(엄격한 workflow), signal(fine-grained reactive).
- **상태 owner 다중화** — 같은 데이터에 query cache와 store가 동시에 owner로 존재. 동기화 버그와 stale data 발생. → "상태 하나당 owner 하나" 원칙. query cache가 원본이면 store는 draft/UI intent만 소유.
- **계산 가능한 값을 별도 state로 저장** — 다른 state에서 파생 가능한 값을 독립 state로 관리. 동기화 누락 시 불일치 발생. → derived/computed/selector로 표현.
- **Next.js App Router에서 request-unsafe store** — store를 서버 전역 singleton으로 생성. request 간 상태 오염 가능. → request-safe한 store 생성과 client boundary를 확인.

---

## Error & Loading 경계

### CRITICAL

- **Expected error와 uncaught exception 미분리** — 검증 실패/비즈니스 규칙 위반을 throw로 처리하여 Error Boundary에서 crash처럼 표시. 사용자 복구 동선 소실. → expected error는 렌더 가능한 값으로 반환, uncaught exception만 boundary로 처리.

### WARNING

- **Suspense/Error Boundary 경계 부재** — root 근처 boundary 하나로 전체를 감싸거나 boundary 없이 전체 화면을 한 번에 로딩/실패 처리. 작은 지연도 전체 화면 교체. → shell은 boundary 밖에 두고 느린 위젯만 nested Suspense로 감싸는 reveal sequence 설계.
- **첫 진입 loading과 background refresh 미분리** — refetch 시 기존 콘텐츠를 spinner로 교체. 사용자가 "데이터가 사라졌다"고 느낌. → 첫 진입만 hard loading, refetch는 stale UI + subtle indicator.
- **Retry 레이어 미분리** — transport retry, query retry, user-triggered retry가 구분 없이 혼재. 중복 재시도 또는 재시도 누락. → 3레이어로 분리: transport retry(HTTP client, transient network error), query retry(React Query/SWR, stale refetch 실패), user-triggered retry(UI 버튼, 사용자 의도). 각 레이어의 조건과 횟수를 독립 설정.
- **Retry 범위 무분별** — 4xx validation/권한 오류에도 자동 retry 적용. idempotent하지 않은 mutation에 retry. → transient failure에만 retry, mutation retry는 보수적으로.
- **Error recovery에서 boundary reset과 data refetch 미구분** — Error Boundary의 retry 버튼이 boundary reset만 수행하고 stale query를 방치하거나, 반대로 전체 refetch만 하고 컴포넌트 상태는 오염된 채 유지. → boundary reset(컴포넌트 트리 초기화)과 data refetch(캐시 무효화 + 재요청)를 복구 시나리오에 맞게 명시적으로 선택.

---

## API 계층

### CRITICAL

- **API boundary 소비자 미구분** — 외부/파트너 API와 내부 TS 계약을 같은 방식으로 처리. contract 불일치 또는 운영비 증가. → 소비자 기준으로 boundary 선택. 외부: REST + OpenAPI, 제품 read: GraphQL, 내부 TS: tRPC.

### WARNING

- **Zod/GraphQL/tRPC 검증 구조 부적합** — Zod transform/Date/Map 등 직렬화 불가 타입이 transport schema에 혼재. generated client가 feature/UI에 직접 노출. → generated client는 data-access 안에만, transport schema는 JSON-serializable 영역 유지.
- **Contract artifact 부재/중복** — 같은 boundary에 canonical contract가 없거나 두 개 이상 존재. 계약 불일치와 drift 발생. → boundary마다 canonical artifact(OpenAPI spec / GraphQL schema / tRPC router) 하나를 정하고 generated client는 adapter 안에 가둠.
- **타입 생성 파이프라인 부재** — canonical artifact가 있으나 타입을 수동으로 동기화. schema 변경 시 타입 drift 발생. → schema → codegen → generated types/client → data-access adapter 파이프라인 구성. 수동 타입 동기화 제거.

---

## 인증 / 인가

### CRITICAL

- **인증/인가 책임 미분리** — authentication, session management, authorization이 한 덩어리. 경계가 흐려져 보안 검증 누락 발생. → 세 책임을 분리하고 각각의 검증 지점을 명확히.
- **Privilege escalation 및 session 관리 미흡** — privilege change(role 변경, 권한 상승) 후 session 미갱신. 세션 cookie에 민감 데이터 과다 포함. → privilege change 후 session/token 재발급. cookie payload는 최소 식별자/opaque ID만. `HttpOnly`, `Secure`, `SameSite` 필수.
- **Server Components/Actions 보안 미검증** — Server Action이 direct POST로 호출 가능한데 내부 auth check 없음. Route Handler를 page-level check만으로 안전하다고 가정. → Server Actions와 Route Handlers는 public endpoint처럼 매 진입마다 입력/권한 재검증.

### WARNING

- **Proxy가 secure check 담당** — App Router Proxy(Middleware)에서 DB hit로 권한 판정 수행. → Proxy는 optimistic redirect/pre-filter만, secure check는 DAL에서.
- **Layout auth를 source of truth로 사용** — RSC layout에서 auth check 후 하위 route가 안전하다고 가정. partial rendering 때문에 layout은 매 navigation마다 재렌더되지 않음. → page/leaf/action/route에서 각각 재검증.
- **RBAC만으로 resource 접근 제어** — `user.role === 'admin'`만으로 끝내고 resource ownership/tenant/team 관계 미모델링. → coarse-grained route gate(RBAC) + fine-grained resource auth(ABAC/ReBAC) 조합.
