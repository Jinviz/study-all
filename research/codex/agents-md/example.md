```md
sources:
  - https://developers.openai.com/codex/guides/agents-md/
  - https://developers.openai.com/codex/learn/best-practices/#make-guidance-reusable-with-agentsmd
  - https://developers.openai.com/codex/concepts/customization/#agents-guidance
  - https://developers.openai.com/codex/integrations/github/#customize-what-codex-reviews
  - https://openai.com/index/harness-engineering/
date: 2026-04-03
note: 아래 예시는 OpenAI 공식 문서와 엔지니어링 글을 바탕으로 재구성한 예시이며, 그대로 복붙하기보다 repo에 맞게 수정하는 것이 전제입니다.
```

## 예시 1. 작은 repo용 기본 `AGENTS.md`

공식 문서가 권장하는 최소 구성을 기준으로 재구성한 예시입니다. 핵심은 "repo 구조", "검증 명령", "금지 규칙", "done 조건"을 짧게 적는 것입니다.

```md
# AGENTS.md

## Project map

- App code lives in `src/`
- Tests live in `tests/`
- Docs live in `docs/`

## Workflow

- Install dependencies with `pnpm install`
- Run the app with `pnpm dev`
- Before handoff, run `pnpm lint` and `pnpm test`

## Conventions

- Keep route handlers thin; move business logic into `src/services/`
- Update `docs/` when public behavior changes
- Ask before adding new production dependencies

## Definition of done

- Changed behavior is covered by tests
- Lint and tests pass
- Final response includes what changed and how it was verified
```

왜 이 정도가 적당한가:
- 공식 문서는 좋은 `AGENTS.md`가 repo layout, run/build/test/lint, conventions, constraints, done 조건을 담아야 한다고 설명합니다.
- 동시에 너무 길어지면 컨텍스트만 차지하므로, 추상적인 문화 문구보다 실행 가능한 규칙 위주가 유리합니다.

## 예시 2. 루트 규칙 + 하위 디렉터리 override

Codex는 현재 작업 디렉터리에 가까운 규칙을 우선합니다. 따라서 repo 전체 규칙과 특정 하위 시스템 규칙을 분리할 수 있습니다.

루트 `AGENTS.md`:

```md
# AGENTS.md

## Repository expectations

- Run `pnpm lint` before opening a PR
- Run `pnpm test` for any behavior change
- Document user-visible changes in `docs/`
```

`services/payments/AGENTS.override.md`:

```md
# services/payments/AGENTS.override.md

## Payments rules

- Use `make test-payments` instead of the global test command
- Treat rounding and currency formatting regressions as release blockers
- Never change payment provider credentials without explicit confirmation
```

이 패턴이 useful한 이유:
- 루트에는 팀 공통 규칙만 남길 수 있습니다.
- 하위 디렉터리에는 해당 도메인에서만 중요한 검증/보안 규칙을 둘 수 있습니다.
- 공식 문서 기준으로 override 파일이 있으면 같은 디렉터리의 일반 `AGENTS.md`보다 우선합니다.

## 예시 3. GitHub 리뷰용 `Review guidelines`

OpenAI 공식 GitHub 연동 문서는 PR 리뷰에도 `AGENTS.md`를 쓰라고 권장합니다. 이 섹션은 "구현 규칙"보다 "리뷰 시 무엇을 중점적으로 볼지"를 적는 쪽이 좋습니다.

```md
## Review guidelines

- Flag any route missing authentication middleware
- Treat PII logging as P1
- Treat silent fallback behavior in billing flows as P1
- Ignore cosmetic wording issues unless they affect user trust or compliance
```

이 예시는 이런 상황에 적합합니다:
- Codex에게 리뷰 기준의 severity를 명확히 주고 싶을 때
- 문서 typo보다 보안/결제 문제를 훨씬 더 강하게 잡고 싶을 때
- changed file 위치에 따라 하위 디렉터리별 리뷰 기준을 다르게 주고 싶을 때

## 예시 4. 큰 repo에서의 "목차형" `AGENTS.md`

OpenAI 엔지니어링 글은 큰 repo에서 `AGENTS.md`를 거대한 규칙집으로 만들지 말고, 더 깊은 문서 체계로 안내하는 "map"처럼 쓰는 방식을 권장합니다. 아래는 그 스타일을 반영한 재구성 예시입니다.

```md
# AGENTS.md

## Start here

- Read `docs/index.md` for the repository map
- Read `docs/architecture/index.md` before changing boundaries between domains
- Read `docs/testing.md` for verification commands
- Read `docs/review.md` before performing review tasks

## Working rules

- Prefer changing one domain at a time
- If the same review feedback appears twice, promote it into docs or tooling
- When behavior changes, update the nearest source-of-truth document

## Definition of done

- Code change is verified with the commands in `docs/testing.md`
- Relevant docs are updated
- If a plan changed, update the active exec plan in `docs/exec-plans/`
```

이 패턴의 장점:
- `AGENTS.md`는 짧게 유지됩니다.
- 더 자세한 규칙은 `docs/` 아래에서 버전 관리됩니다.
- Codex가 "무엇을 읽어야 하는지"를 빠르게 찾을 수 있습니다.

## 예시 5. 개인 `~/.codex/AGENTS.md`

전역 파일은 팀 규칙보다 개인 작업 습관을 담는 편이 더 자연스럽습니다.

```md
# ~/.codex/AGENTS.md

## Personal defaults

- Be concise in status updates
- Prefer `rg` for search
- Run the smallest relevant test first, then broader checks
- Ask before adding dependencies
- When unsure about repo-specific behavior, look for local docs before guessing
```

이 파일은 이런 용도에 맞습니다:
- 말투, 요약 스타일, 기본 검증 습관
- 여러 repo를 옮겨 다녀도 유지하고 싶은 개인 작업 규칙
- 특정 repo에 넣기에는 너무 개인적인 선호

## 짧은 결론

- 작은 repo에서는 "실행 명령 + 규칙 + done 조건"만 있는 짧은 `AGENTS.md`가 가장 실용적입니다.
- 큰 repo에서는 `AGENTS.md`를 짧은 목차로 두고, 자세한 지식은 `docs/`로 보내는 방식이 더 잘 유지됩니다.
- 리뷰 자동화까지 고려하면 `Review guidelines`를 따로 두는 것이 효과적입니다.
