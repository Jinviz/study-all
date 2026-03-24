# react-아키텍처-기준

> 최초 질문: React 팀에서 폴더 구조보다 먼저 합의해야 할 아키텍처 기준은 무엇인가?
> 일시: 2026-03-24
> Q&A: 18개

---

## 핵심 명제

1. React 아키텍처의 출발점은 폴더 구조가 아니라 상태의 최소 표현과 상태 소유권이다. 왜냐하면 React는 저장해야 할 최소 변화 데이터만 state로 두고, 공통 부모가 source of truth를 소유하게 하기 때문이다. (근거: `ref/react.dev/src/content/learn/thinking-in-react.md:212`, `ref/react.dev/src/content/learn/thinking-in-react.md:251`)
2. 기존 props/state/server data로 다시 만들 수 있는 값은 state가 아니라 derived다. 왜냐하면 계산 가능한 값을 state로 복제하면 중복과 불일치가 생기기 때문이다. (근거: `ref/react.dev/src/content/learn/thinking-in-react.md:225`, `ref/react.dev/src/content/learn/you-might-not-need-an-effect.md:63`)
3. 낙관적 UI는 "전체 화면 결과"를 저장하는 것이 아니라 "최소 optimistic overlay"를 저장하는 편이 맞다. 왜냐하면 base server data 위에 덧씌우는 구조가 source of truth를 하나로 유지하기 때문이다. (근거: `ref/react.dev/src/content/reference/react/useOptimistic.md:23`, `ref/react.dev/src/content/reference/react/useOptimistic.md:47`)
4. ref는 derived와 다른 범주의 값이다. ref는 렌더를 위한 계산값이 아니라 렌더 바깥에서 들고 있어야 하는 mutable handle이기 때문이다. (근거: `ref/react.dev/src/content/reference/react/useRef.md:7`, `ref/react.dev/src/content/reference/react/useRef.md:50`, `ref/react.dev/src/content/reference/react/useRef.md:75`)
5. 도메인이 달라도 분류 규칙은 같다. 사용자 입력·선택·낙관적 오버레이는 state, 계산 가능한 화면값은 derived, 외부 객체·타이머·플레이어 핸들은 ref로 두는 것이 일관된 기준이다. (근거: `ref/react.dev/src/content/learn/thinking-in-react.md:212`, `ref/react.dev/src/content/reference/react/useRef.md:75`)

### 오해 -> 정정

- 오해: 계산이 여러 단계를 거치면 일단 state로 올려야 한다.
  정정: 기존 입력으로 재구성 가능하면 여전히 derived다.
- 오해: ref는 "계속 저장되는 값" 전부를 넣는 곳이다.
  정정: ref는 렌더에 필요 없는 mutable handle용 저장소다.
- 오해: 낙관적 업데이트는 전체 결과 목록을 state로 복제해야 한다.
  정정: 낙관적으로 바뀐 최소 필드만 overlay state로 두고, 최종 화면은 합성한다.

## 활용 프레임워크

- 새 화면을 설계할 때 먼저 묻는다: "이 값이 사용자 의도의 원천인가, 현재 화면의 계산물인가, 렌더 바깥의 핸들인가?"
- 사용자 입력, 선택, 토글, 낙관적 수정분은 `state` 후보로 본다.
- props/state/server data로 지금 다시 만들 수 있으면 `derived`로 둔다.
- DOM 노드, 플레이어 인스턴스, timer ID, AbortController, observer는 `ref`로 둔다.
- Effect는 외부 시스템 동기화에만 둔다.
- 예시: 토스 송금 화면에서 `selectedAccountId`는 state, `selectedAccount`와 `fee`는 derived다.
- 예시: 오늘의집 상품 상세에서 `selectedCouponId`는 state, `selectedCoupon`과 `totalPrice`는 derived다.
- 예시: 레딧 피드에서 `optimisticVotes`는 state, `visiblePosts`는 derived다.
- 예시: 넷플릭스 홈에서 `focusedContentId`는 state, `playerRef`와 `autoplayTimerRef`는 ref, `shouldAutoplay`는 derived다.
- 예시: 구글 검색에서 `query`는 state, `filteredResults`는 derived, `abortControllerRef`는 ref다.

## 이해도

- 넷플릭스 예시에서 `focusedContentId / focusedContent / playerRef` 분류 — 유형: 개념, 결과: pass, 비고: state/derived/ref 경계를 정확히 설명함
- 레딧 예시에서 `visiblePosts` 전체를 state로 두지 않는 이유 — 유형: 개념/적용, 결과: pass, 비고: 낙관적 오버레이만 최소 state로 둔다는 점을 정확히 짚음

**종합**: 확실

## 연결

- `study/learn/topics/react-domain-mapper-render-과설계/note.md` — 관계: 같은 상위 원칙, 근거: 두 주제 모두 "저장해야 할 최소 상태만 두고 나머지는 render/hook에서 계산한다"는 판단 기준을 공유함


---

## 2026-03-24 (via /learn)

React 팀의 아키텍처 기준을 폴더 구조보다 앞에 두어야 한다는 점을 학습했다. 핵심은 source state, derived, ref, optimistic overlay의 경계를 도메인 예시(토스, 오늘의집, 레딧, 넷플릭스, 구글)에 매핑하는 것이었고, 최종 이해도 확인에서는 state/derived/ref 분류와 optimistic overlay 설계를 정확히 설명했다.
