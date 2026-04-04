# State Management 설계 핵심 포인트

리서치 기준일: 2026-04-05

## 1. 가장 먼저 "이게 server state인가?"를 분리해야 한다

- 원격에 있고, 비동기로 읽고 쓰며, 다른 주체가 바꿀 수 있고, 애플리케이션 안에서 쉽게 stale 될 수 있는 데이터는 client state가 아니라 server state로 보는 편이 맞다.
- theme, sidebar open 여부, wizard 진행 단계, form draft 같은 동기적 UI 상태는 여전히 client state 영역이다.
- 그래서 remote canonical data는 query cache가 소유하고, client state 도구는 그 위에 얹는 편이 구조적으로 안정적이다.

실무 해석:

- `user`, `project`, `task list` 자체를 전역 store에 그대로 복제해 두기보다 query cache를 source of truth로 둔다.
- 사용자가 편집 중인 draft, 아직 저장하지 않은 필터, 낙관적 UI intent, multi-step workflow는 별도 client state로 분리한다.
- query 결과를 store/atom/signal에 다시 복제하는 것은 예외 케이스여야 한다. 정당화가 가능한 경우는 draft 편집, offline queue, undo/redo snapshot, workflow snapshot 정도다.

- 출처: https://tanstack.com/query/latest/docs/framework/react/overview
- 출처: https://tanstack.com/query/latest/docs/framework/react/guides/does-this-replace-client-state

## 2. 배치 순서는 "더 작은 것부터"가 기본이다

상태 배치는 보통 아래 순서로 검토하는 편이 맞다.

1. 계산 가능한 값이면 state로 두지 않는다.
2. 한 컴포넌트 안에서 끝나면 local state로 둔다.
3. 같은 subtree에서만 공유되면 state를 끌어올리거나 reducer + context로 묶는다.
4. 전역적으로 공유되지만 잘게 쪼개진 상태면 atomic 모델을 검토한다.
5. 앱 전역 mutable data와 cross-feature coordination이면 store 모델을 검토한다.
6. 단계, 이벤트, retry, cancel, timeout이 중요하면 machine 모델을 검토한다.
7. fine-grained reactive graph와 computed-heavy UI면 signal 모델을 검토한다.

React의 기본 원칙은 여기서 여전히 유효하다.

- 함께 바뀌는 state는 묶는다.
- 모순되는 state는 피한다.
- 중복과 복제를 줄인다.
- 깊은 중첩보다 평탄한 구조를 선호한다.

실무 해석:

- state management 라이브러리를 먼저 고르는 것이 아니라, duplication 없이 local로 끝낼 수 있는지부터 본다.
- "전역으로 올리면 편하다"는 이유만으로 store를 선택하면 나중에 ownership이 흐려진다.

- 출처: https://react.dev/learn/choosing-the-state-structure
- 출처: https://react.dev/learn/sharing-state-between-components
- 출처: https://redux.js.org/faq/organizing-state

## 3. Atomic 모델은 "작은 독립 상태를 조합"하는 쪽에 강하다

Jotai 관점에서 atom은 값 자체가 아니라 설정 객체다. 값은 store에 존재하고, `useAtom`은 atom config와 atom value의 매핑을 읽는다. derived atom은 읽기 의존성을 추적하고, 사용이 끊기면 값이 garbage collect된다.

강점:

- 작은 상태 조각을 feature 단위로 나누기 쉽다.
- derived state를 중복 저장하지 않고 조합하기 쉽다.
- 필요한 atom만 구독해 re-render 범위를 줄이기 쉽다.
- subtree store나 테스트용 store로 격리하기 좋다.

잘 맞는 경우:

- 필터, 정렬, selection, panel state처럼 독립성이 높은 shared UI state
- feature 간 import는 필요하지만 중앙 store까지는 과한 상태
- 계산 관계가 명확한 derived state

주의할 점:

- atom identity가 불안정하면 무한 루프나 재생성이 생긴다.
- cross-atom invariant가 많아지면 "작은 조각" 장점이 줄어든다.
- atom 수가 많아질수록 ownership 문서화가 약하면 상태 지도가 흐려진다.

운영 원칙:

- atom은 feature 폴더 안에 두고, public atom만 export한다.
- selector/derived atom으로 해결 가능한 것은 중복 저장하지 않는다.
- 여러 atom을 함께 갱신해야 하면 write atom이나 명시적 action 경계로 묶는다.

- 출처: https://jotai.org/docs/core/atom
- 출처: https://jotai.org/docs/core/use-atom

## 4. Store 모델은 "전역 mutable client state의 공용 계약"에 강하다

Store 계열은 공통적으로 전역 상태 계약, selector 기반 구독, 업데이트 진입점(action/dispatch 또는 store action), feature 단위 모듈화를 제공한다. 다만 엄격도는 다르다.

### Redux Toolkit 식 store

- 단일 store, plain object action, pure reducer, immutable update가 기본 모델이다.
- RTK는 `configureStore`, `createSlice`, selector, normalized state, devtools, middleware 관례를 기본값으로 제공한다.
- time-travel, serializability, devtools, action trace가 중요할수록 잘 맞는다.

### Zustand 식 store

- hook 기반 단일 store를 만들고 selector로 필요한 조각만 읽는다.
- 상태와 action을 store 안에 colocate하는 패턴이 권장된다.
- 큰 앱에서는 slice pattern으로 하나의 bounded store를 여러 slice로 나눈다.

잘 맞는 경우:

- route를 넘나드는 mutable client state
- permissions, layout shell state, editor/session state, feature flags, ephemeral cache 같은 앱 전역 계약
- selector, persistence, devtools, middleware, hot reload 안정성이 중요한 경우

주의할 점:

- dropdown open 여부 같은 비공유 local UI state까지 store에 넣으면 오히려 복잡해진다.
- Redux라면 non-serializable 값이 persistence/time-travel/debugging을 약하게 만든다.
- Next.js App Router에서는 store를 서버 전역 singleton으로 두면 request 간 오염이 생길 수 있다.
- store는 mutable global data를 위해 아껴 두는 편이 맞고, remote canonical data까지 같이 넣으면 경계가 흐려진다.

운영 원칙:

- store에는 "여러 곳이 실제로 신경 쓰는 mutable client data"만 넣는다.
- entity성 데이터는 ID 중심으로 정규화하고, copy보다 reference(ID)를 선호한다.
- feature folder + slice/store module 구조를 기본으로 두고, 앱이 커지면 slice composition으로 확장한다.

- 출처: https://redux.js.org/faq/organizing-state
- 출처: https://redux-toolkit.js.org/introduction/why-rtk-is-redux-today
- 출처: https://redux.js.org/usage/nextjs
- 출처: https://zustand.docs.pmnd.rs/learn/getting-started/introduction
- 출처: https://zustand.docs.pmnd.rs/learn/guides/flux-inspired-practice
- 출처: https://zustand.docs.pmnd.rs/learn/guides/slices-pattern

## 5. Machine 모델은 "불가능한 상태를 막는 workflow"에 강하다

XState의 state machine은 이벤트가 왔을 때 actor의 state가 어떻게 바뀌는지 설명하는 모델이다. context는 actor와 관련된 데이터를 담는 곳이지만, finite state만으로 충분하면 context 없이도 machine을 만들 수 있다. actor는 독립 실행 인스턴스이며, invoke/spawn으로 lifecycle을 제어할 수 있다.

강점:

- 단계와 전이가 명시적이라 impossible state를 줄인다.
- retry, cancel, timeout, delayed transition, child process를 모델링하기 쉽다.
- async task를 invoke/spawn actor로 나눠 workflow와 side effect를 함께 다루기 좋다.

잘 맞는 경우:

- checkout, onboarding, auth refresh, upload, payment, approval flow
- 비즈니스 규칙상 상태 전이가 엄격해야 하는 화면
- 여러 async step과 background task가 엮인 프로세스

주의할 점:

- 단순 토글이나 작은 폼 상태에는 과하다.
- finite state와 context 데이터를 구분하지 않으면 결국 거대한 object store처럼 변한다.
- machine 하나가 너무 많은 책임을 가지면 읽기 어려워진다.

운영 원칙:

- finite state는 최소 집합으로 두고, 파생 가능한 값은 selector/UI에서 계산한다.
- context는 workflow에 필요한 최소 데이터만 넣는다.
- 큰 workflow는 parent machine + child actor로 나눈다.

- 출처: https://stately.ai/docs/machines
- 출처: https://stately.ai/docs/context
- 출처: https://stately.ai/docs/actors

## 6. Signal 모델은 "fine-grained 반응성"에 강하다

Signals는 `.value`를 가진 reactive primitive다. 값 접근과 변경이 추적되고, computed signal은 다른 signal에 기반한 읽기 전용 파생 상태를 제공한다. signal 자체의 참조는 유지되므로, 값을 읽는 컴포넌트만 직접 갱신하는 패턴을 만들기 쉽다.

강점:

- 자동 dependency tracking으로 파생 상태를 자연스럽게 만든다.
- high-frequency update에서 큰 subtree re-render를 줄이기 쉽다.
- computed를 통해 duplicated state를 줄이기 좋다.

잘 맞는 경우:

- canvas/editor/dashboard처럼 update 빈도가 높은 UI
- 작은 reactive model을 조합하는 구조
- derived state가 많고 성능 민감한 화면

주의할 점:

- signal ref를 아무 곳에나 흩뿌리면 mutable graph의 경계가 흐려진다.
- model factory 없이 전역 singleton만 늘리면 테스트와 lifecycle 제어가 어려워진다.
- React 팀 기본 사고와는 다른 반응성 모델이라 팀 공감대가 필요하다.

운영 원칙:

- raw signal export보다 feature model factory를 먼저 만든다.
- computed를 우선하고, 중복 값을 별도 signal로 저장하지 않는다.
- React/Preact 트리에는 model/context 경계를 둬서 접근 지점을 제한한다.

- 출처: https://preactjs.com/guide/v10/signals/

## 7. 상태 배치 판단표

| 질문 | 우선 선택 | 이유 |
|---|---|---|
| 렌더 중 계산 가능한가 | state로 두지 않음 | duplication과 sync bug를 줄인다 |
| 한 컴포넌트에서만 쓰는가 | `useState` / `useReducer` | 가장 작은 소유 경계다 |
| 같은 subtree에서만 공유되는가 | lifting / reducer + context | 전역 도구 없이도 충분하다 |
| remote canonical data인가 | query cache | stale, refetch, invalidation 책임이 다르다 |
| 독립적인 shared UI state가 많은가 | atomic | 조합성과 좁은 구독 범위에 강하다 |
| 전역 mutable contract가 필요한가 | store | 공용 selector/action 경계가 필요하다 |
| 상태 전이가 엄격한 workflow인가 | machine | impossible state를 줄인다 |
| fine-grained 반응성과 computed가 핵심인가 | signal | dependency tracking과 성능에 강하다 |

## 8. 권장 조합

실무에서는 하나만 고집하기보다 역할을 분리하는 편이 낫다.

- 기본값: local state + derived values
- remote data: query cache
- 작은 shared client state: atomic 또는 reducer + context
- 앱 전역 mutable state: store
- 중요한 workflow: machine
- 고빈도 reactive UI: signal

핵심은 "상태 하나당 owner 하나"다.

- query cache가 원본이면 store/atom/signal은 draft나 UI intent만 가져야 한다.
- store가 원본이면 컴포넌트 local state는 편집 buffer로만 두고 commit 시 store에 반영한다.
- machine은 workflow의 truth를 소유하고, 나머지 UI는 snapshot을 읽는 쪽이 단순하다.

## 9. 아키텍처 리뷰 체크리스트

- [ ] 이 상태가 remote/async/shared/stale 가능 데이터인지 먼저 분류했는가
- [ ] 계산 가능한 값을 별도 state로 저장하지 않는가
- [ ] local로 끝날 상태를 전역 store로 올리지 않았는가
- [ ] query 결과를 별도 client state로 복제했다면 이유가 명확한가
- [ ] 전역 store에는 실제로 여러 feature가 신경 쓰는 mutable data만 들어가는가
- [ ] machine을 쓴다면 finite state와 context를 분리했는가
- [ ] atom/signal을 쓴다면 feature ownership과 public surface가 명확한가
- [ ] Next.js App Router에서는 request-safe한 store 생성과 client boundary를 지키는가

## 짧은 결론

State management 설계의 핵심은 "도구 선택"보다 "상태 소유권 분리"다. server state와 client state를 먼저 가르고, client state는 local -> atomic/store -> machine/signal 순으로 필요한 만큼만 올리면 구조가 가장 오래 버틴다.

## sources

- https://react.dev/learn/choosing-the-state-structure
- https://react.dev/learn/sharing-state-between-components
- https://tanstack.com/query/latest/docs/framework/react/overview
- https://tanstack.com/query/latest/docs/framework/react/guides/does-this-replace-client-state
- https://redux.js.org/faq/organizing-state
- https://redux-toolkit.js.org/introduction/why-rtk-is-redux-today
- https://redux.js.org/usage/nextjs
- https://jotai.org/docs/core/atom
- https://jotai.org/docs/core/use-atom
- https://zustand.docs.pmnd.rs/learn/getting-started/introduction
- https://zustand.docs.pmnd.rs/learn/guides/flux-inspired-practice
- https://zustand.docs.pmnd.rs/learn/guides/slices-pattern
- https://stately.ai/docs/machines
- https://stately.ai/docs/context
- https://stately.ai/docs/actors
- https://preactjs.com/guide/v10/signals/
