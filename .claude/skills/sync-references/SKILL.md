---
name: sync-references
description: "research/ analytics.md 변경 사항을 스킬 reference 파일에 동기화한다. research가 업데이트되었을 때, 새 research 주제가 추가되었을 때, reference가 최신인지 확인하고 싶을 때 사용한다. 'reference 동기화', 'research 반영', '패턴 업데이트', 'sync' 등 research→reference 동기화가 목적인 요청에 사용한다."
disable-model-invocation: true
allowed-tools: Read, Glob, Grep, Edit, Write, Bash
---

# Sync References — research → skill reference 동기화

research/에 축적된 패턴이 변경되면, 이를 사용하는 스킬의 reference 파일을 갱신해야 한다. 이 스킬은 변경을 감지하고, 형식에 맞게 변환하여, 사용자 승인 후 반영한다.

reference는 research의 압축본이다. research가 원본이고 reference는 파생물이므로, 항상 research → reference 방향으로 동기화한다.

## Usage

```
/sync-references              ← 전체 스캔 (매핑의 모든 주제)
/sync-references react        ← 특정 주제만
/sync-references --dry-run    ← 변경 감지만, 반영하지 않음
```

## Workflow

### 1. 매핑 로드

`references/mapping.md`를 읽어 research 소스와 skill reference의 대응 관계를 확인한다.

인자로 주제가 지정되면 해당 주제의 매핑만 필터링한다. 지정되지 않으면 전체 매핑을 대상으로 한다.

### 2. 변경 감지

각 매핑 쌍에 대해:

1. research 소스 디렉토리(`research/{topic}/`)의 모든 하위 analytics.md를 읽는다
   - glob: `research/{topic}/*/analytics.md`
   - 하위 주제가 여러 개면 전부 읽어 하나의 패턴 집합으로 합친다
2. 대응하는 skill reference 파일을 읽는다
3. 다음을 식별한다:
   - **추가**: research에 있지만 reference에 없는 패턴
   - **삭제**: reference에 있지만 research에서 제거된 패턴
   - **변경**: research에서 내용이 수정된 패턴

패턴 단위는 reference 형식에 따라 다르다:
- DO/DON'T 형식: 각 DO/DON'T 항목이 하나의 패턴
- 체크리스트 형식: 각 점검 항목이 하나의 패턴
- 기타 형식: 각 섹션 내 핵심 포인트가 하나의 패턴

### 3. diff 리포트

주제별로 변경 사항을 정리하여 보고한다:

```
## 변경 감지 결과

### react (2개 스킬에 영향)

#### research/react/*/analytics.md 변경점
- [추가] useOptimistic 단독 사용 패턴 (Hooks 규칙 섹션)
- [변경] Effect 판단 기준 문구 수정
- [삭제] (없음)

#### 반영 대상
- code-write/references/react.md — DO 1건 추가, DON'T 변경 없음
- code-review/references/react.md — 점검 항목 1건 추가

### typescript (변경 없음) ✓
```

`--dry-run`이면 여기서 종료한다.

### 4. 사용자 승인

변경이 있으면 사용자에게 반영 여부를 묻는다. 주제별로 선택적 승인이 가능하다.

### 5. 반영

승인된 변경만 reference 파일에 적용한다.

반영 원칙:
- reference의 기존 형식과 구조를 유지한다
- 새 패턴은 해당 섹션의 맥락에 맞는 위치에 삽입한다
- 삭제된 패턴은 reference에서도 제거한다
- 변경된 패턴은 reference 형식에 맞게 재작성한다

각 스킬의 reference 형식은 `references/mapping.md`에 정의되어 있다. 형식을 변환할 때:
- **DO/DON'T** (code-write): research의 규칙/권장 사항을 DO/DON'T 명령형으로 압축
- **체크리스트** (code-review): research의 규칙을 점검 가능한 항목으로 변환
- **기타**: 해당 reference의 기존 패턴을 모방하여 동일한 톤과 구조로 작성

### 6. 결과 보고

```
## 동기화 완료

### 반영된 변경
- code-write/references/react.md (+1 DO, 변경 0, 삭제 0)
- code-review/references/react.md (+1 항목, 변경 0, 삭제 0)

### 건너뛴 주제
- typescript (변경 없음)

### 매핑에 없는 research 주제
- codex (매핑 추가 필요 시 references/mapping.md 수정)
```

## 새 research 주제가 추가된 경우

매핑에 없는 research 주제가 발견되면 사용자에게 알린다:

1. 어떤 스킬에 reference를 추가할지 질문
2. 어떤 형식(DO/DON'T, 체크리스트, 기타)으로 변환할지 질문
3. `references/mapping.md`에 매핑 추가
4. reference 파일 신규 생성
5. 해당 스킬의 SKILL.md reference 라우팅 테이블에 행 추가

## Notes

- research 문서를 수정하지 않는다 (읽기 전용)
- reference의 debug-mode.md 같은 스킬 고유 reference는 동기화 대상이 아니다 (매핑에 없음)
- 매핑 자체가 잘못되었으면 `references/mapping.md`를 직접 수정한다
