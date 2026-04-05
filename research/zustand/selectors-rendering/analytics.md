# Zustand Selectors, Equality & Render Optimization

리서치 기준일: 2026-04-05

## 1. 기본 구독 모델은 "selector + 기본 equality"이고, 문서 기준 기본 비교는 `Object.is`다

- Zustand 문서는 store를 읽을 때 selector를 기본 경로로 둔다.
- computed selector는 "출력이 바뀌었는가"에 따라 rerender를 결정하는데, `useShallow` 가이드는 이 기본 비교를 `Object.is`라고 설명한다.
- 그래서 primitive나 기존 참조를 그대로 돌려주는 selector는 단순하지만, 매번 새 object/array를 만드는 selector는 값 의미가 같아도 rerender를 일으킬 수 있다.
- `reference/index.md`도 `useShallow`를 "selector에서 stable reference를 derive"하는 도구로 설명한다. 즉 문제의 중심은 selector 결과의 참조 안정성이다.

- 출처: .ref/zustand/learn/guides/prevent-rerenders-with-use-shallow.md
- 출처: .ref/zustand/reference/index.md
- 출처: .ref/zustand/reference/hooks/use-shallow.md

## 2. `useShallow`는 "shallow equal한 계산 결과"를 안정화하는 첫 번째 선택지다

- `useShallow(selector)`는 selector 자체를 shallow 비교 기반으로 memoize한 버전을 돌려준다.
- 공식 예시는 `Object.keys(state)`처럼 호출마다 새 array를 만드는 computed selector에서 unnecessary rerender를 줄이는 데 `useShallow`를 쓴다.
- beginner TypeScript 가이드는 여러 필드를 한 번에 읽으려고 object를 반환할 때도 `useShallow`를 권장한다.
- v5 migration도 shallow use case라면 custom equality보다 먼저 `useShallow`를 대안으로 제시한다.

실무 해석:

- 여러 필드를 object/tuple로 묶어 읽고 싶을 때는 whole-store subscription보다 `useShallow`가 기본값에 가깝다.
- selector 결과가 shallow equal이면 렌더를 건너뛰고, 동시에 selector 호출부는 `create` 기반 표준 API를 그대로 유지할 수 있다.

- 출처: .ref/zustand/reference/hooks/use-shallow.md
- 출처: .ref/zustand/learn/guides/prevent-rerenders-with-use-shallow.md
- 출처: .ref/zustand/learn/guides/beginner-typescript.md
- 출처: .ref/zustand/reference/migrations/migrating-to-v5.md

## 3. `shallow`는 top-level equality 도구이지 deep equality 도구가 아니다

- `shallow(a, b)`는 top-level property만 비교한다.
- primitive에는 `Object.is`와 같은 결과를 내지만, object/Map/Set처럼 새 참조라도 top-level 값이 같으면 `true`가 될 수 있다.
- 반대로 nested object가 있으면 내부 참조가 달라지는 순간 `false`가 된다.
- 문서는 prototype이 다르면 값이 같아 보여도 `false`가 된다고 명시한다.

실무 해석:

- `shallow`는 "flat object, flat array, Map/Set의 표면적 동등성"에는 유용하지만, 깊은 구조를 감추는 만능 비교가 아니다.
- selector 결과에 nested object를 넣고 `shallow`만 믿으면, 기대보다 rerender가 많거나 적은 이유를 헷갈릴 수 있다.

- 출처: .ref/zustand/reference/apis/shallow.md

## 4. v5에서는 "stable selector outputs"가 성능 최적화를 넘어 안전성 조건이 됐다

- migration 문서는 v5가 React 기본 동작에 더 가깝게 바뀌었다고 설명한다.
- 이 변경 때문에 selector가 새 참조를 계속 반환하면 infinite loop가 날 수 있다.
- 대표 예시가 `[state.searchValue, state.setSearchValue]`처럼 배열을 바로 반환하는 경우다.
- `state.action ?? () => {}`처럼 selector 안에서 fallback 함수를 새로 만드는 것도 같은 문제를 만든다.
- 해결책은 `useShallow`로 stable reference를 만들거나, selector가 미리 선언된 fallback reference를 반환하도록 바꾸는 것이다.

실무 해석:

- v4에서는 "좀 비효율적이지만 돌아가던" selector가 v5에서는 bug surface가 될 수 있다.
- 그래서 selector 리뷰 기준은 "불필요한 rerender를 줄이는가"에서 끝나지 않고, "새 참조를 매 render 생성하지 않는가"까지 올라간다.

- 출처: .ref/zustand/reference/migrations/migrating-to-v5.md

## 5. custom equality가 꼭 필요하면 `traditional` entrypoint가 공식 escape hatch다

- v5 migration은 `create`가 custom equality function을 더 이상 지원하지 않는다고 명시한다.
- bound store에서 custom equality가 필요하면 `createWithEqualityFn`을 쓰고, vanilla store를 React에 연결할 때는 `useStoreWithEqualityFn`을 쓴다.
- 두 API 모두 `zustand/traditional`에 있고, `use-sync-external-store` peer dependency가 필요하다.
- `createWithEqualityFn`의 equality 기본값은 `Object.is`지만, `shallow` 같은 함수를 넘겨 rerender 제어를 바꿀 수 있다.

실무 해석:

- shallow selector 안정화 정도면 `useShallow`가 더 가볍다.
- store 전체에서 equality 전략을 계속 바꿔야 하거나, v4-style custom equality surface를 유지해야 할 때만 `traditional` 계열로 간다.
- 특히 vanilla store를 scoped/context 패턴으로 쓰는 경우에는 `useStoreWithEqualityFn`이 대응 수단이다.

- 출처: .ref/zustand/reference/apis/create-with-equality-fn.md
- 출처: .ref/zustand/reference/hooks/use-store-with-equality-fn.md
- 출처: .ref/zustand/reference/migrations/migrating-to-v5.md

## 6. 문서가 암묵적으로 미는 우선순위는 "selector shape 개선 → `useShallow` → custom equality"다

- Learn 가이드는 먼저 selector 사용을 권장한다.
- 여러 값을 한 번에 읽는 경우에는 whole-store subscription보다 `useShallow`를 붙인 selector를 보여 준다.
- migration 문서도 shallow use case에는 `createWithEqualityFn`보다 `useShallow`를 대안으로 먼저 제시한다.
- 따라서 equality 문제를 만났을 때 첫 질문은 "selector 결과 shape를 더 안정적으로 만들 수 있는가"이지, 바로 custom comparator를 도입할 것인가가 아니다.

- 출처: .ref/zustand/learn/guides/prevent-rerenders-with-use-shallow.md
- 출처: .ref/zustand/learn/guides/beginner-typescript.md
- 출처: .ref/zustand/reference/migrations/migrating-to-v5.md

## 7. 설계 체크리스트

- selector가 primitive나 기존 참조를 그대로 반환하는가, 아니면 매번 새 object/array/function을 만들고 있는가?
- 여러 필드를 묶어 읽는다면 whole-store 구독 대신 `useShallow`로 충분한가?
- `shallow` 비교 대상이 flat shape인가, nested object 때문에 결국 `false`가 날 구조인가?
- v5에서 tuple/object/fallback function selector가 stable reference를 보장하는가?
- custom equality가 정말 필요한가, 아니면 selector shape 조정으로 끝낼 수 있는가?
- `traditional` 계열을 쓰면 `use-sync-external-store` peer dependency와 entrypoint 분리가 허용되는가?
