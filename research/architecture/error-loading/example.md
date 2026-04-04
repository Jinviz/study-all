```md
sources:

- https://react.dev/reference/react/Suspense
- https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary
- https://react.dev/reference/react-dom/server/renderToReadableStream
- https://nextjs.org/docs/app/api-reference/file-conventions/loading
- https://nextjs.org/docs/app/api-reference/file-conventions/error
- https://nextjs.org/docs/app/getting-started/error-handling
- https://tanstack.com/query/latest/docs/framework/react/guides/background-fetching-indicators
- https://tanstack.com/query/latest/docs/framework/react/guides/query-retries
- https://tanstack.com/query/latest/docs/framework/react/reference/useQueryErrorResetBoundary

date: 2026.04.05
```

# Error & Loading 아키텍처 예시 모음

이 문서는 loading fallback, error boundary, retry/recovery를 실제 구조 예시 중심으로 재구성한 synthesis다.

## 1. route shell + nested widget 경계 예시

가장 흔한 좋은 구조는 route shell을 유지하고, 느리고 불안정한 조각만 따로 감싸는 방식이다.

```text
ProductPageRoute
- shell
  - top nav
  - page title
  - product summary
- slow sections
  - reviews
  - recommendations
  - price history chart
```

권장 경계:

```text
Route
├─ shell (boundary 밖)
├─ Suspense: reviews fallback
├─ Suspense + ErrorBoundary: recommendations widget
└─ Suspense + ErrorBoundary: chart widget
```

효과:

- summary와 nav는 먼저 보인다
- 느린 위젯만 skeleton으로 대체된다
- widget crash가 page 전체를 날리지 않는다

## 2. Next.js App Router 파일 구조 예시

```text
app/
  dashboard/
    loading.tsx
    error.tsx
    page.tsx
    analytics/
      loading.tsx
      error.tsx
      page.tsx
  global-error.tsx
```

의미:

- `dashboard/loading.tsx`: dashboard segment 전체의 즉시 loading UI
- `dashboard/error.tsx`: dashboard segment와 nested child의 uncaught exception 처리
- `dashboard/analytics/loading.tsx`: analytics 하위만 더 세밀한 skeleton
- `dashboard/analytics/error.tsx`: analytics 위젯성 crash를 더 좁게 처리
- `global-error.tsx`: root layout 수준 실패 처리

## 3. `loading.tsx` 예시

```tsx
// app/dashboard/loading.tsx
export default function Loading() {
  return (
    <section>
      <DashboardHeaderSkeleton />
      <StatsCardsSkeleton />
      <ChartSkeleton />
    </section>
  );
}
```

원칙:

- spinner 하나보다 "곧 나올 화면의 형태"를 보여 주는 skeleton이 더 낫다
- 가벼워야 하고, route shell 의미를 잃지 않아야 한다

## 4. `error.tsx` 예시

```tsx
'use client';

import { useEffect } from 'react';

export default function ErrorPage({
  error,
  unstable_retry,
}: {
  error: Error & { digest?: string };
  unstable_retry: () => void;
}) {
  useEffect(() => {
    console.error(error);
  }, [error]);

  return (
    <section>
      <h2>Dashboard 데이터를 불러오지 못했습니다.</h2>
      <p>잠시 후 다시 시도해 주세요.</p>
      <button onClick={() => unstable_retry()}>다시 시도</button>
    </section>
  );
}
```

핵심:

- 로깅과 사용자 fallback을 분리
- recovery affordance를 제공
- segment 범위에서만 복구 시도

## 5. nested Suspense + ErrorBoundary 예시

```tsx
import { Suspense } from 'react';
import { ErrorBoundary } from 'react-error-boundary';

export default function ProductPage() {
  return (
    <>
      <ProductHeader />
      <ProductSummary />

      <Suspense fallback={<ReviewsSkeleton />}>
        <ReviewsSection />
      </Suspense>

      <ErrorBoundary fallback={<RecommendationsErrorCard />}>
        <Suspense fallback={<RecommendationsSkeleton />}>
          <RecommendationsSection />
        </Suspense>
      </ErrorBoundary>
    </>
  );
}
```

이 배치가 의미하는 것:

- loading은 Suspense가 담당
- render crash는 ErrorBoundary가 담당
- recommendations 문제는 recommendations 영역에서만 끝난다

## 6. 이미 보이는 UI를 유지하는 검색 예시

검색 결과처럼 이미 보이는 목록이 있는 경우에는 fallback으로 갈아엎지 않는 편이 낫다.

```tsx
import { Suspense, useDeferredValue, useState } from 'react';

export default function SearchPage() {
  const [query, setQuery] = useState('');
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  return (
    <>
      <SearchInput value={query} onChange={setQuery} />
      <div style={{ opacity: isStale ? 0.6 : 1 }}>
        <Suspense fallback={<ResultsSkeleton />}>
          <SearchResults query={deferredQuery} />
        </Suspense>
      </div>
    </>
  );
}
```

핵심:

- 입력은 즉시 반응
- 결과 목록은 이전 결과를 잠시 유지
- 전체 영역을 다시 spinner로 바꾸지 않음

## 7. Query 첫 로딩 vs background refresh 예시

```tsx
function OrdersTable() {
  const {
    status,
    data,
    error,
    isFetching,
  } = useQuery({
    queryKey: ['orders'],
    queryFn: fetchOrders,
  });

  if (status === 'pending') {
    return <OrdersTableSkeleton />;
  }

  if (status === 'error') {
    return <InlineError message={error.message} />;
  }

  return (
    <>
      {isFetching ? <SmallRefreshIndicator /> : null}
      <OrdersRows rows={data} />
    </>
  );
}
```

핵심:

- 첫 로딩만 skeleton
- refetch는 데이터 유지 + 작은 indicator

## 8. Query + ErrorBoundary reset 예시

```tsx
import {
  QueryErrorResetBoundary,
  useQuery,
  useQueryErrorResetBoundary,
} from '@tanstack/react-query';
import { ErrorBoundary } from 'react-error-boundary';

type ApiError = Error & { status?: number };

function OrdersWidget() {
  const { data } = useQuery({
    queryKey: ['orders'],
    queryFn: fetchOrders,
    throwOnError: true,
    retry: (count, error: ApiError) => {
      if (error.status === 400 || error.status === 401 || error.status === 403) {
        return false;
      }
      return count < 2;
    },
  });

  return <OrdersRows rows={data} />;
}

function OrdersBoundary() {
  const { reset } = useQueryErrorResetBoundary();

  return (
    <ErrorBoundary
      onReset={reset}
      fallbackRender={({ resetErrorBoundary }) => (
        <InlineRetryCard onRetry={resetErrorBoundary} />
      )}
    >
      <OrdersWidget />
    </ErrorBoundary>
  );
}

export function OrdersSection() {
  return (
    <QueryErrorResetBoundary>
      <OrdersBoundary />
    </QueryErrorResetBoundary>
  );
}
```

핵심:

- retry policy를 status별로 제한
- boundary reset과 query error reset을 연결
- 재시도 범위를 widget 안으로 제한

## 9. expected error는 return value로 처리하는 예시

Server Function validation 실패는 crash처럼 다루지 않는 편이 맞다.

```tsx
'use server';

export async function createPost(prevState: { message: string }, formData: FormData) {
  const title = String(formData.get('title') ?? '');

  if (title.trim().length === 0) {
    return { message: '제목을 입력해 주세요.' };
  }

  const res = await fetch('https://api.example.com/posts', {
    method: 'POST',
    body: JSON.stringify({ title }),
  });

  if (!res.ok) {
    return { message: '저장에 실패했습니다.' };
  }

  return { message: '' };
}
```

반대로 버그성 예외는 throw해서 boundary로 보낸다.

```tsx
import { notFound } from 'next/navigation';

export default async function Page() {
  const res = await fetch('https://api.example.com/dashboard');

  if (!res.ok && res.status === 404) {
    notFound();
  }

  if (!res.ok) {
    throw new Error('Unexpected dashboard failure');
  }

  const data = await res.json();
  return <Dashboard data={data} />;
}
```

## 10. graceful degradation 예시

client render 실패 때 마지막으로 보던 서버 HTML을 유지하는 전략도 가능하다.

```tsx
'use client';

import React from 'react';

export class GracefullyDegradingErrorBoundary extends React.Component<
  { children: React.ReactNode },
  { hasError: boolean }
> {
  private contentRef = React.createRef<HTMLDivElement>();

  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  render() {
    if (this.state.hasError) {
      return (
        <>
          <div
            ref={this.contentRef}
            suppressHydrationWarning
            dangerouslySetInnerHTML={{
              __html: this.contentRef.current?.innerHTML ?? '',
            }}
          />
          <InlineStickyBanner message="일부 화면 렌더링에 문제가 발생했습니다." />
        </>
      );
    }

    return <div ref={this.contentRef}>{this.props.children}</div>;
  }
}
```

잘 맞는 경우:

- dashboard/read-heavy 화면
- "아예 빈 화면"보다 "조금 오래된 화면 유지"가 나은 경우

주의:

- interactive state 복원까지 자동으로 되는 것은 아니다
- write-heavy 화면에는 더 보수적으로 적용해야 한다

## 11. 레이어별 fallback 예시

```text
루트
- global-error.tsx

route segment
- loading.tsx
- error.tsx

widget
- Suspense fallback
- ErrorBoundary fallback

inline action
- validation message
- retry button
```

좋은 기본 배치:

1. root는 치명 오류만 처리한다.
2. route는 페이지 수준 skeleton과 crash fallback을 가진다.
3. widget은 개별 skeleton/error card를 가진다.
4. form/action은 필드 또는 inline message로 처리한다.

## 12. Retry budget 예시

```text
read query
- network timeout / 5xx: auto retry 2~3회
- 404 / 401 / 403 / validation: no auto retry

mutation
- optimistic UI write: 기본 no retry 또는 매우 보수적 retry
- 결제/주문: 사용자 명시적 retry

segment boundary
- unstable_retry button 제공

global shell
- 자동 retry보다 support path / reload affordance 우선
```

핵심은 "무엇을 누가 다시 시도하는가"를 구분하는 것이다.
