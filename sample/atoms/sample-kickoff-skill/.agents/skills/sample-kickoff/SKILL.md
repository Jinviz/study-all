---
name: sample-kickoff
description: research 문서를 입력으로 받아 새 sample atom/case 계약서와 kickoff 파일 세트를 연다. 사용자가 "sample 시작", "atom 계약서 만들어줘", "case 스캐폴드 열어줘"처럼 새 sample 실험을 시작하려 할 때 사용한다. 일반 설명이나 기존 sample의 세부 수정만 필요할 때는 사용하지 않는다.
---

# Sample Kickoff

## Goal

선택한 `research/...` 문서를 바탕으로 새 `sample`의 `README`, `workflow`, `evals`, `findings` 초안을 일관되게 만든다.

## When To Use

- 새 `sample atom/case`를 시작할 때
- research 기반으로 sample 계약서를 빠르게 열고 싶을 때
- `sample` 구조와 eval 세트를 함께 스캐폴드해야 할 때

## When Not To Use

- research 문서를 설명하거나 비교만 할 때
- 기존 sample의 구현 세부만 수정할 때
- plugin 패키징이나 automation 설정이 목적일 때

## Inputs

- sample 종류 (`atom` 또는 `case`)
- sample 이름
- source research 경로
- 핵심 질문 1개

## Steps

1. `sample/AGENTS.md`와 가장 가까운 `sample/**/AGENTS.md`를 읽는다.
2. 입력 research를 읽고 primary/supporting/verification source를 정한다.
3. 질문이 1개인지 확인한 뒤 `README.md` 계약서를 쓴다.
4. 같은 질문 기준으로 `workflow.md`를 정리한다.
5. runtime별 `evals/*.md`에 baseline 포함 최소 3개 시나리오를 먼저 쓴다.
6. 필요하면 local skill adapter 초안을 `.agents/skills/`와 `.claude/skills/` 경로에 만든다.

## Verification

- `README`, `workflow`, `evals`, `findings`가 모두 존재하는지 확인한다.
- eval에 explicit, correct trigger, boundary/non-trigger가 모두 있는지 확인한다.
- description이 "무엇을 하는지"와 "언제 쓰는지"를 함께 말하는지 확인한다.

## Notes

- instructions-first로 시작한다.
- `scripts/`와 `references/`는 필요가 입증될 때만 추가한다.
- trigger 품질은 `description`이 결정한다.
