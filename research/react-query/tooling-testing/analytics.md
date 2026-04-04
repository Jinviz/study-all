# Tooling, Testing — 핵심 포인트

## 1. React Query Devtools

### 1.1 설치 & 기본

- 별도 패키지: `@tanstack/react-query-devtools`
- `process.env.NODE_ENV === 'development'`일 때만 번들에 포함 — 프로덕션 빌드에서 자동 제외
- v5부터 mutation 관찰도 지원
- Next.js 13+ App Dir에서는 **dev dependency**로 설치
- 출처: .ref/react-query/framework/react/devtools.md

### 1.2 Floating Mode

- `<ReactQueryDevtools initialIsOpen={false} />` — 앱에 floating 패널 추가
- 토글 상태는 localStorage에 저장 (리로드 간 유지)
- `buttonPosition`: `top-left | top-right | bottom-left | bottom-right | relative`
- `position`: `top | bottom | left | right` — 패널 위치
- 가능한 한 앱 루트에 가깝게 배치
- 출처: .ref/react-query/framework/react/devtools.md

### 1.3 Embedded Mode

- `<ReactQueryDevtoolsPanel />` — 자체 개발 도구에 임베드
- `style`, `onClose` 콜백 제공
- 출처: .ref/react-query/framework/react/devtools.md

### 1.4 프로덕션에서 Devtools

- `React.lazy(() => import('@tanstack/react-query-devtools/production'))` 로 lazy load
- `window.toggleDevtools()` 같은 트리거로 수동 활성화 가능
- 출처: .ref/react-query/framework/react/devtools.md

### 1.5 추가 옵션

- `client`: 커스텀 QueryClient 전달
- `errorTypes`: UI에서 토글 가능한 에러 타입 사전 정의 (`{ name, initializer }`)
- `styleNonce`: CSP nonce (인라인 스타일용)
- `shadowDOMTarget`: Shadow DOM 내부에 스타일 적용
- 출처: .ref/react-query/framework/react/devtools.md

### 1.6 브라우저 확장

- Chrome, Firefox, Edge용 공식 브라우저 확장 별도 제공
- React Native: `rn-better-dev-tools` (macOS 앱, 모든 JS 기반 앱 지원)
- 출처: .ref/react-query/framework/react/devtools.md

## 2. ESLint Plugin Query

### 2.1 설치 & 설정

- 별도 패키지: `@tanstack/eslint-plugin-query`
- 설정 방식:
  - **Flat Config**: `pluginQuery.configs['flat/recommended']` 또는 `'flat/recommended-strict'`
  - **Legacy**: `"extends": ["plugin:@tanstack/query/recommended"]`
- `recommended-strict`는 `recommended`를 확장하여 더 엄격한 규칙 추가
- 출처: .ref/react-query/eslint/eslint-plugin-query.md

### 2.2 규칙 요약 (8개)

| 규칙 | 카테고리 | 자동 수정 | 설명 |
|---|---|---|---|
| `exhaustive-deps` | recommended | O | queryFn 내 변수를 queryKey에 포함 강제 |
| `no-rest-destructuring` | recommended | X | 쿼리 결과의 `...rest` destructuring 금지 (tracked query 무력화) |
| `no-unstable-deps` | recommended | X | 쿼리 훅 결과 객체를 React 훅 의존성 배열에 직접 사용 금지 |
| `no-void-query-fn` | recommended | X | queryFn에서 void 반환 금지 |
| `stable-query-client` | recommended | O | 컴포넌트 내에서 매 렌더마다 new QueryClient() 금지 |
| `infinite-query-property-order` | recommended | O | infinite query의 타입 추론 민감 속성 순서 강제 |
| `mutation-property-order` | recommended | O | useMutation의 타입 추론 민감 속성 순서 강제 |
| `prefer-query-options` | strict | X | queryOptions() 사용 강제 + queryKey 재사용 강제 |

- 출처: .ref/react-query/eslint/eslint-plugin-query.md

### 2.3 exhaustive-deps 상세

- queryFn 내부에서 사용하는 모든 변수를 queryKey에 포함해야 함
- 목적: 쿼리 캐시 독립성 보장 + 변수 변경 시 자동 refetch
- `allowlist.variables`: 무시할 변수명 배열 (예: `['api', 'config']`)
- `allowlist.types`: 무시할 TypeScript 타입명 배열 (예: `['ApiClient']`)
- 출처: .ref/react-query/eslint/exhaustive-deps.md

### 2.4 no-rest-destructuring 상세

- `const { data, ...rest } = useQuery(...)` → 모든 필드를 구독하게 됨 → 불필요한 리렌더
- `notifyOnChangeProps`를 수동 설정하는 경우 비활성화 가능
- 출처: .ref/react-query/eslint/no-rest-destructuring.md

### 2.5 no-unstable-deps 상세

- useQuery/useMutation 등의 반환 객체는 **참조적으로 불안정** (매 렌더 새 객체)
- `useEffect(() => {}, [mutation])` → 무한 루프 위험
- 올바른 방식: `const { mutate } = useMutation(...)` → `[mutate]`로 사용 (mutate는 안정적 참조)
- 출처: .ref/react-query/eslint/no-unstable-deps.md

### 2.6 no-void-query-fn 상세

- queryFn은 반드시 캐시할 값을 반환해야 함
- `async () => { await api.fetch() }` → return 없음 → 캐시에 undefined 저장
- 출처: .ref/react-query/eslint/no-void-query-fn.md

### 2.7 prefer-query-options 상세

- queryKey와 queryFn을 `queryOptions()`로 co-locate하여 같은 키에 다른 queryFn이 실수로 연결되는 것을 방지
- QueryClient 메서드에서 queryKey를 직접 작성하지 않고 `opts.queryKey`로 참조 강제
- 출처: .ref/react-query/eslint/prefer-query-options.md

### 2.8 stable-query-client 상세

- 컴포넌트 함수 본문에서 `new QueryClient()`를 직접 호출하면 매 렌더마다 새 인스턴스 → 캐시 유실
- 올바른 방식: `useState(() => new QueryClient())` 또는 모듈 스코프 생성
- 예외: async Server Component 내부는 서버에서 1회만 호출되므로 허용
- 출처: .ref/react-query/eslint/stable-query-client.md

### 2.9 infinite-query-property-order 상세

- 타입 추론 민감 속성 순서: `queryFn` → `getPreviousPageParam` → `getNextPageParam`
- 순서가 틀리면 pageParam 등의 타입 추론이 실패할 수 있음
- 자동 수정 지원
- 출처: .ref/react-query/eslint/infinite-query-property-order.md

### 2.10 mutation-property-order 상세

- 타입 추론 민감 속성 순서: `onMutate` → `onError` → `onSettled`
- 다른 속성은 순서 무관
- 자동 수정 지원
- 출처: .ref/react-query/eslint/mutation-property-order.md

## 3. Testing

### 3.1 테스트 환경 설정

- React 18+: `@testing-library/react`의 `renderHook`과 `waitFor` 사용
- React 17 이하: `@testing-library/react-hooks` 별도 설치
- 출처: .ref/react-query/framework/react/guides/testing.md

### 3.2 QueryClient 격리

- 테스트마다 **별도 QueryClient** 생성 필수
- wrapper로 `<QueryClientProvider client={queryClient}>` 제공
- 단일 QueryClient 공유 시: 매 테스트 전 `queryClient.clear()` + 병렬 테스트 금지
- 출처: .ref/react-query/framework/react/guides/testing.md

### 3.3 Retry 비활성화

- 기본: 3회 재시도 + 지수 백오프 → 에러 테스트 시 타임아웃 발생
- 해결: `new QueryClient({ defaultOptions: { queries: { retry: false } } })`
- 주의: 개별 useQuery에서 `retry: 5`를 명시하면 defaultOptions보다 우선
- 출처: .ref/react-query/framework/react/guides/testing.md

### 3.4 gcTime 설정 (Jest)

- Jest에서 "did not exit one second after test run completed" 에러 방지
- `gcTime: Infinity` 설정 (서버 기본값과 동일)
- 명시적으로 gcTime을 설정한 경우에만 필요
- 출처: .ref/react-query/framework/react/guides/testing.md

### 3.5 네트워크 요청 테스트

- nock 또는 mock-service-worker(msw)로 네트워크 모킹
- `waitFor(() => expect(result.current.isSuccess).toBe(true))` 패턴으로 비동기 완료 대기
- 출처: .ref/react-query/framework/react/guides/testing.md

### 3.6 Infinite Query 테스트

- 모킹: `.persist()` + `.query(true)`로 여러 페이지 요청 처리
- URI에서 page 파라미터 추출하여 응답 분기
- `fetchNextPage()` 호출 후 `waitFor`로 pages 배열 검증
- 출처: .ref/react-query/framework/react/guides/testing.md
