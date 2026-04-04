# Reliability & Flake Control — 핵심 분석

리서치 기준일: 2026-04-04

## 1. flaky test는 "가끔 실패하는 테스트"가 아니라 신뢰도 손실이다

- Google Testing Blog는 flaky test를 "같은 코드에서 pass와 fail이 모두 나오는 테스트"로 설명한다.
- 같은 글은 작은 테스트보다 큰 테스트가 훨씬 더 flaky해지기 쉽다고 보고한다. 예시 수치로 small 0.5%, medium 1.6%, large 14%가 제시된다.
- 따라서 flaky 대응의 출발점은 "재시도 횟수"가 아니라 "무엇이 nondeterminism을 만들고 있는가"를 줄이는 것이다.

정리:

- flaky는 false alarm 증가와 디버깅 비용 증가를 동시에 만든다
- 같은 리스크를 더 작은 레벨에서 검증할 수 있다면 그쪽이 기본값이다
- retry만 올리는 대응은 신뢰도 문제를 숨길 뿐 해결하지 못한다

## 2. 첫 번째 방어선은 시간 기반 대기를 지우고 조건 기반 대기로 바꾸는 것이다

- Testing Library의 `findBy*`는 `getBy* + waitFor` 조합이며, DOM 변화가 바로 일어나지 않아도 조건이 만족될 때까지 기다린다.
- Testing Library의 `waitFor`는 callback이 더 이상 error를 던지지 않을 때까지 재시도한다. 즉 "성공 조건"을 assertion으로 적어야 한다.
- Playwright는 action 전에 `visible`, `stable`, `receives events`, `enabled` 같은 actionability check를 통과할 때까지 auto-wait한다.
- Playwright의 `expect(locator).toBeVisible()` 같은 async matcher는 timeout까지 자동 재시도한다.
- Cypress는 query와 assertion chain 전체를 재실행하는 retry-ability를 기본 동작으로 둔다. 반대로 non-query command는 한 번만 실행된다.

정리:

- `sleep`, `waitForTimeout`, `cy.wait(1000)` 같은 고정 대기는 추측을 코드로 박는 행위다
- 기다림은 "얼마나 기다릴까"보다 "무엇이 완료되어야 하나"를 적는 쪽이 안정적이다
- async UI 테스트의 기본 문법은 manual polling보다 framework의 auto-wait와 retryable assertion이다

## 3. selector 안정성은 flaky control의 핵심이다

- Testing Library query priority는 role, label, text 같은 사용자 관찰 가능 신호를 우선하고, `getByTestId`는 semantic query가 맞지 않거나 텍스트가 동적일 때의 후순위로 둔다.
- Cypress도 같은 방향에서 "텍스트 변경이 실패 조건이면 `contains`", 아니면 `data-*` attribute를 쓰라고 권한다.
- Playwright는 locator strictness를 기본값으로 두며, 하나의 대상 DOM element를 고르지 못하면 실패시킨다.
- Playwright는 `first`, `last`, `nth` 같은 strictness 우회 수단을 제공하지만, 페이지가 바뀌면 의도와 다른 요소를 클릭할 수 있으므로 권장하지 않는다.
- Playwright best practices는 CSS/XPath보다 user-facing attribute와 explicit contract를 우선하고, chaining/filtering으로 범위를 좁히라고 한다.

정리:

- selector는 구현 세부가 아니라 테스트 contract다
- 1순위는 semantic contract, 2순위는 explicit test contract, 마지막은 구조 selector다
- flaky한 selector의 전형은 CSS class, DOM depth, index, 복수 매치 허용이다

## 4. retries는 치료제가 아니라 격리 장치다

- Playwright는 실패가 발생하면 worker process 전체를 버리고 새 worker에서 다음 테스트를 이어 간다. retry를 켜면 실패한 테스트를 깨끗한 worker에서 다시 실행한다.
- Playwright report는 `passed`, `flaky`, `failed`를 구분해 보여 주므로, retry를 켰다고 해서 flaky가 "정상"이 되는 것은 아니다.
- Playwright의 serial group은 실패 후 그룹 전체를 함께 retry하므로, 독립 테스트보다 비용과 불안정성이 커지기 쉽다. 문서도 isolated test를 더 낫다고 본다.
- Vitest는 `retry.count`, `retry.delay`, `retry.condition`을 제공해, 특정 에러 패턴일 때만 제한적으로 retry하도록 만들 수 있다.
- Cypress는 `runMode`와 `openMode`를 따로 설정해 CI와 로컬의 retry 정책을 분리할 수 있다.

[추론] 위 문서들을 종합하면, retry는 "일시적 네트워크/infra 흔들림을 관찰하고 triage하기 위한 완충 장치"로 쓰는 편이 맞고, 결정론적 product bug를 숨기는 용도로 쓰면 안 된다.

정리:

- retry는 low count, narrow scope가 기본값이다
- flaky가 retry 후 통과해도 "해결"이 아니라 "분류"된 것이다
- shared state를 가진 serial flow는 retry 비용이 커지므로 가능하면 분리한다

## 5. flaky test는 추측하지 말고 artifact로 디버깅해야 한다

- Playwright debug 문서는 actionability log로 locator가 몇 개 매치됐는지, visible/stable/enabled 상태가 어땠는지 확인하라고 안내한다.
- Playwright Trace Viewer는 CI 실패 후 DOM snapshot, action log, console, network를 한 번에 재구성해 볼 수 있다.
- Playwright는 CI에서 `trace: 'on-first-retry'`를 권장하고, 모든 테스트에 trace를 켜는 `on`은 성능 비용이 커서 권장하지 않는다.
- CI intro 문서는 HTML report가 flaky test를 필터링해 보여 주고, trace artifact를 열어 실패를 조사할 수 있다고 설명한다.
- 같은 문서는 trace, report, console log가 credentials나 token 같은 민감 정보를 담을 수 있으므로 trusted artifact store나 암호화를 사용하라고 경고한다.
- Vitest debugging guide는 디버깅 시 `--no-file-parallelism`과 필요하면 `--inspect-brk`를 사용하라고 권한다.
- Vitest GitHub Actions reporter는 retry가 필요했던 flaky tests를 job summary에 따로 표시한다.

정리:

- flaky triage는 재현, trace/log 수집, root cause 분리의 순서로 간다
- 디버깅 중에는 병렬성을 줄여 관찰 가능성을 높이는 편이 낫다
- artifact는 진단 자산이지만 동시에 보안 자산이기도 하다

## 6. CI 병렬화는 단순 속도 최적화가 아니라 상태 격리 문제다

- Playwright는 기본적으로 test file 단위 병렬 실행을 하며, worker끼리는 통신하지 않는다.
- Playwright는 worker failure 후 worker를 재기동하므로, worker-local fixture나 test data 초기화가 분명해야 한다.
- Playwright는 `workerIndex`를 이용해 worker별 데이터베이스 사용자나 test data를 분리하는 예시를 제공한다.
- Playwright sharding은 `fullyParallel: true`일 때 test-level로 더 균형 있게 분산되고, 그렇지 않으면 file-level 분산이라 파일 크기 편차가 크면 shard 불균형이 생긴다.
- Vitest도 기본적으로 test file을 병렬 실행하고, file 안의 test는 순차 실행한다.
- Vitest의 `fileParallelism: false`는 `maxWorkers`를 사실상 1로 만들므로, race를 줄이는 대신 속도는 내려간다.
- Vitest sharding도 test case가 아니라 test file을 쪼개므로, 큰 spec 파일이 몇 개 안 되면 특정 shard가 병목이 되기 쉽다.
- Vitest는 기본 `pool: 'forks'`를 호환성 우선값으로 두고, `threads`는 더 빠를 수 있지만 `fetch`나 native module과 엮일 때 hanging/segfault 문제를 만들 수 있다고 문서화한다.

[추론] CI에서 병렬화를 올릴수록 필요한 것은 더 많은 retry가 아니라, worker 간 데이터 분리, 고른 파일 크기, pool 선택 기준 같은 실행 topology 관리다.

정리:

- 병렬화는 isolation이 준비된 뒤에 올린다
- shard 균형은 "파일 개수"보다 "파일 크기 편차"에 좌우된다
- flaky CI를 고칠 때는 workers, pool, shard granularity를 함께 본다

## 7. 실무용 대응 순서

1. 실패 테스트를 단독 실행하고 병렬성을 줄여 재현 여부를 확인한다.
2. 고정 대기와 non-retrying assertion을 auto-wait / retryable assertion으로 바꾼다.
3. selector를 semantic contract 또는 explicit test contract로 다시 잡는다.
4. shared cache, DB row, 계정, 쿠키, clock 같은 상태를 worker/test 단위로 분리한다.
5. trace, screenshot, HTML/blob report 같은 artifact를 남겨 실패 순간을 본다.
6. 그래도 transient infra noise가 남을 때만 low-count retry를 제한적으로 둔다.

## Sources

- https://testing-library.com/docs/dom-testing-library/api-async/
- https://testing-library.com/docs/queries/about/
- https://docs.cypress.io/app/core-concepts/best-practices
- https://docs.cypress.io/app/core-concepts/retry-ability
- https://docs.cypress.io/app/guides/test-retries
- https://testing.googleblog.com/2017/04/where-do-our-flaky-tests-come-from.html
- 출처: .ref/playwright/src/best-practices-js.md
- 출처: .ref/playwright/src/actionability.md
- 출처: .ref/playwright/src/test-assertions-js.md
- 출처: .ref/playwright/src/locators.md
- 출처: .ref/playwright/src/test-retries-js.md
- 출처: .ref/playwright/src/debug.md
- 출처: .ref/playwright/src/trace-viewer.md
- 출처: .ref/playwright/src/ci-intro.md
- 출처: .ref/playwright/src/test-parallel-js.md
- 출처: .ref/playwright/src/test-sharding-js.md
- 출처: .ref/vitest/config/retry.md
- 출처: .ref/vitest/config/fileparallelism.md
- 출처: .ref/vitest/config/maxworkers.md
- 출처: .ref/vitest/guide/parallelism.md
- 출처: .ref/vitest/guide/improving-performance.md
- 출처: .ref/vitest/guide/debugging.md
- 출처: .ref/vitest/guide/common-errors.md
- 출처: .ref/vitest/guide/reporters.md
