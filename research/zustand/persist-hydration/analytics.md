# Zustand Persistence, Rehydration & Storage

리서치 기준일: 2026-04-05

## 1. `persist`는 store 바깥에 "저장소 계층"을 붙이는 middleware다

- `persist`는 store state를 page reload나 application restart 이후에도 유지하기 위한 middleware다.
- 기본 저장소는 `createJSONStorage(() => localStorage)`다.
- 옵션의 중심은 `name`, `storage`, `partialize`, `onRehydrateStorage`, `version`, `migrate`, `merge`, `skipHydration`이다.
- 즉 persist는 상태 관리 모델을 바꾸기보다, store snapshot을 어떤 형식으로 어떤 타이밍에 저장하고 되살릴지를 정의하는 계층에 가깝다.

실무 해석:

- persistence 설계의 핵심은 "무엇을 저장할지"보다 먼저 "무엇을 저장하면 안 되는지"를 정하는 것이다.
- action, 임시 derived state, request-scoped 값까지 무심코 저장하면 hydration 이후 state contract가 흐려질 수 있다.

- 출처: .ref/zustand/reference/middlewares/persist.md
- 출처: .ref/zustand/reference/integrations/persisting-store-data.md

## 2. persistence 옵션의 실질적인 의미는 각각 다르다

### `name`

- 필수 옵션이며 storage key가 된다.
- 문서는 unique name이어야 한다고 반복해서 설명한다.

### `storage`

- 기본은 localStorage지만, `createJSONStorage`를 통해 sessionStorage, AsyncStorage, URL search params, URL hash, custom storage engine으로 바꿀 수 있다.
- storage는 persist의 물리적 backend를 교체하는 지점이다.

### `partialize`

- 저장할 필드만 남기거나 제외할 필드를 제거하는 함수다.
- state 전체를 그대로 저장하지 않고 persistence boundary를 분리하는 데 쓴다.

### `version` + `migrate`

- storage schema가 깨지는 변경이 생기면 version을 올리고 migrate로 이전 persisted state를 새 구조로 변환한다.
- version mismatch가 나면 stored value는 기본적으로 그대로 쓰이지 않는다.

### `merge`

- rehydrate 시 persisted state와 current state를 합치는 로직이다.
- 기본은 shallow merge라서 partially persisted nested object에는 불충분할 수 있다.

### `onRehydrateStorage`

- hydration 시작/종료 시점에 부가 로직을 붙일 수 있다.
- hydration 완료 flag, 로깅, 에러 처리 같은 운영 훅으로 쓰기 좋다.

### `skipHydration`

- 초기화 시 자동 hydration을 막고 수동 `rehydrate()` 호출로 넘긴다.
- 문서가 직접 SSR용으로 유용하다고 설명한다.

- 출처: .ref/zustand/reference/middlewares/persist.md
- 출처: .ref/zustand/reference/integrations/persisting-store-data.md

## 3. `partialize`, `merge`, `version`/`migrate`는 서로 다른 문제를 푼다

- `partialize`는 "저장 범위"를 줄이는 문제다.
- `merge`는 "되살릴 때 현재 초기 state와 어떻게 합칠지"의 문제다.
- `version`/`migrate`는 "저장된 과거 구조를 현재 구조로 어떻게 변환할지"의 문제다.
- 문서 예시상 nested object를 일부만 저장한 경우 shallow merge는 누락 필드를 날릴 수 있으므로 custom deep merge가 필요하다.
- 반대로 schema rename 같은 변화는 merge가 아니라 migrate로 해결해야 한다.

실무 해석:

- 이 셋을 한 도구로 보지 않는 편이 좋다.
- 저장 대상을 줄이는 일과 schema evolution을 섞으면 "왜 값이 사라졌는지" 추적이 어려워진다.

- 출처: .ref/zustand/reference/middlewares/persist.md
- 출처: .ref/zustand/reference/integrations/persisting-store-data.md

## 4. custom storage의 핵심은 "persist 인터페이스를 다른 저장소에 매핑"하는 것이다

- URL hash/search params 예시는 storage를 `getItem`/`setItem`/`removeItem` 인터페이스로 감싸서 persist에 연결한다.
- integration 문서는 IndexedDB나 기타 storage가 기본 API와 다르면 custom storage object를 만들어 `createJSONStorage`로 감싸라고 설명한다.
- `createJSONStorage`는 reviver/replacer도 받을 수 있어 serialization/deserialization을 제어할 수 있다.
- JSON이 직접 지원하지 않는 타입은 custom serialization이나 third-party serializer를 써야 한다고 설명한다.

실무 해석:

- persist는 localStorage 전용 기능이 아니라 "storage adapter" 패턴으로 보는 편이 정확하다.
- URL, sessionStorage, AsyncStorage, IndexedDB를 같은 store 설정 아래 바꿔 끼울 수 있다는 점이 운영상 강점이다.

- 출처: .ref/zustand/learn/guides/connect-to-state-with-url-hash.md
- 출처: .ref/zustand/reference/middlewares/persist.md
- 출처: .ref/zustand/reference/integrations/persisting-store-data.md

## 5. hydration은 저장소 종류에 따라 시점이 달라지고, async storage는 초기 렌더를 흔들 수 있다

- integration 문서는 hydration을 "persisted state를 읽어 current state와 merge하는 과정"으로 정의한다.
- synchronous storage는 store 생성 시점에 바로 hydration된다.
- asynchronous storage는 microtask에서 나중에 hydration되므로, 초기 render 시점에는 default state가 먼저 보일 수 있다.
- 문서가 직접 든 예시는 auth 상태다. default가 "로그아웃"인데 async hydration 전이라 실제 persisted 로그인 상태를 아직 못 읽어, UI가 잘못 판단할 수 있다.

실무 해석:

- async storage를 쓰는 순간 "persisted state가 page load에서 항상 즉시 available하다"는 가정을 버려야 한다.
- 첫 paint에서 persisted 값이 꼭 필요하면 hydration 완료 전 fallback/loading 상태를 분리해야 한다.

- 출처: .ref/zustand/reference/integrations/persisting-store-data.md

## 6. hydration readiness를 다루는 공식 도구는 `rehydrate`, `hasHydrated`, hydrate listeners다

- Persist API는 `rehydrate`, `hasHydrated`, `onHydrate`, `onFinishHydration`, `clearStorage`, `getOptions`, `setOptions`를 제공한다.
- FAQ는 hydration 완료 여부를 다루는 두 가지 패턴을 보여 준다.
- 첫째, `onRehydrateStorage`로 `_hasHydrated` 같은 필드를 store에 넣어 UI gating에 쓴다.
- 둘째, `persist.onHydrate`, `persist.onFinishHydration`, `persist.hasHydrated`를 조합한 custom hook으로 hydration 상태를 관리한다.
- `skipHydration: true`를 사용하면 초기 hydration을 막고, 적절한 타이밍에 `persist.rehydrate()`를 직접 호출할 수 있다.

실무 해석:

- hydration readiness는 React state처럼 다뤄야 한다. "언젠가 되겠지"로 두면 flicker와 mismatch가 난다.
- store 값 자체와 hydration 상태를 분리해 생각해야 SSR/async storage 문제가 명확해진다.

- 출처: .ref/zustand/reference/integrations/persisting-store-data.md
- 출처: .ref/zustand/reference/middlewares/persist.md

## 7. SSR과 Next.js에서는 automatic hydration보다 timing control이 더 중요해진다

- `persist` 문서는 `skipHydration`이 SSR 앱에 유용하다고 직접 명시한다.
- integration 문서는 Next.js에서 browser-derived persisted 값 때문에 server/client render 결과가 달라지면 hydration warning이 발생한다고 설명한다.
- 제안하는 해결 방향은 컴포넌트가 store 값을 즉시 렌더하지 않고, client effect 이후에 읽도록 custom hook으로 한 번 지연시키는 방식이다.
- Next.js 가이드는 general rule로 per-request store와 동일한 server/client 초기값을 강조한다.

실무 해석:

- SSR 환경에서 persist는 단순 "브라우저에 저장하면 끝"이 아니라 render timing 문제다.
- server render 단계에서는 browser storage를 truth로 볼 수 없으므로, hydration 전 UI와 hydration 후 UI를 어떻게 연결할지 결정해야 한다.

- 출처: .ref/zustand/reference/middlewares/persist.md
- 출처: .ref/zustand/reference/integrations/persisting-store-data.md
- 출처: .ref/zustand/learn/guides/nextjs.md
- 출처: .ref/zustand/learn/guides/ssr-and-hydration.md

## 8. v5에서는 persist가 store 생성 시 초기 state를 자동 저장하지 않는다

- migration 문서는 v4까지 persist가 store creation 시 initial state를 storage에 써 두던 동작이 v5와 v4.5.5에서 제거됐다고 명시한다.
- 따라서 v5에서는 "store만 만들면 초기 snapshot이 storage에 들어가 있다"는 가정을 하면 안 된다.
- 문서 표현대로, 필요하면 store 생성 후 state를 명시적으로 설정해야 한다.

실무 해석:

- seed data를 storage에 자동로 남기던 코드나 테스트는 v5에서 조용히 동작이 달라질 수 있다.
- persist는 now/at-creation side effect라기보다 "실제 state transition 이후 기록"에 더 가깝게 이해하는 편이 안전하다.

- 출처: .ref/zustand/reference/migrations/migrating-to-v5.md

## 9. 설계 체크리스트

- 정말 persistence가 필요한 원본 상태만 저장하고 있는가?
- `partialize`, `merge`, `version`/`migrate`의 역할을 섞지 않고 있는가?
- async storage 사용 시 initial render가 default state로 먼저 보일 수 있음을 감안했는가?
- hydration readiness를 `hasHydrated`/listener/flag로 명시적으로 다루고 있는가?
- SSR/Next.js에서 automatic hydration 대신 `skipHydration` + manual `rehydrate`가 필요한가?
- nested object partial persistence라면 shallow merge로 필드가 사라지지 않는가?
- v5 기준으로 store creation 시 초기 state가 자동 저장되지 않는다는 점을 반영했는가?
