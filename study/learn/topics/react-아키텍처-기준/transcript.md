# react-아키텍처-기준 — Transcript

> 일시: 2026-03-24

---

## Q1. React 팀에서 폴더 구조보다 먼저 합의해야 할 아키텍처 기준은 무엇인가?

폴더보다 먼저 합의할 것은 상태 소유권, 최소 state, 컴포넌트 책임, Effect 경계, 프레임워크/데이터 계층이라고 설명했다. React 공식 문서의 component hierarchy, minimal state, single source of truth, Effect 규칙을 근거로 정리했다.

## Q2. 글로만 봐서는 잘 이해가 안 됩니다. 도메인 하나씩 예시 및 가상 의사 코드로 이해해봅시다. 1번부터 시작해봅시다

토스 송금 화면을 가상 예시로 잡고 `SendMoneyPage` 중심으로 server state, local state, derived, effect를 나눴다. `selectedAccountId`, `amountText`는 state, `fee`, `canSubmit`는 derived라고 설명하고 의사 코드를 제시했다.

## Q3. "파생 계산이 가능한지 최대한 시도,확인해보고 정 안되면 상태로 올린다" 이렇게 규칙화해도 될까요?

방향은 맞지만 표현을 다듬어야 한다고 답했다. "정 안 되면 상태로 올린다"보다 "기존 props/state에서 계산 가능하면 state로 저장하지 않는다"가 정확하다고 설명했다.

## Q4. amountText, selectedAccountId에 대한 첫 체크포인트 답변

답변을 부분 정답으로 평가했다. `amountText`, `selectedAccountId`가 원천 state라는 판단은 맞지만, 질문에서 찾으려던 `state로 두면 안 되는 값`은 `fee`, `canSubmit`라고 보충했다.

## Q5. selectedAccountId가 state인 이유가 헷갈립니다

`selectedAccountId`는 사용자의 선택 자체를 기억하는 최소 원천값이고, `selectedAccount`는 `accounts + selectedAccountId`로 계산되는 derived라고 설명했다. 서버 데이터와의 중복을 피하려면 객체 전체가 아니라 id만 state로 두는 편이 맞다고 정리했다.

## Q6. 네 진행해주세요

토스 송금 화면의 값들을 `state / derived / server data`로 분류하는 짧은 연습 문제를 제시했다.

## Q7. accounts, selectedAccountId, amountText, selectedAccount, fee, canSubmit 분류 답변

분류 결과를 검토하고, `canSubmit`도 derived라는 점만 보충했다. `accounts`는 server state, `selectedAccountId`와 `amountText`는 state, 나머지는 derived라는 분류를 확정했다.

## Q8. selectedAccount -> some account -> accounts 중 어떤것, 즉 서버 상태와 중복됨 -> 상태 불일치 가능성 생김

핵심을 정확히 짚었다고 평가했다. `selectedAccount`를 state로 들고 있으면 `accounts`와 중복되어 stale state가 생길 수 있고, `selectedAccountId`만 두는 이유가 바로 이것이라고 확인했다.

## Q9. 2번으로

오늘의집 상품 상세 페이지를 가상 예시로 들고 `selectedOptionId`, `quantity`, `selectedCouponId`는 state, `selectedCoupon`, `shippingFee`, `totalPrice`, `canBuy`는 derived라고 설명했다. 구매 박스는 사용자의 선택만 저장하고 가격/배송비/버튼 활성화는 계산한다고 정리했다.

## Q10. selectedCouponId: state -> 이게 진실의 원천이됨, 나머지 둘은 기존 state 조합으로 파생가능

정답이라고 확인했다. `selectedCouponId`는 사용자 선택 자체라 source of truth이고, `selectedCoupon`, `totalPrice`는 계산 가능한 derived라고 평가했다.

## Q11. 네 진행해주세요

레딧 홈 피드 예시로 넘어가서 `selectedSubreddit`, `sortOrder`, `expandedPostIds`, `optimisticVotes`는 state, `filteredPosts`, `sortedPosts`, `visiblePosts`는 derived라고 설명했다. 낙관적 업데이트는 최소 overlay만 state로 두고 화면 결과는 합성한다고 정리했다.

## Q12. 낙관적 오버레이 (낙관적 업데이트 결과)를 state로 관리해야한다는 말씀이신가요?

보통은 그렇지만 "전체 결과 복제 state"가 아니라 "최소 오버레이 state"를 둬야 한다고 답했다. React의 `useOptimistic`을 근거로, 서버 원본 위에 optimistic layer를 덧씌우는 구조를 설명했다.

## Q13. 2번: 낙관적 오버레이가 필요한 최소만 상태로 만든다

체크포인트 통과로 평가했다. `visiblePosts` 전체를 state로 두지 않고, 필요한 optimistic delta만 state로 둔다는 핵심을 정확히 짚었다고 확인했다.

## Q14. 네

넷플릭스 홈 추천 화면을 가상 예시로 들고 `focusedContentId`, `isMuted`, `optimisticMyList`는 state, `focusedContent`, `isInMyList`, `resumeLabel`, `shouldAutoplay`는 derived라고 설명했다. 비디오 플레이어 동기화는 외부 시스템이므로 Effect가 적절하다고 정리했다.

## Q15. 보통 이런 ott는 useRef를 활용하여 렌더에 관여하지 않은 참조값 저장을 관리하는데 이건 어떤 구분 기준으로 바라봐야하나요?

`useRef`는 렌더에 필요 없는 값을 저장하는 mutable handle로 봐야 한다고 설명했다. 화면을 바꾸면 state, 다시 계산 가능하면 derived, 화면 바깥에서 들고만 있어야 하면 ref라는 기준을 제시했다.

## Q16. 그러면 파생값과 ref의 차이는 계속 저장되어있어야하나와 재계산하면되는지의 차이일까요?

방향은 맞지만 핵심 차이는 "렌더 계산물인가, 렌더 바깥 저장소인가"라고 설명했다. derived는 현재 화면용 계산값이고, ref는 플레이어 인스턴스, timer id, AbortController처럼 렌더 외부에서 쓰는 저장소라고 정리했다.

## Q17. >>정리

세션 종료 절차로 들어가며 최종 이해도 확인 질문 2개를 제시했다. 넷플릭스 예시의 `state / derived / ref` 분류와 레딧 예시의 optimistic overlay 설계를 묻는 질문이었다.

## Q18. 최종 이해도 확인 답변

답변을 모두 pass로 평가했다. `focusedContentId / focusedContent / playerRef` 분류와 `visiblePosts` 전체를 state로 두지 않고 `optimisticVotes`만 state로 두는 이유를 정확히 설명했다고 정리했다.
