# Error & Loading 아키텍처 핵심 포인트

리서치 기준일: 2026-04-05

## 1. Error와 Loading은 "상태값"보다 "경계 설계"로 봐야 한다

- 작은 앱에서는 `isLoading`, `error` 같은 지역 상태로 충분해 보이지만, 규모가 커지면 핵심은 "어디까지 기다리고, 어디서 대체 UI를 보여 주며, 어디서 복구할지"가 된다.
- Loading은 단일 spinner 문제가 아니라 Suspense boundary와 background refresh 분리 문제다.
- Error는 단일 try/catch 문제가 아니라 expected error, uncaught exception, recoverable render error를 다른 레이어에서 처리하는 문제다.

실무 해석:

- boundary 없이 화면 전체를 한 번에 로딩/실패 처리하면 작은 지연도 전체 화면 교체로 이어진다.
- 전역 root spinner나 전역 error page는 최후 수단이어야 한다.

- 출처: https://react.dev/reference/react/Suspense
- 출처: https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary

## 2. 먼저 "예상 가능한 실패"와 "버그성 예외"를 분리해야 한다

Next.js 문서는 에러를 두 부류로 나눈다.

- expected errors: 검증 실패, 비즈니스 규칙 위반, 정상적인 요청 실패
- uncaught exceptions: 버그, 런타임 결함, 예기치 않은 render failure

운영 원칙:

- expected error는 가능한 한 throw하지 말고 UI가 렌더 가능한 값으로 돌려준다.
- uncaught exception은 throw해서 Error Boundary가 처리하게 둔다.

잘 맞는 예:

- 폼 validation 실패, 권한 없음, API 409/422: expected error
- undefined access, invariant 위반, render 중 unexpected throw: uncaught exception

실무 해석:

- 사용자가 고칠 수 있는 실패는 form/message 영역에서 보여 준다.
- 개발자가 고쳐야 하는 실패는 boundary와 로깅으로 흘려 보낸다.

- 출처: https://nextjs.org/docs/app/getting-started/error-handling

## 3. Error Boundary는 강력하지만 범위가 제한적이다

React Error Boundary는 render 중 터진 에러를 fallback UI로 바꾸는 도구다. 하지만 다음은 잡지 못한다.

- event handler 내부 에러
- 일반 async callback 에러
- server-side rendering 중 에러
- boundary 자신이 던진 에러

예외적으로 `startTransition` 안에서 throw된 에러는 가장 가까운 Error Boundary로 버블된다.

운영 원칙:

- render path 예외는 boundary로 처리한다.
- event handler와 imperative async 실패는 직접 catch하고 local UI 상태로 반영한다.
- boundary는 "대체 화면 + 로깅"을 담당하고, business validation은 담당하지 않는다.

- 출처: https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary
- 출처: https://nextjs.org/docs/app/getting-started/error-handling

## 4. Suspense boundary는 reveal sequence를 설계하는 도구다

Suspense는 가장 가까운 parent boundary의 fallback을 보여 준다. 하나의 boundary 아래 묶인 subtree는 함께 reveal되고, nested boundary를 두면 단계적으로 reveal된다.

핵심 규칙:

- root 근처 boundary 하나로 모든 걸 감싸면 작은 지연도 레이아웃 전체가 spinner로 바뀐다.
- 최소하지만 완결된 shell은 boundary 밖에 두고, 느린 위젯/리스트/보조 패널만 안쪽으로 넣는 편이 좋다.
- nested boundary는 "사용자가 따로 기다려도 이해할 수 있는 조각" 기준으로 자른다.

실무 해석:

- page title, nav, tabs, 주요 summary는 먼저 보여 준다.
- comments, recommendations, chart, related items 같은 부가 콘텐츠는 별도 Suspense로 잘라 늦게 채운다.

- 출처: https://react.dev/reference/react/Suspense
- 출처: https://react.dev/reference/react-dom/server/renderToReadableStream

## 5. 이미 보여 준 UI를 다시 fallback으로 바꾸는 일은 가능한 한 피해야 한다

React 문서는 이미 표시된 콘텐츠가 다시 suspend되면 fallback이 재노출될 수 있다고 설명한다. 이것은 UX를 크게 해친다.

완화 수단:

- navigation이나 비긴급 전환은 `startTransition`으로 감싼다.
- 검색/필터처럼 일부만 늦춰도 되는 업데이트는 `useDeferredValue`를 써서 기존 결과를 유지한다.
- background refresh는 화면 전체를 다시 spinner로 바꾸지 말고 inline indicator로 표시한다.

운영 원칙:

- hard loading은 "첫 진입"에만 허용한다.
- 재조회/refetch/route refresh는 stale UI + 작은 pending signal을 기본값으로 둔다.

- 출처: https://react.dev/reference/react/Suspense
- 출처: https://tanstack.com/query/latest/docs/framework/react/guides/background-fetching-indicators

## 6. Query 로딩은 "초기 대기"와 "백그라운드 갱신"을 분리해야 한다

TanStack Query는 `status === 'pending'`과 `isFetching`을 분리한다.

- `pending`: 아직 데이터가 없어 hard loading을 보여 줘야 하는 상태
- `isFetching`: 데이터는 있지만 백그라운드 refetch 중인 상태

실무 해석:

- 첫 로딩과 새로고침을 같은 spinner로 처리하면 사용자가 "데이터가 사라졌다"고 느낀다.
- background fetching은 badge, progress bar, subtle refresh copy가 더 맞다.

운영 원칙:

- 데이터가 이미 있으면 내용은 유지하고 `Refreshing...` 같은 보조 피드백만 준다.
- 전역 activity indicator가 필요하면 `useIsFetching`을 route shell 수준에서만 제한적으로 쓴다.

- 출처: https://tanstack.com/query/latest/docs/framework/react/guides/background-fetching-indicators

## 7. Retry는 한 종류가 아니라 레이어별로 나눠야 한다

Retry는 기본적으로 transient failure용이다. TanStack Query 기본값은 client에서 3회 retry, server에서는 0회 retry다. retry delay는 지수 백오프로 커진다.

retry를 켜기 좋은 경우:

- 일시적 네트워크 오류
- 5xx
- 짧은 upstream 불안정

retry를 끄거나 커스텀해야 하는 경우:

- 4xx validation/권한 오류
- idempotent하지 않은 mutation
- 사용자 액션 재시도가 필요한 결제/주문/업로드

운영 원칙:

- transport retry, query retry, user-triggered retry를 구분한다.
- mutation retry는 query retry보다 더 보수적으로 본다.
- server render 중에는 retry를 줄여 TTFB 악화를 막는다.

- 출처: https://tanstack.com/query/latest/docs/framework/react/guides/query-retries

## 8. Error recovery는 boundary reset과 data refetch를 구분해야 한다

TanStack Query의 `useQueryErrorResetBoundary`는 가장 가까운 `QueryErrorResetBoundary` 안의 query error를 reset한다. React Error Boundary의 reset 버튼과 연결하면 "다시 시도" 동선을 만들 수 있다.

중요한 구분:

- boundary reset: error UI를 치우고 다시 렌더를 시도
- data refetch: 실패한 query를 다시 읽음
- local reset: form 입력/selection만 초기화

Next.js `error.js`의 `unstable_retry()`도 비슷하게 segment를 다시 fetch/render하는 복구 경로다.

운영 원칙:

- recover 버튼은 "무엇을 다시 시도하는지"가 명확해야 한다.
- 단순 re-render만 필요한지, 데이터 재요청이 필요한지 분리한다.

- 출처: https://tanstack.com/query/latest/docs/framework/react/reference/useQueryErrorResetBoundary
- 출처: https://nextjs.org/docs/app/api-reference/file-conventions/error

## 9. Streaming SSR에서는 에러와 상태 코드가 Suspense 경계에 묶인다

React streaming SSR에서는 서버 컴포넌트가 에러를 던져도 항상 전체 렌더를 중단하지 않는다.

- shell 안에서 실패하면 fallback HTML 문서로 내려가야 한다.
- shell 밖, 즉 Suspense boundary 안에서 실패하면 서버는 fallback을 보내고 클라이언트에서 재시도한다.
- client 재시도도 실패하면 가장 가까운 Error Boundary가 최종 에러 UI를 보여 준다.

중요한 함의:

- 스트리밍이 시작되면 HTTP status를 바꾸기 어렵다.
- `loading.js`나 Suspense fallback이 먼저 나가면 응답은 보통 `200`으로 굳는다.
- 404/redirect/status가 중요한 판단은 boundary 바깥, streaming 전에 끝내야 한다.

- 출처: https://react.dev/reference/react/Suspense
- 출처: https://react.dev/reference/react-dom/server/renderToReadableStream
- 출처: https://nextjs.org/docs/app/api-reference/file-conventions/loading

## 10. Next.js App Router는 파일 시스템 자체가 boundary 구조다

`loading.js`

- route segment와 nested children에 Suspense fallback을 제공한다.
- `page.js`와 nested `layout.js`를 감싸지만, 같은 segment의 `layout.js`, `template.js`, `error.js`는 감싸지 않는다.
- navigation은 interruptible이고 shared layout은 interactive 상태를 유지한다.

`error.js`

- route segment와 nested children을 React Error Boundary로 감싼다.
- `loading.js`, `not-found.js`, `page.js`, nested `layout.js`는 감싸지만, 같은 segment 위쪽 `layout.js`와 `template.js`는 감싸지 않는다.
- root layout까지 처리하려면 `global-error.js`가 필요하다.

실무 해석:

- route-level skeleton은 `loading.tsx`
- route-level crash fallback은 `error.tsx`
- app shell/root layout crash는 `global-error.tsx`
- widget-level 복구는 수동 Suspense/ErrorBoundary를 추가

- 출처: https://nextjs.org/docs/app/api-reference/file-conventions/loading
- 출처: https://nextjs.org/docs/app/api-reference/file-conventions/error
- 출처: https://nextjs.org/docs/app/getting-started/error-handling

## 11. Graceful degradation의 핵심은 "전체 중단 대신 부분 손실"이다

좋은 graceful degradation은 아래 방향을 가진다.

- 전체 페이지를 실패시키지 않고 실패한 조각만 대체한다.
- 이미 본 콘텐츠는 유지한다.
- 데이터가 조금 오래돼도 읽을 수 있는 상태를 우선 유지한다.
- retry affordance를 명확히 준다.
- 민감한 서버 에러 세부정보는 클라이언트에 노출하지 않는다.

좋은 패턴:

- stale content + subtle refresh indicator
- widget-level fallback + page shell 유지
- last known good HTML/summary 유지
- segment retry 버튼 제공

나쁜 패턴:

- background refetch마다 전체 화면 spinner
- 작은 위젯 오류 때문에 root error page로 승격
- validation 오류를 boundary로 던져 crash처럼 보이게 처리

- 출처: https://react.dev/reference/react/Suspense
- 출처: https://nextjs.org/docs/app/api-reference/file-conventions/error
- 출처: https://tanstack.com/query/latest/docs/framework/react/guides/background-fetching-indicators

## 12. 레이어별 에러 흐름 맵

| 레이어 | 다뤄야 할 실패 | 권장 처리 |
|---|---|---|
| action/form | validation, business reject | return value로 렌더 가능한 메시지 |
| server component/data fetch | expected 404/empty/permission | conditional UI, `notFound`, redirect |
| query cache | transient network/server error | bounded retry + reset/retry affordance |
| widget render | unexpected render crash | local Error Boundary fallback |
| route segment | uncaught subtree crash | `error.js` |
| root shell | layout/template 수준 치명 오류 | `global-error.js` |
| refresh/navigation | resuspend | `startTransition`, stale UI 유지 |

## 13. 아키텍처 리뷰 체크리스트

- [ ] expected error와 uncaught exception을 분리했는가
- [ ] 첫 진입 hard loading과 background refresh UI를 분리했는가
- [ ] root spinner 대신 shell + nested Suspense로 잘랐는가
- [ ] 이미 표시된 콘텐츠가 refetch 때 사라지지 않는가
- [ ] retry가 transient failure에만 적용되는가
- [ ] recover 버튼이 boundary reset인지 data refetch인지 명확한가
- [ ] route-level fallback은 `loading.js`/`error.js`, widget-level fallback은 수동 boundary로 분리했는가
- [ ] status code가 중요한 판정을 streaming 이전에 끝내는가
- [ ] event handler 에러를 boundary에 기대지 않고 직접 처리하는가
- [ ] 서버 에러 세부정보를 클라이언트에 과도하게 노출하지 않는가

## 짧은 결론

Error & Loading 아키텍처의 핵심은 "실패를 없애는 것"이 아니라 "실패와 지연의 폭발 반경을 줄이는 것"이다. shell은 유지하고, 늦는 부분은 Suspense로 늦게 채우고, 깨지는 부분은 가장 가까운 boundary에서 막고, retry와 refresh는 전체 화면 교체 없이 좁게 설계하는 편이 가장 견고하다.

## sources

- https://react.dev/reference/react/Suspense
- https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary
- https://react.dev/reference/react-dom/server/renderToReadableStream
- https://nextjs.org/docs/app/api-reference/file-conventions/loading
- https://nextjs.org/docs/app/api-reference/file-conventions/error
- https://nextjs.org/docs/app/getting-started/error-handling
- https://tanstack.com/query/latest/docs/framework/react/guides/background-fetching-indicators
- https://tanstack.com/query/latest/docs/framework/react/guides/query-retries
- https://tanstack.com/query/latest/docs/framework/react/reference/useQueryErrorResetBoundary
