# Zustand Testing & Operational Practices

리서치 기준일: 2026-04-05

## 1. 공식 테스트 가이드는 "React 컴포넌트는 RTL, 네트워크는 MSW, DOM 환경은 JSDOM"을 기본값으로 둔다

- `testing` 가이드는 UI component를 테스트할 때 test runner가 JSDOM 같은 mock DOM 환경을 써야 할 가능성이 높다고 설명한다.
- React component 테스트에는 React Testing Library(RTL)를 권장하고, React Native는 RNTL을 대응 도구로 제시한다.
- 네트워크 mocking에는 Mock Service Worker(MSW)를 권장한다.
- 즉 Zustand 자체보다도 "사용자 관점의 component 테스트 + 실제 앱 로직 유지"를 우선하는 방향이다.

실무 해석:

- Zustand를 쓴다고 해서 store 내부 구현만 직접 두드리는 테스트가 기본은 아니다.
- 컴포넌트는 가능한 한 사용자 상호작용 기준으로 검증하고, network layer는 MSW로 바깥에서 막는 흐름이 공식 문서 톤과 맞다.

- 출처: .ref/zustand/learn/guides/testing.md

## 2. 테스트에서 가장 중요한 운영 규칙은 store isolation과 reset이다

- `testing` 가이드는 Jest/Vitest mock을 통해 app에서 생성된 모든 store의 초기 state를 잡아두고, `afterEach`에서 reset하는 패턴을 보여 준다.
- 구현 핵심은 `store.getInitialState()`를 저장해 두고, 각 테스트 종료 시 `store.setState(initialState, true)`로 되돌리는 것이다.
- `how-to-reset-state` 가이드도 동일한 패턴을 더 짧게 보여 준다. 단일 store는 `reset: () => set(store.getInitialState())`, 다중 store는 `storeResetFns` 집합으로 일괄 reset한다.
- 즉 테스트/운영 양쪽 모두에서 reset 기준점은 임의 snapshot이 아니라 store creation 시점의 initial state다.

실무 해석:

- 테스트 flake의 흔한 원인은 store singleton이 이전 테스트 state를 끌고 오는 것이다.
- Zustand에서는 store reset을 별도 인프라로 취급하는 편이 맞고, 특히 module singleton store를 쓰는 앱일수록 `afterEach` reset이 사실상 필수다.

- 출처: .ref/zustand/learn/guides/testing.md
- 출처: .ref/zustand/learn/guides/how-to-reset-state.md

## 3. Jest와 Vitest 차이는 "module system과 mock wiring"에 있고, reset 전략 자체는 같다

- 문서는 Jest와 Vitest가 각각 CommonJS와 ES modules 차이를 가진다고 짚는다.
- Jest 예시는 `jest.requireActual`, Vitest 예시는 `vi.importActual`로 실제 Zustand export를 불러온다.
- 두 경우 모두 `create`와 `createStore`를 감싼 테스트용 mock을 만들고, 생성 시점에 initial state를 캡처해 reset 함수 집합에 등록한다.
- Vitest 쪽은 `__mocks__` 위치와 `globals` 설정 여부에 따라 `vi`, `afterEach` import 처리, `vi.mock('zustand')` wiring이 달라질 수 있다고 경고한다.

실무 해석:

- runner마다 문법은 달라도, store reset registry라는 운영 전략은 동일하다.
- 테스트 환경 불안정은 Zustand semantics보다 mock placement/root 설정 문제일 때가 많다.

- 출처: .ref/zustand/learn/guides/testing.md

## 4. 테스트 대상은 "component", "store", "context-scoped store"로 나눠 보는 편이 자연스럽다

### component 테스트

- 문서는 bound store를 쓰는 component를 렌더하고, user event로 버튼을 클릭한 뒤 화면 텍스트 변화나 버튼 존재를 확인하는 RTL 예시를 준다.
- 이 경우 store는 앱이 쓰는 실제 store를 그대로 사용하고, 전역 reset 인프라가 테스트 간 격리를 보장한다.

### store 테스트

- 같은 counter 예시를 store 관점으로 볼 때는 `useCounterStore.getState().count`를 직접 읽어 변화 여부를 검증한다.
- 즉 UI를 거쳐 상호작용을 발생시키되, assert는 store state에 둘 수도 있다.

### context-scoped store 테스트

- 문서는 provider가 있는 경우 wrapper에서 `CounterStoreContext.Provider`에 테스트용 store instance를 직접 주입하는 패턴을 보여 준다.
- 이 방식은 scoped store를 독립적으로 구성해, 테스트마다 다른 seed state나 다른 instance identity를 줄 수 있다.

실무 해석:

- singleton bound store는 global reset으로 관리하고, scoped/context store는 테스트마다 instance를 직접 주입하는 편이 단순하다.
- "무엇을 검증하느냐"보다 "store identity를 누가 소유하느냐"가 harness 구조를 결정한다.

- 출처: .ref/zustand/learn/guides/testing.md

## 5. shared store creator를 분리하면 bound store와 context store를 같은 로직으로 검증하기 쉬워진다

- `testing` 가이드는 `counterStoreCreator`를 shared 코드로 분리하고, 이를 `create`와 `createStore` 양쪽에서 재사용한다.
- 이 패턴 덕분에 with-context/without-context 구현이 store logic을 공유하면서도 다른 소비 경로를 테스트할 수 있다.
- 문서상 목적은 demo에서 code duplication을 피하는 것이지만, 실무적으로는 store logic 단일 source of truth를 유지하는 효과가 있다.

실무 해석:

- 테스트 가능한 store 구조는 대개 "state creator 분리"와 함께 온다.
- bound hook 내부에 모든 로직을 인라인으로 묶어 두면 context-scoped harness나 vanilla store harness로 재사용하기 어려워진다.

- 출처: .ref/zustand/learn/guides/testing.md

## 6. 운영 관점의 reset은 테스트를 넘어서 session/logout/feature teardown에도 같은 원리로 확장된다

- `how-to-reset-state`의 기본 예시는 store 내부 `reset` action으로 initial state 복원을 구현한다.
- 다중 store reset 예시는 `storeResetFns`를 따로 모아 전역적으로 실행한다.
- 이는 테스트 전용 트릭이 아니라, logout, workspace switch, route teardown 같은 운영 시점에도 그대로 확장 가능한 패턴이다.

실무 해석:

- reset은 "테스트 편의 기능"이 아니라 state lifecycle 도구다.
- persist나 multi-store 구조를 쓰는 앱에서는 언제 어떤 store를 초기화해야 하는지 운영 규칙으로 명시하는 편이 낫다.

- 출처: .ref/zustand/learn/guides/how-to-reset-state.md
- 출처: .ref/zustand/learn/guides/testing.md

## 7. pre-React 18에서는 React event handler 밖 action 호출에 batching caveat가 있다

- `event-handler-in-pre-react-18` 가이드는 React 18 이전에는 React event handler 밖에서 `setState`가 동기적으로 처리될 수 있다고 설명한다.
- 이 경우 zombie-child effect 위험이 있으므로, non-React callback 안에서 action을 호출할 때 `unstable_batchedUpdates`로 감싸라고 제안한다.
- 예시는 `useFishStore.getState().increaseFishes()` 호출을 `unstable_batchedUpdates` 안으로 넣는다.

실무 해석:

- 외부 이벤트 소스에서 Zustand action을 호출하는 패턴은 vanilla integration에서 흔하다.
- React 18 미만 환경을 아직 지원한다면, 테스트에서 재현이 안 되더라도 운영 시점 batching 차이로 화면 이상이 생길 수 있어 별도 주의가 필요하다.

- 출처: .ref/zustand/learn/guides/event-handler-in-pre-react-18.md

## 8. 설계 체크리스트

- component 테스트는 RTL/user event 기준으로, store 테스트는 state assert 기준으로 분리했는가?
- module singleton store가 테스트 간에 state를 새지 않도록 `afterEach` reset을 갖추었는가?
- scoped/context store는 테스트마다 instance를 직접 주입할 수 있는 구조인가?
- `getInitialState()`를 reset baseline으로 쓰고 있는가?
- pre-React 18 지원 범위가 있다면 non-React callback의 batching caveat를 처리하고 있는가?
