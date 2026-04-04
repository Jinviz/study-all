# Server Cache & Async Resources — 예제 모음

리서치 기준일: 2026-04-04

## 1. 같은 server fetch를 여러 컴포넌트가 공유한다

```jsx
import { cache } from 'react';

const getUser = cache(async (id) => {
  return db.user.query(id);
});

async function Header({ id }) {
  const user = await getUser(id);
  return <h1>{user.name}</h1>;
}

async function Sidebar({ id }) {
  const user = await getUser(id);
  return <img src={user.avatarUrl} alt="" />;
}
```

- `Header`와 `Sidebar`는 같은 memoized function을 호출하므로 한 request 안에서 같은 Promise/result를 공유한다.

- 출처: `.ref/react/reference/react/cache.md`

## 2. 부모에서 먼저 시작하고 자식에서 기다리는 preload 패턴

```jsx
import { cache } from 'react';

const getUser = cache(async (id) => {
  return db.user.query(id);
});

function Page({ id }) {
  getUser(id);

  return (
    <>
      <Profile id={id} />
      <ActivityLog id={id} />
    </>
  );
}

async function Profile({ id }) {
  const user = await getUser(id);
  return <h2>{user.name}</h2>;
}
```

- 첫 호출은 Promise를 cache에 올리고 작업을 시작한다.
- 자식의 `await getUser(id)`는 새 fetch를 만들지 않고 같은 in-flight Promise를 기다린다.

- 출처: `.ref/react/reference/react/cache.md`

## 3. server에서 만든 Promise를 client에서 `use`로 이어받는다

```jsx
// Page.jsx
import { Suspense } from 'react';
import Comments from './Comments';

export default async function Page({ id }) {
  const note = await db.notes.get(id);
  const commentsPromise = db.comments.get(note.id);

  return (
    <>
      <NoteView note={note} />
      <Suspense fallback={<p>Loading comments...</p>}>
        <Comments commentsPromise={commentsPromise} />
      </Suspense>
    </>
  );
}
```

```jsx
// Comments.jsx
'use client';

import { use } from 'react';

export default function Comments({ commentsPromise }) {
  const comments = use(commentsPromise);
  return comments.map((comment) => <p key={comment.id}>{comment.body}</p>);
}
```

- 핵심 데이터 `note`는 server에서 `await`한다.
- 낮은 우선순위 데이터 `comments`는 Promise만 넘기고 client에서 `use`로 resume한다.

- 출처: `.ref/react/reference/rsc/server-components.md`, `.ref/react/reference/react/use.md`

## 4. Client Component에서 rejected Promise는 Error Boundary나 `catch`로 처리한다

```jsx
'use client';

import { Suspense, use } from 'react';

function Message({ messagePromise }) {
  const content = use(messagePromise);
  return <p>{content}</p>;
}

export default function MessageBox({ messagePromise }) {
  const safePromise = messagePromise.catch(() => 'fallback message');

  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Message messagePromise={safePromise} />
    </Suspense>
  );
}
```

- `use`는 `try/catch` 안에서 쓰지 않는다.
- 사용자용 fallback이 필요하면 Error Boundary를 쓰거나 Promise에 `catch`를 붙여 대체값으로 resolve시킨다.

- 출처: `.ref/react/reference/react/use.md`

## 5. `cacheSignal`로 render lifetime이 끝난 fetch를 취소한다

```jsx
import { cache, cacheSignal } from 'react';

const dedupedFetch = cache(fetch);

async function ProductPage({ id }) {
  const response = await dedupedFetch(
    `https://api.example.com/products/${id}`,
    { signal: cacheSignal() }
  );

  const product = await response.json();
  return <ProductDetails product={product} />;
}
```

- render가 성공하거나 중단되거나 실패하면 signal이 abort될 수 있다.
- 오래 걸리는 fetch가 더 이상 필요 없을 때 정리할 수 있다.

- 출처: `.ref/react/reference/react/cacheSignal.md`, `.ref/react/blog/2025/10/01/react-19-2.md`

## 6. render 밖에서 시작한 작업은 `cacheSignal`로 취소되지 않는다

```jsx
import { cacheSignal } from 'react';

const responsePromise = fetch('https://api.example.com/data', {
  signal: cacheSignal(),
});

export default async function Page() {
  const response = await responsePromise;
  const data = await response.json();
  return <pre>{JSON.stringify(data, null, 2)}</pre>;
}
```

- 이 패턴은 문서상 pitfall이다.
- fetch가 render 밖에서 시작됐기 때문에 React가 현재 render lifetime과 연결해 취소할 수 없다.

- 출처: `.ref/react/reference/react/cacheSignal.md`

## 7. streaming SSR은 fallback을 먼저 보내고 실제 HTML을 나중에 보낸다

```jsx
import { Suspense } from 'react';

function ProfilePage() {
  return (
    <ProfileLayout>
      <ProfileCover />
      <Suspense fallback={<PostsGlimmer />}>
        <Posts />
      </Suspense>
    </ProfileLayout>
  );
}
```

- `renderToReadableStream` 또는 `renderToPipeableStream`에서는 `Posts`가 늦으면 먼저 `PostsGlimmer`가 나간다.
- 나중에 데이터가 준비되면 실제 HTML과 교체용 inline script가 이어서 전송된다.

- 출처: `.ref/react/reference/react-dom/server/renderToReadableStream.md`, `.ref/react/reference/react-dom/server/renderToPipeableStream.md`

## 8. `prerender`는 전체 완료를 기다리지만, abort하면 `postponed` 상태를 남길 수 있다

```jsx
import { prerender } from 'react-dom/static';
import { resume } from 'react-dom/server';

async function buildPrelude() {
  const controller = new AbortController();

  setTimeout(() => {
    controller.abort();
  }, 3000);

  const { prelude, postponed } = await prerender(<App />, {
    signal: controller.signal,
  });

  await savePostponedState(postponed);
  return prelude;
}

async function continueLater() {
  const postponed = await loadPostponedState();
  return resume(<App />, postponed);
}
```

- `prerender` 자체는 원래 모든 Suspense가 끝날 때까지 기다리는 SSG용 API다.
- 하지만 abort와 `postponed`를 함께 쓰면 partial pre-rendering 후 나중에 `resume`으로 이어 그릴 수 있다.

- 출처: `.ref/react/reference/react-dom/static/prerender.md`, `.ref/react/blog/2025/10/01/react-19-2.md`

## sources

- `.ref/react/reference/react/cache.md`
- `.ref/react/reference/react/cacheSignal.md`
- `.ref/react/reference/react/use.md`
- `.ref/react/reference/rsc/server-components.md`
- `.ref/react/reference/react-dom/server/renderToReadableStream.md`
- `.ref/react/reference/react-dom/server/renderToPipeableStream.md`
- `.ref/react/reference/react-dom/static/prerender.md`
- `.ref/react/blog/2025/10/01/react-19-2.md`
