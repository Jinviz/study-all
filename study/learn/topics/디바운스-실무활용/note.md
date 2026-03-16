# 디바운스-실무활용

> 최초 질문: 디바운스에 대해서 알려주시고, 실무에서 어떻게 활용해야할지와 js/ts/react등에서 실제로 코드를 어떻게 작성하는게 베스트인지 알려주세요
> 일시: 2026-03-16

---

## Q1. 디바운스 개념, 실무 활용, JS/TS/React 베스트 프랙티스

### 비유: 엘리베이터 문 닫힘 버튼

| 비유 요소 | 실제 개념 | 대응 이유 |
|-----------|-----------|-----------|
| 엘리베이터 문 | 실행될 함수 (API 호출, 필터링 등) | 최종적으로 "한 번" 실행되는 대상 |
| 사람이 탈 때마다 문 닫힘 타이머 리셋 | 이벤트 발생마다 `clearTimeout` + 새 `setTimeout` | 새 입력이 들어오면 이전 대기를 취소하고 다시 기다림 |
| 아무도 안 타고 N초 지나면 문 닫힘 | delay 시간 동안 추가 호출 없으면 함수 실행 | "조용해진 뒤" 한 번만 실행 |
| 문이 닫힌 후에야 엘리베이터 이동 | 함수 실행 후 결과 반영 | 불필요한 중간 실행 없이 최종 입력만 처리 |

핵심: **"마지막 입력 후 일정 시간 동안 추가 입력이 없을 때만 실행"** — 이것이 디바운스의 전부.

### 코드/텍스트 설명

#### 순수 JS/TS 디바운스 구현

```typescript
function debounce<T extends (...args: any[]) => void>(
  fn: T,
  delay: number
): (...args: Parameters<T>) => void {
  let timeoutId: ReturnType<typeof setTimeout>;
  return (...args: Parameters<T>) => {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => fn(...args), delay);
  };
}
```

- **클로저**로 `timeoutId`를 유지. 반환된 함수가 호출될 때마다 이전 타이머를 `clearTimeout`으로 취소하고 새 타이머를 설정.
- `setTimeout`/`clearTimeout`은 브라우저 이벤트 루프의 Task Queue에 등록/제거.

근거: [freeCodeCamp - Debounce](https://www.freecodecamp.org/news/javascript-debounce-example/), [Josh W. Comeau - debounce snippet](https://www.joshwcomeau.com/snippets/javascript/debounce/)

#### 실무 확장 옵션

| 옵션 | 사용 시나리오 |
|------|-------------|
| `trailing: true` (기본) | 검색 자동완성 — 타이핑 멈춘 후 API 호출 |
| `leading: true` | 버튼 더블클릭 방지 — 첫 클릭 즉시 실행, 이후 무시 |
| `maxWait` | 연속 스크롤 중에도 N초마다 한 번은 실행 보장 |

실무에서는 **lodash-es의 `debounce`** 사용 권장 — edge case 검증 완료.

#### React 패턴: `useRef` + cleanup

```typescript
function SearchInput() {
  const [query, setQuery] = useState('');
  const debouncedFetch = useRef(
    debounce(async (q: string) => {
      fetch(`/api/search?q=${encodeURIComponent(q)}`);
    }, 300)
  ).current;

  useEffect(() => () => debouncedFetch.cancel(), []);

  return (
    <input
      value={query}
      onChange={(e) => {
        setQuery(e.target.value);
        debouncedFetch(e.target.value);
      }}
    />
  );
}
```

#### 디바운스 vs `useDeferredValue`

| 기준 | `debounce` | `useDeferredValue` |
|------|-----------|-------------------|
| 목적 | **함수 호출 횟수 제한** | **렌더링 우선순위 조절** |
| API 호출 줄이기 | **적합** | 부적합 |
| 무거운 리렌더링 최적화 | 간접적 | **적합** |

근거: [React 공식 문서 - useDeferredValue](https://react.dev/reference/react/useDeferredValue)

#### 디바운스 vs 쓰로틀

| | 디바운스 | 쓰로틀 |
|---|---------|--------|
| 비유 | 엘리베이터 문 (조용해지면 닫힘) | 버스 시간표 (N초마다 한 대) |
| 실행 시점 | 마지막 호출 후 delay 뒤 | N초마다 최대 1회 |
| 검색 자동완성 | **적합** | 부적합 |
| 스크롤 위치 추적 | 부적합 | **적합** |

### 시각화

```
이벤트 타임라인 (검색 입력 예시, delay=300ms)

시간 →  0ms   100   200   300   400   500   600   700   800   900
입력:    H     e     l     l     o
         ↓     ↓     ↓     ↓     ↓
디바운스: [set] [clr→set] [clr→set] [clr→set] [clr→set]──300ms──→ ✅ 실행("Hello")
쓰로틀:  ✅("H")──────────────────✅("l")──────────────────✅("o")

※ 디바운스: 타이핑이 멈춘 뒤 1회만 실행
※ 쓰로틀: 300ms마다 최대 1회 실행
```

---

## Q2. 디바운스의 "함수를 반환하는 구조", 클로저/clear 메커니즘, useRef 사용 이유

### 비유: 비서가 있는 사장실

| 비유 요소 | 실제 개념 | 대응 이유 |
|-----------|-----------|-----------|
| **비서를 고용하는 행위** | `debounce(fn, 300)` 호출 | "이 업무를 이런 규칙으로 처리해줘"라고 비서를 세팅하는 것 |
| **고용된 비서** | 반환된 함수 | 요청은 비서를 통해야 함. 비서는 규칙(delay)을 기억 |
| **비서의 메모장** | 클로저 속 `timeoutId` 변수 | 비서만 볼 수 있는 개인 메모장. "지금 예약된 일정이 있는지" 기록 |
| **"이전 예약 취소"** | `clearTimeout(timeoutId)` | 새 요청이 오면 이전 예약을 찢어버림 |
| **"N초 후 실행 예약"** | `setTimeout(() => fn(), delay)` | 새 예약을 메모장에 기록 |
| **비서의 사원증** | `useRef`로 보관된 참조 | 비서가 바뀌면 안 됨 — "같은 비서"임을 보장 |

### 코드/텍스트 설명

#### 왜 함수를 반환하는가?

핵심: **"기억"이 필요하기 때문**.

```typescript
// ❌ 매번 새 변수 → 이전 타이머 취소 불가
function handleInput(value: string) {
  let timeoutId;                    // 매번 새로 만들어짐!
  clearTimeout(timeoutId);          // undefined → 아무 효과 없음
  timeoutId = setTimeout(() => searchAPI(value), 300);
}

// ✅ 클로저로 timeoutId 공유
function debounce(fn, delay) {
  let timeoutId;                    // ← "비서의 메모장"
  return (...args) => {             // ← "비서"
    clearTimeout(timeoutId);        // 메모장 → 이전 예약 취소
    timeoutId = setTimeout(() => fn(...args), delay);
  };
}
const debouncedSearch = debounce(searchAPI, 300);  // 비서 고용 (1회)
```

#### 클로저와 clear — 메모리 추적

```
1) const debouncedSearch = debounce(searchAPI, 300)
   클로저 환경: timeoutId = undefined

2) debouncedSearch('H')
   clearTimeout(undefined) → 무효
   timeoutId = setTimeout(→ 'H', 300) → 타이머 #42
   클로저 환경: timeoutId = 42

3) debouncedSearch('He')  — 100ms 후
   clearTimeout(42) → 타이머 #42 취소! searchAPI('H') 영영 실행 안 됨
   timeoutId = setTimeout(→ 'He', 300) → 타이머 #57
   클로저 환경: timeoutId = 57

4) 300ms 경과, 추가 호출 없음
   → searchAPI('He') ✅
```

#### React에서 useRef를 쓰는 이유

```typescript
// ❌ 렌더마다 새 비서 고용 → 이전 비서 메모장 접근 불가
function SearchInput() {
  const debouncedFetch = debounce(fetchResults, 300); // 매 렌더마다 새 인스턴스
}

// ✅ useRef: 같은 비서를 렌더 간 유지
function SearchInput() {
  const debouncedFetch = useRef(
    debounce(fetchResults, 300)   // 최초 1회만 생성
  ).current;
}
```

### 시각화

```
[직접 정의 — 실패]
  호출 1: handleInput('H')          호출 2: handleInput('He')
  ┌──────────────────┐              ┌──────────────────┐
  │ timeoutId = new  │              │ timeoutId = new  │  ← 별개의 변수
  │ clear(undefined) │              │ clear(undefined) │  ← 이전 타이머 모름
  └──────────────────┘              └──────────────────┘
    searchAPI('H') ✅               searchAPI('He') ✅    ← 둘 다 실행!

[클로저 반환 — 성공]
  debounce(searchAPI, 300) → 반환된 함수 (공유 메모장)
  ┌─────────────┴─────────────┐
  │    timeoutId (공유!)        │
  └─────────────┬─────────────┘
  호출 1: fn('H')              호출 2: fn('He')
  │ set → #42   │───×          │ clear(#42) → set → #57 │
                                      ↓ 300ms
                               searchAPI('He') ✅  ← 1회만!
```

---

## Q3. useMemo/useCallback으로도 디바운스 함수를 유지할 수 있지 않은가?

가능하지만 각각 차이와 주의점이 있다.

### 세 가지 방법 비교

```typescript
// useRef — ✅ 의미적으로 정확, 참조 보장
const debouncedFetch = useRef(debounce(fetchResults, 300)).current;

// useMemo — △ 작동하지만 캐시 보장 없음
const debouncedFetch = useMemo(() => debounce(fetchResults, 300), []);

// useCallback — ❌ 매 렌더마다 debounce() 표현식 평가 (낭비)
const debouncedFetch = useCallback(debounce(fetchResults, 300), []);
```

| 기준 | `useRef` | `useMemo` | `useCallback` |
|------|----------|-----------|---------------|
| 매 렌더마다 새 인스턴스 생성? | 아니오 (초기값 1회) | 아니오 (팩토리) | **예** (낭비) |
| 참조 유지 보장? | **보장** | 힌트 (버려질 수 있음) | 힌트 |
| 의미적 용도 | 렌더링 무관한 값 유지 | 비싼 계산 캐싱 | 콜백 참조 안정화 |
| 디바운스 함수에 적합? | **적합** | 실용적으로 OK | 부적합 |

`useMemo`는 React 공식 문서에서 "React may throw away the cached value and re-run the factory in the future"라고 경고 — 성능 힌트이지 의미적 보장이 아님.

근거: [react.dev/reference/react/useMemo](https://react.dev/reference/react/useMemo)

`useRef`의 초기값은 최초 마운트 시 1회만 평가되고, `ref.current`는 컴포넌트 언마운트까지 React에 의해 재설정되지 않음. 디바운스 함수는 "렌더링에 필요하지 않은, 렌더 간 유지해야 하는 값"이므로 ref가 의미적으로 정확.

---

## Q4. JS/TS, React 디바운스 베스트 코드 (근거 포함)

### 순수 TypeScript — 프로덕션 레벨 구현

```typescript
function debounce<T extends (...args: any[]) => any>(
  fn: T,
  delay: number,
  options: { leading?: boolean; maxWait?: number } = {}
) {
  let timeoutId: ReturnType<typeof setTimeout> | null = null;
  let lastCallTime: number | null = null;
  let lastArgs: Parameters<T> | null = null;

  const invoke = () => {
    if (lastArgs) { fn(...lastArgs); lastArgs = null; lastCallTime = null; }
  };

  const debounced = (...args: Parameters<T>) => {
    lastArgs = args;
    const now = Date.now();
    if (options.leading && timeoutId === null) invoke();
    if (options.maxWait && lastCallTime && now - lastCallTime >= options.maxWait) invoke();
    if (!lastCallTime) lastCallTime = now;
    if (timeoutId !== null) clearTimeout(timeoutId);
    timeoutId = setTimeout(() => { invoke(); timeoutId = null; }, delay);
  };

  debounced.cancel = () => {
    if (timeoutId !== null) clearTimeout(timeoutId);
    timeoutId = null; lastArgs = null; lastCallTime = null;
  };
  debounced.flush = () => {
    if (timeoutId !== null) clearTimeout(timeoutId);
    invoke(); timeoutId = null;
  };

  return debounced;
}
```

프로덕션에서는 **lodash-es의 `debounce`** 권장 — edge case 검증 완료.

근거: [ts-debounce 라이브러리](https://github.com/chodorowicz/ts-debounce), [developerway.com - Debouncing in React](https://www.developerway.com/posts/debouncing-in-react)

### React — 시나리오별 베스트 패턴

#### 패턴 A: 검색 입력 + API 호출 (가장 흔한 케이스)

```typescript
function SearchInput() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState<Result[]>([]);

  const debouncedFetch = useRef(
    debounce(async (q: string) => {
      const res = await fetch(`/api/search?q=${encodeURIComponent(q)}`);
      setResults(await res.json());
    }, 300)
  ).current;

  useEffect(() => () => debouncedFetch.cancel(), []);

  return (
    <input value={query} onChange={(e) => {
      setQuery(e.target.value);
      debouncedFetch(e.target.value);
    }} />
  );
}
```

근거: [LogRocket - Custom debounce Hook](https://blog.logrocket.com/create-custom-debounce-hook-react/)

#### 패턴 B: AbortController 결합 — 이전 API 요청까지 취소

```typescript
function SearchInput() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState<string[]>([]);
  const controllerRef = useRef<AbortController | null>(null);

  const debouncedFetch = useRef(
    debounce(async (q: string) => {
      controllerRef.current?.abort();
      controllerRef.current = new AbortController();
      try {
        const res = await fetch(`/api/search?q=${encodeURIComponent(q)}`, {
          signal: controllerRef.current.signal,
        });
        setResults(await res.json());
      } catch (e) {
        if (e instanceof DOMException && e.name === 'AbortError') return;
        throw e;
      }
    }, 300)
  ).current;

  useEffect(() => () => {
    debouncedFetch.cancel();
    controllerRef.current?.abort();
  }, []);

  return <input value={query} onChange={(e) => {
    setQuery(e.target.value);
    debouncedFetch(e.target.value);
  }} />;
}
```

근거: [CoreUI - debounce with abort](https://coreui.io/answers/how-to-implement-debounce-with-abort-in-javascript/)

#### 패턴 C: 재사용 가능한 커스텀 훅

```typescript
function useDebouncedCallback<T extends (...args: any[]) => any>(
  callback: T,
  delay: number
): DebouncedFunc<T> {
  const callbackRef = useRef(callback);
  useEffect(() => { callbackRef.current = callback; }, [callback]);

  const debouncedFn = useRef(
    debounce((...args: Parameters<T>) => callbackRef.current(...args), delay)
  ).current;

  useEffect(() => () => debouncedFn.cancel(), []);
  return debouncedFn;
}
```

핵심: `callbackRef`로 최신 콜백을 추적 — stale closure 방지.

근거: [Ayub Begimkulov - Creating useDebounce hook](https://ayubbegimkulov.com/use-debounce/), [usehooks-ts - useDebounceCallback](https://usehooks-ts.com/react-hook/use-debounce-callback)

#### 패턴 D: 값 디바운스 (useDebouncedValue)

```typescript
function useDebouncedValue<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  return debouncedValue;
}
```

근거: [usehooks-ts - useDebounceValue](https://usehooks-ts.com/react-hook/use-debounce-value)

### 시나리오 선택 가이드

```
어떤 패턴을 쓸까?
  API 호출을 줄여야 하는가?
  ├─ YES → 콜백이 바뀔 수 있는가?
  │        ├─ YES → 패턴 C (useDebouncedCallback)
  │        └─ NO  → 이전 요청도 취소해야 하는가?
  │                 ├─ YES → 패턴 B (AbortController)
  │                 └─ NO  → 패턴 A (useRef + lodash)
  └─ NO → 비싼 연산/렌더링을 줄여야 하는가?
          ├─ 값 기반 → 패턴 D (useDebouncedValue)
          └─ 렌더링 우선순위 → useDeferredValue (디바운스 아님)
```

---

## Q5. 면접에서 Autocomplete + 디바운스 구현 시 설명해야 할 것

면접관이 "디바운스 조건의 Autocomplete를 구현하세요"라고 하면, **구현만 하는 것이 아니라 왜 이렇게 했는지를 설명**하는 것이 핵심.

### 4단계 답변 흐름

**1단계: 문제 정의 (30초)**

> "타이핑마다 API 호출 → 불필요한 요청 + race condition + 서버 부하"

**2단계: 디바운스 원리 (1분)**

> "클로저로 타이머 ID를 유지하면서, 새 호출마다 이전 타이머를 clearTimeout하고 새 setTimeout을 설정. 마지막 호출 후 delay 시간이 지나야 실제 함수가 실행."

직접 구현 요청 시:

```typescript
function debounce<T extends (...args: any[]) => void>(fn: T, delay: number) {
  let timeoutId: ReturnType<typeof setTimeout>;
  return (...args: Parameters<T>) => {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => fn(...args), delay);
  };
}
```

**3단계: React 통합 (1분)**

> "함수 컴포넌트는 렌더마다 재실행 → 디바운스 인스턴스 재생성 → useRef로 인스턴스 보관 + useEffect cleanup으로 메모리 누수 방지."

**4단계: 구현 + 차별화 (5-7분)**

```typescript
function Autocomplete() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState<string[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  const controllerRef = useRef<AbortController | null>(null);

  const debouncedFetch = useRef(
    debounce(async (q: string) => {
      if (!q.trim()) { setResults([]); return; }
      controllerRef.current?.abort();
      controllerRef.current = new AbortController();
      setIsLoading(true);
      try {
        const res = await fetch(`/api/suggest?q=${encodeURIComponent(q)}`, {
          signal: controllerRef.current.signal,
        });
        setResults((await res.json()).suggestions);
      } catch (e) {
        if (e instanceof DOMException && e.name === 'AbortError') return;
      } finally {
        setIsLoading(false);
      }
    }, 300)
  ).current;

  useEffect(() => () => {
    debouncedFetch.cancel();
    controllerRef.current?.abort();
  }, []);

  return (
    <div>
      <input value={query} onChange={(e) => {
        setQuery(e.target.value);
        debouncedFetch(e.target.value);
      }} />
      {isLoading && <span>Loading...</span>}
      <ul>{results.map((item, i) => <li key={i}>{item}</li>)}</ul>
    </div>
  );
}
```

### 차별화 포인트

| 주제 | 설명 포인트 |
|------|-----------|
| **AbortController** | 디바운스는 호출을 줄이지만 이미 보낸 요청의 응답 순서 역전은 막지 못함. 네트워크 레벨 취소로 race condition 완전 방지 |
| **cleanup** | 언마운트 시 cancel() + abort()로 메모리 누수와 state 업데이트 경고 방지 |
| **빈 입력 처리** | 빈 문자열일 때 API 미호출 + 결과 초기화 |
| **controlled input** | setQuery는 즉시 호출(UI 반응성), API만 디바운스 — 타이밍 분리 |

### 면접 답변 흐름

```
① 문제 정의 (30초)
"타이핑마다 API 호출 → 불필요한 요청 + race condition"
     ↓
② 디바운스 원리 (1분)
"클로저 + clearTimeout/setTimeout → 마지막 입력 후 delay 뒤 1회 실행"
     ↓
③ React 통합 (1분)
"렌더마다 재생성 → useRef로 인스턴스 유지 + cleanup"
     ↓
④ 구현 (5-7분)
     ↓
⑤ 차별화 (2분) ← 합격/불합격 갈림
"AbortController + 빈 입력 guard + controlled input 분리"
```

---

## 핵심 명제

1. 디바운스는 "마지막 호출 후 일정 시간 동안 추가 호출이 없을 때만 실행"하는 기법이다 (근거: [freeCodeCamp](https://www.freecodecamp.org/news/javascript-debounce-example/))
2. 디바운스가 함수를 반환하는 이유는 클로저로 `timeoutId`를 공유해야 이전 타이머를 취소할 수 있기 때문이다 (근거: [Josh W. Comeau](https://www.joshwcomeau.com/snippets/javascript/debounce/))
3. React에서 디바운스 인스턴스는 `useRef`로 보관해야 렌더 간 동일 참조가 **보장**된다 — `useMemo`는 캐시 힌트일 뿐 보장이 아니다 (근거: [react.dev/useMemo](https://react.dev/reference/react/useMemo))
4. 디바운스만으로는 이미 출발한 요청의 race condition을 막지 못하므로, API 호출 시 `AbortController`를 결합해야 완전한 방어가 된다 (근거: [CoreUI](https://coreui.io/answers/how-to-implement-debounce-with-abort-in-javascript/))
5. `debounce`는 네트워크 요청 횟수 제한, `useDeferredValue`는 렌더링 우선순위 조절 — 목적이 다르며 상호 대체가 아니다 (근거: [react.dev/useDeferredValue](https://react.dev/reference/react/useDeferredValue))

## 활용 프레임워크

- 검색/자동완성 입력을 구현할 때, **디바운스 + AbortController + useRef 3가지를 조합**하여 불필요한 호출 감소 + race condition 방어 + 렌더 간 인스턴스 유지를 확인한다.
  - 예시: 검색 입력 → `setQuery`(즉시 UI 반영) + `debouncedFetch`(API 디바운스) 분리, cleanup에서 `cancel()` + `abort()`
- 디바운스 함수를 커스텀 훅으로 만들 때, **`callbackRef` 패턴**으로 stale closure를 방지하는지 확인한다.
  - 예시: `useDebouncedCallback` 내부에서 `useRef`로 최신 콜백 추적, 디바운스 인스턴스는 별도 `useRef`로 유지

## 연결

| 대상 토픽 | 관계 | 근거 |
|-----------|------|------|
| `study/learn/topics/브라우저-JS-실행-원리/note.md` | 하위 메커니즘 | `setTimeout`/`clearTimeout`은 이벤트 루프의 Task Queue에 등록/제거되는 Web API |
| `study/learn/topics/useRef-렌더링-참조규칙/note.md` | 전제 지식 | 디바운스 인스턴스를 `useRef`로 보관 — "렌더링에 필요하지 않은 값을 렌더 간 유지" |
| `study/learn/topics/useEffect-사이드이펙트-역할/note.md` | 동일 메커니즘의 다른 관점 | `useDebouncedValue`의 cleanup 패턴 = useEffect의 "배달 회수 후 새 배달" |
| `study/react/topics/autocomplete-설계-구현-테스트/review/meta.md` | 실전 적용 | 동일 개념(debounce useRef, AbortController)이 복습 항목으로 등록됨 |
