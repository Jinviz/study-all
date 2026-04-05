# Zustand Middleware Stack

리서치 기준일: 2026-04-05

## 1. Zustand middleware는 `StateCreator`를 감싸는 확장 계층이고, 일부는 store 타입 자체를 변형한다

- `devtools`, `immer`, `redux`는 모두 `stateCreatorFn`을 받아 다음 `StateCreator`를 돌려주는 형태다.
- advanced TypeScript 가이드는 Zustand middleware가 store를 mutate할 수 있다고 설명한다.
- 이 변화는 타입 수준에서 mutator tuple로 기록된다. 문서가 직접 주는 식별자는 `devtools`의 `["zustand/devtools", never]`, `immer`의 `["zustand/immer", never]`, `redux`의 `["zustand/redux", YourAction]`다.
- 반대로 `combine`은 middleware처럼 보이지만 store를 mutate하지 않아서 mutator가 없다고 정리된다.

실무 해석:

- middleware를 붙인다는 것은 단순 "옵션 추가"가 아니라 `setState`, `dispatch`, devtools handle 같은 API surface를 바꾸는 일이다.
- 그래서 조합 순서와 TypeScript inference가 설계 이슈가 된다.

- 출처: .ref/zustand/reference/middlewares/devtools.md
- 출처: .ref/zustand/reference/middlewares/immer.md
- 출처: .ref/zustand/reference/middlewares/redux.md
- 출처: .ref/zustand/learn/guides/advanced-typescript.md

## 2. `devtools`는 Redux DevTools timeline을 붙여 디버깅 가시성을 올리는 middleware다

- `devtools`는 Redux 없이도 Redux DevTools Extension을 쓸 수 있게 해 준다.
- 사용 전제는 `@redux-devtools/extension` 설치다.
- 액션 이름을 명시하지 않으면 DevTools에는 `anonymous`로 보일 수 있다.
- slice 기반 store에서도 각 slice action에 세 번째 인자로 명시적 action type을 넘기면 timeline이 읽기 쉬워진다.
- dynamic/scoped store처럼 store를 생성·폐기하는 구조라면 `store.devtools.cleanup()`으로 연결을 정리할 수 있다.
- `actionsDenylist`로 특정 action pattern을 화면에서 숨길 수 있지만, 문서 기준 action 자체를 DevTools로 보내지 않는 것은 아니다.

실무 해석:

- `devtools`의 주가치는 state management semantics를 바꾸는 것이 아니라 "관측 가능성"을 주는 데 있다.
- action 이름을 일관되게 붙이지 않으면 timeline 품질이 급격히 떨어진다.

- 출처: .ref/zustand/reference/middlewares/devtools.md

## 3. `immer`는 nested immutable update 비용을 줄이는 대신 Immer 규칙을 반드시 지켜야 한다

- `immer`는 `zustand/middleware/immer`에서 가져오며, 별도 `immer` 패키지 설치가 필요하다.
- 공식 예시는 nested object를 spread로 복사하던 코드를 draft mutation 스타일로 바꾸는 데 초점을 둔다.
- 단순 shallow patch가 많은 store보다 nested object나 record tree를 자주 갱신하는 store에서 이점이 크다.
- 다만 integration 문서는 Immer 규칙을 어기면 subscription이 호출되지 않을 수 있다고 경고한다.
- 특히 class object에 `[immerable] = true`를 두지 않으면 proxy가 아니라 원본 mutation이 일어나, Zustand가 state가 바뀌지 않았다고 판단할 수 있다.

실무 해석:

- `immer`는 보일러플레이트 절감 도구이지, mutable state를 허용하는 예외가 아니다.
- draft mutation 문법을 쓰더라도 최종 의미는 여전히 immutable update다.

- 출처: .ref/zustand/reference/middlewares/immer.md
- 출처: .ref/zustand/reference/integrations/immer-middleware.md

## 4. `redux`는 reducer/dispatch discipline을 store에 다시 도입하는 middleware다

- `redux(reducerFn, initialState)`는 reducer와 초기 상태를 받아 `dispatch`가 포함된 store를 만든다.
- 공식 예시는 field별 action object와 pure reducer를 통해 상태를 갱신한다.
- advanced TypeScript 가이드는 `redux`를 state를 "creates" 하는 middleware로 분류하고, 이 경우 curried `create<T>()(...)` 패턴을 권장하지 않는다고 설명한다.

실무 해석:

- colocated actions가 기본인 Zustand에서 `redux`를 쓰는 이유는 ergonomics가 아니라 규율이다.
- action audit, reducer 테스트, dispatch 중심 팀 습관이 중요하면 유용하고, 그렇지 않으면 ceremony가 다시 늘어난다.

- 출처: .ref/zustand/reference/middlewares/redux.md
- 출처: .ref/zustand/learn/guides/advanced-typescript.md

## 5. 조합 규칙의 핵심은 "middleware는 `create` 바로 안쪽에서, `devtools`는 가능한 마지막에"다

- advanced TypeScript 가이드는 middleware를 `create` 바로 안쪽에서 써야 contextual inference가 잘 작동한다고 설명한다.
- 중간 wrapper 함수로 감싸는 순간 더 고급 타입 작업이 필요해진다.
- 같은 문서는 `devtools`를 가능한 마지막에 둘 것을 권장한다. 예시는 `devtools(immer(...))`가 맞고 `immer(devtools(...))`는 피하라고 적는다.
- 이유는 `devtools`가 `setState`를 mutate하고 타입 파라미터를 추가하는데, 다른 middleware가 먼저 `setState`를 바꾸면 이 정보가 유실될 수 있기 때문이다.

- 출처: .ref/zustand/learn/guides/advanced-typescript.md

## 6. slice 구조에서는 middleware를 각 slice가 아니라 결합된 최종 store에만 적용해야 한다

- slices pattern 가이드는 middleware를 combined store에만 적용하라고 명시한다.
- 개별 slice 안에 middleware를 넣으면 unexpected issues가 날 수 있다고 경고한다.
- devtools 문서의 slice 예시도 각 slice의 `StateCreator`에는 devtools mutator 타입을 반영하되, 실제 `devtools(...)` 적용은 최종 결합 지점에서 수행한다.

실무 해석:

- middleware는 feature-local concern처럼 보여도 실제로는 store boundary concern에 가깝다.
- slice마다 제각각 붙이기 시작하면 action naming, persist/devtools scope, typing이 모두 흔들리기 쉽다.

- 출처: .ref/zustand/learn/guides/slices-pattern.md
- 출처: .ref/zustand/reference/middlewares/devtools.md
- 출처: .ref/zustand/learn/guides/advanced-typescript.md

## 7. third-party ecosystem은 "공식 확장"이 아니라 결손 기능을 메우는 커뮤니티 레이어다

- `third-party-libraries` 문서는 community library 목록을 "starting point"로 제공하지만, pmndrs나 maintainer가 공식 추천하는 것은 아니라고 분명히 적는다.
- 목록을 보면 devtools/inspection, selector generation, computed state, sync/persist, multiplayer/collaboration, framework adapter, forms/query 연동처럼 공백을 메우는 방향으로 분포한다.
- 즉 공식 middleware 셋은 작고 보수적이며, 그 밖의 문제는 ecosystem으로 위임하는 전략에 가깝다.

실무 해석:

- third-party는 "무언가 더 있다"는 신호이지 "안전하게 써도 된다"는 보증이 아니다.
- 유지보수 상태, 버전 경계, 팀 lock-in 비용을 먼저 검토해야 한다.

- 출처: .ref/zustand/reference/integrations/third-party-libraries.md

## 8. 도구 선택 기준

`devtools`가 잘 맞는 경우:

- action 흐름과 state diff를 timeline으로 추적해야 할 때
- dynamic store라도 cleanup을 관리할 수 있을 때

`immer`가 잘 맞는 경우:

- nested object/record tree update가 잦아 spread 보일러플레이트가 커질 때
- 팀이 Immer 규칙과 class gotcha를 이해하고 있을 때

`redux`가 잘 맞는 경우:

- reducer/dispatch 중심 규율이 팀 표준이거나, action object 단위 테스트가 중요한 경우
- Redux에서 넘어오되 dispatch 모델을 유지하고 싶은 경우

third-party를 검토할 경우:

- 공식 middleware로는 해결되지 않는 cross-tab sync, computed state, selector generation, custom devtools 같은 요구가 분명할 때
- 커뮤니티 유지보수 리스크를 감수할 근거가 있을 때

## 9. 설계 체크리스트

- 이 store에 필요한 것은 상태 의미 변화인가, 아니면 디버깅/가시성 추가인가?
- nested update 복잡도가 `immer` 비용을 정당화할 만큼 큰가?
- reducer/dispatch 규율이 실제 팀 문제를 해결하는가, 아니면 ceremony만 늘리는가?
- middleware를 `create` 바로 안쪽에서 조합하고 있는가?
- 여러 middleware를 함께 쓸 때 `devtools`를 가장 바깥에 두고 있는가?
- slice 구조라면 middleware를 최종 combined store에만 붙이고 있는가?
- third-party 도입 시 공식 비권장/maintenance risk를 감수할 근거가 있는가?
