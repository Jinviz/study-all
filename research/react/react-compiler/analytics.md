# React Compiler — 핵심 분석

리서치 기준일: 2026-04-04

## 1. React Compiler는 build-time 자동 memoization 도구다

- React Compiler는 빌드 시점에 컴포넌트와 Hook을 분석해 **업데이트 성능 중심의 자동 memoization**을 적용한다.
- 주된 최적화 대상은 두 가지다.
  - 부모 re-render가 자식 트리 전체로 연쇄 전파되는 것을 줄이는 것
  - 컴포넌트/Hook 내부에서 실행되는 비싼 계산을 다시 하지 않게 하는 것
- 수동 `useMemo` / `useCallback` / `React.memo`를 대체하거나 줄여 주지만, 모든 함수를 범용적으로 캐시하는 도구는 아니다.
- React Compiler가 memoize하는 범위는 **React 컴포넌트와 Hook 내부**다. 별도 유틸 함수 자체는 공유 캐시를 가지지 않는다.

실무 해석:
- "React 앱 전체를 더 세밀하게 memoize하는 빌드 도구"로 이해하는 편이 정확하다.
- expensive utility가 여러 컴포넌트에서 반복 호출된다면, compiler만으로는 cross-component 공유 캐시가 생기지 않는다.

- 출처: `.ref/react/learn/react-compiler/introduction.md`

## 2. 전제 조건은 "Rules of React를 지키는 코드"다

- Compiler는 Rules of React를 따르는 코드를 전제로 동작한다.
- 규칙 위반이 명확하면 가능한 한 **빌드를 깨기보다 해당 함수 최적화를 건너뛴다**.
- 실제 문제는 build error보다 runtime issue일 가능성이 높다. 이는 코드가 미묘하게 규칙을 어기고 있는데 compiler가 그 함수를 잘못 compile한 경우에 생긴다.
- 특히 "memoization이 correctness를 보장해 주는 구조"는 위험하다. manual memoization과 compiler의 memoization 경계가 다르면 effect 과다 실행, 무한 루프, 누락된 갱신이 발생할 수 있다.

운영 원칙:
- 앱이 memoization 없이도 먼저 올바르게 동작해야 한다.
- compiler 문제를 의심할 때는 먼저 problematic component에서 manual memoization을 다 빼도 동작이 맞는지 본다.
- bug isolation에는 `"use no memo"`가 임시 escape hatch로 유용하다.

- 출처: `.ref/react/learn/react-compiler/debugging.md`, `.ref/react/learn/react-compiler/introduction.md`, `.ref/react/reference/react-compiler/directives/use-no-memo.md`

## 3. 설치 자체는 단순하지만, plugin 순서와 버전 target이 중요하다

- 기본 설치는 `babel-plugin-react-compiler` devDependency 추가다.
- Babel 파이프라인에서는 compiler plugin이 **가장 먼저 실행**되어야 한다. 원본 소스 형태를 보고 분석해야 하기 때문이다.
- React 19가 기본 target이며 추가 runtime이 필요 없다.
- React 17/18에서는 `react-compiler-runtime`이 필요하고, `target: '17' | '18'`을 명시해야 한다.
- 검증은 두 축으로 한다.
  - React DevTools의 `Memo ✨` badge 확인
  - build output에 compiler runtime import와 memo cache 코드가 생기는지 확인

보조 도구:
- `eslint-plugin-react-hooks`의 `recommended-latest` preset으로 compiler가 최적화할 수 없는 코드를 점진적으로 드러낼 수 있다.

- 출처: `.ref/react/learn/react-compiler/installation.md`, `.ref/react/reference/react-compiler/target.md`

## 4. 기본 모드는 `infer`, 점진 도입은 `annotation`이 핵심이다

`compilationMode`는 어떤 함수를 compile할지 정한다.

| 모드 | 의미 | 언제 쓰나 |
|---|---|---|
| `infer` | PascalCase 컴포넌트, `use*` Hook, JSX/Hook 사용 패턴을 heuristic으로 추론 | 기본값, 일반 앱 |
| `annotation` | `"use memo"`가 붙은 함수만 compile | 점진 도입, 작은 범위 실험 |
| `syntax` | Flow component/hook syntax만 compile | Flow 코드베이스 |
| `all` | 모든 top-level 함수를 compile | 일반적으로 비권장 |

핵심 포인트:
- 대부분의 앱은 `infer`면 충분하다.
- `infer`에서 compile되지 않는다면 먼저 naming convention과 React 형태를 고친다.
- 큰 레거시 코드베이스나 보수적 rollout에는 `annotation` + `"use memo"`가 가장 통제력이 높다.
- `all`은 React가 아닌 util 함수까지 건드릴 수 있어 실익보다 비용이 커질 수 있다.

- 출처: `.ref/react/reference/react-compiler/compilationMode.md`, `.ref/react/reference/react-compiler/directives/use-memo.md`

## 5. 디렉티브는 escape hatch이지 기본 전략이 아니다

### `"use memo"`
- 해당 함수의 compile을 명시적으로 요청한다.
- `annotation` 모드에서는 opt-in 수단이라 사실상 필수다.
- `infer` 모드에서는 heuristic override 용도로만 제한적으로 쓴다.
- 컴포넌트/Hook이 infer 모드에서 안 잡히면, 보통 directive보다 **이름과 구조를 React 관례에 맞추는 쪽**이 우선이다.

### `"use no memo"`
- 해당 함수의 compile을 막는다.
- 디버깅, 서드파티 호환성 문제, 잠정 우회에 쓰는 **임시 escape hatch**다.
- function-level, module-level 모두 가능하지만 반드시 함수/파일 최상단에 있어야 한다.
- alias `"use no forget"`도 존재하지만 문서상 기본 표기는 `"use no memo"`다.

실무 원칙:
- directive는 project-level configuration보다 뒤에 오는 미세 조정 장치다.
- `"use no memo"`를 넣을 때는 제거 조건이나 이슈 번호를 함께 남기는 편이 좋다.

- 출처: `.ref/react/reference/react-compiler/directives.md`, `.ref/react/reference/react-compiler/directives/use-memo.md`, `.ref/react/reference/react-compiler/directives/use-no-memo.md`

## 6. 운영에 중요한 설정은 `target`, `gating`, `panicThreshold`, `logger`다

| 설정 | 역할 | 실무 해석 |
|---|---|---|
| `target` | React 17/18/19 호환 코드 생성 | React major와 맞춰야 하며, 17/18은 runtime dependency 필요 |
| `gating` | compile된 버전과 원본 버전 사이를 runtime feature flag로 선택 | A/B 테스트와 점진 rollout에 적합하지만 번들 크기 증가 |
| `panicThreshold` | compile 문제 발생 시 build fail 여부 제어 | production은 `none` 권장 |
| `logger` | compile success/error/skip 이벤트 수집 | rollout 관측성과 skip 원인 추적에 유용 |

세부 판단:
- `gating`은 module load 시점에 한 번 평가되므로, 브라우저 세션 중간에 동적으로 컴포넌트별 전환되는 방식이 아니다.
- `panicThreshold: 'none'`이면 문제 함수는 건너뛰고 나머지 빌드는 계속된다. production 배포 안정성 관점에서 기본값이 합리적이다.
- `logger`는 large codebase에서 log volume이 커질 수 있으므로 success/error/skip만 선별하는 식으로 써야 한다.

- 출처: `.ref/react/reference/react-compiler/configuration.md`, `.ref/react/reference/react-compiler/target.md`, `.ref/react/reference/react-compiler/gating.md`, `.ref/react/reference/react-compiler/panicThreshold.md`, `.ref/react/reference/react-compiler/logger.md`

## 7. 점진 도입 전략은 세 갈래다

### 1) 디렉터리 단위 rollout
- Babel `overrides`로 특정 폴더만 compiler 적용
- feature 단위, modern code 단위로 coverage를 넓히기 좋다

### 2) `annotation` + `"use memo"`
- 가장 보수적이고 통제력이 높다
- leaf component부터 opt-in 하며 행동 검증 가능

### 3) `gating`
- feature flag로 compiled/original을 나눠 실제 사용자군에서 비교
- 성능 개선과 회귀 여부를 A/B 테스트하기 좋다

권장 순서:
1. 특정 디렉터리 또는 `annotation`으로 작은 범위 시작
2. ESLint와 DevTools로 최적화 가능 범위 파악
3. 문제가 있으면 `"use no memo"`로 격리
4. 안정화 후 `infer` 또는 wider override로 확장

- 출처: `.ref/react/learn/react-compiler/incremental-adoption.md`, `.ref/react/reference/react-compiler/compilationMode.md`

## 8. 라이브러리는 "사전 compile + 최소 target" 관점으로 봐야 한다

- 앱이 아니라 라이브러리라면, 사용자 쪽에서 compiler를 쓰지 않아도 최적화된 결과를 받게 하려면 **publish 전에 라이브러리를 compile**할 수 있다.
- React 17/18까지 지원하는 라이브러리는 `react-compiler-runtime`을 `dependencies`에 두고, `target`을 최소 지원 React major로 맞추는 편이 안전하다.
- 테스트는 compiled build와 non-compiled build를 모두 돌려야 한다.

핵심 차이:
- 앱은 "내 빌드 파이프라인에서 compiler 켠다"가 중심
- 라이브러리는 "배포물 자체를 compile해 사용자 설정 부담을 줄인다"가 중심

- 출처: `.ref/react/reference/react-compiler/compiling-libraries.md`, `.ref/react/reference/react-compiler/target.md`

## 9. 실무 체크리스트

- React 19면 기본 설정부터 시작하고, 17/18이면 runtime + `target`부터 맞춘다.
- plugin 순서를 가장 먼저 확인한다.
- production은 `panicThreshold: 'none'`을 유지한다.
- DevTools `Memo ✨` badge와 logger로 "정말 compile되고 있는지" 먼저 본다.
- 문제가 생기면 `"use no memo"`로 격리하고, Rules of React 위반 여부를 먼저 의심한다.
- manual memoization은 급하게 지우지 않는다. 새 코드는 compiler 우선, 기존 코드는 검증 후 정리한다.

- 출처: `.ref/react/learn/react-compiler/installation.md`, `.ref/react/learn/react-compiler/debugging.md`, `.ref/react/learn/react-compiler/introduction.md`
