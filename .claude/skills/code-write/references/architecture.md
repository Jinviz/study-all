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
