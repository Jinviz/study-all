# Demystifying Evals For AI Agents

## Source

- 문서: `Demystifying evals for AI agents`
- 게시일: `2026-01-09`
- 작성자: `Mikaela Grace, Jeremy Hadfield, Rodrigo Olivares, Jiri De Jonghe`
- URL: `https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents`

## 한줄 요약

좋은 에이전트 eval은 문제셋, 안정적인 환경, 명확한 grader, 운영 데이터, 인간 검토를 함께 설계할 때 비로소 신뢰할 수 있습니다.

## 핵심 포인트

### 1. manual QA와 실제 버그부터 eval로 옮긴다

가장 먼저 자동화할 대상은 이미 사람이 수동으로 확인하는 체크와 실제 사용자 실패 사례입니다. 그래야 eval이 현실 문제를 반영합니다.

### 2. 과제는 모호하면 안 된다

grader가 기대하는 성공 조건은 과제 설명만으로 충분히 유도되어야 합니다. 파일 경로 같은 숨은 가정이 있으면 모델 성능이 아니라 eval 품질이 나빠집니다.

### 3. 문제셋은 난이도와 대표성이 균형 잡혀야 한다

너무 쉬우면 차이를 못 보고, 너무 특이하면 일반성을 잃습니다. 실제 사용 패턴과 난이도 분포를 반영해야 신호가 좋아집니다.

### 4. eval harness는 안정적이고 격리된 환경을 제공해야 한다

각 trial은 깨끗한 환경에서 실행되어야 하며, 캐시나 남은 파일 같은 공유 상태가 결과를 오염시키면 안 됩니다.

### 5. grader는 결정적 검사, LLM 검사, 인간 검토를 섞어야 한다

한 종류만으로는 구멍이 생깁니다. 글은 Swiss Cheese Model에 비유하며 자동 eval, production monitoring, 주기적 human review를 조합하라고 권합니다.

## 로컬 적용 포인트

- 현재 수동 릴리스 체크리스트와 실제 장애 사례를 eval 케이스의 출발점으로 삼습니다.
- task 설명, fixture, grader 가정을 한 세트로 검토합니다.
- eval 결과 숫자만 보지 말고 transcript를 읽어 실패 모드를 파악합니다.
