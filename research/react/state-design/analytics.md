# State 설계 — 핵심 분석

리서치 기준일: 2026-04-04

## 1. 선언적 UI 사고법

명령형(imperative)은 "버튼 비활성화 → 스피너 표시 → 폼 숨김" 같은 단계별 DOM 조작이다. React는 **선언적(declarative)** — "이 상태일 때 UI는 이렇게 보인다"만 기술한다.

### UI를 state로 설계하는 5단계

1. **Visual states 식별** — 컴포넌트가 가질 수 있는 시각적 상태를 나열 (empty, typing, submitting, success, error)
2. **Triggers 결정** — 어떤 입력(사용자 이벤트, 네트워크 응답)이 상태 전환을 유발하는지 매핑
3. **`useState`로 표현** — 식별한 상태를 state 변수로 모델링
4. **비필수 state 제거** — 중복/모순/계산 가능한 state를 제거
5. **Event handler 연결** — state를 변경하는 핸들러 작성

- 출처: `.ref/react/learn/reacting-to-input-with-state.md`

## 2. State 구조 5원칙

| 원칙 | 설명 | 위반 시 문제 |
|---|---|---|
| **관련 state 그룹화** | 항상 함께 변하는 변수는 하나의 객체/배열로 묶기 | 동기화 누락 |
| **모순 방지** | 동시에 true일 수 없는 boolean 쌍(isSending + isSent) 금지 | 불가능한 상태 도달 |
| **중복 제거** | 기존 state/props에서 계산 가능하면 state로 만들지 않기 | 갱신 누락 버그 |
| **복제 방지** | 객체 전체 대신 ID만 저장 | 원본-사본 불일치 |
| **깊은 중첩 회피** | 트리 구조는 flat하게 정규화 | 갱신 코드 복잡화 |

> 핵심: "state를 갱신할 때 실수하기 어렵게 만드는 것"이 목표. DB 정규화와 동일한 사고.

### Props 미러링 금지

```js
// 🔴 prop을 state에 복사하면 부모가 갱신해도 반영 안 됨
const [color, setColor] = useState(messageColor);

// ✅ prop을 직접 사용
const color = messageColor;
```

예외: `initialColor`처럼 "초기값만 사용하고 이후 변경은 무시"할 때만 미러링이 의미 있다.

### 중복 → ID 참조

```
// 🔴 중복: selectedItem 객체가 items 배열의 항목과 별도 관리
items = [...], selectedItem = { id: 0, title: 'pretzels' }

// ✅ ID만 저장 → items에서 계산
items = [...], selectedId = 0
const selectedItem = items.find(item => item.id === selectedId)
```

- 출처: `.ref/react/learn/choosing-the-state-structure.md`

## 3. State 끌어올리기 (Lifting State Up)

두 컴포넌트의 state가 항상 함께 변해야 할 때:

1. **자식에서 state 제거** — `useState` 호출 삭제
2. **공통 부모에서 state 관리** — 부모가 값을 props로 내려줌
3. **이벤트 핸들러 전달** — 자식이 부모의 state를 변경할 수 있도록 콜백 prop 제공

### Controlled vs Uncontrolled 컴포넌트

| 유형 | 동작 주체 | state 위치 |
|---|---|---|
| **Uncontrolled** | 컴포넌트 자신 | 내부 useState |
| **Controlled** | 부모 컴포넌트 | 부모의 state → props로 전달 |

하나의 컴포넌트에 controlled와 uncontrolled state가 혼재할 수 있다.

- 출처: `.ref/react/learn/sharing-state-between-components.md`

## 4. Reducer

### 도입 시점
- 여러 이벤트 핸들러에 state 갱신 로직이 산재하여 **파악이 어려울 때**
- `useState`로 자주 버그가 발생할 때

### useState → useReducer 마이그레이션 3단계

1. **setState → dispatch** — "무엇을 했다"(action)로 교체
2. **reducer 함수 작성** — `(state, action) => nextState`
3. **컴포넌트에서 useReducer 사용** — `const [state, dispatch] = useReducer(reducer, initialState)`

### useState vs useReducer 비교

| 관점 | useState | useReducer |
|---|---|---|
| 코드량 | 적음 (단순) | 많음 (reducer + action) |
| 가독성 | 단순 갱신에 적합 | 복잡한 갱신 로직 분리 |
| 디버깅 | state 어디서 잘못 설정됐는지 추적 어려움 | reducer에 로그 추가하면 모든 갱신 추적 가능 |
| 테스트 | - | reducer는 순수 함수 → 독립 테스트 가능 |

### Reducer 작성 규칙
- **순수 함수** — rendering 중 실행되므로 side effect 금지
- **하나의 action = 하나의 사용자 상호작용** — 폼 리셋 시 5개 set_field 대신 1개 reset_form
- **Immer 활용** — `useImmerReducer`로 불변 갱신 보일러플레이트 감소

- 출처: `.ref/react/learn/extracting-state-logic-into-a-reducer.md`

## 5. Reducer + Context 패턴

Reducer와 Context를 조합하면 prop drilling 없이 깊은 컴포넌트에서 state 읽기/갱신이 가능하다.

### 패턴 구조

1. **Context 2개 생성** — state용(`TasksContext`) + dispatch용(`TasksDispatchContext`)
2. **Provider 컴포넌트** — `useReducer` 결과를 두 Context의 value로 전달
3. **커스텀 Hook 노출** — `useTasks()`, `useTasksDispatch()`로 캡슐화

### 왜 Context를 2개로 분리하나
- state를 읽기만 하는 컴포넌트는 `TasksContext`만 구독 → dispatch 변경에 불필요한 re-render 방지
- 관심사 분리: "읽기"와 "쓰기"를 명확히 구분

### 파일 구조

```
TasksContext.js
├── TasksContext (createContext)
├── TasksDispatchContext (createContext)
├── TasksProvider (useReducer + Provider)
├── useTasks() (useContext 래퍼)
└── useTasksDispatch() (useContext 래퍼)
```

컴포넌트 파일은 `useTasks()`와 `useTasksDispatch()`만 import하면 된다.

- 출처: `.ref/react/learn/scaling-up-with-reducer-and-context.md`
