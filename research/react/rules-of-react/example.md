# Rules of React — 예제 모음

리서치 기준일: 2026-04-04

## 1. 컴포넌트를 JSX로 사용 vs 직접 호출

```jsx
function BlogPost() {
  return <Layout><Article /></Layout>;    // ✅ JSX로 사용
}

function BlogPost() {
  return <Layout>{Article()}</Layout>;    // 🔴 직접 호출 → Hook identity 깨짐
}
```

- 출처: `.ref/react/reference/rules/react-calls-components-and-hooks.md`

## 2. Hook을 props로 전달하지 말 것

```jsx
// 🔴 Bad: Hook을 props로 전달 (dependency injection)
function ChatInput() {
  return <Button useData={useDataWithLogging} />;
}

// ✅ Good: 컴포넌트 내에서 직접 호출
function Button() {
  const data = useDataWithLogging();
}

function useDataWithLogging() {
  // 조건 분기가 필요하면 Hook 내부에서 처리
}
```

- 출처: `.ref/react/reference/rules/react-calls-components-and-hooks.md`

## 3. Higher-order Hook 금지

```jsx
// 🔴 Bad: Hook을 동적으로 변형
function ChatInput() {
  const useDataWithLogging = withLogging(useData);
  const data = useDataWithLogging();
}

// ✅ Good: 새로운 Hook으로 정적 정의
function ChatInput() {
  const data = useDataWithLogging();
}

function useDataWithLogging() {
  // useData + 로깅 로직을 여기서 직접 구현
}
```

- 출처: `.ref/react/reference/rules/react-calls-components-and-hooks.md`

## 4. Hook 호출 금지 위치 — 종합 예제

```jsx
// 🔴 조건문 내부
function Bad({ cond }) {
  if (cond) {
    const theme = useContext(ThemeContext); // 🔴
  }
}

// 🔴 반복문 내부
function Bad() {
  for (let i = 0; i < 10; i++) {
    const theme = useContext(ThemeContext); // 🔴
  }
}

// 🔴 조건부 return 이후
function Bad({ cond }) {
  if (cond) return;
  const theme = useContext(ThemeContext); // 🔴
}

// 🔴 이벤트 핸들러 내부
function Bad() {
  function handleClick() {
    const theme = useContext(ThemeContext); // 🔴
  }
}

// 🔴 useMemo 콜백 내부
function Bad() {
  const style = useMemo(() => {
    const theme = useContext(ThemeContext); // 🔴
    return createStyle(theme);
  });
}

// 🔴 클래스 컴포넌트
class Bad extends React.Component {
  render() {
    useEffect(() => {}); // 🔴
  }
}

// 🔴 try/catch 블록
function Bad() {
  try {
    const [x, setX] = useState(0); // 🔴
  } catch {
    const [x, setX] = useState(1); // 🔴
  }
}
```

- 출처: `.ref/react/reference/rules/rules-of-hooks.md`

## 5. Hook 호출 허용 위치

```jsx
function Counter() {
  const [count, setCount] = useState(0);   // ✅ 함수 컴포넌트 최상위
}

function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth); // ✅ custom Hook 최상위
}
```

- 출처: `.ref/react/reference/rules/rules-of-hooks.md`

## 6. React 함수에서만 Hook 호출

```jsx
function FriendList() {
  const [onlineStatus, setOnlineStatus] = useOnlineStatus(); // ✅ 컴포넌트
}

function setOnlineStatus() {
  const [onlineStatus, setOnlineStatus] = useOnlineStatus(); // 🔴 일반 함수
}
```

- 출처: `.ref/react/reference/rules/rules-of-hooks.md`

## 7. Props 직접 수정 금지

```jsx
// 🔴 Bad: prop 객체 직접 변경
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

## 8. JSX 전달 후 값 변경 금지

```jsx
// 🔴 Bad: JSX에 전달한 객체를 이후에 변경
function Page({ colour }) {
  const styles = { colour, size: "large" };
  const header = <Header styles={styles} />;
  styles.size = "small";                      // 🔴 header에 이미 전달됨
  const footer = <Footer styles={styles} />;
  return <>{header}<Content />{footer}</>;
}

// ✅ Good: 별도 객체 생성
function Page({ colour }) {
  const headerStyles = { colour, size: "large" };
  const header = <Header styles={headerStyles} />;
  const footerStyles = { colour, size: "small" };   // ✅ 새 객체
  const footer = <Footer styles={footerStyles} />;
  return <>{header}<Content />{footer}</>;
}
```

- 출처: `.ref/react/reference/rules/components-and-hooks-must-be-pure.md`

## 9. Hook 인자 변경 금지 — 메모이제이션 무효화

```jsx
// 🔴 Bad: Hook에 전달한 인자를 이후에 변경
style = useIconStyle(icon);
icon.enabled = false;           // 🔴 메모이제이션된 결과가 갱신 안 됨
style = useIconStyle(icon);     // 이전 캐시 반환 (잘못된 결과)

// ✅ Good: 새 객체 생성
style = useIconStyle(icon);
icon = { ...icon, enabled: false }; // ✅ 새 참조
style = useIconStyle(icon);         // 새로 계산됨
```

- 출처: `.ref/react/reference/rules/components-and-hooks-must-be-pure.md`

## 10. Render 코드 vs Non-render 코드 판별

```jsx
function Dropdown() {
  const selectedItems = new Set();       // render 코드 (최상위)

  const onSelect = (item) => {
    selectedItems.add(item);             // non-render (이벤트 핸들러)
  };

  useEffect(() => {
    logForAnalytics(selectedItems);      // non-render (Effect)
  }, [selectedItems]);
}
```

- 출처: `.ref/react/reference/rules/components-and-hooks-must-be-pure.md`
