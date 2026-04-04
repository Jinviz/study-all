# Package: MSW — 예제 모음

리서치 기준일: 2026-04-04

아래 예시는 `.ref/msw` 문서를 바탕으로 실무용 기본 패턴만 재구성한 synthesis다.

## 1. 공통 handler 자산은 별도 모듈로 둔다

```ts
// src/mocks/handlers.ts
import { http, HttpResponse } from "msw"

export const handlers = [
  http.get("/api/user", () => {
    return HttpResponse.json({
      id: "u_123",
      name: "Kim Younghoon",
    })
  }),
]
```

핵심:

- handler는 테스트 파일 안에 흩뿌리지 않는다
- 성공 상태를 공통 자산으로 두고 여러 환경에서 재사용한다
- request client가 `fetch`든 `axios`든 같은 handler를 그대로 쓸 수 있다

## 2. Node 테스트 통합은 `setupServer` + setup file이 기본이다

```ts
// src/mocks/node.ts
import { setupServer } from "msw/node"
import { handlers } from "./handlers"

export const server = setupServer(...handlers)
```

```ts
// vitest.setup.ts
import { beforeAll, afterEach, afterAll } from "vitest"
import { server } from "./src/mocks/node"

beforeAll(() => {
  server.listen({ onUnhandledRequest: "error" })
})

afterEach(() => {
  server.resetHandlers()
})

afterAll(() => {
  server.close()
})
```

핵심:

- Node에서는 `listen()`이 동기다
- 테스트 사이 override 누수를 막으려면 `resetHandlers()`가 필수다
- test setup에서 `onUnhandledRequest: "error"`를 주면 알 수 없는 호출을 빨리 발견할 수 있다

## 3. Browser 통합은 `setupWorker`와 async startup이 핵심이다

```ts
// src/mocks/browser.ts
import { setupWorker } from "msw/browser"
import { handlers } from "./handlers"

export const worker = setupWorker(...handlers)
```

```ts
// src/main.tsx
async function enableMocking() {
  if (import.meta.env.MODE !== "development") {
    return
  }

  const { worker } = await import("./mocks/browser")
  await worker.start({
    onUnhandledRequest: "bypass",
  })
}

await enableMocking()
```

운영 포인트:

- browser에서는 `worker.start()`를 반드시 await한다
- worker script는 `npx msw init public --save`로 public dir에 배치해야 한다
- startup을 기다리지 않으면 초기 request race condition이 생길 수 있다

## 4. happy path baseline과 per-test override를 분리한다

```ts
// src/mocks/handlers.ts
import { http, HttpResponse } from "msw"

export const handlers = [
  http.get("/api/orders", () => {
    return HttpResponse.json([{ id: "o_1", total: 12000 }])
  }),
]
```

```ts
test("주문 조회 실패를 보여준다", async () => {
  server.use(
    http.get("/api/orders", () => {
      return new HttpResponse(null, { status: 500 })
    })
  )

  render(<OrdersPage />)

  expect(await screen.findByRole("alert")).toHaveTextContent("주문을 불러오지 못했습니다")
})
```

핵심:

- 공통 성공 상태는 baseline handler에 둔다
- 에러/edge case는 테스트 안에서 `.use()`로 override한다
- 이 패턴이 baseline 자체를 자주 바꾸는 것보다 안정적이다

## 5. handler가 많아지면 도메인별로 분리하고 루트에서 합친다

```ts
// src/mocks/handlers/user.ts
import { http, HttpResponse } from "msw"

export const userHandlers = [
  http.get("/api/user", () => HttpResponse.json({ id: "u_1", name: "Kim" })),
  http.post("/api/login", () => HttpResponse.json({ ok: true })),
]
```

```ts
// src/mocks/handlers/checkout.ts
import { http, HttpResponse } from "msw"

export const checkoutHandlers = [
  http.post("/api/checkout", () => HttpResponse.json({ id: "c_1" })),
]
```

```ts
// src/mocks/handlers/index.ts
import { userHandlers } from "./user"
import { checkoutHandlers } from "./checkout"

export const handlers = [...userHandlers, ...checkoutHandlers]
```

핵심:

- 엔드포인트가 커질수록 배열 하나에 몰아넣지 않는다
- 도메인 단위 조합 구조가 읽기 쉽고 부분 재사용도 쉽다

## 6. request 검증은 handler 안에서 서버처럼 처리한다

```ts
server.use(
  http.post("/api/login", async ({ request }) => {
    const form = await request.formData()
    const email = form.get("email")

    if (!email) {
      return new HttpResponse("Missing email", { status: 400 })
    }

    return HttpResponse.json({ ok: true })
  })
)

render(<LoginForm />)
await userEvent.click(screen.getByRole("button", { name: "로그인" }))

expect(await screen.findByText("Missing email")).toBeVisible()
```

핵심:

- 테스트 본문에서 "이 request가 이렇게 갔는가"를 직접 assert하지 않는다
- handler가 request validity를 검사하고 서버 응답을 만든다
- 테스트는 애플리케이션 outcome을 본다

## 7. `passthrough()`와 fallthrough는 용도가 다르다

```ts
import { http, HttpResponse, passthrough } from "msw"

export const handlers = [
  http.get("/api/report", ({ request }) => {
    console.log("Intercepted:", request.method, request.url)
  }),
  http.get("/api/report", ({ request }) => {
    const url = new URL(request.url)

    if (url.searchParams.get("mode") === "mock") {
      return HttpResponse.json({ value: "mocked" })
    }

    return passthrough()
  }),
]
```

구분:

- 첫 번째 handler는 아무것도 반환하지 않으므로 다음 handler로 넘어간다
- 두 번째 handler가 `passthrough()`를 반환하면 그 request는 handled로 끝난다
- `passthrough()` 뒤에는 다른 handler가 개입하지 못한다

## 8. GraphQL도 별도 provider mock 없이 같은 모델로 쓴다

```ts
import { graphql, HttpResponse } from "msw"

export const handlers = [
  graphql.query("GetViewer", () => {
    return HttpResponse.json({
      data: {
        viewer: { id: "u_1", name: "Kim" },
      },
    })
  }),
]
```

핵심:

- Apollo/Relay/URQL 같은 특정 client provider에 묶이지 않는다
- operation 이름 기준으로 intercept하므로 client 교체에도 handler 자산이 비교적 안정적이다

## 9. WebSocket은 `ws.link()`로 별도 다룬다

```ts
import { ws } from "msw"

const chat = ws.link("wss://chat.example.com")

export const handlers = [
  chat.addEventListener("connection", ({ client }) => {
    client.send(JSON.stringify({ type: "welcome" }))

    client.addEventListener("message", (event) => {
      if (event.data === "ping") {
        client.send("pong")
      }
    })
  }),
]
```

핵심:

- WebSocket은 `http` handler가 아니라 `ws.link()`와 connection listener를 쓴다
- 기본은 mock-first라 실제 서버 연결 없이도 client/server 이벤트를 재현할 수 있다

## 10. 문제를 디버깅할 때는 interception부터 확인한다

```ts
server.events.on("request:start", ({ request }) => {
  console.log("Outgoing:", request.method, request.url)
})
```

확인 포인트:

- 문제가 되는 request가 실제로 intercept되는가
- method와 absolute URL이 기대와 같은가
- intercept는 되는데 handler log가 안 찍히면 predicate mismatch를 먼저 의심한다

## Sources

- 출처: .ref/msw/mswjs.io/src/content/docs/quick-start.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/integrations/browser.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/integrations/node.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/best-practices/structuring-handlers.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/best-practices/network-behavior-overrides.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/best-practices/avoid-request-assertions.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/http/handling-requests.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/graphql/index.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/websocket/index.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/api/ws.mdx
- 출처: .ref/msw/mswjs.io/src/content/docs/runbook.mdx
