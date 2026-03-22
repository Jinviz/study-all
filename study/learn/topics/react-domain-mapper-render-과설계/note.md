# react-domain-mapper-render-과설계

> 최초 질문: React 앱에서 domain -> mapper -> render를 모든 화면에 강제하면 왜 과설계가 되기 쉬운가?
> 일시: 2026-03-23
> Q&A: 6개

---

## 핵심 명제

1. React FE 구조의 기본값은 얇게 시작하는 것이다. 저장해야 할 상태만 두고, 나머지는 render에서 계산한다. (근거: https://react.dev/learn/thinking-in-react, https://react.dev/learn/choosing-the-state-structure, https://react.dev/learn/you-might-not-need-an-effect)
2. `mapper`는 “두 곳 이상에서 쓴다”가 아니라 “외부 표현과 앱 내부 의미 모델 사이의 경계 변환이 있다”일 때 도입한다. (근거: https://martinfowler.com/articles/refactoring-document-load.html, https://react.dev/learn/you-might-not-need-an-effect)
3. 화면 전용 포맷팅과 표시 가공은 보통 `component/hook` 또는 작은 `util`에 둔다. 공용 의미 모델이 아니라 view shaping이기 때문이다. (근거: https://react.dev/learn/you-might-not-need-an-effect, 추론: 화면 전용 날짜 포맷/문자열 truncate 사례)
4. 복잡한 편집 폼은 UI보다 규칙이 핵심이므로, submit command 조립 규칙과 불변식은 `domain/helper`로 끌어올릴 가치가 크다. (근거: https://martinfowler.com/eaaDev/PresentationModel.html, 추론: 입력 규칙/명령 생성이 여러 handler에 흩어지는 비용)
5. FE 구조는 고정 레이어보다 화면 유형에 따라 선택하는 편이 맞다. 작은 CRUD, 검색/필터 화면, 복잡한 폼, 실시간 대시보드는 핵심 복잡성이 서로 다르다. (근거: https://www.martinfowler.com/articles/dont-start-monolith.html, 추론: 화면별 복잡성 기준 분류)

### 오해 -> 정정

- 오해: 전송 모델과 UI 모델이 다르면 항상 `mapper`다.
  정정: 공용 경계 변환이면 `mapper`, 화면 전용 포맷이면 `hook/component`가 우선이다.
- 오해: 두 곳 이상에서 쓰면 `mapper`다.
  정정: 재사용은 공용화 신호일 뿐이고, `mapper` 여부는 경계 변환인지로 판단한다.

## 활용 프레임워크

- 새 화면을 만들 때 먼저 묻는다: “이 화면의 핵심 복잡성은 무엇인가?”
- 단순 조회/수정이면 `page -> query hook -> component`로 얇게 시작한다.
- 검색/필터/정렬/URL 동기화가 핵심이면 `screen hook`을 중심에 둔다.
- 입력 규칙과 submit 조립이 핵심이면 `form schema + domain/helper`를 둔다.
- polling/streaming/window 관리가 핵심이면 `realtime hook`과 `adapter/service`를 강화한다.
- 외부 응답의 `snake_case`, proto enum, bigint, `Map`, 여러 transport 통합이 보이면 `mapper`를 추가한다.
- 예시: `created_at -> yyyy.MM.dd`처럼 화면에서만 쓰는 포맷은 `component/hook`에 둔다.
- 예시: 예약 공지처럼 시작 시각, 종료 시각, 빈 문자열 처리, command payload 규칙이 있으면 `domain/helper`를 둔다.

## 이해도

| 검증 항목 | 유형 | 결과 | 비고 |
|-----------|------|------|------|
| `mapper` 필요 조건 설명 | 개념 | pass | 경계 변환 기준으로 설명함 |
| 화면 전용 포맷 위치 판단 | 개념 | pass | `component/hook`에 두는 이유를 설명함 |
| 복잡한 폼에서 `domain/helper` 필요 이유 | 코드/적용 | pass | 규칙 강제와 흩어진 로직 방지로 설명함 |

**종합**: 확실



---

## 2026-03-22 (via /learn)

React FE 구조 판단 기준을 정리했다. 핵심은 모든 화면에 domain->mapper->render를 강제하지 않고, 화면 복잡성을 먼저 분류한 뒤 경계 변환이면 mapper, 공용 규칙이면 domain/helper, 화면 전용 가공이면 hook/component에 둔다는 점이다. 최종 이해도 확인에서는 mapper=경계 변환, 화면 포맷=hook/component, 복잡한 폼=domain/helper를 정확히 설명했다.
