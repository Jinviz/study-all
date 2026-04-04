# React Compiler — 예제 모음

리서치 기준일: 2026-04-04

## 1. 기본 Babel 설정

가장 작은 형태의 설정이다. compiler plugin은 Babel plugin 목록의 맨 앞에 둔다.

```js
// babel.config.js
module.exports = {
  plugins: [
    'babel-plugin-react-compiler',
    // ...other plugins
  ],
};
```

- 출처: `.ref/react/learn/react-compiler/installation.md`

## 2. React 18 프로젝트 설정

React 17/18은 `react-compiler-runtime`과 `target` 설정이 같이 필요하다.

```bash
npm install react-compiler-runtime@latest
```

```js
// babel.config.js
module.exports = {
  plugins: [
    ['babel-plugin-react-compiler', {
      target: '18',
    }],
  ],
};
```

- 출처: `.ref/react/reference/react-compiler/target.md`, `.ref/react/reference/react-compiler/configuration.md`

## 3. `infer` 모드에서 자동 감지되는 함수

기본 모드는 이름과 JSX/Hook 사용 패턴으로 compile 대상을 추론한다.

```jsx
// ✅ PascalCase + JSX
function Button(props) {
  return <button>{props.label}</button>;
}

// ✅ use prefix + Hook 호출
function useCounter() {
  const [count, setCount] = useState(0);
  return [count, setCount];
}

// ❌ 일반 util 함수라 compile 대상 아님
function calculateTotal(items) {
  return items.reduce((a, b) => a + b, 0);
}
```

- 출처: `.ref/react/reference/react-compiler/compilationMode.md`

## 4. `annotation` 모드 + `"use memo"` opt-in

작은 범위부터 시작하고 싶을 때 가장 보수적인 패턴이다.

```js
// babel.config.js
module.exports = {
  plugins: [
    ['babel-plugin-react-compiler', {
      compilationMode: 'annotation',
    }],
  ],
};
```

```jsx
function TodoList({ todos }) {
  "use memo";

  const sortedTodos = todos.slice().sort();

  return (
    <ul>
      {sortedTodos.map(todo => (
        <TodoItem key={todo.id} todo={todo} />
      ))}
    </ul>
  );
}

function useSortedData(data) {
  "use memo";
  return data.slice().sort();
}
```

- 출처: `.ref/react/learn/react-compiler/incremental-adoption.md`, `.ref/react/reference/react-compiler/directives/use-memo.md`

## 5. 문제 컴포넌트 임시 격리

회귀 원인을 분리할 때는 `"use no memo"`로 compile을 잠시 꺼 본다.

```jsx
function ProblematicComponent({ data }) {
  "use no memo"; // TODO: 규칙 위반 수정 후 제거

  return <ThirdPartyGrid rows={data} />;
}
```

이 directive는 function body의 가장 앞에 있어야 하며, 임시 조치로 보는 편이 맞다.

- 출처: `.ref/react/reference/react-compiler/directives/use-no-memo.md`, `.ref/react/learn/react-compiler/debugging.md`

## 6. 디렉터리 단위 rollout

레거시 전체를 한 번에 compile하지 않고, 특정 폴더부터 넓혀 갈 수 있다.

```js
// babel.config.js
module.exports = {
  plugins: [],
  overrides: [
    {
      test: './src/modern/**/*.{js,jsx,ts,tsx}',
      plugins: ['babel-plugin-react-compiler'],
    },
    {
      test: './src/legacy/**/*.{js,jsx,ts,tsx}',
      plugins: [
        // legacy-only plugins
      ],
    },
  ],
};
```

- 출처: `.ref/react/learn/react-compiler/incremental-adoption.md`

## 7. runtime gating으로 A/B 테스트

compile된 버전과 원본 버전 사이를 feature flag로 나눌 수 있다.

```js
// babel.config.js
module.exports = {
  plugins: [
    ['babel-plugin-react-compiler', {
      gating: {
        source: './src/utils/feature-flags',
        importSpecifierName: 'shouldUseCompiler',
      },
    }],
  ],
};
```

```js
// src/utils/feature-flags.js
export function shouldUseCompiler() {
  return getFeatureFlag('react-compiler-enabled');
}
```

주의:
- gate는 module 시점에 평가되므로, 세션 중간에 같은 모듈이 동적으로 원본/최적화 버전으로 바뀌는 구조는 아니다.
- compiled/original 두 버전이 함께 들어가므로 번들 크기 비용이 있다.

- 출처: `.ref/react/reference/react-compiler/gating.md`, `.ref/react/learn/react-compiler/incremental-adoption.md`

## 8. production-safe 설정 예시

배포에서는 build fail보다 skip이 낫다. development에서만 좀 더 공격적으로 로그를 남긴다.

```js
const isDevelopment = process.env.NODE_ENV === 'development';

module.exports = {
  plugins: [
    ['babel-plugin-react-compiler', {
      panicThreshold: isDevelopment ? 'critical_errors' : 'none',
      logger: {
        logEvent(filename, event) {
          if (event.kind === 'CompileError') {
            console.error('[Compiler skip]', filename, event.detail?.reason);
          }
        },
      },
    }],
  ],
};
```

- 출처: `.ref/react/reference/react-compiler/panicThreshold.md`, `.ref/react/reference/react-compiler/logger.md`

## 9. compile 여부 확인 포인트

### DevTools

- 최적화된 컴포넌트는 React DevTools에 `Memo ✨` badge가 보인다.

### build output

compile 결과물에는 runtime import와 memo cache 코드가 생긴다.

```js
import { c as _c } from "react/compiler-runtime";

export default function MyApp() {
  const $ = _c(1);
  let t0;
  if ($[0] === Symbol.for("react.memo_cache_sentinel")) {
    t0 = <div>Hello World</div>;
    $[0] = t0;
  } else {
    t0 = $[0];
  }
  return t0;
}
```

- 출처: `.ref/react/learn/react-compiler/installation.md`

## 10. 라이브러리 배포 설정 예시

라이브러리는 사용자 프로젝트가 compiler를 켜지 않아도 최적화 이득을 받도록 사전 compile할 수 있다.

```json
{
  "dependencies": {
    "react-compiler-runtime": "^1.0.0"
  },
  "peerDependencies": {
    "react": "^17.0.0 || ^18.0.0 || ^19.0.0"
  }
}
```

```js
// babel.config.js
module.exports = {
  plugins: [
    ['babel-plugin-react-compiler', {
      target: '17',
    }],
  ],
};
```

포인트:
- `target`은 최소 지원 React major에 맞춘다.
- `react-compiler-runtime`은 `devDependencies`가 아니라 `dependencies`에 둔다.

- 출처: `.ref/react/reference/react-compiler/compiling-libraries.md`, `.ref/react/reference/react-compiler/target.md`
