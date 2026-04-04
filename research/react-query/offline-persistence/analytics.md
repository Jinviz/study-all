# Offline, Persistence & Multi-Environment — 핵심 분석

리서치 기준일: 2026-04-04

## 1. 이 주제의 핵심은 "오프라인을 어떻게 감지할지"와 "캐시를 언제 어디서 복원할지"를 TanStack Query 바깥 환경과 연결하는 데 있다

- 기본 query/mutation 모델은 브라우저 중심 가정을 가진다.
- 하지만 실제 앱은 다음처럼 환경 차이가 크다.
  - 브라우저 탭 간 상태 동기화
  - 앱 재실행 후 cache 복원
  - React Native의 네트워크/포커스 이벤트
  - extension worker 같은 비표준 런타임
- 이 차이를 흡수하는 층이 `networkMode`, persister, `focusManager`, `onlineManager`, `environmentManager`다.

실무 해석:
- offline/persistence 이슈는 query key나 staleTime보다도 "현재 런타임을 TanStack Query가 어떻게 인식하느냐"가 먼저다.

- 출처: `.ref/react-query/framework/react/guides/network-mode.md`, `.ref/react-query/framework/react/plugins/persistQueryClient.md`, `.ref/react-query/reference/focusManager.md`, `.ref/react-query/reference/onlineManager.md`, `.ref/react-query/reference/environmentManager.md`

## 2. `networkMode`는 네트워크 단절을 에러로 볼지, 일시 정지로 볼지 결정한다

- 기본 `online` 모드에서는 네트워크가 없으면 query/mutation이 실행되지 않고 query는 `fetchStatus: 'paused'`가 될 수 있다.
- 이미 실행 중인 fetch가 offline을 만나면 retry가 멈췄다가 reconnect 후 이어서 계속된다.
- `always`는 online/offline을 무시한다. local storage, AsyncStorage, mock promise처럼 네트워크가 필요 없는 query에 맞다.
- `offlineFirst`는 한 번은 실행해 보고, 이후 retry는 offline 시 pause하는 절충안이다. service worker나 HTTP cache와 잘 맞는다.

실무 해석:
- 오프라인 앱에서 `pending`만 보는 UI는 불충분하다.
- "지금 못 하는 것"인지, "실패한 것"인지, "나중에 이어서 계속할 것"인지가 모드에 따라 달라진다.

- 출처: `.ref/react-query/framework/react/guides/network-mode.md`

## 3. `onlineManager`와 `focusManager`는 기본 브라우저 가정을 환경별 이벤트로 치환하는 adapter layer다

- `onlineManager`는 기본적으로 `window`의 `online`/`offline` 이벤트를 듣고, 시작 상태는 항상 `online: true`로 둔다.
- 문서는 과거 `navigator.onLine`이 Chromium 계열에서 false negative가 많아 더 이상 기본 판단에 쓰지 않는다고 설명한다.
- `focusManager`는 visibility/focus 상태를 관리하고, 기본 listener를 교체하거나 수동으로 focus를 밀어 넣을 수 있다.
- 둘 다 `setEventListener`, `subscribe`, 수동 setter를 제공한다.

실무 해석:
- 웹이 아닌 환경에서는 TanStack Query 기본 listener를 그대로 믿지 말고, 플랫폼 이벤트와 연결해야 한다.
- 반대로 브라우저에서도 iframe/embedded view 같은 특수 환경이면 custom listener가 필요할 수 있다.

- 출처: `.ref/react-query/reference/onlineManager.md`, `.ref/react-query/reference/focusManager.md`

## 4. React Native에서는 online/focus를 직접 연결해 주지 않으면 reconnect/refocus semantics가 온전히 동작하지 않는다

- React Native 문서는 `onlineManager`를 NetInfo 또는 Expo Network에 연결하는 패턴을 제공한다.
- app focus는 `AppState`와 `focusManager.setFocused`로 연결한다.
- screen-level focus는 React Navigation의 `useFocusEffect`나 `useIsFocused`와 함께 다룰 수 있다.
- `subscribed`를 `useIsFocused()`와 연결하면, out-of-focus screen에서 query를 live 상태로 유지하지 않을 수 있다.

실무 해석:
- 모바일에서는 브라우저 탭 모델이 없으므로, app focus와 screen focus를 구분해서 다루는 편이 중요하다.
- background screen까지 계속 subscribe시키면 배터리와 re-render 비용이 커질 수 있다.

- 출처: `.ref/react-query/framework/react/react-native.md`

## 5. persistence의 핵심은 "dehydrate된 client state를 저장하고, restore 시 race condition 없이 hydrate하는 것"이다

- `persistQueryClientSave`, `persistQueryClientSubscribe`, `persistQueryClientRestore`, `persistQueryClient`가 핵심 API다.
- persister는 `persistClient`, `restoreClient`, `removeClient` 세 함수만 구현하면 된다.
- 문제는 restore가 비동기라는 점이다. 앱이 restore보다 먼저 렌더되면 mount된 query가 restore와 경쟁해 race condition이 생길 수 있다.
- 그래서 문서는 일반 `persistQueryClient(...)` + 수동 render보다 `PersistQueryClientProvider` 사용을 권장한다.
- 이 provider는 lifecycle에 맞춰 subscribe/unsubscribe를 관리하고, restore가 끝날 때까지 query가 즉시 fetch를 시작하지 않게 막는다.

실무 해석:
- persistence는 저장보다 restore 타이밍이 더 중요하다.
- "앱 켜자마자 refetch해서 방금 복원한 cache를 덮어쓴다"는 문제를 막으려면 provider 경로가 사실상 기본값이다.

- 출처: `.ref/react-query/framework/react/plugins/persistQueryClient.md`

## 6. persistence에서는 `gcTime`, `maxAge`, `buster`를 함께 맞춰야 한다

- 문서는 persist를 제대로 쓰려면 `QueryClient`의 `gcTime`을 hydration 시점 기본값 5분보다 길게 잡으라고 경고한다.
- 보통 `gcTime >= maxAge`가 되어야 한다. 예를 들어 `maxAge`가 24시간이면 `gcTime`도 24시간 이상이어야 한다.
- 더 낮으면 저장된 cache가 기대보다 빨리 버려진다.
- `buster`를 두면 앱 버전 변경 등으로 기존 persisted cache를 강제로 무효화할 수 있다.
- expired, busted, error, empty 상태의 persisted cache는 즉시 제거된다.

실무 해석:
- persistence는 단순히 localStorage에 저장하는 기능이 아니라 "얼마나 오래 신뢰할지" 정책 설계다.
- 버전 배포 후 schema가 바뀔 수 있는 앱은 `buster` 없이는 낡은 cache를 다시 hydrate할 수 있다.

- 출처: `.ref/react-query/framework/react/plugins/persistQueryClient.md`

## 7. 현재 권장 persister는 async 쪽이고, sync storage persister는 deprecated다

- `createAsyncStoragePersister`는 React Native AsyncStorage를 포함해 async interface를 따르는 storage를 받는다.
- 중요한 점은 `window.localStorage`처럼 동기 storage도 async interface를 만족하므로 async persister로 감쌀 수 있다는 것이다.
- `createSyncStoragePersister`는 deprecated이며 다음 major에서 제거 예정이라고 명시돼 있다.
- 두 persister 모두 기본 `throttleTime` 1000ms, key `REACT_QUERY_OFFLINE_CACHE`, serialize/deserialize override, retry hook을 제공한다.
- sync persister 문서는 용량 초과 같은 실패 시 `removeOldestQuery` 같은 retry 전략을 예시로 든다.

실무 해석:
- 새 코드라면 async persister를 기본으로 보고, sync persister는 레거시 호환용으로만 보는 편이 맞다.
- storage 용량이 빡빡하면 serialization/compression/retry 정책까지 같이 설계해야 한다.

- 출처: `.ref/react-query/framework/react/plugins/createAsyncStoragePersister.md`, `.ref/react-query/framework/react/plugins/createSyncStoragePersister.md`

## 8. persisted mutations까지 고려하면 restore 이후 `resumePausedMutations`와 mutation defaults가 연결된다

- `PersistQueryClientProvider`의 `onSuccess`는 restore 완료 후 추가 작업을 넣는 지점이다.
- 문서는 여기서 `queryClient.resumePausedMutations()`를 호출할 수 있다고 안내한다.
- `queryClient.setMutationDefaults`를 쓰면 `mutationKey` 기반 기본 mutation options를 등록할 수 있다.
- 이 조합은 offline 중 pause된 mutation을 앱 재실행 후 재개하는 기반이 된다.

이 문단은 source에 근거한 해석이다:
- 즉, persisted query cache만 복원하면 offline workflow가 완성되는 것이 아니다.
- write queue까지 다루려면 mutation defaults와 resume 시점을 같이 설계해야 한다.

- 출처: `.ref/react-query/framework/react/plugins/persistQueryClient.md`, `.ref/react-query/reference/QueryClient.md`

## 9. `broadcastQueryClient`는 storage persistence와 별개의 "실시간 탭 간 동기화" 도구다

- `broadcastQueryClient`는 같은 origin의 브라우저 탭/윈도우 사이에서 queryClient 상태를 브로드캐스트한다.
- 저장이 아니라 동기화가 목적이다.
- 문서는 이를 experimental로 분류하고, minor/patch에서도 breaking change가 날 수 있으니 patch 버전까지 고정하라고 경고한다.

실무 해석:
- persistence는 "앱 재시작 후 복원", broadcast는 "동시에 열린 탭 간 즉시 반영"에 가깝다.
- 둘은 대체 관계가 아니라 성격이 다르다.

- 출처: `.ref/react-query/framework/react/plugins/broadcastQueryClient.md`

## 10. `environmentManager`는 non-browser/non-traditional runtime에서 server detection 자체를 바꾸는 escape hatch다

- `environmentManager`는 현재 런타임을 server처럼 볼지 판정하는 전역 훅이다.
- 기본적으로 query-core의 `isServer` 판단을 따르지만, extension worker 같은 환경에서는 직접 override할 수 있다.

실무 해석:
- SSR/CSR 경계가 애매한 런타임에서는 `focusManager`나 `onlineManager`보다 먼저 "이 환경을 server로 볼지"가 잘못 잡혀 있을 수 있다.
- 일반 웹앱에서는 거의 안 건드리지만, 특수 런타임에서는 중요한 탈출구다.

- 출처: `.ref/react-query/reference/environmentManager.md`

## 11. 실무 체크리스트

- 네트워크 단절을 pause로 볼지 무시할지 `networkMode`부터 정한다.
- 모바일/특수 런타임에서는 `onlineManager`와 `focusManager`를 플랫폼 이벤트에 연결한다.
- persistence는 수동 restore보다 `PersistQueryClientProvider`를 기본으로 본다.
- `gcTime >= maxAge`를 맞추고, 배포 버전 변경 시 `buster`를 검토한다.
- 새 코드는 `createAsyncStoragePersister`를 우선하고, sync persister는 deprecated 전제에서만 쓴다.
- 여러 탭 즉시 동기화가 필요하면 persistence와 별도로 `broadcastQueryClient`를 검토한다.
- offline write까지 필요하면 `setMutationDefaults`와 `resumePausedMutations`를 함께 설계한다.
- 비표준 런타임이면 마지막으로 `environmentManager` override 필요 여부를 본다.

## sources

- `.ref/react-query/framework/react/guides/network-mode.md`
- `.ref/react-query/framework/react/plugins/persistQueryClient.md`
- `.ref/react-query/framework/react/plugins/createAsyncStoragePersister.md`
- `.ref/react-query/framework/react/plugins/createSyncStoragePersister.md`
- `.ref/react-query/framework/react/plugins/broadcastQueryClient.md`
- `.ref/react-query/framework/react/react-native.md`
- `.ref/react-query/reference/focusManager.md`
- `.ref/react-query/reference/onlineManager.md`
- `.ref/react-query/reference/environmentManager.md`
- `.ref/react-query/reference/QueryClient.md`
