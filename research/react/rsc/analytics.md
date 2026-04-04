# RSC (React Server Components) — 핵심 분석

리서치 기준일: 2026-04-04

## 1. Server Components 개요

Server Components는 **번들링 전**, 클라이언트 앱이나 SSR 서버와 별도의 환경에서 렌더되는 컴포넌트다.

### 실행 환경

| 모드 | 실행 시점 | 용도 |
|---|---|---|
| 빌드 타임 | CI 서버에서 1회 | 정적 콘텐츠 (마크다운, CMS 데이터) |
| 요청 시 | 웹 서버에서 매 요청 | 동적 데이터 (DB 직접 접근) |

### 핵심 이점
- **번들 크기 감소** — Server Component가 사용하는 라이브러리(marked, sanitize-html 등)는 클라이언트 번들에 포함되지 않음
- **워터폴 제거** — 서버에서 데이터를 직접 읽으므로 클라이언트 fetch 체인(Note → Author) 불필요
- **MPA + SPA 결합** — 서버 중심의 request/response 모델 + 클라이언트 측 인터랙티비티

- 출처: `.ref/react/reference/rsc/server-components.md`

## 2. Server vs Client Components

| | Server Component | Client Component |
|---|---|---|
| 기본값 | **예** (디렉티브 없으면) | 아니오 |
| 표시 방법 | 디렉티브 없음 | `'use client'` |
| 실행 위치 | 서버 (빌드 타임 또는 요청 시) | 브라우저 |
| 번들 포함 | 아니오 (렌더 결과만 전송) | 예 |
| useState/useEffect | 불가 | 가능 |
| onClick 등 이벤트 | 불가 | 가능 |
| async/await | 가능 | 불가 (use로 대체) |
| 파일시스템/DB 접근 | 가능 | 불가 |

> **"Server Component"에 대한 디렉티브는 없다.** `"use server"`는 Server Function용이지 Server Component용이 아니다.

### 컴포넌트 정의 vs 사용 (usage)
- 같은 함수 정의(`FancyText`)가 **Server Component로도 Client Component로도** 사용될 수 있다.
- "Server/Client Component"는 **정의**가 아닌 **사용 위치(usage)**에 따라 결정된다.
  - `'use client'` 모듈에서 import → Client Component
  - 그 외 → Server Component

- 출처: `.ref/react/reference/rsc/use-client.md`

## 3. 'use client' 디렉티브

### 동작 원리
- 파일 최상단에 `'use client'` 선언
- **module dependency tree**에서 서버-클라이언트 경계를 생성
- 해당 모듈 + **전이적 의존성(transitive dependencies)** 전체가 클라이언트 모듈이 됨

### 핵심 구분: module dependency tree vs render tree
- 경계는 **module dependency tree** 기준으로 결정된다 (import 관계)
- **render tree** 기준이 아니므로, Client Component의 children으로 전달된 Server Component는 여전히 서버에서 렌더된다

```
App.js (Server) → Copyright.js (Server, 'use client' 없음)
                → InspirationGenerator.js ('use client')
                    → FancyText.js (Client, 전이적 의존)
                    → inspirations.js (Client, 전이적 의존)
```

`Copyright`은 `InspirationGenerator`의 children으로 렌더되지만, module dependency에서 `InspirationGenerator`가 `Copyright`을 import하지 않으므로 **Server Component로 유지**된다.

### 사용 시점
- `useState`, `useEffect` 등 Hooks 사용
- `onClick` 등 이벤트 핸들러 등록
- 브라우저 API(DOM, Web Storage, Canvas 등) 사용
- 서드파티 라이브러리가 위 기능에 의존

### 주의사항
- 다른 `'use client'` 모듈에서 import하면 디렉티브 효과 없음 (이미 클라이언트)
- `'use client'` 없는 컴포넌트도 클라이언트에서 실행될 수 있음 (전이적 의존 시)

- 출처: `.ref/react/reference/rsc/use-client.md`

## 4. 'use server' 디렉티브 / Server Functions

### 정의
- `'use server'`로 표시된 비동기 함수 → **Server Function**
- 클라이언트에서 호출하면 네트워크 요청으로 서버에서 실행, 결과를 직렬화하여 반환

### 사용 위치 2가지

| 위치 | 문법 | 효과 |
|---|---|---|
| **함수 본문 내** (인라인) | `async function fn() { 'use server'; ... }` | 해당 함수만 Server Function |
| **파일 최상단** (모듈 레벨) | `'use server';` 후 `export async function ...` | 파일 내 모든 export가 Server Function |

### Server Function vs Server Action
- **Server Function**: `'use server'`로 표시된 모든 비동기 함수 (포괄적)
- **Server Action**: action prop에 전달되거나 action 내에서 호출되는 Server Function (하위 개념)

### 설계 원칙
- **mutation용** — 서버 측 상태를 변경하는 데 사용. 데이터 페칭용이 아님
- 프레임워크는 보통 한 번에 하나의 action만 처리하고 반환값을 캐시하지 않음
- **Transition 내에서 호출** — form action으로 전달 시 자동으로 transition, 그 외에는 `startTransition`으로 감싸야 함

### 보안
- 인자는 **완전히 클라이언트가 제어**하므로, 항상 **신뢰하지 않는 입력**으로 취급
- 인증/인가 검증 필수

- 출처: `.ref/react/reference/rsc/use-server.md`, `.ref/react/reference/rsc/server-functions.md`

## 5. 직렬화 규칙

Server ↔ Client 사이 데이터 전달은 직렬화 가능한 타입만 허용된다.

### Server → Client (props)

| 지원 | 미지원 |
|---|---|
| primitives (string, number, bigint, boolean, null, undefined) | 일반 함수 (Server Function이 아닌) |
| Array, Map, Set, TypedArray | 클래스 인스턴스 |
| Date, plain objects | null prototype 객체 |
| Server Functions | 로컬 Symbol |
| JSX (React elements) | |
| Promise | |
| Symbol.for()로 등록된 Symbol | |

### Client → Server (Server Function 인자)

위 목록과 동일하되:
- **FormData 추가** 지원
- **JSX 미지원** (Server → Client와 다름)
- **이벤트 객체 미지원**

- 출처: `.ref/react/reference/rsc/use-client.md`, `.ref/react/reference/rsc/use-server.md`

## 6. Async Components & Promise 전달 패턴

- Server Component만 `async function`으로 정의 가능 (`await` 사용)
- `await` 시 React가 Suspense로 일시 정지하고 Promise 해결 후 렌더 재개
- **Promise를 클라이언트에 전달**하고 `use` API로 소비하는 패턴:
  - 서버에서 Promise 생성 (await하지 않음)
  - Client Component에서 `use(promise)`로 소비 → Suspense와 연동
  - 우선순위 분리: 중요한 데이터는 서버에서 await, 덜 중요한 데이터는 클라이언트에서 streaming

- 출처: `.ref/react/reference/rsc/server-components.md`

## 7. Server Functions 사용 패턴

### form action
- `<form action={serverFn}>` → form 제출 시 자동으로 서버 호출
- FormData가 첫 번째 인자로 전달
- progressive enhancement: JS 로드 전에도 제출 가능

### useActionState
- `const [state, action, isPending] = useActionState(serverFn, initialState)`
- pending 상태 + 마지막 반환값 접근
- hydration 전 제출도 자동 재생(replay)

### form 외부 호출
- `startTransition` 내에서 호출해야 함 (로딩 표시, optimistic update, 에러 처리)

- 출처: `.ref/react/reference/rsc/server-functions.md`, `.ref/react/reference/rsc/use-server.md`
