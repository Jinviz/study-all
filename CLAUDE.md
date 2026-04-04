# study-all

개인 학습 저장소. 리서치·스터디·실습 결과물을 체계적으로 축적한다.

## 디렉토리 구조

- `research/` — 주제별 정보 수집 및 문서화 (수집→발췌→정리)
- `study/` — socratic 스킬이 관리하는 학습 기록
- `sample/` — atom/case 기반 구현 검증과 skill 실험
- `.ref/` — 공식문서 원본 (gitignore, 읽기 전용)

## 규칙

- research 문서를 수정하지 않는다 (명시적 요청 없으면)
- .ref/ 파일은 읽기 전용
- study/ 는 socratic 스킬 워크플로우를 따른다
- sample/ 는 sample/AGENTS.md 와 `.claude/rules/sample*.md` 워크플로우를 따른다
- 같은 실수 2회 반복 시, 적용 범위에 맞는 문서(전역→CLAUDE.md, 디렉토리→rules/, 스킬→SKILL.md)에 행동형·검증 가능한 규칙으로 추가한다
