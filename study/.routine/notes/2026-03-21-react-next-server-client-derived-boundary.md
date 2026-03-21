# React Next 앱 구조의 판단 기준: 서버/클라이언트/파생 계산 경계

> 일시: 2026-03-21
> 결과: PASS
> Q&A: 3개

## 핵심 명제

1. App Router에서는 서버가 기본이며, 상호작용과 브라우저 API, 최신 URL 상태가 필요한 작은 leaf만 Client Component로 둔다.
   근거: `ref/nextjs-v16/docs/01-app/01-getting-started/05-server-and-client-components.mdx:11`
2. `'use client'`는 "이 컴포넌트 하나" 표시가 아니라 클라이언트 모듈 그래프 경계이므로 가능한 아래쪽에 둬야 한다.
   근거: `ref/nextjs-v16/docs/01-app/01-getting-started/05-server-and-client-components.mdx:174`, `ref/react-v19/packages/react-server-dom-webpack/src/ReactFlightWebpackNodeRegister.js:75`
3. `pathname`과 `searchParams`는 layout이 아니라 page prop 또는 client navigation hook에서 다뤄야 한다. layout은 navigation 시 재실행되지 않아 stale해질 수 있기 때문이다.
   근거: `ref/nextjs-v16/docs/01-app/03-api-reference/03-file-conventions/layout.mdx:180`, `ref/nextjs-v16/packages/next/src/server/app-render/create-component-tree.tsx:831`
4. props/state로 계산 가능한 값은 state로 저장하지 않고 render에서 계산한다.
   근거: `ref/react.dev/src/content/learn/you-might-not-need-an-effect.md:63`, `ref/react.dev/src/content/learn/thinking-in-react.md:212`
5. 구조 설계에서는 서버/클라이언트 경계를 나누기 전에 먼저 원본 상태와 파생값을 구분해야 한다.
   근거: Phase 1-3 세션 요약, `ref/react.dev/src/content/learn/you-might-not-need-an-effect.md:63`

## 활용 프레임워크

- 페이지를 설계할 때 먼저 "이 값이 원본 상태인가, 파생 계산인가?"를 구분한다.
- 서버에서 데이터 fetch와 직렬화 가능한 props 전달을 끝내고, 입력/라우팅 같은 상호작용 leaf만 client로 남긴다.
- URL 기반 필터 페이지는 `page searchParams -> server fetch -> client input` 패턴을 기본값으로 삼는다.

## 연결

| 대상 토픽 | 관계 | 근거 |
| --- | --- | --- |
| API 응답에서 UI props까지: React Next 매핑 경계 설계 | 서버/클라이언트 경계를 정한 다음 어디서 DTO를 View Model로 바꿀지 이어서 다루는 주제 | `study/suggest/2026-03-21-frontend-architecture.md`의 2번 주제 |
| Next App Router Server-First 구조와 client boundary 설계 | 오늘 배운 server-first 판단 기준을 App Router 패턴으로 확장하는 주제 | `study/suggest/2026-03-21-frontend-architecture.md`의 4번 주제 |
| React에서 API 응답을 가공한 값은 왜 state/useEffect보다 render 계산으로 두는 편이 맞는가? | 파생 계산과 stored state 경계를 더 깊게 다루는 주제 | `study/suggest/2026-03-21-frontend-architecture.md`의 6번 주제 |
