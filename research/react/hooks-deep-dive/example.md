# Hooks 심층 — 예제 모음

리서치 기준일: 2026-04-04

## 1. derived state를 Effect로 만들지 않는다

`fullName`은 기존 state로 계산 가능하므로 별도 state와 Effect가 필요 없다.

```jsx
// 🔴 Bad
function Form() {
  const [firstName, setFirstName] = useState('Taylor');
  const [lastName, setLastName] = useState('Swift');
  const [fullName, setFullName] = useState('');

  useEffect(() => {
    setFullName(firstName + ' ' + lastName);
  }, [firstName, lastName]);
}

// ✅ Good
function Form() {
  const [firstName, setFirstName] = useState('Taylor');
  const [lastName, setLastName] = useState('Swift');
  const fullName = firstName + ' ' + lastName;
}
```

- 출처: `.ref/react/learn/you-might-not-need-an-effect.md`

## 2. user action은 event handler에 둔다

메시지 전송은 "버튼을 눌렀다"는 특정 상호작용 때문에 실행되어야 하므로 Effect가 아니라 click handler에 둔다.

```jsx
function ChatRoom({ roomId }) {
  const [message, setMessage] = useState('');

  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]);

  function handleSendClick() {
    sendMessage(message);
  }

  return (
    <>
      <input value={message} onChange={e => setMessage(e.target.value)} />
      <button onClick={handleSendClick}>Send</button>
    </>
  );
}
```

- 출처: `.ref/react/learn/separating-events-from-effects.md`

## 3. `useEffect`는 setup/cleanup이 짝을 이뤄야 한다

의존성인 `roomId`가 바뀌면 이전 room 연결을 끊고 새 room으로 다시 연결한다.

```jsx
function ChatRoom({ roomId }) {
  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.connect();

    return () => {
      connection.disconnect();
    };
  }, [roomId]);
}
```

이 Effect는 아래 순서로 읽는다.
- mount 시 현재 room에 연결
- `roomId` 변경 시 이전 room cleanup 후 새 room setup
- unmount 시 마지막 cleanup

- 출처: `.ref/react/reference/react/useEffect.md`, `.ref/react/learn/lifecycle-of-reactive-effects.md`

## 4. prop 변경 리셋은 Effect보다 `key`가 낫다

`userId`가 바뀔 때 comment를 비우려고 Effect를 두기보다, 사용자별 프로필을 다른 인스턴스로 취급한다.

```jsx
// 🔴 Bad
function ProfilePage({ userId }) {
  const [comment, setComment] = useState('');

  useEffect(() => {
    setComment('');
  }, [userId]);
}

// ✅ Good
function ProfilePage({ userId }) {
  return <Profile key={userId} userId={userId} />;
}

function Profile({ userId }) {
  const [comment, setComment] = useState('');
}
```

- 출처: `.ref/react/learn/you-might-not-need-an-effect.md`

## 5. 느린 계산만 `useMemo`로 감싼다

필터링이 실제 병목일 때만 `useMemo`를 쓴다. 단순히 "배열을 계산한다"는 이유만으로 쓰지 않는다.

```jsx
function TodoList({ todos, filter }) {
  const [newTodo, setNewTodo] = useState('');

  const visibleTodos = useMemo(() => {
    return getFilteredTodos(todos, filter);
  }, [todos, filter]);

  return (
    <>
      <input value={newTodo} onChange={e => setNewTodo(e.target.value)} />
      <TodoItems items={visibleTodos} />
    </>
  );
}
```

판단 기준:
- `getFilteredTodos`가 실제로 느린가
- `todos`, `filter`가 자주 안 바뀌는가
- production build에서도 차이가 나는가

- 출처: `.ref/react/learn/you-might-not-need-an-effect.md`, `.ref/react/reference/react/useMemo.md`

## 6. `useCallback`은 memoized child와 같이 쓸 때 의미가 크다

자식이 `memo`로 최적화되어 있다면, 부모가 넘기는 함수 참조도 안정적이어야 한다.

```jsx
const ShippingForm = memo(function ShippingForm({ onSubmit }) {
  // 느린 렌더링이라고 가정
  return <form>{/* ... */}</form>;
});

function ProductPage({ productId, referrer, theme }) {
  const handleSubmit = useCallback((orderDetails) => {
    post('/product/' + productId + '/buy', {
      referrer,
      orderDetails,
    });
  }, [productId, referrer]);

  return (
    <div className={theme}>
      <ShippingForm onSubmit={handleSubmit} />
    </div>
  );
}
```

`useCallback` 없이 함수를 본문에 직접 선언하면 부모가 다시 렌더될 때마다 새 함수가 생겨 `memo` 최적화가 깨진다.

- 출처: `.ref/react/reference/react/useCallback.md`

## 7. 함수 의존성 루프는 구조를 바꿔서 푼다

함수를 매 렌더마다 새로 만들고 그것을 Effect 의존성에 넣으면 무한 루프가 생기기 쉽다.

```jsx
// 🔴 Bad
function List({ items }) {
  const logItems = () => {
    console.log(items);
  };

  useEffect(() => {
    logItems();
  }, [logItems]);
}
```

보통은 Effect 자체가 필요 없다.

```jsx
// ✅ 이벤트에서 실행
function List({ items }) {
  const logItems = () => {
    console.log(items);
  };

  return <button onClick={logItems}>Log</button>;
}

// ✅ 정말 Effect가 필요하면 로직을 직접 넣는다
function List({ items }) {
  useEffect(() => {
    console.log(items);
  }, [items]);
}
```

- 출처: `.ref/react/reference/eslint-plugin-react-hooks/lints/exhaustive-deps.md`

## 8. `useEffectEvent`로 최신 값만 읽고 재연결은 막는다

연결 자체는 `roomId`에만 반응하고, notification은 최신 `theme`와 `muted`를 읽되 재연결 원인은 되지 않게 분리한다.

```jsx
function ChatRoom({ roomId, theme, muted }) {
  const onConnected = useEffectEvent(() => {
    if (!muted) {
      showNotification('Connected!', theme);
    }
  });

  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.on('connected', onConnected);
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]);
}
```

주의:
- `theme`나 `muted`가 room 재연결의 원인이 되어야 한다면 `useEffectEvent`로 숨기면 안 된다.
- 이 패턴은 "의존성 회피"가 아니라 "비반응적 조각 분리"일 때만 맞다.

- 출처: `.ref/react/reference/react/useEffectEvent.md`, `.ref/react/learn/separating-events-from-effects.md`

## 9. Compiler가 있어도 측정은 남는다

manual memoization은 다음처럼 작은 실수로도 쉽게 깨진다.

```jsx
const ExpensiveComponent = memo(function ExpensiveComponent({ data, onClick }) {
  const handleClick = useCallback((item) => {
    onClick(item.id);
  }, [onClick]);

  return data.map(item => (
    <Item key={item.id} onClick={() => handleClick(item)} />
  ));
});
```

위 코드는 `handleClick`은 안정적이지만, `() => handleClick(item)`이 매 렌더마다 새로 생긴다. React Compiler는 이런 수동 memoization 부담을 줄여 주지만, 병목이 실제인지 프로파일링하는 단계까지 대신해 주지는 않는다.

- 출처: `.ref/react/learn/react-compiler/introduction.md`
