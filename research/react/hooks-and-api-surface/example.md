# Hooks & API 전체 분석 — 예제 모음

리서치 기준일: 2026-04-04

## 1. import만 봐도 "core semantics"와 "DOM integration"을 나눌 수 있어야 한다

```jsx
import {
  Activity,
  Suspense,
  createContext,
  lazy,
  startTransition,
  use,
  useActionState,
  useContext,
  useDeferredValue,
  useOptimistic,
  useTransition,
} from 'react';
import { createPortal, useFormStatus } from 'react-dom';
import { createRoot, hydrateRoot } from 'react-dom/client';
```

- `react` import는 컴포넌트 semantics와 render-time coordination을 다룬다.
- `react-dom` import는 DOM tree, form submission status, browser runtime 통합을 다룬다.
- `react-dom/client`는 entry file에서만 쓰는 boot API다.

- 출처: `.ref/react/reference/react/index.md`, `.ref/react/reference/react-dom/index.md`, `.ref/react/reference/react-dom/client/index.md`

## 2. React 19 context provider는 `<SomeContext value>`가 기본 표기다

```jsx
import { createContext, useContext } from 'react';

const ThemeContext = createContext('light');

export default function App({ theme }) {
  return (
    <ThemeContext value={theme}>
      <Toolbar />
    </ThemeContext>
  );
}

function Toolbar() {
  const theme = useContext(ThemeContext);
  return <div className={`toolbar-${theme}`}>Toolbar</div>;
}
```

- `createContext`는 context identity를 만들고, `useContext`가 그 값을 읽는다.
- React 19에서는 `<ThemeContext.Provider>`보다 `<ThemeContext value={...}>`가 기본 경로다.

- 출처: `.ref/react/reference/react/createContext.md`, `.ref/react/reference/react/useContext.md`

## 3. conditional/loop 안에서 resource를 읽어야 하면 `use`를 쓴다

```jsx
import { createContext, use } from 'react';

const ThemeContext = createContext('light');

function Divider({ show }) {
  if (!show) {
    return null;
  }

  const theme = use(ThemeContext);
  return <hr className={`divider-${theme}`} />;
}
```

- `useContext`는 top-level 호출 규칙을 따르지만, `use`는 conditional 안에서도 context를 읽을 수 있다.
- 같은 문법으로 Promise도 읽을 수 있기 때문에 `use`는 Hook보다 resource read API에 가깝다.

- 출처: `.ref/react/reference/react/use.md`, `.ref/react/reference/react/apis.md`

## 4. Action 계열은 `useActionState` + `useOptimistic` + `useFormStatus`로 역할을 분리한다

```jsx
import { useActionState, useOptimistic } from 'react';
import { useFormStatus } from 'react-dom';

async function saveName(previousName, formData) {
  const nextName = formData.get('name');
  await updateNameOnServer(nextName);
  return nextName;
}

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? 'Saving...' : 'Save'}</button>;
}

export default function ProfileForm({ initialName }) {
  const [serverName, submitName] = useActionState(saveName, initialName);
  const [optimisticName, setOptimisticName] = useOptimistic(serverName);

  async function action(formData) {
    setOptimisticName(formData.get('name'));
    await submitName(formData);
  }

  return (
    <form action={action}>
      <input name="name" defaultValue={serverName} />
      <SubmitButton />
      <p>현재 표시 이름: {optimisticName}</p>
    </form>
  );
}
```

- `useActionState`는 서버/비동기 Action 결과를 현재 상태로 만든다.
- `useOptimistic`은 Action 진행 중의 임시 UI를 만든다.
- `useFormStatus`는 해당 `<form>` 트리의 pending 상태를 읽는다.

- 출처: `.ref/react/reference/react/useActionState.md`, `.ref/react/reference/react/useOptimistic.md`, `.ref/react/reference/react-dom/hooks/useFormStatus.md`

## 5. `use(Promise)`는 `Suspense`와 같이 읽어야 한다

```jsx
import { Suspense, use } from 'react';

function Message({ messagePromise }) {
  const message = use(messagePromise);
  return <p>{message}</p>;
}

export default function Inbox({ messagePromise }) {
  return (
    <Suspense fallback={<p>Loading message...</p>}>
      <Message messagePromise={messagePromise} />
    </Suspense>
  );
}
```

- `use`는 Promise가 pending이면 suspend하고, 가장 가까운 `<Suspense>` fallback을 보여 준다.
- 이 패턴은 Promise를 upstream에서 만들고 하위 컴포넌트가 render 중 읽는 구조에서 가장 자연스럽다.

- 출처: `.ref/react/reference/react/use.md`, `.ref/react/reference/react/Suspense.md`

## 6. Transition 계열은 "pending 필요 여부"와 "값 자체를 늦출지"로 나눈다

```jsx
import {
  startTransition,
  useDeferredValue,
  useState,
  useTransition,
} from 'react';

export default function SearchPage() {
  const [query, setQuery] = useState('');
  const [tab, setTab] = useState('all');
  const [isPending, startTabTransition] = useTransition();
  const deferredQuery = useDeferredValue(query);

  function selectTab(nextTab) {
    startTabTransition(() => {
      setTab(nextTab);
    });
  }

  function refreshInBackground(nextTab) {
    startTransition(() => {
      setTab(nextTab);
    });
  }

  return (
    <>
      <input value={query} onChange={e => setQuery(e.target.value)} />
      <button onClick={() => selectTab('news')}>
        {isPending ? 'Loading...' : 'News'}
      </button>
      <SearchResults tab={tab} query={deferredQuery} />
      <button onClick={() => refreshInBackground('all')}>Reset</button>
    </>
  );
}
```

- `useTransition`은 pending UI까지 같이 다룰 때 쓴다.
- `startTransition`은 pending flag 없이 non-blocking update만 표시하면 될 때 쓴다.
- `useDeferredValue`는 입력은 즉시 반영하고 무거운 파생 결과만 늦추고 싶을 때 맞는다.

- 출처: `.ref/react/reference/react/startTransition.md`, `.ref/react/reference/react/useTransition.md`, `.ref/react/reference/react/useDeferredValue.md`

## 7. `react-dom` API는 컴포넌트 의미가 아니라 DOM 통합을 푼다

```jsx
import { createPortal } from 'react-dom';

function Modal({ children }) {
  return createPortal(
    <div className="backdrop">
      <div className="dialog">{children}</div>
    </div>,
    document.body
  );
}
```

```jsx
import { createRoot } from 'react-dom/client';
import App from './App.js';

const root = createRoot(document.getElementById('root'));
root.render(<App />);
```

```jsx
import { hydrateRoot } from 'react-dom/client';
import App from './App.js';

hydrateRoot(document.getElementById('root'), <App />);
```

- `createPortal`은 component tree는 유지하면서 DOM 위치만 바꾼다.
- `createRoot`와 `hydrateRoot`는 leaf component가 아니라 앱 진입점에서만 다루는 API다.

- 출처: `.ref/react/reference/react-dom/index.md`, `.ref/react/reference/react-dom/createPortal.md`, `.ref/react/reference/react-dom/client/createRoot.md`, `.ref/react/reference/react-dom/client/hydrateRoot.md`

## 8. React 19 새 코드는 `forwardRef`보다 `ref` prop 경로를 우선한다

```jsx
function TextInput({ label, ref, ...props }) {
  return (
    <label>
      {label}
      <input {...props} ref={ref} />
    </label>
  );
}
```

- React 19에서는 `forwardRef`가 더 이상 필수 전제 조건이 아니다.
- 다만 생태계 호환성 때문에 일부 라이브러리/타입 정의는 아직 `forwardRef`를 유지할 수 있으므로, migration 문맥과 library 지원 범위를 같이 봐야 한다.

- 출처: `.ref/react/reference/react/forwardRef.md`, `.ref/react/blog/2024/04/25/react-19-upgrade-guide.md`
