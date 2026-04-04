# Rendering Model — 예제 모음

리서치 기준일: 2026-04-04

## 1. 스냅샷 치환법 — setState가 현재 렌더 값을 바꾸지 않음

`setNumber(number + 1)`을 3번 호출해도 결과는 `1`이다. 세 호출 모두 같은 스냅샷(`0`)을 참조한다.

```jsx
function Counter() {
  const [number, setNumber] = useState(0);

  return (
    <button onClick={() => {
      setNumber(number + 1); // setNumber(0 + 1)
      setNumber(number + 1); // setNumber(0 + 1)
      setNumber(number + 1); // setNumber(0 + 1)
    }}>+3</button>
  );
}
// 클릭 후 number = 1 (3 아님)
```

- 출처: `.ref/react/learn/state-as-a-snapshot.md`

## 2. 비동기 코드에서도 스냅샷 유지

setTimeout 콜백이 실행될 때 state가 이미 변경되었더라도, 콜백은 **생성 시점의 스냅샷**을 사용한다.

```jsx
function Counter() {
  const [number, setNumber] = useState(0);

  return (
    <button onClick={() => {
      setNumber(number + 5);
      setTimeout(() => {
        alert(number); // 항상 0 (5 아님)
      }, 3000);
    }}>+5</button>
  );
}
```

- 출처: `.ref/react/learn/state-as-a-snapshot.md`

## 3. Updater 함수로 같은 state 여러 번 갱신

값 대신 함수를 전달하면 이전 업데이트 결과를 이어받는다.

```jsx
<button onClick={() => {
  setNumber(n => n + 1); // 0 → 1
  setNumber(n => n + 1); // 1 → 2
  setNumber(n => n + 1); // 2 → 3
}}>+3</button>
// 클릭 후 number = 3
```

- 출처: `.ref/react/learn/queueing-a-series-of-state-updates.md`

## 4. 값과 updater 혼합 시 큐 처리

```jsx
<button onClick={() => {
  setNumber(number + 5);  // "replace with 5"
  setNumber(n => n + 1);  // 5 → 6
  setNumber(42);          // "replace with 42"
}}>
// 큐: [replace 5, n=>n+1, replace 42]
// 결과: 42
```

| 큐 항목 | n | 반환 |
|---|---|---|
| replace 5 | 0 (무시) | 5 |
| n => n+1 | 5 | 6 |
| replace 42 | 6 (무시) | 42 |

- 출처: `.ref/react/learn/queueing-a-series-of-state-updates.md`

## 5. 불순 컴포넌트 — 외부 변수 mutation

```jsx
// 🔴 Bad: 외부 변수를 렌더 중 변경
let guest = 0;
function Cup() {
  guest = guest + 1;
  return <h2>Tea cup for guest #{guest}</h2>;
}

// ✅ Good: prop으로 전달
function Cup({ guest }) {
  return <h2>Tea cup for guest #{guest}</h2>;
}
```

StrictMode에서 2회 호출 시 Bad 버전은 `#2, #4, #6`을 출력한다.

- 출처: `.ref/react/learn/keeping-components-pure.md`

## 6. Local mutation은 허용

렌더 중 **새로 생성한** 변수/배열의 mutation은 순수성을 깨지 않는다.

```jsx
function FriendList({ friends }) {
  const items = []; // ✅ 이 렌더에서 새로 생성
  for (let i = 0; i < friends.length; i++) {
    items.push(<Friend key={friends[i].id} friend={friends[i]} />);
  }
  return <section>{items}</section>;
}
```

- 출처: `.ref/react/reference/rules/components-and-hooks-must-be-pure.md`

## 7. 같은 위치 + 같은 타입 → state 보존

`isFancy`가 바뀌어도 `<Counter />`가 같은 위치에 있으므로 score가 유지된다.

```jsx
function App() {
  const [isFancy, setIsFancy] = useState(false);
  return (
    <div>
      {isFancy ? (
        <Counter isFancy={true} />   // 위치: div의 첫 번째 자식
      ) : (
        <Counter isFancy={false} />  // 위치: div의 첫 번째 자식 (동일)
      )}
    </div>
  );
}
// → Counter의 score state가 보존됨
```

- 출처: `.ref/react/learn/preserving-and-resetting-state.md`

## 8. 같은 위치 + 다른 타입 → state 파괴

래퍼가 `<section>`에서 `<div>`로 바뀌면 서브트리 전체(Counter 포함)가 파괴된다.

```jsx
{isFancy ? (
  <div>
    <Counter isFancy={true} />
  </div>
) : (
  <section>
    <Counter isFancy={false} />
  </section>
)}
// → section↔div 전환 시 Counter의 state가 리셋됨
```

- 출처: `.ref/react/learn/preserving-and-resetting-state.md`

## 9. key로 state 강제 리셋

같은 위치의 같은 컴포넌트여도 `key`가 다르면 별개 인스턴스로 취급한다.

```jsx
{isPlayerA ? (
  <Counter key="Taylor" person="Taylor" />
) : (
  <Counter key="Sarah" person="Sarah" />
)}
// → 플레이어 전환 시 score가 0으로 리셋됨
```

- 출처: `.ref/react/learn/preserving-and-resetting-state.md`

## 10. 안티패턴 — 컴포넌트 중첩 정의

```jsx
// 🔴 Bad: 매 렌더마다 MyTextField가 새로운 함수로 생성됨
function MyComponent() {
  const [counter, setCounter] = useState(0);

  function MyTextField() {
    const [text, setText] = useState('');
    return <input value={text} onChange={e => setText(e.target.value)} />;
  }

  return (
    <>
      <MyTextField />
      <button onClick={() => setCounter(counter + 1)}>
        Clicked {counter} times
      </button>
    </>
  );
}
// → 버튼 클릭마다 input의 text state가 사라짐
```

해결: 컴포넌트 정의를 **최상위 레벨**로 분리한다.

- 출처: `.ref/react/learn/preserving-and-resetting-state.md`

## 11. Props 불변성 — 복사 후 사용

```jsx
// 🔴 Bad: prop 직접 수정
function Post({ item }) {
  item.url = new Url(item.url, base);
  return <Link url={item.url}>{item.title}</Link>;
}

// ✅ Good: 복사본 생성
function Post({ item }) {
  const url = new Url(item.url, base);
  return <Link url={url}>{item.title}</Link>;
}
```

- 출처: `.ref/react/reference/rules/components-and-hooks-must-be-pure.md`
