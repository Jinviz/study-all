# Mutation Workflow & Cache Updates — 핵심 분석

리서치 기준일: 2026-04-04

## 1. Mutation은 "서버 상태를 읽는 query"와 달리 "서버에 side effect를 만드는 쓰기 흐름"이다

- 문서는 mutation을 create/update/delete 또는 그 밖의 server side-effect를 수행하는 용도로 정의한다.
- query가 선언형 구독이라면, mutation은 사용자가 명시적으로 트리거하는 비동기 작업에 가깝다.
- 그래서 mutation의 핵심은 캐시 저장 자체보다 "성공/실패 후 읽기 쪽을 어떻게 동기화할지"에 있다.

실무 해석:
- `useMutation`만 호출한다고 UI가 자동으로 최신화되지는 않는다.
- mutation 설계의 중심은 서버 쓰기 + query cache reconciliation의 묶음이다.

- 출처: `.ref/react-query/framework/react/guides/mutations.md`

## 2. Mutation 상태 모델은 query보다 단순하지만, callback lifecycle이 훨씬 중요하다

- mutation 상태는 `idle`, `pending`, `error`, `success` 네 가지다.
- `variables`, `submittedAt`, `data`, `error`가 함께 남아 현재 쓰기 흐름을 표현한다.
- `onMutate -> onSuccess/onError -> onSettled`가 기본 lifecycle이고, 각 callback은 Promise를 반환하면 다음 단계 전에 await된다.
- `mutate`에 넘기는 per-call callback은 component-specific side effect에 적합하지만, 연속 호출에서는 마지막 호출 기준으로 한 번만 실행될 수 있다.
- 반면 `useMutation` 옵션에 둔 handler는 각 mutation 실행마다 호출된다.

실무 해석:
- "저장 성공 후 toast"처럼 호출 지점별 효과는 `mutate` 옵션으로 두고,
- cache update나 invalidation처럼 모든 호출에 공통인 것은 `useMutation` 레벨에 두는 편이 안전하다.

- 출처: `.ref/react-query/framework/react/guides/mutations.md`, `.ref/react-query/framework/react/reference/useMutation.md`

## 3. Mutation 후 cache reconciliation에는 세 가지 큰 전략이 있다

- 문서 기준으로 크게 세 갈래다.
  - 관련 query를 invalidate해서 서버 진실을 다시 읽는다.
  - mutation response를 바로 `setQueryData`로 반영한다.
  - 성공 전에 optimistic update를 먼저 보여 주고, 실패 시 rollback한다.
- 어떤 전략을 쓰든 핵심은 "이 쓰기 결과가 어떤 query key들에 영향을 주는가"를 명확히 아는 것이다.

실무 해석:
- mutation 자체보다 "어떤 read model이 깨졌는가"를 먼저 식별해야 후속 처리가 설계된다.

- 출처: `.ref/react-query/framework/react/guides/invalidations-from-mutations.md`, `.ref/react-query/framework/react/guides/updates-from-mutation-responses.md`, `.ref/react-query/framework/react/guides/optimistic-updates.md`

## 4. 가장 보수적인 기본 전략은 `onSuccess`에서 invalidate하는 것이다

- mutation 성공 후 관련 query들을 `invalidateQueries`하면 stale 처리 후 필요 시 refetch가 일어난다.
- 여러 query를 invalidate해야 하면 `Promise.all`로 묶을 수 있다.
- `onSuccess`에서 Promise를 반환하면 mutation은 그 작업이 끝날 때까지 `pending` 상태를 유지한다.

운영 원칙:
- 서버가 최종 객체를 완전히 돌려주지 않거나, 여러 list/detail view를 함께 갱신해야 하면 invalidate가 가장 안전하다.
- 반대로 "정확히 어느 cache entry를 어떤 값으로 바꿀지"를 모르면 direct write보다 invalidate가 낫다.

- 출처: `.ref/react-query/framework/react/guides/invalidations-from-mutations.md`, `.ref/react-query/framework/react/guides/mutations.md`

## 5. 서버가 최신 객체를 응답으로 준다면 `setQueryData`가 invalidate보다 효율적일 수 있다

- update mutation이 최신 object를 응답으로 주면, 같은 객체를 읽는 query에 바로 `setQueryData`를 적용할 수 있다.
- 이 패턴은 detail query처럼 영향을 받는 key가 명확할 때 특히 유용하다.
- 중요한 제약은 immutability다. cache에서 꺼낸 객체를 제자리에서 mutate하면 안 된다.

실무 해석:
- "상세 1건 수정"은 direct write가 잘 맞고,
- "여러 필터 list에 퍼져 있는 항목 변경"은 invalidate가 더 단순할 수 있다.
- direct write는 정밀하지만 영향 범위를 잘못 판단하면 stale view를 남기기 쉽다.

- 출처: `.ref/react-query/framework/react/guides/updates-from-mutation-responses.md`

## 6. Optimistic update는 UI-only 방식과 cache 방식으로 나눠서 봐야 한다

- UI-only optimistic update는 mutation의 `variables`, `isPending`, `isError`를 이용해 임시 행을 렌더링하는 방식이다.
- 이 방식은 cache를 건드리지 않아 rollback 코드가 단순하다.
- 여러 화면이 동시에 같은 optimistic 결과를 알아야 하면 cache 기반 optimistic update가 필요하다.
- cache 방식에서는 보통 `onMutate`에서:
  - 관련 refetch를 취소하고
  - 이전 값을 snapshot하고
  - optimistic value를 `setQueryData`로 기록한 뒤
  - snapshot을 반환한다.
- 이후 `onError`에서 snapshot으로 rollback하고, `onSettled`에서 invalidate해 서버 진실과 다시 맞춘다.

실무 해석:
- 한 화면에서만 임시 항목을 보여 주면 충분하면 UI 방식이 더 쉽다.
- 여러 위젯, badge, list가 동시에 반응해야 하면 cache 방식이 필요하다.

- 출처: `.ref/react-query/framework/react/guides/optimistic-updates.md`

## 7. Rollback에서 중요한 것은 "optimistic write 전에 refetch를 막고, 이전 상태를 정확히 보존하는 것"이다

- 문서는 optimistic write 전에 `cancelQueries`를 먼저 호출해 뒤늦은 refetch가 optimistic state를 덮어쓰지 않게 한다.
- `onMutate` 반환값은 `onError`와 `onSettled`에 전달되므로 rollback payload로 쓰기 좋다.
- rollback이 refetch만으로 충분한 경우도 있지만, 서버 오류 때문에 refetch가 실패할 수 있으면 snapshot 복원이 더 안전하다.

이 문단은 source에 근거한 해석이다:
- optimistic update의 진짜 비용은 "먼저 그려 보는 것"이 아니라 "실패 시 일관되게 되돌리는 것"이다.
- 따라서 optimistic update를 도입할수록 write 대상 query key 범위와 rollback payload 설계가 더 중요해진다.

- 출처: `.ref/react-query/framework/react/guides/optimistic-updates.md`, `.ref/react-query/framework/react/guides/mutations.md`

## 8. Mutation 관측 범위가 넓어지면 `mutationKey`, `useMutationState`, global callbacks가 유용해진다

- `mutationKey`를 두면 `setMutationDefaults`나 `useMutationState`와 연결해 mutation 계열을 그룹화할 수 있다.
- `useMutationState`는 다른 component에서도 pending mutation의 `variables`나 `data`를 읽을 수 있게 해 준다.
- `MutationCache`의 global callbacks는 개별 mutation이 override할 수 없는 전역 side effect를 두는 지점이다.
- 문서상 이 global callback은 `defaultOptions`와 달리 항상 호출된다.

실무 해석:
- 전역 toast, audit logging, 공통 optimistic telemetry 같은 것은 `MutationCache` 레벨이 맞다.
- 반대로 domain cache update는 여전히 개별 mutation 가까이에 두는 편이 추적 가능하다.

- 출처: `.ref/react-query/framework/react/reference/useMutation.md`, `.ref/react-query/framework/react/reference/useMutationState.md`, `.ref/react-query/reference/MutationCache.md`

## 9. Mutation은 기본적으로 retry하지 않으며, 병렬이 기본이고 필요하면 직렬화할 수 있다

- `useMutation`의 retry 기본값은 0이다.
- mutations는 기본적으로 서로 병렬로 실행된다.
- 같은 `scope.id`를 주면 해당 mutations는 직렬로 실행된다.
- offline 때문에 실패한 mutation은 reconnect 후 같은 순서로 retry될 수 있다.

실무 해석:
- write 작업은 query보다 보수적으로 다루는 것이 기본이다.
- 같은 리소스에 순서가 중요한 쓰기라면 `scope`나 상위 레벨 큐잉 전략을 검토해야 한다.

- 출처: `.ref/react-query/framework/react/guides/mutations.md`, `.ref/react-query/framework/react/reference/useMutation.md`

## 10. 실무 체크리스트

- mutation을 만들 때는 "성공 후 어떤 query key들이 깨지는가"를 먼저 적는다.
- 최신 객체 응답이 충분하면 `setQueryData`, 영향 범위가 넓거나 불확실하면 invalidate를 우선 검토한다.
- optimistic update는 UI-only와 cache 방식 중 더 싼 쪽을 고른다.
- cache optimistic update에서는 `cancelQueries -> snapshot -> optimistic write -> rollback/invalidate` 순서를 지킨다.
- cache write는 항상 immutable하게 수행한다.
- 공통 cache update는 `useMutation` 옵션에, 호출별 부가 효과는 `mutate` 옵션에 둔다.
- 연속 mutation에서는 per-call callback이 마지막 호출 기준으로만 실행될 수 있음을 기억한다.

## sources

- `.ref/react-query/framework/react/guides/mutations.md`
- `.ref/react-query/framework/react/guides/invalidations-from-mutations.md`
- `.ref/react-query/framework/react/guides/updates-from-mutation-responses.md`
- `.ref/react-query/framework/react/guides/optimistic-updates.md`
- `.ref/react-query/framework/react/reference/useMutation.md`
- `.ref/react-query/framework/react/reference/useMutationState.md`
- `.ref/react-query/framework/react/reference/mutationOptions.md`
- `.ref/react-query/reference/MutationCache.md`
