# Core Internals & Extensibility — 핵심 포인트

## 1. 내부 아키텍처 계층

### 1.1 3-레이어 구조

```
QueryClient (Facade)
  ├── QueryCache       — 쿼리 저장소 (Query 인스턴스 관리)
  └── MutationCache    — 뮤테이션 저장소 (Mutation 인스턴스 관리)

Observer 계열 (구독자)
  ├── QueryObserver        — 단일 쿼리 구독 (useQuery의 내부)
  ├── QueriesObserver      — 복수 쿼리 구독 (useQueries의 내부)
  └── InfiniteQueryObserver — infinite query 구독 (useInfiniteQuery의 내부)

Manager 계열 (환경 추상화)
  ├── notifyManager        — 콜백 스케줄링/배치
  ├── timeoutManager       — 타이머 추상화
  ├── focusManager         — 포커스 상태
  ├── onlineManager        — 온라인 상태
  └── environmentManager   — 서버/클라이언트 감지
```

- QueryClient는 QueryCache/MutationCache의 파사드 — 대부분의 작업은 QueryClient를 통해 수행
- Observer는 Cache의 특정 쿼리를 구독하며, React 훅(useQuery 등)은 내부적으로 Observer를 사용
- Manager 계열은 프레임워크/환경 차이를 추상화하는 확장 포인트
- 출처: .ref/react-query/reference/QueryClient.md, .ref/react-query/reference/QueryCache.md

## 2. QueryClient

### 2.1 역할

- QueryCache와 MutationCache에 대한 통합 인터페이스
- 쿼리 fetch/prefetch, 캐시 읽기/쓰기, 무효화/refetch/리셋/삭제, 기본값 관리
- 선택적으로 커스텀 QueryCache/MutationCache 주입 가능
- 출처: .ref/react-query/reference/QueryClient.md

### 2.2 defaultOptions 계층

1. `new QueryClient({ defaultOptions })` — 글로벌 기본값
2. `setQueryDefaults(queryKey, options)` — 키 패턴별 기본값 (등록 순서 중요: 일반 → 구체적)
3. `useQuery({ ... })` — 개별 쿼리 옵션 (최우선)
- 여러 queryDefaults가 매칭되면 등록 순서대로 merge
- `setDefaultOptions(options)`로 런타임에 글로벌 기본값 동적 변경 가능
- 출처: .ref/react-query/reference/QueryClient.md

## 3. QueryCache

### 3.1 역할

- 모든 Query 인스턴스의 저장소 — 데이터, 메타 정보, 상태를 보관
- 보통 직접 접근하지 않고 QueryClient를 통해 사용
- 출처: .ref/react-query/reference/QueryCache.md

### 3.2 글로벌 콜백

| 콜백 | 시점 | 인자 |
|---|---|---|
| `onError` | 쿼리 에러 | `(error, query)` |
| `onSuccess` | 쿼리 성공 | `(data, query)` |
| `onSettled` | 성공/에러 무관 | `(data, error, query)` |

- `defaultOptions`의 콜백과 차이: 개별 쿼리가 콜백을 덮어써도 글로벌 콜백은 **항상 호출**
- 출처: .ref/react-query/reference/QueryCache.md

### 3.3 메서드

- `find(filters)` → `Query | undefined` — 단일 쿼리 인스턴스 조회 (내부 상태 접근용)
- `findAll(filters)` → `Query[]` — 매칭 쿼리 배열
- `subscribe(callback)` → unsubscribe — 캐시 변경 이벤트 구독 (query.setState, removeQueries 등)
- `clear()` — 전체 캐시 초기화
- 출처: .ref/react-query/reference/QueryCache.md

## 4. MutationCache

### 4.1 역할

- 모든 Mutation 인스턴스의 저장소
- QueryClient를 통해 간접 접근하는 것이 일반적
- 출처: .ref/react-query/reference/MutationCache.md

### 4.2 글로벌 콜백

| 콜백 | 시점 | Promise 반환 시 |
|---|---|---|
| `onMutate` | mutationFn 실행 **전** | awaited |
| `onError` | 에러 발생 | awaited |
| `onSuccess` | 성공 | awaited |
| `onSettled` | 성공/에러 무관 | awaited |

- `defaultOptions`와 차이:
  - 글로벌 콜백은 개별 mutation이 덮어써도 **항상 호출**
  - `onMutate` 글로벌 콜백은 결과를 반환할 수 없음 (개별 onMutate는 context 반환 가능)
- 인자: `(error/data, variables, onMutateResult, mutation, mutationFnContext)` — 5개
- 출처: .ref/react-query/reference/MutationCache.md

### 4.3 메서드

- `getAll()` → `Mutation[]` — 모든 mutation 인스턴스
- `subscribe(callback)` → unsubscribe — 캐시 변경 구독
- `clear()` — 전체 mutation 캐시 초기화
- 출처: .ref/react-query/reference/MutationCache.md

## 5. Observer 계열

### 5.1 QueryObserver

- 단일 쿼리를 구독하고 결과 변경 시 콜백 호출
- `useQuery`는 내부적으로 QueryObserver를 생성·구독
- 옵션은 `useQuery`와 완전히 동일
- React 외 환경(vanilla JS, Vue, Svelte 등)에서 TanStack Query를 사용할 때 핵심
- 출처: .ref/react-query/reference/QueryObserver.md

### 5.2 QueriesObserver

- 복수 쿼리를 동시에 구독 (useQueries의 내부)
- 쿼리 옵션 배열을 받아 결과 배열로 콜백
- 출처: .ref/react-query/reference/QueriesObserver.md

### 5.3 InfiniteQueryObserver

- infinite query 전용 구독 (useInfiniteQuery의 내부)
- 옵션은 `useInfiniteQuery`와 동일
- 출처: .ref/react-query/reference/InfiniteQueryObserver.md

### 5.4 Observer 사용 시기

- 프레임워크 어댑터를 직접 만들 때
- React 외 환경에서 쿼리를 구독할 때
- 커스텀 훅 없이 쿼리 결과를 프로그래밍적으로 다룰 때
- 출처: .ref/react-query/reference/QueryObserver.md

## 6. streamedQuery (실험적)

### 6.1 목적

- AsyncIterable에서 데이터를 스트리밍하는 queryFn 헬퍼
- 첫 청크 수신 전까지 `pending`, 이후 `success`, 스트림 종료까지 `fetchStatus: 'fetching'`
- data는 모든 청크의 배열 (기본)
- 출처: .ref/react-query/reference/streamedQuery.md

### 6.2 옵션

| 옵션 | 필수 | 설명 |
|---|---|---|
| `streamFn` | O | `(context) => Promise<AsyncIterable<TData>>` |
| `refetchMode` | X | `'reset'`(기본): 기존 데이터 지우고 pending 복귀 / `'append'`: 기존에 추가 / `'replace'`: 스트림 종료 시 한 번에 교체 |
| `reducer` | X | 청크를 누적하는 커스텀 리듀서. TData가 배열이 아니면 필수 |
| `initialValue` | X | 첫 청크 전 초기 데이터. 커스텀 reducer 사용 시 필수 |

- import: `experimental_streamedQuery as streamedQuery`
- 출처: .ref/react-query/reference/streamedQuery.md

## 7. notifyManager

### 7.1 역할

- 콜백의 스케줄링과 배칭을 관리
- React의 배치 업데이트와 통합되어 불필요한 리렌더를 방지
- 출처: .ref/react-query/reference/notifyManager.md

### 7.2 주요 메서드

| 메서드 | 용도 |
|---|---|
| `batch(callback)` | 콜백 내 모든 업데이트를 하나로 배치 (내부 최적화용) |
| `batchCalls(callback)` | 콜백을 래핑하여 호출 시마다 다음 배치에 스케줄 |
| `schedule(callback)` | 다음 배치에 함수 스케줄 (기본: setTimeout(cb, 0)) |
| `setNotifyFunction(fn)` | notify 함수 오버라이드 (테스트에서 `React.act` 래핑 등) |
| `setBatchNotifyFunction(fn)` | 배치 함수 설정 (Solid.js의 `batch` 등 프레임워크 통합) |
| `setScheduler(fn)` | 배치 스케줄러 변경 (`queueMicrotask`, `requestAnimationFrame` 등) |

- 출처: .ref/react-query/reference/notifyManager.md

## 8. timeoutManager

### 8.1 역할

- staleTime, gcTime, retry, polling 등에 사용되는 타이머를 추상화
- 기본: 글로벌 `setTimeout`/`setInterval` 사용
- 출처: .ref/react-query/reference/timeoutManager.md

### 8.2 커스텀 TimeoutProvider

- `timeoutManager.setTimeoutProvider(provider)` — QueryClient 생성 **전에** 호출 필수
- 사용 사례:
  - 수천 개 쿼리의 타이머 성능 문제 → timer coalescing(hierarchical time wheel 등)
  - setTimeout 최대 지연값(~24일) 초과 필요 시
- `TimeoutProvider` 인터페이스: `setTimeout`, `clearTimeout`, `setInterval`, `clearInterval` 4개 메서드
- 타이머 ID는 `number` 또는 `{ [Symbol.toPrimitive]: () => number }` 형태
- 출처: .ref/react-query/reference/timeoutManager.md

## 9. focusManager

### 9.1 역할

- 창/탭의 포커스 상태를 관리
- `refetchOnWindowFocus` 기능의 기반
- 출처: .ref/react-query/reference/focusManager.md

### 9.2 확장 포인트

- `setEventListener(handler => cleanup)` — 커스텀 포커스 감지 이벤트 (예: `visibilitychange` 직접 등록)
- `setFocused(boolean | undefined)` — 수동 포커스 상태 설정 (undefined면 기본 체크로 복원)
- `subscribe(callback)` — 포커스 변경 구독
- `isFocused()` — 현재 포커스 상태 조회
- 출처: .ref/react-query/reference/focusManager.md

## 10. onlineManager

### 10.1 역할

- 네트워크 온라인 상태를 관리
- `networkMode`와 `refetchOnReconnect` 기능의 기반
- 기본값: `online: true`로 시작, `online`/`offline` window 이벤트로 업데이트
- `navigator.onLine`은 Chromium에서 false negative 문제가 많아 사용하지 않음
- 출처: .ref/react-query/reference/onlineManager.md

### 10.2 확장 포인트

- `setEventListener(setOnline => cleanup)` — 커스텀 네트워크 감지 (React Native NetInfo 등)
- `setOnline(boolean)` — 수동 온라인 상태 설정
- `subscribe(callback)` — 온라인 변경 구독
- `isOnline()` — 현재 온라인 상태 조회
- 출처: .ref/react-query/reference/onlineManager.md

## 11. environmentManager

### 11.1 역할

- 현재 런타임이 서버인지 클라이언트인지 감지
- 기본: `isServer` 유틸리티 (query-core 내장)
- 출처: .ref/react-query/reference/environmentManager.md

### 11.2 확장 포인트

- `setIsServer(() => boolean)` — 서버 감지 로직 오버라이드
- 사용 사례: 브라우저 확장 worker 등 전통적인 브라우저/서버가 아닌 환경
- `isServer()` — 현재 런타임이 서버로 취급되는지 조회
- 기본 복원: `environmentManager.setIsServer(() => isServer)`
- 출처: .ref/react-query/reference/environmentManager.md

## 12. 내부 동작 모델 요약

### 12.1 쿼리 라이프사이클 (내부 관점)

1. `useQuery` 호출 → `QueryObserver` 생성
2. Observer가 `QueryCache`에서 해당 queryKey의 `Query` 인스턴스를 찾거나 새로 생성
3. Observer가 Query를 구독 (`subscribe`)
4. Query가 stale이면 `queryFn` 실행 (timeoutManager의 타이머와 연동)
5. 결과가 Query에 저장 → `notifyManager`를 통해 구독자에게 배치 알림
6. Observer가 결과를 받아 컴포넌트에 전달
7. 컴포넌트 unmount → Observer가 구독 해제 → inactive 쿼리는 gcTime 타이머 시작

### 12.2 Manager 교체의 영향 범위

| Manager | 영향받는 기능 |
|---|---|
| focusManager | refetchOnWindowFocus |
| onlineManager | networkMode, refetchOnReconnect, paused 상태 |
| timeoutManager | staleTime, gcTime, retry delay, refetchInterval |
| notifyManager | 모든 캐시 업데이트의 배칭/스케줄링 |
| environmentManager | SSR 감지, gcTime 기본값(Infinity vs 5분) |
