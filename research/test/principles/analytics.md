# Testing Principles — 핵심 분석

리서치 기준일: 2026-04-04

## 1. 테스트의 1차 목표는 coverage가 아니라 confidence와 feedback loop다

- Testing Library는 "사용 방식과 닮을수록 confidence가 커진다"는 관점을 전면에 둔다.
- Google Testing Blog는 좋은 피드백 루프의 핵심을 `fast`, `reliable`, `isolates failures`로 정리한다.
- 따라서 테스트 원칙의 출발점은 "몇 개를 썼는가"보다 "실패가 실제 버그를 빨리 드러내고, 고친 뒤 다시 확인하기 쉬운가"다.
- 이 관점에서 coverage 수치는 보조 지표일 뿐, 테스트 전략 자체를 대신하지 못한다.

정리:

- confidence가 목적이고, coverage는 일부 신호다
- 피드백은 빨라야 하고, flaky하지 않아야 하며, 원인 범위를 좁혀야 한다
- 느리고 모호한 큰 테스트를 늘리기보다, 작은 고신뢰 테스트를 기본값으로 두는 편이 낫다

## 2. 구현 세부보다 사용자 관찰 가능 행위를 우선한다

- Testing Library는 component instance보다 DOM node, 내부 메서드보다 사용자가 실제로 보는 결과를 우선한다.
- Playwright도 테스트가 함수 이름, 배열 여부, CSS 클래스 같은 implementation detail이 아니라 "렌더된 결과"를 검증해야 한다고 명시한다.
- 프론트엔드 테스트에서 핵심은 state 자체를 들여다보는 것이 아니라, 그 state가 만드는 accessible name, text, enabled/disabled, selection, focus, navigation, network outcome 같은 외부 효과를 보는 것이다.

정리:

- private state, private method, CSS 구조는 기본 검증 대상이 아니다
- "무엇을 렌더했고 사용자가 무엇을 할 수 있는가"를 우선 검증한다
- 리팩터링 내성이 좋은 테스트는 대체로 사용자 행위 중심이다

## 3. 각 테스트는 단독 실행 가능해야 하고, 상태는 테스트가 직접 통제해야 한다

- Playwright는 각 테스트가 완전히 분리된 clean-slate 환경에서 돌아야 reproducibility와 debugging이 좋아진다고 설명한다.
- Cypress도 이전 테스트 상태에 의존하지 말고, 각 테스트가 혼자 실행돼도 통과해야 한다고 권한다.
- 상태 정리는 `afterEach`에서 뒤처리하는 방식보다, `beforeEach` 또는 테스트 시작 시점에 필요한 상태를 명시적으로 구성하는 편이 더 안정적이다.
- 데이터베이스나 외부 상태를 포함하는 테스트도 "변하지 않는 staging data" 또는 테스트가 직접 seed한 데이터 위에서 돌아야 한다.

정리:

- `it.only`로 떼어 돌려도 통과해야 한다
- 테스트 시작 전에 상태를 만들고, 종료 후 정리에 의존하지 않는다
- 테스트 순서에 의미가 생기면 설계가 약해진다

## 4. fidelity는 최대화하되, 테스트 크기를 불필요하게 키우지 않는다

- Google은 dependency 선택 순서를 `real implementation -> fake -> mock`으로 제안한다.
- Hermetic test 관점에서는 테스트에 필요한 리소스를 가능한 한 로컬/자급형으로 가져와 network와 외부 시스템 의존을 줄인다.
- Playwright와 Cypress 모두 "내가 통제하지 않는 제3자 시스템"을 직접 검증 대상으로 넣지 말라고 권한다.
- [추론] 프론트엔드에서는 함수 단위 mocking보다 HTTP boundary나 storage boundary 같은 시스템 경계에서 대역을 두는 쪽이 production과 더 닮은 경우가 많다.

정리:

- mock은 기본값이 아니라 마지막 수단에 가깝다
- fidelity를 올리되, small test 제약을 깨며 무겁게 만들 필요는 없다
- 외부 서비스는 직접 방문하기보다 계약된 응답이나 local fake로 통제한다

## 5. selector와 assertion은 의도에 맞는 contract를 골라야 한다

- Testing Library는 semantic query를 통해 사용자가 요소를 찾는 방식에 가까운 선택을 권한다.
- Playwright는 user-facing attribute와 explicit contract를 우선하라고 한다.
- Cypress는 text가 요구사항 자체라면 text 기반 선택을, copy 변경이 허용되는 영역이면 `data-*` 기반 선택을 권한다.
- [추론] 이 세 가이드는 충돌이 아니라 역할 분담으로 읽는 편이 맞다. 의미 자체를 보장해야 하는 테스트는 role/label/text를, 문구 변경 가능성이 높지만 상호작용 contract는 유지돼야 하는 테스트는 `data-testid`/`data-cy`를 쓰면 된다.

정리:

- semantic selector가 기본값이다
- copy 자체가 요구사항이 아니면 explicit test contract를 둘 수 있다
- brittle selector의 전형은 DOM 구조, CSS class, nth-child 의존이다

## 6. 시간으로 기다리지 말고, 조건으로 기다린다

- Playwright는 web-first assertions와 locator auto-wait를 통해 조건이 만족될 때까지 기다리라고 권한다.
- Cypress도 arbitrary sleep 대신 route alias나 assertion으로 진행을 제어하라고 권한다.
- 고정 시간 대기는 flaky test와 느린 CI의 대표 원인이다. 반대로 조건 기반 대기는 테스트 의도를 문서화한다.

정리:

- `sleep(1000)`보다 `expect(...).toBeVisible()`가 낫다
- 네트워크는 alias 또는 mocked route 완료를 기다린다
- "언제 끝날지"가 아니라 "무엇이 끝나야 하는지"를 코드에 적는다

## 7. 실패는 바로 디버깅 가능한 형태여야 한다

- Google은 테스트 실패가 test name과 failure message만으로도 조사 시작이 가능해야 한다고 말한다.
- broad assertion은 관련 없는 변화까지 실패로 만들기 쉬워 brittle하다.
- narrow assertion은 테스트가 실제로 보장하려는 invariant를 더 정확히 드러낸다.
- [추론] 다만 이 원칙은 "모든 테스트를 한 assertion으로 쪼개라"는 뜻은 아니다. unit/component 테스트는 한 행동의 invariant를 좁게 잡는 편이 좋고, e2e/integration flow는 하나의 사용자 시나리오 안에서 여러 assertion을 가져도 된다. 단, 그 assertion들이 같은 story를 검증해야 한다.

정리:

- 실패 메시지는 원인 추정에 직접 도움이 돼야 한다
- 정확한 matcher와 narrow assertion을 선호한다
- unrelated behavior를 한 번에 엮는 assertion은 줄인다

## 8. 기본 전략은 "작은 테스트를 기본값으로, 큰 테스트는 소수의 핵심 경로에만"

- Google은 "Think smaller, not larger"를 권하고, 큰 테스트 비중이 커질수록 runtime과 flakes가 급격히 늘어난다고 설명한다.
- unit과 focused integration test가 기본 피드백 루프를 담당하고, end-to-end test는 시스템 전체 연결을 확인하는 소수의 guardrail로 두는 편이 안정적이다.
- 정확한 비율과 모델 비교는 `portfolio` 주제로 넘기더라도, 원칙 수준에서는 "작은 것 다수 + 큰 것 소수"가 기본값이다.

정리:

- 대부분의 버그는 더 작은 test size에서 더 싸게 잡는다
- 큰 테스트는 핵심 사용자 여정, 통합 위험, release guard에 집중한다
- 테스트 포트폴리오가 커질수록 "왜 이 크기의 테스트여야 하는가"를 설명할 수 있어야 한다

## 9. 실무용 체크리스트

- 이 테스트는 혼자 실행돼도 통과하는가
- 사용자가 볼 수 없는 implementation detail에 불필요하게 묶여 있지 않은가
- selector가 semantic contract 또는 explicit test contract를 따르는가
- mock보다 real/fake를 쓸 수 있는 지점은 없는가
- 기다림이 시간 기반이 아니라 조건 기반인가
- 실패 메시지 하나만 보고도 어디부터 볼지 감이 오는가
- 이 테스트를 더 작은 크기에서 더 싸게 검증할 수는 없는가

## Sources

- https://testing-library.com/docs/guiding-principles
- https://testing-library.com/docs/queries/about
- https://playwright.dev/docs/best-practices
- https://playwright.dev/docs/browser-contexts
- https://docs.cypress.io/app/core-concepts/best-practices
- https://testing.googleblog.com/2012/10/hermetic-servers.html
- https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html
- https://testing.googleblog.com/2024/02/increase-test-fidelity-by-avoiding-mocks.html
- https://testing.googleblog.com/2024/04/prefer-narrow-assertions-in-unit-tests.html
- https://testing.googleblog.com/2024/05/test-failures-should-be-actionable.html
