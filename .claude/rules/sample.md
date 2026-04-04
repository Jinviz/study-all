---
paths:
  - "sample/**"
---

# Sample 규칙

- `sample/`은 `research/`를 구현 검증과 skill 실험으로 되돌려 검증하는 공간이다.
- 분류 기준은 `atoms/`, `cases/`다. `projects/`와 `skills/`로 top-level 분리하지 않는다.
- 각 샘플은 핵심 질문 1개만 가진다. 질문이 둘로 갈라지면 샘플을 분리한다.
- `README.md`는 실험 전 계약서, `findings.md`는 실험 후 verdict 문서다.
- `workflow.md`를 먼저 만들고, Codex/Claude Code skill은 그 workflow의 adapter로 다룬다.
- 실행 가능한 Codex draft skill은 샘플 내부 `.agents/skills/<skill-name>/`에 둔다.
- 실행 가능한 Claude Code draft skill은 샘플 내부 `.claude/skills/<skill-name>/`에 둔다.
- runtime별 `evals/*.md`에 최소 3개 시나리오와 baseline을 먼저 적는다.
- `scripts/`와 `references/`는 instructions-only로 부족할 때만 추가한다.
