# Rules of React — 핵심 분석

리서치 기준일: 2026-04-04

React의 규칙은 가이드라인이 아닌 **규칙**이다. 위반하면 앱에 버그가 생길 가능성이 높다.
검증 도구: StrictMode + eslint-plugin-react-hooks

## 1. Components and Hooks must be pure

> 상세 분석은 `../rendering-model/analytics.md` §4(순수성 제약), §5(불변성 규칙) 참조

### 5가지 하위 규칙

| 규칙 | 핵심 | 위반 시 문제 |
|---|---|---|
| **멱등성** | 같은 inputs(props/state/context) → 같은 output | concurrent rendering에서 예측 불가 |
| **Side effect는 render 밖에서** | render 중 DOM 변경, fetch 등 금지 | 다중 렌더 시 중복 실행 |
| **Props/state 불변** | 직접 수정 금지, setter 사용 | 갱신이 UI에 반영 안 됨 |
| **Hook 인자/반환값 불변** | Hook에 전달한 값 수정 금지 | 메모이제이션 무효화 |
| **JSX 전달 후 불변** | JSX에 넘긴 값 이후 변경 금지 | outdated UI |

### Render 코드 판별법
- 컴포넌트 함수 본문 최상위에 쓰인 코드 = **render 코드**
- 이벤트 핸들러, useEffect 콜백 = **render 밖**

### 허용되는 예외
- **Local mutation**: 렌더 중 새로 생성한 변수/객체 변경은 허용
- **Lazy initialization**: 다른 컴포넌트에 영향 없으면 허용 (`SuperCalculator.initializeIfNotReady()`)

- 출처: `.ref/react/reference/rules/components-and-hooks-must-be-pure.md`

## 2. React calls Components and Hooks

React가 컴포넌트와 Hook의 호출 시점을 관리한다. 개발자가 직접 호출하면 안 된다.

### 규칙 A: 컴포넌트 함수를 직접 호출하지 말 것

```
✅ <Article />          // JSX로 사용
🔴 Article()            // 함수로 직접 호출
```

**직접 호출 시 잃는 것:**
- **local state**: Hook이 트리 내 컴포넌트 identity에 연결되지 않음
- **reconciliation**: React가 타입 기반 비교를 할 수 없음 (예: `<Feed>` → `<Profile>` 전환 시 재사용 방지 불가)
- **concurrent features**: 큰 트리 렌더 시 메인 스레드 양보 불가
- **DevTools 지원**: 컴포넌트 트리 탐색 불가

### 규칙 B: Hook을 일반 값으로 전달하지 말 것

```
🔴 <Button useData={useDataWithLogging} />    // props로 Hook 전달
🔴 const useX = withLogging(useData);          // higher-order Hook
✅ const data = useDataWithLogging();           // 컴포넌트 내에서 직접 호출
```

**이유: local reasoning**
- 컴포넌트를 단독으로 읽어도 동작을 파악할 수 있어야 한다
- Hook을 동적으로 주입하면 조건부 호출 규칙 위반이 쉽게 발생

### Hook 동적 사용 대신 해야 할 것
- 로직 분기가 필요하면 **custom Hook 내부**에서 조건 처리
- 테스트에서 컴포넌트를 mock하려면 서버를 mock하거나 E2E 테스트 사용

- 출처: `.ref/react/reference/rules/react-calls-components-and-hooks.md`

## 3. Rules of Hooks

### 규칙 A: 최상위에서만 호출

Hook은 컴포넌트/custom Hook 함수 본문의 **최상위 레벨**에서만 호출한다.

| 허용 | 금지 |
|---|---|
| 함수 컴포넌트 본문 최상위 | 조건문 (`if`) 내부 |
| custom Hook 본문 최상위 | 반복문 (`for`) 내부 |
| | 조건부 return 이후 |
| | 이벤트 핸들러 내부 |
| | `useMemo`/`useReducer`/`useEffect` 콜백 내부 |
| | `try`/`catch`/`finally` 블록 내부 |
| | 클래스 컴포넌트 |

**이유**: React는 Hook 호출 순서로 state를 추적한다. 조건부 호출이면 순서가 달라져 state가 엉킴.

### 규칙 B: React 함수에서만 호출

| 허용 | 금지 |
|---|---|
| 함수 컴포넌트 | 일반 JavaScript 함수 |
| custom Hook (`use`로 시작) | 클래스 메서드 |

**이유**: 컴포넌트의 stateful 로직이 소스 코드에서 명확히 보여야 한다.

- 출처: `.ref/react/reference/rules/rules-of-hooks.md`
