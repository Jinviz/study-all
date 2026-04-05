# Zustand SSR, Next.js & Initialization

리서치 기준일: 2026-04-05

## 1. Next.js에서 Zustand의 첫 전제는 "store는 module state"라는 점이다

- Next.js 가이드는 Zustand store를 global variable, 즉 module state라고 직접 설명한다.
- 이 특성 때문에 Next.js 서버가 여러 요청을 동시에 처리할 때 store를 전역 singleton으로 두면 request 간 공유가 생길 수 있다.
- 그래서 공식 권장은 **No global stores**다. store는 request마다 새로 만들어야 한다.

실무 해석:

- CSR 앱에서 편했던 `export const useStore = create(...)` 패턴을 Next.js 서버 경계까지 그대로 들고 가면 오염 위험이 생긴다.
- Next.js에서 핵심은 "전역 hook store를 바로 export"가 아니라 "store factory를 만들고 boundary에서 주입"이다.

- 출처: .ref/zustand/learn/guides/nextjs.md

## 2. SSR의 핵심 불변식은 "서버와 클라이언트가 같은 초기 출력을 만들어야 한다"는 점이다

- Next.js 가이드는 앱이 서버에서 한 번, 클라이언트에서 다시 한 번 렌더되므로 두 출력이 다르면 hydration error가 난다고 설명한다.
- SSR & Hydration 가이드는 `hydrateRoot`에 넘기는 React tree가 서버 출력과 같은 마크업을 만들어야 한다고 경고한다.
- 흔한 hydration error 원인으로는 `typeof window !== 'undefined'` 분기, `window.matchMedia` 같은 browser-only API 사용, 서버와 클라이언트의 서로 다른 데이터 렌더링이 직접 적혀 있다.
- 따라서 store도 "서버에서 초기화한 값"과 "클라이언트에서 다시 만든 값"이 같아야 한다.

실무 해석:

- Zustand 문제처럼 보이는 hydration mismatch의 상당수는 사실 "같은 store를 서로 다른 초기값으로 두 번 만들었다"는 문제다.
- 초기값에 시간, 랜덤값, 브라우저 상태를 섞고 싶다면 hydration 이후 effect로 옮기거나, 서버에서 계산한 값을 props로 넘겨 둘 다 동일하게 써야 한다.

- 출처: .ref/zustand/learn/guides/nextjs.md
- 출처: .ref/zustand/learn/guides/ssr-and-hydration.md

## 3. 공식 Next.js 패턴은 `createStore` 기반 factory + client Context provider다

- Next.js 가이드는 `createStore`로 vanilla store factory를 만들고, 이를 React Context provider를 통해 주입하는 패턴을 제시한다.
- provider 안에서는 `useState(() => createCounterStore())`를 써서 client rerender 동안 store가 한 번만 만들어지게 한다.
- consumer는 `useStore(contextStore, selector)` 형태로 읽는다.
- 가이드가 이렇게 하는 이유는 request마다 새 store를 만들면서도, client side rerender에는 같은 instance를 유지하려는 데 있다.

실무 해석:

- Next.js에서 React-bound store hook보다 vanilla store + provider 조합이 더 자주 나오는 이유가 여기 있다.
- store 생성 시점과 store 소비 시점을 분리해야 request scope와 client stability를 동시에 만족시킬 수 있다.

- 출처: .ref/zustand/learn/guides/nextjs.md
- 출처: .ref/zustand/reference/hooks/use-store.md

## 4. App Router와 RSC에서는 "store를 client boundary 아래로 내린다"가 핵심 제약이다

- Next.js 가이드는 **React Server Components should not read from or write to the store**라고 명시한다.
- 이유는 RSC가 hook이나 context를 쓸 수 없고, stateful client container가 아니기 때문이다.
- App Router는 aggressive server caching을 쓰므로, RSC 쪽에서 mutable module state를 건드리는 방식은 아키텍처와도 맞지 않는다.
- 따라서 App Router에서는 store provider를 client component로 두고, server component는 초기 props를 계산해 넘기는 쪽이 기본 설계가 된다.

실무 해석:

- App Router에서 store는 "서버에서 공유하는 데이터 레이어"가 아니라 "클라이언트 상호작용을 담는 boundary-local container"다.
- RSC는 store source가 아니라 input producer 역할에 더 가깝다.

- 출처: .ref/zustand/learn/guides/nextjs.md

## 5. store lifecycle은 provider placement가 결정한다. layout scope냐 route scope냐를 먼저 정해야 한다

- Next.js 가이드는 Pages Router와 App Router 모두에서 provider를 앱 루트에 둘 수도, 특정 page/route level에 둘 수도 있는 예시를 보여 준다.
- 같은 가이드는 SPA routing friendly 관점에서 store reset이 필요하면 component level Context로 초기화해야 한다고 설명한다.
- 즉 provider를 `layout`에 두면 앱 전반에 걸쳐 store가 유지되고, page/route에 두면 해당 navigation boundary마다 다시 생성된다.

실무 해석:

- "store를 어디에 둘까"는 곧 "어느 navigation boundary까지 상태를 유지할까"라는 질문이다.
- session/layout shell은 layout scope가 맞고, route마다 초기화돼야 하는 editor/filter/wizard는 page scope가 더 안전하다.

- 출처: .ref/zustand/learn/guides/nextjs.md

## 6. props 기반 초기화는 SSR 데이터를 store로 들여오는 공식 DI 패턴이다

- `initialize-state-with-props` 가이드는 dependency injection이 필요할 때 `createStore(initProps)` + React Context를 권장한다.
- provider wrapper는 `useState(() => createBearStore(props))`로 초기 props를 넣어 store를 만든다.
- custom hook을 뽑아 `useBearContext(selector)` 형태로 쓰면, `create`가 돌려주는 bound hook과 비슷한 사용성을 얻을 수 있다.
- 필요하면 `useShallow`로 selector 결과를 안정화하거나 `useStoreWithEqualityFn`으로 custom equality도 붙일 수 있다.

실무 해석:

- 서버에서 가져온 데이터, route params, feature flags처럼 "렌더 전에 이미 정해진 값"을 store 초기값으로 넣고 싶을 때 이 패턴이 가장 자연스럽다.
- 핵심은 props를 store factory에 단 한 번 주입하고, consumer는 그 이후 일반 store처럼 쓰게 만드는 것이다.

- 출처: .ref/zustand/learn/guides/initialize-state-with-props.md

## 7. 설계 체크리스트

- 이 store는 request마다 격리돼야 하는가, 아니면 truly client-only singleton이어도 되는가?
- 서버와 클라이언트가 같은 초기 snapshot을 재구성하고 있는가?
- store 생성은 client provider 안에서 한 번만 일어나게 만들었는가?
- App Router/RSC에서 server component가 store를 직접 읽거나 쓰고 있지 않은가?
- provider를 layout에 둘지 page에 둘지, 즉 상태 유지 범위를 먼저 결정했는가?
- 서버 데이터나 props를 store에 넣어야 한다면 `createStore(initProps)` + Context wrapper로 주입하고 있는가?
