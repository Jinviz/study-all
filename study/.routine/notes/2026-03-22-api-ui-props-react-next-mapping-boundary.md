# API 응답에서 UI props까지: React Next 매핑 경계 설계

> 일시: 2026-03-22
> 결과: PASS
> Q&A: 10개

## 핵심 명제

1. 외부 API 응답은 `server-only` 경계에서 `fetch -> safeParse -> mapper`를 끝내고, Client에는 최소 UI props만 넘겨야 한다.
   근거: `ref/nextjs-v16/docs/01-app/02-guides/data-security.mdx:57`, `ref/nextjs-v16/docs/01-app/01-getting-started/05-server-and-client-components.mdx:289`
2. Server DTO 변경 감지는 shared generated type이 있으면 컴파일 단계에서, 그렇지 않으면 boundary schema parse 단계에서 잡힌다.
   근거: `ref/nextjs-v16/docs/01-app/03-api-reference/05-config/02-typescript.mdx:71`, Phase 1 세션 요약
3. raw DTO나 DB row 전체를 Client로 넘기면 보안, 직렬화, 결합도 문제가 동시에 생기므로 use case별 최소 View Model로 좁혀야 한다.
   근거: `ref/react.dev/src/content/reference/react/experimental_taintObjectReference.md:82`, `ref/react-v19/packages/react-server/src/ReactFlightServer.js:3750`
4. parse 실패는 조용히 삼키지 말고 핵심 화면이면 error boundary, 비핵심 위젯이면 degraded state로 처리해야 한다.
   근거: `ref/nextjs-v16/docs/01-app/01-getting-started/10-error-handling.mdx:15`, `ref/nextjs-v16/docs/01-app/03-api-reference/03-file-conventions/error.mdx:10`
5. Client state에는 상호작용의 source state만 두고, `visibleUsers`, `adminCount` 같은 값은 render에서 파생 계산한다.
   근거: `ref/react.dev/src/content/learn/you-might-not-need-an-effect.md:63`, Phase 3 모범 답안

## 활용 프레임워크

- 외부 REST를 붙일 때는 `raw: unknown -> schema parse -> mapper -> UI props` 순서를 기본 템플릿으로 둔다.
- Client Component 설계 시 먼저 "이 값이 상호작용 상태인가, 이미 props/state로 계산 가능한 파생값인가?"를 구분한다.
- 계약 드리프트 대응은 `generated types + schema validation + contract test`의 다층 방어로 잡고, raw DTO를 화면 전역으로 퍼뜨리지 않는다.

## 연결

| 대상 토픽 | 관계 | 근거 |
|-----------|------|------|
| React Next 앱 구조의 판단 기준: 서버/클라이언트/파생 계산 경계 | 오늘 주제의 상위 판단 기준. 어떤 데이터를 어디까지 Client로 보낼지 결정하기 전에 server/client 및 원본/파생 경계를 먼저 세운다. | `study/.routine/notes/2026-03-21-react-next-server-client-derived-boundary.md` |
| Next.js App Router에서 Server-First 구조 잡기 | 오늘 정리한 loader/DAL 선처리와 최소 client props 설계를 App Router 기본 구조로 확장하는 주제다. | `study/suggest/2026-03-21-frontend-architecture.md`의 4번 주제 |
| React에서 API 응답을 가공한 값은 왜 state/useEffect보다 render 계산으로 두는 편이 맞는가? | 오늘 나온 `visibleUsers`, `adminCount` 같은 파생값 처리 원칙을 더 깊게 다루는 주제다. | `study/suggest/2026-03-21-frontend-architecture.md`의 6번 주제 |
