---
name: sample-kickoff
description: Creates initial sample atom or case contracts from selected research docs. Use when starting a new sample experiment or when the user asks to scaffold a sample kickoff from research.
allowed-tools: Read, Glob, Grep, Write, Edit
---

# Sample Kickoff

## When To Use

- 새 `sample atom/case`를 시작할 때
- research를 기반으로 계약서와 eval 세트를 함께 열고 싶을 때

## When Not To Use

- research 요약이나 설명만 필요할 때
- 기존 sample 구현만 수정할 때

## Inputs

- sample 종류
- sample 이름
- source research 경로
- 핵심 질문 1개

## Workflow

1. `sample` 규칙과 입력 research를 읽는다.
2. 질문이 1개인지 확인하고 `README.md` 계약서를 쓴다.
3. `workflow.md`와 `evals/*.md`를 먼저 만든다.
4. 필요 시 runtime별 local adapter 초안을 만든다.

## Verification

- `README`, `workflow`, `evals`, `findings`가 모두 있는지 확인한다.
- baseline과 3개 eval 시나리오가 있는지 확인한다.
- description과 호출 경계가 workflow와 충돌하지 않는지 확인한다.

## Notes

- `description`은 trigger 경계를 설명해야 한다.
- 본문이 길어지면 `references/` 또는 `scripts/`로 분리한다.
