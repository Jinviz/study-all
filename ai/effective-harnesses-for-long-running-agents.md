# Effective Harnesses For Long Running Agents

## Source

- 문서: `Effective harnesses for long-running agents`
- 게시일: `2025-11-26`
- 작성자: `Justin Young`
- URL: `https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents`

## 한줄 요약

여러 컨텍스트 윈도우에 걸쳐 일하는 에이전트는 한 번에 다 잘하게 만들려 하지 말고, 초기 환경을 준비하는 initializer와 점진적 작업을 수행하는 coding agent로 분리하는 편이 안정적입니다.

## 핵심 포인트

### 1. long-running agent의 핵심 문제는 세션 간 기억 단절이다

새 세션은 이전 세션을 기억하지 못하므로, 작업 지속성은 모델 내부 기억이 아니라 외부 아티팩트로 해결해야 합니다.

### 2. initializer agent와 coding agent를 분리한다

첫 세션에서는 환경, feature list, 기본 스크립트, 진행 파일을 준비하고, 이후 세션은 이 산출물을 읽고 한 단계씩 진도를 나가게 하는 구조가 소개됩니다.

### 3. feature list는 조기 승리 선언을 막는다

구조화된 feature list가 있으면 에이전트가 "다 끝났다"고 너무 일찍 판단하는 문제를 줄일 수 있습니다.

### 4. progress notes와 git log가 세션 브리지 역할을 한다

새 세션은 먼저 progress notes, commit log, 기본 테스트를 읽고 현재 상태를 파악해야 합니다.

### 5. `init.sh` 같은 시작 스크립트가 토큰과 실수를 줄인다

앱 실행법을 매번 추론하게 두지 말고, 시작 스크립트를 표준화해 세션마다 같은 방식으로 부팅/검증하게 해야 합니다.

### 6. clean state를 종료 조건으로 둔다

매 세션이 끝날 때 환경이 merge 가능한 상태에 가깝게 유지되어야 다음 세션 비용이 커지지 않습니다.

## 로컬 적용 포인트

- 긴 작업은 최초 세션과 반복 세션의 역할을 분리해 프롬프트/산출물을 다르게 설계합니다.
- feature list, progress note, init script를 기본 산출물로 취급합니다.
- 세션 종료 조건에 "동작함"뿐 아니라 "깨끗한 상태로 남김"을 포함합니다.
