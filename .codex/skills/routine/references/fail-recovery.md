# FAIL 세션 복원 절차

Phase 0에서 `state.md`에 `nextSeed`와 `failSessionArchive`가 있으면 이전 FAIL 세션을 이어간다.

## 복원 절차

1. `failSessionArchive` 경로의 아카이브 JSONL 파일을 Read
2. 아카이브 entries에서 이전 세션의 전체 Q&A 맥락 복원
3. `previousApproach`와 `suggestedApproach`를 확인
4. 사용자에게 보고:
   ```
   이전 FAIL 세션 복원:
   - 주제: {topic}
   - Q&A {N}회 학습 내용 로드 완료
   - gap: {nextSeed}
   - 이전 접근: {previousApproach}
   - 제안 접근: {suggestedApproach}
   이번에는 "{suggestedApproach}" 방향으로 진행합니다.
   ```
5. 이전 세션의 Q&A 내용을 컨텍스트로 유지한 채, suggestedApproach 방향으로 Phase 1 진입
6. PASS 시: `state.md`에서 `nextSeed`, `failSessionArchive`, `previousApproach`, `suggestedApproach` 제거

## 접근 방식 카테고리

FAIL seed 감지 시, 이전과 다른 접근 방식을 제안한다:

1. 작동 원리 중심 (how it works)
2. 실패 케이스 중심 (when it breaks)
3. 비교 중심 (vs alternatives)
4. 구현 중심 (build it yourself)
5. 사용 패턴 중심 (practical usage)
