# Debug Mode Reference

`--debug` 인자 또는 요청에 "디버그 모드"가 포함되면 활성화된다.
적용하는 reference 패턴을 코드 위 추적 주석으로 남기고, 검증·점검 후 주석을 삭제하여 깨끗한 코드를 제출한다.

## 추적 주석 형식

### 기본 형식

```
// @pattern [reference 파일]: [적용한 패턴 1줄 요약]
```

### 파일 타입별 문법

| 파일 타입 | 주석 형식 |
|-----------|----------|
| `.ts`, `.tsx`, `.js`, `.jsx` | `// @pattern ...` |
| JSX 템플릿 내부 | `{/* @pattern ... */}` |
| `.css`, `.scss` | `/* @pattern ... */` |
| `.html` | `<!-- @pattern ... -->` |

### 출처 표기

| 출처 | 표기 |
|------|------|
| reference 파일 | `// @pattern react.md: 서버/클라이언트 컴포넌트 경계 분리` |
| reference 밖 (일반 지식) | `// @pattern [일반 지식]: CSS Grid로 반응형 레이아웃` |

## 예시

```typescript
// @pattern react.md: 서버/클라이언트 컴포넌트 경계 분리
'use client';

import { useState } from 'react';

// @pattern typescript.md: discriminated union으로 상태 모델링
type State =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'error'; error: Error };

// @pattern react.md: useActionState + useOptimistic을 form/mutation 기본으로
export function ContactForm() {
  // @pattern react-query.md: useMutation으로 서버 상태 변경
  const mutation = useMutation({ ... });

  return (
    // @pattern [일반 지식]: form noValidate로 브라우저 기본 검증 비활성화
    <form noValidate onSubmit={handleSubmit}>
      {/* @pattern react.md: ref는 prop으로 직접 전달 (React 19+) */}
      <input ref={inputRef} />
    </form>
  );
}
```

## 주석 밀도

- 의도적 패턴 적용마다 남긴다 — "왜 이렇게 썼는가"의 근거가 되는 지점
- 자명한 코드(import문, 변수 선언 등)에는 남기지 않는다
- 하나의 패턴이 연속된 여러 줄에 걸치면 블록 시작점에 한 번만 남긴다

## 워크플로우 내 역할

### 코드 작성 (step 3)

코드를 작성하면서 동시에 추적 주석을 남긴다. 주석이 있으면 검증·점검 단계에서 어떤 패턴이 어디에 적용됐는지 즉시 확인할 수 있다.

### 패턴 점검 (step 5)

`// @pattern` 주석이 인라인에 남아 있으므로, 주석과 대조하며 점검한다:
- 주석에 적힌 패턴이 실제로 올바르게 적용됐는가
- 주석이 빠진 곳에 미적용 패턴이 있지 않은가
- DON'T 위반이 없는가

### 마무리 정리 (step 6)

검증과 패턴 점검이 모두 통과한 후:

1. 작성한 코드에서 `// @pattern` (및 파일 타입별 변형) 주석을 모두 삭제한다
2. 삭제로 인한 빈 줄이 연속되면 하나로 합친다
3. 최종 코드가 주석 없이 깨끗한 상태인지 확인한다

추적 주석은 작성·검증 과정에서만 쓰이며, 최종 코드에는 남기지 않는다.
