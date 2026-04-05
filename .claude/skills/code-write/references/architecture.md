# Frontend Architecture Patterns Reference

research/architecture/frontend/ 에서 추출한 코드 작성 패턴.

---

## 도메인 모델

**DO:**
- 도메인 모델을 기능 모델보다 먼저 안정화한다. 안정된 ID 체계가 기반.
- DTO → domain → view 변환 레이어를 분리한다. 매핑/포맷 로직은 별도 레이어에서.

**DON'T:**
- resolver/컴포넌트에 변환 로직을 섞지 않는다.

---

## Feature 단위

**DO:**
- feature = loader + action + validation + eligibility + navigation metadata. 페이지 컴포넌트만이 아님.
- loaders/queries로 데이터 요구를 선언한다 (Effect가 아님).
- route manifest를 navigation metadata의 single source of truth로.

**DON'T:**
- feature를 "페이지 컴포넌트"로만 생각하지 않는다.

---

## 플러그인 & 팀 경계

**DO:**
- 플러그인 소유권 = 팀 경계 = 릴리스 단위.
- utility API(로깅, 인증, 백엔드) 주입 방식으로 교체 가능하게.
- 검증되지 않은 원격 UI는 validation layer 없이 렌더하지 않는다.

---

## 렌더 전략

**DO:**
- 렌더 전략(SSR/CSR/Edge)은 페이지 단위가 아니라 서브트리 단위로 결정.
- SSR, client, edge는 조합 가능. 배타적이 아님.

---

## 성능

**DO:**
- 성능은 아키텍처의 출력이다. 사후 최적화가 아님.
- 설계 시점에 번들 분할, 데이터 로딩 전략, 렌더 전략을 함께 결정.

---

## State Management

**DO:**
- server state와 client state를 먼저 구분한다. remote canonical data는 query cache가 원본이고, client state 도구는 그 위에 얹는다.
- 상태 배치 7단계 계층을 따른다: 계산값(derived) → local → subtree(lifting/composition) → 전역 원시적(atom) → 전역 mutable(store) → workflow(machine) → fine-grained reactive(signal). 가장 작은 소유 경계부터 시도한다.
- "상태 하나당 owner 하나" 원칙을 지킨다. query cache가 원본이면 store/atom/signal은 draft나 UI intent만 소유한다. 하나의 상태에 두 개 이상의 owner가 있으면 동기화 버그가 생긴다.

**DON'T:**
- query 결과를 store/atom/signal에 다시 복제하지 않는다. 정당화 가능한 예외: draft 편집, offline queue, undo/redo snapshot.
- "전역으로 올리면 편하다"만으로 store를 선택하지 않는다. local/lifting으로 끝나는지 먼저 본다.
- 계산 가능한 값을 별도 state로 저장하지 않는다. derived/computed로 표현한다.

---

## Error & Loading 경계

**DO:**
- expected error(검증 실패, 비즈니스 규칙 위반)와 uncaught exception(버그, 런타임 결함)을 분리한다. expected error는 throw 대신 렌더 가능한 값으로 반환한다.
- Suspense boundary를 reveal sequence로 설계한다. shell(title, nav, summary)은 boundary 밖에 두고, 느린 위젯/리스트만 안쪽에 넣는다.
- 첫 진입 hard loading과 background refresh UI를 분리한다. refetch 시 stale UI + 작은 pending indicator를 기본값으로 둔다.
- Retry를 3레이어로 분리한다: transport retry(HTTP client 레벨, transient network error), query retry(React Query/SWR 레벨, stale refetch 실패), user-triggered retry(UI 버튼, 사용자 의도). 각 레이어의 재시도 조건과 횟수를 독립적으로 설정한다.
- Error recovery에서 boundary reset과 data refetch를 구분한다. boundary reset은 컴포넌트 트리를 초기 상태로 되돌리고, data refetch는 캐시를 무효화하고 데이터를 다시 가져온다. 복구 동선에서 둘 중 어떤 것이 필요한지 명시적으로 선택한다.

**DON'T:**
- 이미 표시된 콘텐츠를 refetch 때 전체 spinner로 교체하지 않는다.
- validation 오류를 Error Boundary로 던져 crash처럼 보이게 처리하지 않는다.
- 4xx(validation/권한) 오류나 non-idempotent mutation에 자동 retry를 적용하지 않는다. transient failure만 자동 retry 대상이다.
- Error Boundary의 resetKeys/onReset에서 boundary reset만 하고 stale query를 방치하지 않는다. 필요 시 queryClient.invalidateQueries와 함께 사용한다.

---

## API 계층

**DO:**
- API boundary는 소비자 기준으로 선택한다. 외부/파트너: REST + OpenAPI, 제품 read graph: GraphQL, 같은 TS 코드베이스: tRPC.
- contract-first로 운영한다. boundary마다 canonical artifact(OpenAPI spec / GraphQL schema / tRPC router) 하나를 정하고, generated client는 data-access 안에만 가둔다.
- canonical artifact에서 타입 생성 파이프라인을 구성한다. schema → codegen → generated types/client → data-access adapter. 수동 타입 동기화를 제거한다.

**DON'T:**
- 같은 경계에 두 개의 canonical contract를 두지 않는다.
- generated client를 feature/UI 코드에 직접 노출하지 않는다.
- canonical artifact와 별도로 수동 타입을 관리하지 않는다. schema가 변경되면 파이프라인을 통해 타입이 자동 갱신되어야 한다.

---

## 인증 / 인가

**DO:**
- session 전략을 revoke/audit/device 요구에 맞춰 선택한다. JWT cookie는 빠르지만 강제 폐기가 어렵고, database session은 운영 기능에 유리하다.
- 세션 cookie 기본값: `HttpOnly`, `Secure`, `SameSite=Lax` 이상, 명시적 만료. payload는 최소 식별자 또는 opaque ID만.
- authorization는 role check 하나로 끝내지 않는다. coarse-grained route gate(RBAC) + fine-grained resource auth(ABAC/ReBAC)로 나눈다.
- App Router Proxy는 optimistic redirect/pre-filter만 담당한다. secure check는 DAL에서 수행한다.
- RSC에서 layout auth check는 source of truth가 아니다. partial rendering 때문에 layout은 매 navigation마다 재렌더되지 않는다.
- 횡단 관심사(session check, authorization, DTO shaping)는 DAL + DTO + `server-only` 조합으로 중앙화한다.
- Server Actions와 Route Handlers는 public endpoint처럼 매 진입마다 재검증한다.

**DON'T:**
- Proxy에서 매 요청 DB hit를 하지 않는다. cookie만 읽고 redirect한다.
- layout에서 `return null`로 auth를 끝내지 않는다.
- UI 숨김(optimistic check)을 실제 권한 검증(secure check)과 혼동하지 않는다.
