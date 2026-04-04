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
