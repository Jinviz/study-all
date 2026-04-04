# Activity & Background UI — 예제 모음

리서치 기준일: 2026-04-04

## 1. conditional rendering 대신 Activity로 sidebar state를 살린다

```jsx
import { Activity, useState } from 'react';

function App() {
  const [isShowingSidebar, setIsShowingSidebar] = useState(true);

  return (
    <>
      <Activity mode={isShowingSidebar ? 'visible' : 'hidden'}>
        <Sidebar />
      </Activity>

      <main>
        <button onClick={() => setIsShowingSidebar(v => !v)}>
          Toggle sidebar
        </button>
      </main>
    </>
  );
}
```

- 접었다 펴도 `Sidebar` 내부 확장 상태가 유지된다.
- 단순 boolean 조건부 렌더였다면 내부 state가 매번 초기화된다.

- 출처: `.ref/react/reference/react/Activity.md`

## 2. 탭 전환 중 `<textarea>` draft 같은 DOM state도 보존된다

```jsx
import { Activity, useState } from 'react';

function App() {
  const [activeTab, setActiveTab] = useState('contact');

  return (
    <>
      <button onClick={() => setActiveTab('home')}>Home</button>
      <button onClick={() => setActiveTab('contact')}>Contact</button>

      <Activity mode={activeTab === 'home' ? 'visible' : 'hidden'}>
        <Home />
      </Activity>
      <Activity mode={activeTab === 'contact' ? 'visible' : 'hidden'}>
        <Contact />
      </Activity>
    </>
  );
}
```

```jsx
function Contact() {
  return <textarea />;
}
```

- `Contact`를 unmount하지 않으므로 textarea draft가 날아가지 않는다.

- 출처: `.ref/react/reference/react/Activity.md`

## 3. hidden Activity로 다음 탭을 미리 준비한다

```jsx
import { Activity, Suspense, useState } from 'react';

function App() {
  const [activeTab, setActiveTab] = useState('home');

  return (
    <>
      <button onClick={() => setActiveTab('home')}>Home</button>
      <button onClick={() => setActiveTab('posts')}>Posts</button>

      <Suspense fallback={<h1>Loading...</h1>}>
        <Activity mode={activeTab === 'home' ? 'visible' : 'hidden'}>
          <Home />
        </Activity>
        <Activity mode={activeTab === 'posts' ? 'visible' : 'hidden'}>
          <Posts />
        </Activity>
      </Suspense>
    </>
  );
}
```

```jsx
import { use } from 'react';

function Posts() {
  const posts = use(fetchData('/posts'));
  return <PostsList posts={posts} />;
}
```

- `Posts`는 처음에 hidden이어도 background에서 render될 수 있다.
- Suspense-enabled data source를 쓰면 탭을 열기 전에 code/data 준비가 시작된다.

- 출처: `.ref/react/reference/react/Activity.md`

## 4. hidden이라고 해서 DOM side effect가 자동으로 멈추지는 않는다

```jsx
import { Activity, useState } from 'react';

function App() {
  const [activeTab, setActiveTab] = useState('video');

  return (
    <>
      <button onClick={() => setActiveTab('home')}>Home</button>
      <button onClick={() => setActiveTab('video')}>Video</button>

      <Activity mode={activeTab === 'home' ? 'visible' : 'hidden'}>
        <Home />
      </Activity>
      <Activity mode={activeTab === 'video' ? 'visible' : 'hidden'}>
        <video controls playsInline src="..." />
      </Activity>
    </>
  );
}
```

- 이 상태로는 hidden 뒤에도 video/audio가 계속 재생될 수 있다.
- DOM이 지워지지 않기 때문이다.

- 출처: `.ref/react/reference/react/Activity.md`

## 5. media cleanup은 `useLayoutEffect` cleanup으로 맞춘다

```jsx
import { useLayoutEffect, useRef } from 'react';

function VideoTab() {
  const ref = useRef(null);

  useLayoutEffect(() => {
    const node = ref.current;

    return () => {
      node.pause();
    };
  }, []);

  return <video ref={ref} controls playsInline src="..." />;
}
```

- hidden 시점에 바로 `pause()`가 실행되게 cleanup을 둔다.
- timecode와 DOM state는 남기면서 unwanted playback만 막는다.

- 출처: `.ref/react/reference/react/Activity.md`

## 6. 항상 visible인 Activity boundary도 hydration 경계로 쓸 수 있다

```jsx
function Page() {
  return (
    <>
      <Post />

      <Activity>
        <Comments />
      </Activity>
    </>
  );
}
```

- UI를 숨기지 않아도 boundary를 나눠 hydration 우선순위 힌트로 쓸 수 있다.
- fallback UI를 추가하지 않고도 selective hydration 분할점을 만들 수 있는 패턴이다.

- 출처: `.ref/react/reference/react/Activity.md`

## 7. ViewTransition 안에서 visible/hidden 전환을 animation으로 연결한다

```jsx
import { Activity, ViewTransition, startTransition, useState } from 'react';

function App() {
  const [open, setOpen] = useState(false);

  function toggle() {
    startTransition(() => {
      setOpen(v => !v);
    });
  }

  return (
    <>
      <button onClick={toggle}>Toggle</button>
      <ViewTransition>
        <Activity mode={open ? 'visible' : 'hidden'}>
          <Panel />
        </Activity>
      </ViewTransition>
    </>
  );
}
```

- non-urgent transition 문맥에서 visible이 되면 `enter`, hidden이 되면 `exit` animation이 연결될 수 있다.
- 이 조합의 핵심은 "미리 준비된 content를 자연스럽게 드러내기"다.

- 출처: `.ref/react/reference/react/Activity.md`, `.ref/react/reference/react/ViewTransition.md`, `.ref/react/reference/react/startTransition.md`

## 8. hidden text-only subtree는 DOM에 남지 않을 수 있다

```jsx
const TextOnly = () => 'Hello, World!';

function App() {
  return (
    <Activity mode="hidden">
      <TextOnly />
    </Activity>
  );
}
```

- 숨길 DOM 노드가 없어서 아무 DOM도 출력되지 않을 수 있다.
- "hidden이면 항상 기존 마크업이 남는다"는 가정은 text-only subtree에는 성립하지 않는다.

- 출처: `.ref/react/reference/react/Activity.md`

## 9. labs 맥락의 SSR with Activity는 visible-first hydration을 지향한다

```jsx
// 개념 예시
<Activity mode="hidden">
  <SlowBackgroundPanel />
</Activity>
```

- Labs 글에서는 hidden Activity를 SSR 응답에서 빼고, visible content hydration을 우선시하는 방향을 설명한다.
- stable reference보다 릴리스 맥락에 가까운 설명이므로 framework/버전에 따라 다시 확인하는 편이 안전하다.

- 출처: `.ref/react/blog/2025/04/23/react-labs-view-transitions-activity-and-more.md`

## sources

- `.ref/react/reference/react/Activity.md`
- `.ref/react/blog/2025/04/23/react-labs-view-transitions-activity-and-more.md`
- `.ref/react/reference/react/ViewTransition.md`
- `.ref/react/reference/react/startTransition.md`
