# Zustand TypeScript Patterns

리서치 기준일: 2026-04-05

## 1. Zustand의 기본 TypeScript 패턴은 `create<T>()(...)`이고, 이유는 상태 제네릭 `T`가 invariant이기 때문이다

- advanced TypeScript 가이드는 `create`에서 상태 제네릭 `T`를 자동 추론하기 어려운 이유를 `T`의 invariance로 설명한다.
- 그래서 권장 기본값은 `create<T>()(...)`처럼 curried form으로 state type만 먼저 명시하고, 나머지 제네릭은 추론에 맡기는 방식이다.
- beginner 가이드도 typed store의 첫 예시를 `create<BearState>()(...)`로 시작한다.
- 이 currying은 runtime 기능이 아니라 TypeScript 제약을 우회하기 위한 패턴이다.

실무 해석:

- Zustand에서 TS를 쓸 때 가장 먼저 외워야 하는 문법은 `create<T>()(...)`다.
- "왜 괄호가 두 번 나오나"는 스타일 문제가 아니라 추론을 살리기 위한 타입 설계다.

- 출처: .ref/zustand/learn/guides/advanced-typescript.md
- 출처: .ref/zustand/learn/guides/beginner-typescript.md

## 2. 다만 타입은 완전히 sound하지 않다. 특히 초기 생성 시점의 `get()`과 `replace`는 주의가 필요하다

- advanced 가이드는 creator 내부에서 동기적으로 `get()`을 호출하면 runtime에서 `undefined`를 만날 수 있다고 직접 설명한다.
- 즉 타입상 `get(): T`로 보이더라도, 초기 state를 만드는 동기 구간에서는 아직 store가 완성되지 않았을 수 있다.
- 같은 문서는 dynamic `replace` flag가 필요할 때 `Parameters<typeof useBearStore.setState>`로 인자를 주석화하는 workaround를 제시한다.
- `combine` 문단에서는 `set({ bears: 0 }, true)` 같은 replace가 action을 지워 버릴 수 있는 unsound case도 경고한다.

실무 해석:

- Zustand TS는 "대부분 실용적이지만 몇 군데 의도적 거짓말이 있는 타입"으로 보는 편이 맞다.
- creator 안에서 `get()`을 즉시 믿지 말고, replace를 동적으로 다룰 때는 `setState` 시그니처를 그대로 재사용하는 쪽이 안전하다.

- 출처: .ref/zustand/learn/guides/advanced-typescript.md

## 3. 타입 선언을 줄이고 싶다면 `combine`과 `redux` 같은 state-creating middleware가 대안이다

- advanced 가이드는 `combine`이 state를 "creates" 하기 때문에 curried form 없이도 타입을 추론할 수 있다고 설명한다.
- 같은 이유로 `redux`도 state-creating middleware로 분류되어, 이런 경우에는 curried `create<T>()(...)` 패턴을 권장하지 않는다.
- beginner 가이드는 `combine`을 "state와 actions를 분리하면서 inference를 얻는" 인기 패턴으로 소개한다.
- 하지만 advanced 가이드는 이 편의가 작은 type-safety tradeoff를 만든다고 경고한다. `get`, `set`, `store` 파라미터 타입이 실제 merged state보다 좁게 보일 수 있기 때문이다.

실무 해석:

- 간결한 store authoring과 inference가 중요하면 `combine`은 유용하다.
- 대신 replace semantics나 `Object.keys(get())` 같은 경계에서는 "타입이 조금 낙관적이다"는 점을 기억해야 한다.

- 출처: .ref/zustand/learn/guides/advanced-typescript.md
- 출처: .ref/zustand/learn/guides/beginner-typescript.md

## 4. 재사용 가능한 store typings의 기본 도구는 `typeof initialState`, `ExtractState`, bounded hook helper다

- beginner 가이드는 reset 가능한 store에서 `typeof initialState`로 state shape를 재사용하는 패턴을 보여 준다.
- 같은 문서는 `ExtractState<typeof useBearStore>`를 tests, utility, props에 재사용하는 기본 helper로 소개한다.
- advanced 가이드는 vanilla store에 대해 overloaded bounded `useStore` hook과, 이를 일반화한 `createBoundedUseStore` helper를 제시한다.
- 즉 TS 패턴의 핵심은 "store를 만들고 끝"이 아니라, 그 타입을 store 밖으로 어떻게 안전하게 꺼내 재사용할 것인가에 있다.

실무 해석:

- 작은 앱에서는 `typeof initialState`와 `ExtractState`만으로도 반복 타입 선언을 많이 줄일 수 있다.
- vanilla store나 scoped store가 많아지면 bounded hook factory까지 올리는 편이 낫다.

- 출처: .ref/zustand/learn/guides/beginner-typescript.md
- 출처: .ref/zustand/learn/guides/advanced-typescript.md

## 5. selector 쪽 TS ergonomics는 "typed selector + `useShallow` + 필요시 `createWithEqualityFn`" 순서로 읽는 편이 맞다

- beginner 가이드는 단일 field selector로 autocomplete와 오타 방지를 얻는 기본 패턴을 보여 준다.
- 여러 필드를 object로 묶어 읽을 때는 `useShallow`를 권장하며, 이는 타입 안정성과 rerender 제어를 동시에 챙기는 예시로 제시된다.
- derived state도 store에 중복 저장하지 않고 selector에서 계산하는 패턴을 TS와 함께 설명한다.
- `createWithEqualityFn`은 "항상 custom equality가 필요할 때"의 확장형으로 소개되지만, beginner 가이드도 흔한 패턴은 아니라고 톤을 낮춘다.

실무 해석:

- TypeScript 관점에서 selector의 핵심 가치는 값 타입 추론과 필드 자동완성이다.
- custom equality는 기본 도구가 아니라, typed selector와 `useShallow`로 해결되지 않을 때만 올리는 선택지에 가깝다.

- 출처: .ref/zustand/learn/guides/beginner-typescript.md

## 6. selector auto-generation은 공식 권장 selector 모델을 유지하면서 호출 문법만 줄이는 DIY helper 패턴이다

- auto-generating-selectors 가이드는 "property나 action을 읽을 때 selector를 권장한다"는 전제를 먼저 둔다.
- 그 위에 `createSelectors` helper를 만들어 `store.use.bears()` 같은 형태의 자동 생성 selector를 붙이는 방식을 제시한다.
- bound store용 구현은 `UseBoundStore<StoreApi<object>>`, vanilla store용 구현은 `StoreApi<object>`와 `useStore`를 이용한다.
- 구현은 `Object.keys(store.getState())`를 돌며 `use` namespace를 채우는 단순한 타입 확장 패턴이다.
- 같은 문서는 third-party 대안도 함께 나열하지만, 순서는 어디까지나 "직접 helper를 만들 수 있다"가 먼저다.

실무 해석:

- 반복 selector 작성이 너무 많을 때는 useful한 절충안이지만, selector가 코드에서 명시적으로 보이지 않는다는 비용도 있다.
- store shape가 안정적이고 팀이 `.use.<key>()` 패턴에 합의했을 때만 도입하는 편이 낫다.

- 출처: .ref/zustand/learn/guides/auto-generating-selectors.md

## 7. middleware typing의 핵심 개념은 higher-kinded mutator와 `StateCreator`의 mutator 슬롯이다

- advanced 가이드는 custom middleware typing이 어려운 이유와 해법을 "higher-kinded mutator" 개념으로 설명한다.
- middleware가 store type을 바꾸지 않으면 `StateCreator<T, Mps, Mcs>`를 그대로 감싸는 logger 형태로 적을 수 있다.
- store type을 바꾸는 middleware는 `Mutate`, `StoreMutators`, `StoreMutatorIdentifier`와 module augmentation까지 써서 새 필드를 타입에 반영한다.
- 같은 문서의 mutator reference는 공식 middleware 식별자를 정리한다: `devtools`, `persist`, `immer`, `subscribeWithSelector`, `redux`; `combine`은 mutator가 없다.
- slice pattern에도 이 개념이 그대로 적용돼, middleware가 있으면 `StateCreator<MyState, Mutators, [], MySlice>`로 slice 타입을 확장하라고 안내한다.

실무 해석:

- 대부분 팀은 여기까지 직접 작성할 일은 적지만, slice + middleware + shared helper가 겹치기 시작하면 결국 이 레이어를 이해해야 한다.
- TS 에러가 `StateCreator`와 mutator tuple 주변에서 나기 시작하면, 그건 보통 "middleware가 store type을 어떻게 바꾸는지"를 다시 맞춰야 한다는 뜻이다.

- 출처: .ref/zustand/learn/guides/advanced-typescript.md

## 8. 설계 체크리스트

- 기본 store는 `create<T>()(...)`로 충분한가, 아니면 `combine`/`redux`처럼 state-creating middleware가 더 자연스러운가?
- creator 초기화 구간에서 `get()`을 동기 호출하고 있지 않은가?
- reset/props/test/util에 재사용할 타입을 `typeof initialState`나 `ExtractState`로 뽑고 있는가?
- vanilla store가 많다면 bounded `useStore` helper를 공통화할 가치가 있는가?
- selector 반복이 너무 많다면 auto-generated selector helper 도입이 실제로 코드를 줄이는가?
- slice와 middleware를 함께 쓴다면 `StateCreator` mutator tuple이 실제 stack과 맞는가?
- dynamic `replace` flag를 다룰 때 `Parameters<typeof store.setState>` 같은 안전장치를 쓰고 있는가?
