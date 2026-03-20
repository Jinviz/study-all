# Docs Rules

## 기록 파일

- 스킬 모드: `study/{skill}/{Topic-Name}.md`, `study/{skill}/{Topic-Name}-meta.md`
- 프로젝트 모드: `{project}/.study/` 하위 동일 규칙
- 프로젝트 분석 모드: `{project}/.study/plan.md` + `{project}/.study/{Area-Name}.md`
- 루틴 모드: `study/.routine/state.md`, `study/.routine/history.md`, `study/.routine/forges/{날짜}-{주제}.md`, `study/.routine/transcripts/{날짜}-{주제}.md`, `study/.routine/.session-log.{날짜}-{주제}.jsonl`
- 프로젝트 루틴 모드: `{project}/.study/.routine/state.md`, `{project}/.study/.routine/history.md`, `{project}/.study/.routine/forges/{날짜}-{주제}.md`, `{project}/.study/.routine/transcripts/{날짜}-{주제}.md`, `{project}/.study/.routine/.session-log.{날짜}-{주제}.jsonl`
- 설명 연습 모드: `study/explain/topics/<주제명>/session-state.md`, `study/explain/topics/<주제명>/article.md`, `study/explain/topics/<주제명>/transcript.md`
- Gap 등록: `study/suggest/{날짜}-explain-{주제}.md`
- 레거시 기록(`study/src/**`, `{project}/.study/apply/**`)은 읽기 전용으로만 보존한다.

## 변경 규칙

- 세션 로그 append는 MCP `session.appendLog`를 우선 사용한다.
- 문서 포맷 변경은 명시 요청 없으면 수행하지 않는다.

## 검증 규칙

- 정적 검증: `bash scripts/check-docs.sh`
- 타입/테스트: `pnpm -C mcp typecheck`, `pnpm -C mcp test`
