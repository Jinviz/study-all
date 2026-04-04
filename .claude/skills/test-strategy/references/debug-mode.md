# Debug Mode Reference

`--debug` 인자 또는 요청에 "디버그 모드"가 포함되면 활성화된다.
적용하는 reference 패턴을 테스트 코드 위 추적 주석으로 남기고, 검증·점검 후 주석을 삭제하여 깨끗한 코드를 제출한다.

## 추적 주석 형식

### 기본 형식

```
// @pattern [reference 파일]: [적용한 패턴 1줄 요약]
```

### 파일 타입별 문법

| 파일 타입 | 주석 형식 |
|-----------|----------|
| `.test.ts`, `.test.tsx`, `.spec.ts` | `// @pattern ...` |
| `.test.js`, `.test.jsx`, `.spec.js` | `// @pattern ...` |
| `playwright.config.ts` 등 설정 파일 | `// @pattern ...` |

### 출처 표기

| 출처 | 표기 |
|------|------|
| reference 파일 | `// @pattern strategy.md: unit 레벨에서 순수 로직 검증` |
| reference 밖 (일반 지식) | `// @pattern [일반 지식]: axe-core로 접근성 자동 검증` |

## 예시

```typescript
// @pattern strategy.md: 관찰 가능한 사용자 행동을 테스트
// @pattern vitest.md: getByRole 시맨틱 셀렉터 우선
it('submits the form when user clicks submit button', async () => {
  render(<ContactForm />);

  // @pattern vitest.md: userEvent로 실제 사용자 상호작용 시뮬레이션
  await userEvent.type(screen.getByRole('textbox', { name: /email/i }), 'test@example.com');
  await userEvent.click(screen.getByRole('button', { name: /submit/i }));

  // @pattern vitest.md: 좁은 assertion — 하나의 불변식에 집중
  expect(screen.getByText(/success/i)).toBeInTheDocument();
});

// @pattern strategy.md: MSW를 HTTP 경계에서 mock (3순위)
// @pattern vitest.md: baseline 핸들러 + per-test override 패턴
const server = setupServer(...handlers);

// @pattern [일반 지식]: axe-core로 접근성 자동 검증
it('has no accessibility violations', async () => {
  const { container } = render(<ContactForm />);
  expect(await axe(container)).toHaveNoViolations();
});
```

## 주석 밀도

- 의도적 패턴 적용마다 남긴다 — "왜 이 테스트 구조/셀렉터/mock 방식을 선택했는가"의 근거가 되는 지점
- 자명한 코드(import문, describe 블록 선언 등)에는 남기지 않는다
- 하나의 패턴이 연속된 여러 줄에 걸치면 블록 시작점에 한 번만 남긴다

## 워크플로우 내 역할

### 테스트 작성 (step 4)

테스트를 작성하면서 동시에 추적 주석을 남긴다. 주석이 있으면 검증·점검 단계에서 어떤 패턴이 어디에 적용됐는지 즉시 확인할 수 있다.

### 패턴 점검 (step 6)

`// @pattern` 주석이 인라인에 남아 있으므로, 주석과 대조하며 점검한다:
- 주석에 적힌 패턴이 실제로 올바르게 적용됐는가
- 주석이 빠진 곳에 미적용 패턴이 있지 않은가
- DON'T 위반이 없는가 (예: 구현 세부사항 테스트, sleep 사용, vi.mock 남용)

### 마무리 정리 (step 7)

검증과 패턴 점검이 모두 통과한 후:

1. 작성한 테스트 코드에서 `// @pattern` 주석을 모두 삭제한다
2. 삭제로 인한 빈 줄이 연속되면 하나로 합친다
3. 최종 코드가 주석 없이 깨끗한 상태인지 확인한다

추적 주석은 작성·검증 과정에서만 쓰이며, 최종 코드에는 남기지 않는다.
