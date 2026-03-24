# Harness Design For Long-Running Application Development

## Source

- 문서: `Harness design for long-running application development`
- 게시일: `2026-03-24`
- 작성자: `Prithvi Rajasekaran`
- URL: `https://www.anthropic.com/engineering/harness-design-long-running-apps`

## 한줄 요약

긴 자율 코딩과 프론트엔드 디자인 품질을 끌어올리려면, 작업 생성과 평가를 분리한 `planner`-`generator`-`evaluator` 하네스와 명시적 평가 기준, 그리고 모델 세대에 맞춘 지속적인 단순화가 필요합니다.

## 핵심 포인트

### 1. 긴 작업은 컨텍스트 피로와 자기평가 관대함이 핵심 실패 원인이다

단일 에이전트는 컨텍스트가 길어질수록 coherence를 잃거나, 아직 할 일이 남았는데도 조기 종료하려는 경향을 보일 수 있습니다. 또 자기 작업을 스스로 평가할 때는 지나치게 후하게 점수 주는 문제가 반복됩니다.

### 2. 주관적 품질도 grading criteria로 바꾸면 반복 개선이 가능하다

디자인처럼 정답이 모호한 작업도 `design quality`, `originality`, `craft`, `functionality` 같은 기준으로 외부화하면 평가 가능한 과제로 바뀝니다. 특히 generic한 "AI slop"을 감점 규칙으로 명시한 점이 중요합니다.

### 3. 생성기와 평가기를 분리해야 피드백 루프가 살아난다

generator가 결과물을 만들고 evaluator가 별도 시각으로 비판하면, 모델이 스스로를 관대하게 통과시키는 문제를 줄일 수 있습니다. 평가 프롬프트는 few-shot 예시와 세부 점수 기준으로 따로 보정하는 편이 효과적입니다.

### 4. long-running app build에는 planner, generator, evaluator의 역할 분리가 유효하다

planner는 짧은 사용자 요청을 더 큰 product spec으로 확장하고, generator는 그 spec을 구현하며, evaluator는 Playwright MCP로 실제 앱을 조작하면서 버그와 미완성 기능을 찾습니다. 역할을 분리하면 한 모델에 모든 판단을 몰아주지 않아도 됩니다.

### 5. sprint contract가 high-level spec과 테스트 가능한 구현 사이를 잇는다

각 sprint 전에 generator와 evaluator가 "이번 단계에서 무엇을 만들고, 무엇이 통과 조건인지"를 문서로 합의하면, 추상적인 제품 요구를 바로 코드로 뛰어드는 실수를 줄일 수 있습니다. 파일 기반 커뮤니케이션은 여러 에이전트 간 handoff를 단순하게 만듭니다.

### 6. evaluator는 실제 앱을 만져보는 QA여야 한다

글에서는 evaluator가 Playwright MCP로 화면을 클릭하고 API와 DB 상태까지 확인하며, 각 기준에 hard threshold를 두고 fail/pass를 판단합니다. 보기 좋은 데모가 아니라 실제 사용 가능한 앱인지 확인하는 단계가 성능 차이를 만들었습니다.

### 7. 하네스 복잡도는 모델이 좋아질수록 다시 줄여봐야 한다

초기 버전에서는 context reset, sprint decomposition 같은 구조가 필수였지만, 이후 더 강한 모델에서는 일부 scaffolding이 불필요한 오버헤드가 되었습니다. 하네스 구성 요소는 영구 규칙이 아니라, 현재 모델 한계를 메우는 임시 구조로 보고 계속 load-bearing 여부를 점검해야 합니다.

## 로컬 적용 포인트

- 디자인 품질, 제품 완성도, 코드 품질처럼 모호한 요구도 3~5개의 rubric으로 쪼개고, 어떤 항목을 더 강하게 볼지 가중치를 명시합니다.
- 구현 agent와 QA agent를 분리하고, 각 단계마다 `definition of done` 또는 sprint contract 파일을 남겨 검증 대상을 고정합니다.
- context reset, compaction, evaluator loop는 기본값으로 고정하지 말고 현재 모델 실패 패턴에 맞춰 켜고 끄는 옵션으로 다룹니다.
- 하네스를 복잡하게 만들었다면 반드시 단순화 실험도 같이 돌려서, 지금도 실제로 필요한 구조인지 확인합니다.
