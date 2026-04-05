# Zustand State Updates & Immutable Semantics

리서치 기준일: 2026-04-05

## 1. Zustand 업데이트의 기본 규칙은 "immutable update + top-level shallow merge"다

- Zustand는 React의 `useState`처럼 state를 immutable하게 다뤄야 한다.
- 다만 객체 store에서는 `set`이 top-level에서 shallow merge를 수행하므로, 흔한 flat update에서는 `...state`를 직접 펼치지 않아도 된다.
- 즉 `set((state) => ({ count: state.count + 1 }))`는 `set((state) => ({ ...state, count: state.count + 1 }))`와 같은 목적을 더 짧게 표현한 것이다.
- 이 편의는 "한 단계"까지만 적용된다. nested object를 건드릴 때는 각 단계에서 새 객체를 만들어 직접 merge해야 한다.
- 이 규칙은 React hook store인 `create`와 vanilla store인 `createStore`에 동일하게 적용된다.

- 출처: .ref/zustand/learn/guides/immutable-state-and-merging.md
- 출처: .ref/zustand/learn/guides/updating-state.md
- 출처: .ref/zustand/reference/apis/create.md
- 출처: .ref/zustand/reference/apis/create-store.md

## 2. 데이터 형태에 따라 update 방식이 달라진다

### object store

- object를 state에 넣을 때는 mutable한 값을 직접 바꾸지 말고 새 object를 만들어 넣어야 한다.
- flat field update는 shallow merge가 기본이므로 부분 patch가 간단하다.
- 반대로 `replace: true`를 쓰면 기존 nested data를 버리고 전체 state를 교체하므로, 완전 교체가 필요한 경우에만 조심해서 써야 한다.

### primitive root state

- root state가 number/string/boolean 같은 primitive면 부분 merge 개념이 없다.
- 문서는 primitive 값을 "직접 새 값으로 할당"하고, 전체 교체가 필요하므로 `replace`를 `true`로 두는 예시를 사용한다.

### array root state

- array 역시 mutable하므로 새 array를 만들어 넣어야 한다.
- root가 array일 때도 전체 교체가 자연스러우므로 `replace: true`가 기본 패턴이다.
- 문서는 `push`, `splice`, `sort` 같은 mutable 연산 대신 spread, `concat`, `filter`, `map`, `toSpliced`, `toSorted`, `toReversed` 같은 immutable 연산을 권장한다.

실무 해석:

- Zustand의 update ergonomics는 "object root store에 flat field를 patch하는 경우"에 가장 좋다.
- root를 primitive나 array로 잡으면 API는 더 작아질 수 있지만, partial merge 이점은 줄고 `replace`를 더 자주 의식해야 한다.

- 출처: .ref/zustand/reference/apis/create.md
- 출처: .ref/zustand/reference/apis/create-store.md

## 3. nested object는 자동으로 깊게 merge되지 않는다

- `set`의 merge는 one-level only다.
- 따라서 `state.deep.nested.obj.count` 같은 값을 바꾸려면 각 중간 객체를 spread로 복사하면서 내려가야 한다.
- 문서는 이 수동 spread 패턴을 baseline으로 두고, deeply nested update가 길어질 때는 Immer, optics-ts, Ramda 같은 보조 도구를 대안으로 소개한다.
- 다만 어떤 도구를 쓰든 핵심 의미는 같다. 기존 참조를 직접 mutate하는 것이 아니라, 새로운 state shape를 만들어 store에 반영해야 한다.

실무 해석:

- nested object가 자주 바뀌는 store라면 "이 구조가 너무 깊지 않은가"를 먼저 점검하는 편이 낫다.
- helper library를 붙이기 전에 state shape를 평탄화하거나 slice 경계를 나누는 것이 더 단순할 수 있다.

- 출처: .ref/zustand/learn/guides/updating-state.md
- 출처: .ref/zustand/learn/guides/immutable-state-and-merging.md

## 4. `Map`과 `Set`은 "새 인스턴스"가 핵심이다

- `Map`과 `Set`은 자체적으로 mutable한 자료구조다.
- Zustand에서 이들을 안전하게 쓰려면 update할 때마다 `new Map(state.foo)` 또는 `new Set(state.bar)`로 새 인스턴스를 만든 뒤 수정해야 한다.
- 기존 `Map`/`Set`을 그대로 mutate하면 참조가 유지되므로, 문서 기준으로는 change detection이 되지 않아 rerender가 일어나지 않는다.
- empty `Map`/`Set` 초기화 시에는 TypeScript가 `never[]`로 추론하지 않도록 타입 힌트를 주는 패턴도 함께 권장된다.

실무 해석:

- `Map`/`Set`은 "성능상 편해 보여서" 넣기 쉽지만, update discipline이 object/array보다 더 엄격하다.
- selector가 `Map`/`Set` 자체를 읽는다면 참조 안정성 규칙을 어기기 쉬우므로, team rule로 새 인스턴스 생성 패턴을 고정하는 편이 안전하다.

- 출처: .ref/zustand/learn/guides/maps-and-sets-usage.md

## 5. no-store-actions 패턴은 update semantics를 바꾸지 않고 API 조직만 바꾼다

- 공식 권장 기본값은 "state와 action을 store 안에 colocate"하는 방식이다.
- 대안으로 action을 module level에 분리해서 `useBoundStore.setState(...)`를 직접 호출하는 패턴도 제시한다.
- 문서가 꼽는 장점은 hook 없이 action을 호출할 수 있다는 점과 code splitting을 돕는다는 점이다.
- 이 선택은 어디에 action을 둘지에 대한 문제이지, immutable update 규칙 자체를 바꾸지는 않는다. 외부 action도 결국 `setState` 규약을 그대로 따라야 한다.

실무 해석:

- 외부 action은 imperative integration이나 분리 배포에 유용하지만, store API가 흩어지기 쉬우므로 공개 action surface를 의식적으로 관리하는 편이 낫다.
- 팀 문서화가 약하면 "어떤 업데이트는 store 안, 어떤 업데이트는 module 함수" 식으로 섞여 discoverability가 떨어질 수 있다.

- 출처: .ref/zustand/learn/guides/practice-with-no-store-actions.md
- 출처: .ref/zustand/reference/apis/create.md

## 6. 설계 체크리스트

- 지금 update 대상이 flat field인가, nested object인가, primitive/array root인가?
- shallow merge로 충분한가, 아니면 `replace: true`가 필요한 전체 교체인가?
- array, `Map`, `Set`을 새 인스턴스로 만들고 있는가?
- nested path update가 반복된다면 state shape 자체를 평탄화할 여지는 없는가?
- action을 store 안에 둘지 module level로 뺄지 팀 기준이 분명한가?
