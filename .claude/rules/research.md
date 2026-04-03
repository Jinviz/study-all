---
paths:
  - "research/**"
---

# Research 규칙

## 파일 구조

각 주제: `research/{도구}/{하위주제}/`
- `links.md` — 수집 단계에서만 존재 (발췌 완료 시 삭제)
- `analytics.md` — 개념, 분류, 규칙, 파라미터 등 핵심 포인트
- `example.md` — 코드 예제, 설정 예제, 입출력 쌍

## 수집 단계 (links.md)

- 각 항목: `- {URL} — {한 줄 설명}` 형식
- URL은 원본 공식 문서 또는 블로그 우선
- 같은 주제의 링크를 한 파일에 모은다

## 발췌 단계 (analytics.md + example.md)

### analytics.md
- 각 포인트에 원본 링크 포함
- 분류/계층 구조로 정리 (조밀한 단락 금지)
- 포인트 간 중복 없이 원자적으로 작성

### example.md
- 각 예제에 원본 링크 포함
- 코드 블록 + 간단한 설명 (1~2줄)
- 예제 간 번호로 구분

## 정리 단계

- analytics.md + example.md 작성 완료 후 links.md 삭제

## .ref 기반 리서치

사용자가 ".ref/<주제>를 참고하여" 리서치를 요청하면:
- 수집 단계: WebSearch 대신 `.ref/<주제>/` 내 파일을 Glob/Read로 탐색
- links.md 형식: `- .ref/<주제>/<경로> — {한 줄 설명}`
- analytics.md / example.md의 출처: `- 출처: .ref/<주제>/<경로>` (URL 대신 파일 경로)
- 나머지 워크플로우(발췌→정리)는 동일
