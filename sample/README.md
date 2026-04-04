# sample

`sample/`은 `research/`를 실제 구현과 tool workflow에 적용해 검증하는 영역이다.

## 운영 모델

- 분류 기준은 `atoms/`, `cases/`다.
- 구현 축과 skill 축은 같은 샘플 내부에서 함께 다룬다.
- `atom`은 메커니즘 검증 벤치다.
- `case`는 실전형 vertical slice 앱 벤치다.
- skill 초안은 `atom`에서 빠르게 검증할 수 있지만, 승격 판단은 `case`를 더 신뢰한다.

## 디렉터리 구조

```text
sample/
  AGENTS.md
  README.md
  atoms/
  cases/
  templates/
```

실행 가능한 skill 실험물은 각 샘플 내부의 `.agents/skills/` 또는 `.claude/skills/`에 둔다.

## 기본 흐름

1. 기준이 되는 `research/...` 주제를 고른다.
2. 지금 필요한 검증이 메커니즘 분리인지, 작은 앱 통합 검증인지 판단한다.
3. `atom` 또는 `case`를 만들고 `README.md`에 질문과 범위를 적는다.
4. 구현 축과 skill 축을 필요한 만큼 진행한다.
5. `findings.md`에 verdict와 research 환류를 남긴다.
6. 결과를 `promote`, `iterate`, `park` 중 하나로 분류한다.
