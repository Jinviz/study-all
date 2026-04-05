# Zustand Store Composition & Boundaries

리서치 기준일: 2026-04-05

## 1. 공식 기본값은 "앱 전역 상태는 single store, 구조화는 slices"다

- `flux-inspired-practice`는 애플리케이션의 global state를 single Zustand store에 두는 것을 권장한다.
- store가 커지면 이 single store를 여러 slice로 나눠 모듈화하라고 바로 이어서 안내한다.
- 즉 Zustand 문맥에서 "single store"는 파일 하나에 모든 코드를 몰아넣으라는 뜻이 아니라, 최종적으로는 하나의 bounded store contract 아래에서 상태를 관리하라는 방향에 가깝다.
- 이 계약 안에서 state와 action을 colocate하고, 업데이트는 `set`/`setState`를 통해서만 수행하는 것이 기본 규약이다.

실무 해석:

- feature가 늘어날수록 store를 여러 개로 무작정 쪼개기보다, 먼저 "같은 전역 계약 아래 있어야 하는가"를 보고 slice로 쪼개는 편이 Zustand 기본 철학과 맞다.
- 전역 상태 ownership은 하나로 두고, 구현 모듈만 나누는 것이 slices 패턴의 핵심이다.

- 출처: .ref/zustand/learn/guides/flux-inspired-practice.md
- 출처: .ref/zustand/learn/guides/slices-pattern.md

## 2. slices 패턴은 "작은 store들을 따로 운영"하는 것이 아니라 "하나의 bounded store를 조립"하는 방식이다

- `slices-pattern` 문서는 개별 slice creator를 만든 뒤 `create((...a) => ({ ...sliceA(...a), ...sliceB(...a) }))`로 하나의 bounded store에 합친다.
- 각 slice는 자신이 소유한 state와 action을 정의하되, 최종 소비는 합쳐진 store hook 하나를 통해 이뤄진다.
- 여러 slice를 한 번에 업데이트해야 할 때는 별도 slice creator에서 `get().addBear()` / `get().addFish()`처럼 다른 action을 호출하는 composite action을 만들 수 있다.
- 이 패턴은 Zustand가 권장하는 single store 원칙과 모듈화를 동시에 만족시키는 공식 해법이다.

실무 해석:

- slice 경계는 reducer 단위가 아니라 feature/도메인 단위로 잡는 편이 자연스럽다.
- cross-slice action이 많아진다면 slice를 더 잘게 쪼갠 것이 아니라, 경계를 잘못 자른 신호일 수 있다.

- 출처: .ref/zustand/learn/guides/slices-pattern.md
- 출처: .ref/zustand/learn/guides/flux-inspired-practice.md

## 3. middleware는 slice 안이 아니라 결합된 root store에만 적용해야 한다

- `slices-pattern` 문서는 middleware를 combined store에 적용하는 예시를 보여 준다.
- 그리고 middleware를 individual slice 내부에 적용하면 unexpected issues가 생길 수 있다고 명시한다.
- 즉 slice는 상태 조각과 action 정의의 단위이고, middleware stack은 최종 store contract의 단위다.

실무 해석:

- persist, devtools, immer 같은 middleware를 feature slice마다 따로 넣기 시작하면 mutator 순서와 동작 범위가 불명확해진다.
- "어떤 slice가 아니라 어떤 최종 store가 이 middleware를 가진다"로 사고하는 편이 안전하다.

- 출처: .ref/zustand/learn/guides/slices-pattern.md

## 4. `combine`은 architecture primitive라기보다 "작은 cohesive store를 빠르게 만들기 위한 조합 헬퍼"에 가깝다

- `combine` middleware는 initial state와 additional state creator를 합쳐 cohesive state creator를 만든다.
- 핵심 장점은 타입을 자동 추론해 `create`/`createStore`의 curried generic을 줄여 준다는 점이다.
- reference 예시는 `position` initial state 위에 `setPosition` action을 얹는 작은 store를 보여 준다.
- tic-tac-toe 튜토리얼도 같은 이유로 `combine`을 써서 `history`, `currentMove` 같은 상태와 setter를 빠르게 조립한다.

실무 해석:

- `combine`은 feature store 하나를 빠르게 시작하거나 튜토리얼/작은 모듈을 설명할 때 유용하다.
- 반대로 여러 feature slice를 길게 조합하는 구조에서는 `combine` 하나보다 명시적인 slice creator 합성이 store boundary를 더 잘 드러낼 수 있다.

- 출처: .ref/zustand/reference/middlewares/combine.md
- 출처: .ref/zustand/learn/guides/tutorial-tic-tac-toe.md

## 5. tic-tac-toe 튜토리얼은 "공유가 필요한 곳까지 state를 끌어올리는 것"이 boundary 설계의 핵심임을 보여 준다

- 튜토리얼은 각 `Square`가 따로 state를 가지는 대신, 공유 판단이 필요한 `Board`가 `squares`를 소유해야 한다고 설명한다.
- 이유는 여러 child 간 통신과 winner 계산이 필요하기 때문이다. 공식 표현대로 shared state는 가장 가까운 공통 부모에 둔다.
- 이후 time-travel이 필요해지자 `squares`보다 상위 개념인 `history`를 top-level `Game`으로 다시 끌어올린다.
- 즉 boundary는 "어디서 처음 쓰였는가"가 아니라 "누가 coordination truth를 소유해야 하는가"로 정해진다.

실무 해석:

- Zustand store 경계도 같다. 여러 feature가 함께 판단해야 하는 상태는 더 높은 owner store로 올리고, leaf-local UI state는 아래에 남기는 편이 낫다.
- 너무 아래에 두면 cross-component sync가 어려워지고, 너무 위에 두면 불필요한 전역 계약이 생긴다.

- 출처: .ref/zustand/learn/guides/tutorial-tic-tac-toe.md

## 6. 좋은 store boundary는 "원본 상태는 저장하고, 파생 상태는 계산한다"를 지킨다

- 튜토리얼 후반부는 `xIsNext`가 `currentMove`의 짝수/홀수 여부로 항상 계산 가능하므로 별도 state로 저장할 필요가 없다고 정리한다.
- 이 정리는 redundant state를 줄여 bug를 줄이고 코드를 이해하기 쉽게 만든다고 설명한다.
- 같은 흐름에서 `currentSquares`도 `history[currentMove]`로 계산한다.
- 즉 store는 원본 사실과 업데이트 진입점에 집중하고, 파생 가능한 값은 selector나 render 단계에서 계산하는 쪽이 권장된다.

실무 해석:

- slice를 쪼갤 때도 "이 값을 저장할지, 이미 다른 state에서 계산할지"를 먼저 따져야 한다.
- 파생 상태를 별도 slice에 저장하기 시작하면 cross-slice sync 비용이 커지고 boundary가 흐려진다.

- 출처: .ref/zustand/learn/guides/tutorial-tic-tac-toe.md

## 7. 설계 체크리스트

- 이 전역 상태는 single bounded store 아래 두는 편이 맞는가, 아니면 scoped/dynamic store가 필요한가?
- 지금 나누려는 단위가 실제 feature boundary인가, 아니면 단순 파일 분할인가?
- slice 간 action 호출이 잦다면 경계를 다시 그어야 하지 않는가?
- middleware를 개별 slice가 아니라 최종 combined store에만 적용하고 있는가?
- 저장하는 값이 coordination truth인가, 아니면 selector로 계산 가능한 redundant state인가?
