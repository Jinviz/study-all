# Concurrent Features — 예제 모음

리서치 기준일: 2026-04-04

## 1. `useTransition`으로 탭 전환을 non-blocking 처리

탭 전환은 급한 입력보다 우선순위가 낮다. `isPending`으로 사용자에게 전환 중 상태도 보여 줄 수 있다.

```jsx
function TabContainer() {
  const [tab, setTab] = useState('about');
  const [isPending, startTransition] = useTransition();

  function selectTab(nextTab) {
    startTransition(() => {
      setTab(nextTab);
    });
  }

  return (
    <>
      <TabButton isActive={tab === 'about'} isPending={isPending} onClick={() => selectTab('about')}>
        About
      </TabButton>
      <TabButton isActive={tab === 'posts'} isPending={isPending} onClick={() => selectTab('posts')}>
        Posts
      </TabButton>
      {tab === 'about' ? <AboutTab /> : <PostsTab />}
    </>
  );
}
```

- 출처: `.ref/react/reference/react/useTransition.md`

## 2. `await` 뒤 update는 다시 감싸야 한다

현재 React는 `await` 뒤 state update를 자동으로 Transition으로 이어 주지 않는다.

```jsx
function CheckoutForm() {
  const [quantity, setQuantity] = useState(1);
  const [isPending, startTransition] = useTransition();

  function onSubmit(newQuantity) {
    startTransition(async () => {
      const savedQuantity = await updateQuantity(newQuantity);

      startTransition(() => {
        setQuantity(savedQuantity);
      });
    });
  }
}
```

- 출처: `.ref/react/reference/react/useTransition.md`, `.ref/react/reference/react/startTransition.md`

## 3. input state는 Transition으로 다루지 않는다

controlled input은 항상 동기적으로 갱신해야 한다.

```jsx
// 🔴 Bad
function SearchBox() {
  const [text, setText] = useState('');
  const [isPending, startTransition] = useTransition();

  function handleChange(e) {
    startTransition(() => {
      setText(e.target.value);
    });
  }

  return <input value={text} onChange={handleChange} />;
}

// ✅ Good
function SearchBox() {
  const [text, setText] = useState('');
  const deferredText = useDeferredValue(text);

  return (
    <>
      <input value={text} onChange={e => setText(e.target.value)} />
      <SlowResults query={deferredText} />
    </>
  );
}
```

- 출처: `.ref/react/reference/react/useTransition.md`, `.ref/react/reference/react/useDeferredValue.md`

## 4. `useDeferredValue`로 stale result 유지

새 결과를 기다리는 동안 fallback 대신 이전 결과를 그대로 보여 줄 수 있다.

```jsx
function SearchPage() {
  const [query, setQuery] = useState('');
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  return (
    <>
      <input value={query} onChange={e => setQuery(e.target.value)} />
      <Suspense fallback={<h2>Loading...</h2>}>
        <div style={{ opacity: isStale ? 0.5 : 1 }}>
          <SearchResults query={deferredQuery} />
        </div>
      </Suspense>
    </>
  );
}
```

포인트:
- input은 즉시 갱신된다
- 결과 목록은 잠시 이전 query를 유지한다
- stale 상태를 opacity 같은 inline signal로 드러낼 수 있다

- 출처: `.ref/react/reference/react/useDeferredValue.md`, `.ref/react/reference/react/Suspense.md`

## 5. 느린 하위 트리는 `memo`와 같이 쓴다

`useDeferredValue`만으로는 느린 하위 트리의 re-render를 건너뛸 수 없다. prop이 같은 동안 실제로 skip하려면 `memo`가 필요하다.

```jsx
const SlowList = memo(function SlowList({ text }) {
  return <ExpensiveList text={text} />;
});

function App() {
  const [text, setText] = useState('');
  const deferredText = useDeferredValue(text);

  return (
    <>
      <input value={text} onChange={e => setText(e.target.value)} />
      <SlowList text={deferredText} />
    </>
  );
}
```

- 출처: `.ref/react/reference/react/useDeferredValue.md`

## 6. Suspense boundary는 reveal sequence 단위로 나눈다

한 boundary에 묶으면 함께 나타나고, nested boundary로 나누면 순차 로딩이 가능하다.

```jsx
// 함께 reveal
<Suspense fallback={<Loading />}>
  <Biography artistId={artist.id} />
  <Panel>
    <Albums artistId={artist.id} />
  </Panel>
</Suspense>

// 순차 reveal
<Suspense fallback={<BigSpinner />}>
  <Biography artistId={artist.id} />
  <Suspense fallback={<AlbumsGlimmer />}>
    <Panel>
      <Albums artistId={artist.id} />
    </Panel>
  </Suspense>
</Suspense>
```

- 출처: `.ref/react/reference/react/Suspense.md`

## 7. navigation을 Transition으로 감싸서 레이아웃 fallback 점프를 막는다

이미 보이는 레이아웃이 통째로 spinner로 바뀌는 것을 피하는 대표 패턴이다.

```jsx
function Router() {
  const [page, setPage] = useState('/');

  function navigate(url) {
    startTransition(() => {
      setPage(url);
    });
  }

  return (
    <Layout>
      {page === '/' ? (
        <IndexPage navigate={navigate} />
      ) : (
        <ArtistPage artist={{ id: 'the-beatles', name: 'The Beatles' }} />
      )}
    </Layout>
  );
}

function App() {
  return (
    <Suspense fallback={<BigSpinner />}>
      <Router />
    </Suspense>
  );
}
```

- 출처: `.ref/react/reference/react/Suspense.md`, `.ref/react/reference/react/startTransition.md`

## 8. component 밖에서는 standalone `startTransition`

Hook을 쓸 수 없는 계층에서는 standalone API를 쓴다.

```jsx
import { startTransition } from 'react';

export function navigateWithStore(setRoute, nextRoute) {
  startTransition(() => {
    setRoute(nextRoute);
  });
}
```

이 패턴은 pending UI는 제공하지 않지만, data/router layer에서 update priority를 낮출 때 유용하다.

- 출처: `.ref/react/reference/react/startTransition.md`

## 9. `<ViewTransition>`은 Transition 문맥에서만 활성화된다

일반 `setState`가 아니라 Transition과 함께 써야 enter/exit animation이 작동한다.

```jsx
function Item() {
  return (
    <ViewTransition enter="auto" exit="auto" default="none">
      <div>Hi</div>
    </ViewTransition>
  );
}

function Component() {
  const [showItem, setShowItem] = useState(false);

  return (
    <>
      <button
        onClick={() => {
          startTransition(() => {
            setShowItem(prev => !prev);
          });
        }}
      >
        Toggle
      </button>

      {showItem ? <Item /> : null}
    </>
  );
}
```

주의:
- `<ViewTransition>`은 canary/experimental 전용이다
- enter/exit는 boundary가 DOM 노드보다 먼저 나와야 한다

- 출처: `.ref/react/reference/react/ViewTransition.md`

## 10. shared element transition은 `name`을 신중히 쓴다

기본적으로는 자동 이름을 쓰고, 완전히 다른 트리 사이 continuity가 필요할 때만 `name`을 지정한다.

```jsx
const THUMBNAIL_NAME = 'video-thumbnail';

function ThumbnailCard() {
  return (
    <ViewTransition name={THUMBNAIL_NAME}>
      <img src="/thumb.jpg" alt="" />
    </ViewTransition>
  );
}

function FullscreenCard() {
  return (
    <ViewTransition name={THUMBNAIL_NAME}>
      <img src="/thumb.jpg" alt="" />
    </ViewTransition>
  );
}
```

같은 이름의 `<ViewTransition>`이 앱 안에서 동시에 둘 이상 mount되면 에러가 날 수 있으므로, 실제 앱에서는 보통 `item-${id}`처럼 더 고유한 이름을 쓴다.

- 출처: `.ref/react/reference/react/ViewTransition.md`
