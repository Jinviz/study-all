# Rendering Model — 핵심 분석

리서치 기준일: 2026-04-04

## 1. 렌더링 파이프라인 (3단계)

React의 화면 갱신은 항상 세 단계를 거친다.

| 단계 | 역할 | 세부 |
|---|---|---|
| **Trigger** | 렌더 요청 | initial render(`createRoot` → `render`) 또는 state 업데이트(`setState`) |
| **Render** | 컴포넌트 호출 | 함수 컴포넌트를 재귀적으로 호출하여 JSX 산출 |
| **Commit** | DOM 반영 | 이전 렌더 결과와 비교하여 **변경된 부분만** DOM에 적용 |

- Commit 이후 브라우저가 **paint**(repaint)를 수행한다. React 문서에서 "rendering"이라 부르는 것은 paint가 아니라 컴포넌트 호출 단계다.
- **렌더 결과가 이전과 동일하면 React는 DOM을 건드리지 않는다.**

- 출처: `.ref/react/learn/render-and-commit.md`

## 2. State 스냅샷 모델

- state는 컴포넌트 내부 변수처럼 보이지만 **React 외부에 보관**된다.
- `useState`는 **해당 렌더의 스냅샷**을 반환한다.
- `setState`는 현재 렌더의 값을 변경하지 않고 **다음 렌더를 큐에 넣는다.**
- 한 렌더 내에서 state 값은 이벤트 핸들러가 비동기(setTimeout 등)여도 **절대 변하지 않는다.**

> 핵심 사고법: 이벤트 핸들러 코드에서 state 변수를 해당 렌더 시점의 **리터럴 값으로 치환**하면 동작을 예측할 수 있다.

- 출처: `.ref/react/learn/state-as-a-snapshot.md`

## 3. Batching과 State 큐

### Batching
- React는 이벤트 핸들러 내의 **모든 `setState` 호출이 끝날 때까지 기다린 후** 한 번에 처리한다.
- 결과적으로 여러 `setState`가 있어도 **re-render는 1회**만 발생한다.
- **서로 다른 의도적 이벤트(예: 클릭 2회)는 별도로 처리**된다. 안전이 보장되는 경우에만 배치한다.

### State 큐 처리 알고리즘
큐에 쌓인 업데이트를 순서대로 처리:
- **값(예: `5`)** → "replace with 5" — 이전 결과를 무시하고 교체
- **updater 함수(예: `n => n+1`)** → 이전 결과를 인자로 받아 다음 값 계산

이 두 유형이 섞이면 큐 순서대로 체이닝된다.

- 출처: `.ref/react/learn/queueing-a-series-of-state-updates.md`

## 4. 순수성 제약 (Purity)

### 컴포넌트 = 순수 함수
- **Same inputs → Same output**: 같은 props/state/context라면 항상 같은 JSX 반환
- **No side effects in render**: 렌더링 중 외부 상태 변경 금지

### 허용/금지 구분

| 허용 | 금지 |
|---|---|
| Local mutation (렌더 중 생성한 변수/배열 변경) | 외부 변수 mutation |
| Lazy initialization (다른 컴포넌트에 영향 없으면) | `document.title` 등 DOM 직접 변경 |
| | `new Date()`, `Math.random()` 등 비멱등 코드 |

### Side effect 배치 장소
1. **이벤트 핸들러** (우선)
2. **`useEffect`** (최후 수단)

### StrictMode
- 개발 모드에서 컴포넌트를 **2회 호출**하여 불순 함수를 감지한다.
- 프로덕션에는 영향 없음.

- 출처: `.ref/react/learn/keeping-components-pure.md`, `.ref/react/reference/rules/components-and-hooks-must-be-pure.md`

## 5. 불변성 규칙

- **props**: 절대 직접 수정 금지. 복사본을 만들어 사용.
- **state**: setter 함수로만 갱신. 직접 할당은 re-render를 유발하지 않는다.
- **Hook 인자/반환값**: 불변 취급. 메모이제이션이 깨질 수 있다.
- **JSX에 전달된 값**: 전달 후 mutation 금지. React가 JSX를 즉시 평가할 수 있어 outdated UI 발생.

- 출처: `.ref/react/reference/rules/components-and-hooks-must-be-pure.md`

## 6. Render Tree와 State 위치

### 트리 구조
- React는 컴포넌트 부모-자식 관계를 **render tree**로 모델링한다.
- render tree는 React 컴포넌트만 포함하며 HTML 태그는 포함하지 않는다.
- **module dependency tree**(import 관계)와는 별개.

### State는 트리 위치에 귀속

| 조건 | 결과 |
|---|---|
| 같은 위치 + 같은 컴포넌트 타입 | state **보존** |
| 같은 위치 + 다른 컴포넌트 타입 | state **파괴** (서브트리 전체) |
| 컴포넌트가 트리에서 제거됨 | state **파괴** |
| `key`가 변경됨 | state **파괴** (강제 리셋) |

> "위치"는 JSX 소스 코드의 위치가 아니라 **render tree 상의 위치**다.

### State 리셋 방법
1. **다른 위치에 렌더링**: 조건부로 각각 별도 슬롯에 배치
2. **`key` prop 사용**: 같은 위치여도 key가 다르면 별개 인스턴스로 취급

### 안티패턴: 컴포넌트 중첩 정의
- 컴포넌트 함수 내부에 다른 컴포넌트를 정의하면 매 렌더마다 **새로운 함수 참조** 생성 → React가 **다른 타입**으로 인식 → state 매번 파괴

- 출처: `.ref/react/learn/understanding-your-ui-as-a-tree.md`, `.ref/react/learn/preserving-and-resetting-state.md`
