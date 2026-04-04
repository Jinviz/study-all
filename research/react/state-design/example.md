# State 설계 — 예제 모음

리서치 기준일: 2026-04-04

## 1. 모순 방지 — boolean 쌍을 status enum으로 교체

```jsx
// 🔴 Bad: isSending과 isSent가 동시에 true가 될 수 있음
const [isSending, setIsSending] = useState(false);
const [isSent, setIsSent] = useState(false);

// ✅ Good: 하나의 status로 불가능한 상태 원천 차단
const [status, setStatus] = useState('typing'); // 'typing' | 'sending' | 'sent'

const isSending = status === 'sending';
const isSent = status === 'sent';
```

- 출처: `.ref/react/learn/choosing-the-state-structure.md`

## 2. 중복 제거 — 계산 가능한 값은 state에 넣지 않기

```jsx
// 🔴 Bad: fullName은 firstName + lastName에서 계산 가능
const [firstName, setFirstName] = useState('');
const [lastName, setLastName] = useState('');
const [fullName, setFullName] = useState('');

// ✅ Good: 렌더 중 계산
const [firstName, setFirstName] = useState('');
const [lastName, setLastName] = useState('');
const fullName = firstName + ' ' + lastName;
```

- 출처: `.ref/react/learn/choosing-the-state-structure.md`

## 3. 복제 방지 — 객체 대신 ID 저장

```jsx
// 🔴 Bad: selectedItem이 items의 항목과 별도 객체 → 수정 시 불일치
const [items, setItems] = useState(initialItems);
const [selectedItem, setSelectedItem] = useState(items[0]);
// items를 수정해도 selectedItem은 갱신 안 됨

// ✅ Good: ID만 저장, 객체는 items에서 파생
const [items, setItems] = useState(initialItems);
const [selectedId, setSelectedId] = useState(0);
const selectedItem = items.find(item => item.id === selectedId);
```

- 출처: `.ref/react/learn/choosing-the-state-structure.md`

## 4. State 끌어올리기 — 아코디언 패턴

한 번에 하나의 패널만 열리게 하려면 부모가 activeIndex를 관리한다.

```jsx
function Accordion() {
  const [activeIndex, setActiveIndex] = useState(0);
  return (
    <>
      <Panel
        isActive={activeIndex === 0}
        onShow={() => setActiveIndex(0)}
      >
        첫 번째 패널 내용
      </Panel>
      <Panel
        isActive={activeIndex === 1}
        onShow={() => setActiveIndex(1)}
      >
        두 번째 패널 내용
      </Panel>
    </>
  );
}

function Panel({ children, isActive, onShow }) {
  return (
    <section>
      {isActive ? <p>{children}</p> : <button onClick={onShow}>Show</button>}
    </section>
  );
}
```

- 출처: `.ref/react/learn/sharing-state-between-components.md`

## 5. useState → useReducer 마이그레이션

### Before (useState — 갱신 로직이 핸들러에 산재)

```jsx
function handleAddTask(text) {
  setTasks([...tasks, { id: nextId++, text, done: false }]);
}
function handleChangeTask(task) {
  setTasks(tasks.map(t => t.id === task.id ? task : t));
}
function handleDeleteTask(taskId) {
  setTasks(tasks.filter(t => t.id !== taskId));
}
```

### After (useReducer — "무엇을 했다"만 전달)

```jsx
function handleAddTask(text) {
  dispatch({ type: 'added', id: nextId++, text });
}
function handleChangeTask(task) {
  dispatch({ type: 'changed', task });
}
function handleDeleteTask(taskId) {
  dispatch({ type: 'deleted', id: taskId });
}

function tasksReducer(tasks, action) {
  switch (action.type) {
    case 'added':
      return [...tasks, { id: action.id, text: action.text, done: false }];
    case 'changed':
      return tasks.map(t => t.id === action.task.id ? action.task : t);
    case 'deleted':
      return tasks.filter(t => t.id !== action.id);
    default:
      throw Error('Unknown action: ' + action.type);
  }
}
```

- 출처: `.ref/react/learn/extracting-state-logic-into-a-reducer.md`

## 6. Reducer + Context — 전체 패턴

### TasksContext.js (Provider + custom hooks)

```jsx
import { createContext, useContext, useReducer } from 'react';

const TasksContext = createContext(null);
const TasksDispatchContext = createContext(null);

export function TasksProvider({ children }) {
  const [tasks, dispatch] = useReducer(tasksReducer, initialTasks);
  return (
    <TasksContext value={tasks}>
      <TasksDispatchContext value={dispatch}>
        {children}
      </TasksDispatchContext>
    </TasksContext>
  );
}

export function useTasks() {
  return useContext(TasksContext);
}

export function useTasksDispatch() {
  return useContext(TasksDispatchContext);
}
```

### 사용하는 컴포넌트

```jsx
// App.js — Provider로 감싸기만
function TaskApp() {
  return (
    <TasksProvider>
      <AddTask />
      <TaskList />
    </TasksProvider>
  );
}

// AddTask.js — dispatch만 필요
function AddTask() {
  const dispatch = useTasksDispatch();
  // dispatch({ type: 'added', ... })
}

// TaskList.js — state만 필요
function TaskList() {
  const tasks = useTasks();
  // tasks.map(...)
}
```

- 출처: `.ref/react/learn/scaling-up-with-reducer-and-context.md`

## 7. Immer로 reducer 간소화

불변 갱신 보일러플레이트를 제거할 수 있다.

```jsx
import { useImmerReducer } from 'use-immer';

function tasksReducer(draft, action) {
  switch (action.type) {
    case 'added':
      draft.push({ id: action.id, text: action.text, done: false });
      break;
    case 'changed': {
      const index = draft.findIndex(t => t.id === action.task.id);
      draft[index] = action.task;
      break;
    }
    case 'deleted':
      return draft.filter(t => t.id !== action.id);
  }
}
```

- 출처: `.ref/react/learn/extracting-state-logic-into-a-reducer.md`

## 8. 선언적 UI — 상태 머신 기반 폼

visual states를 열거하고 status state 하나로 UI를 구동한다.

```jsx
function Form() {
  const [answer, setAnswer] = useState('');
  const [error, setError] = useState(null);
  const [status, setStatus] = useState('typing'); // 'typing' | 'submitting' | 'success'

  if (status === 'success') {
    return <h1>That's right!</h1>;
  }

  async function handleSubmit(e) {
    e.preventDefault();
    setStatus('submitting');
    try {
      await submitForm(answer);
      setStatus('success');
    } catch (err) {
      setStatus('typing');
      setError(err);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <textarea
        value={answer}
        onChange={e => setAnswer(e.target.value)}
        disabled={status === 'submitting'}
      />
      <button disabled={answer.length === 0 || status === 'submitting'}>
        Submit
      </button>
      {error && <p className="Error">{error.message}</p>}
    </form>
  );
}
```

- 출처: `.ref/react/learn/reacting-to-input-with-state.md`
