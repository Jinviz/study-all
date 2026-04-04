# Accessibility Assertions — 핵심 분석

리서치 기준일: 2026-04-04

## 1. 접근성 assertion은 "자동 인증"이 아니라 빠른 의미 계약 검증이다

- Testing Library는 query 우선순위를 사용자가 요소를 찾는 방식과 최대한 닮게 잡으라고 권한다.
- Playwright는 role locator가 사용자와 assistive technology가 페이지를 인식하는 방식에 가깝다고 설명한다.
- 동시에 Playwright는 role locator가 accessibility audit이나 conformance test를 대체하지는 않는다고 선을 긋는다.
- 접근성 자동 테스트 문서도 자동화는 일부 공통 문제만 잡을 수 있고, 많은 문제는 수동 테스트가 필요하다고 명시한다.

정리:

- 접근성 assertion은 early feedback 역할이다
- semantic query와 semantic matcher는 접근성 결함을 빨리 드러내지만, WCAG 충족 자체를 보증하지는 않는다
- "자동 스캔 통과 = 접근성 완료"로 읽으면 안 된다

## 2. semantic query의 기본값은 `role + accessible name`이다

- Testing Library의 priority guide는 `getByRole`을 사실상 최우선으로 둔다.
- 같은 문서는 `getByRole`로 못 찾는다면 UI가 비접근적일 가능성이 있다고까지 말한다.
- Playwright도 `getByRole`에 accessible name을 함께 주는 방식을 기본 예제로 제시한다.
- role query는 `checked`, `selected`, `pressed`, `current`, `busy`, `description` 같은 semantic state filter도 함께 제공한다.

정리:

- interactive element는 우선 `role + name`으로 찾는다
- role query 자체가 이미 a11y assertion의 일부다
- DOM 구조나 CSS보다 semantics를 직접 건드리는 query가 더 낫다

## 3. form control은 `label` 기반 query가 두 번째 축이다

- Testing Library는 form field에 `getByLabelText`를 강하게 권한다.
- `ByLabelText` 문서는 `for/htmlFor`, wrapper label, `aria-labelledby`, `aria-label`까지 포괄한다고 설명한다.
- 다만 `<input type="password" />`는 implicit role이 없기 때문에 `ByRole`에서 `ByLabelText`로 fallback해야 한다.
- `ByLabelText` 문서도 일반적으로는 `getByRole('textbox', { name })`가 더 robust하지만, password 같은 예외는 label query가 맞다고 정리한다.

정리:

- 텍스트 입력, 셀렉트, textarea 같은 form control은 label query가 자연스럽다
- password input은 label query가 사실상 기본값이다
- placeholder는 label 대체재가 아니라 최후의 차선책이다

## 4. `text`, `alt`, `title`, `testid`는 역할이 다르다

- Testing Library는 forms 바깥의 비상호작용 요소에는 `getByText`가 적절하다고 본다.
- 이미지/area/input처럼 `alt`를 지원하는 요소는 `getByAltText`가 semantic query 축에 들어간다.
- 같은 priority guide는 `title`이 screen reader에서 일관되게 읽히지 않고 시각 사용자에게도 기본적으로 드러나지 않는다고 경고한다.
- `getByTestId`는 사용자가 보거나 듣지 못하는 식별자이므로 마지막 수단으로만 권장된다.

정리:

- 문서 텍스트 자체가 요구사항이면 `getByText`
- 이미지 대체 텍스트를 검증하고 싶으면 `getByAltText` 또는 role/name 조합
- `title`은 보조적이고, `testid`는 semantic query가 불가능할 때만 쓴다

## 5. query와 assertion은 분리해서 본다

- query는 "사용자나 assistive technology가 어떻게 찾는가"를 모델링한다.
- assertion은 "찾은 요소가 어떤 semantic state를 갖는가"를 검증한다.
- Playwright는 `toHaveAccessibleName`, `toHaveAccessibleDescription`, `toHaveAccessibleErrorMessage`, `toHaveRole`을 제공한다.
- Vitest Browser Mode도 `toHaveAccessibleName`, `toHaveAccessibleDescription`, `toHaveAccessibleErrorMessage`, `toBeInvalid`, `toBeRequired`, `toBeValid`를 제공한다.
- [추론] 이미 semantic matcher가 있는 경우 raw `aria-*` attribute를 직접 비교하는 것보다 matcher를 우선 쓰는 편이 구현 세부에 덜 묶인다.

정리:

- query는 role/label/text contract를 잡는다
- assertion은 name/description/error/required/invalid/focus 같은 semantic outcome을 본다
- raw attribute assertion은 semantic matcher가 없을 때만 보조적으로 쓴다

## 6. 자동화가 잘 잡는 접근성 리스크

- Playwright accessibility testing 문서는 axe 기반 자동화가 poor color contrast, unlabeled control, duplicate ID 같은 문제를 잡을 수 있다고 예시를 든다.
- Vitest assertion API는 accessible name, accessible description, accessible error message, valid/invalid/required 상태를 직접 검증할 수 있게 한다.
- Vitest component testing 문서는 focus management, keyboard navigation, ARIA attribute를 real browser component test에서 확인하는 예시를 제공한다.
- [추론] 즉 자동화는 "semantic metadata의 존재와 연결", "기본 키보드/포커스 동작", "자동 룰 엔진이 포착 가능한 위반"에 특히 강하다.

정리:

- label-control association
- accessible name/description/error message
- required/invalid state
- focus 이동, Escape dismiss, focus trap 같은 상호작용 contract
- color contrast나 duplicate ID 같은 자동 검출 가능 규칙

## 7. 자동화가 단독으로 증명하기 어려운 리스크

- Playwright는 많은 접근성 문제는 manual testing으로만 발견할 수 있다고 명시한다.
- [추론] 이 범주에는 "이 문구가 실제 사용자에게 충분히 설명적인가", "alt text가 존재할 뿐 아니라 유용한가", "screen reader announcement 흐름이 과도하게 장황하거나 혼란스럽지 않은가", "복합 태스크를 보조기기 사용자가 끝까지 수행할 수 있는가" 같은 문제가 포함된다.
- [추론] 즉 semantic 속성이 technically valid하더라도, 실제 이해 가능성과 작업 가능성은 자동화만으로는 부족하다.

정리:

- 자동화는 존재/연결/명세 위반에 강하고 의미 품질 평가는 약하다
- 수동 평가와 inclusive user testing이 필요한 영역이 분명히 남는다
- zero violations는 "남은 일이 없다"가 아니라 "기계가 잡을 수 있는 큰 문제를 아직 못 봤다" 정도로 읽는 편이 안전하다

## 8. 브라우저 환경 선택이 중요하다

- Vitest component testing은 Browser Mode가 실제 브라우저에서 DOM, CSS, focus management, accessibility feature를 검증한다고 설명한다.
- 같은 문서의 접근성 예시는 dialog focus, `aria-modal`, Escape dismiss, focus trap을 브라우저 환경에서 테스트한다.
- [추론] 단순 accessible name, error message, required/invalid 상태 같은 DOM contract는 JSDOM에서도 상당 부분 검증할 수 있지만, 포커스 이동과 키보드 순환은 real browser가 더 안전하다.

정리:

- role/name/error state만 보면 JSDOM도 유용하다
- focus/keyboard/dialog/file input처럼 브라우저 semantics가 개입하면 browser mode나 e2e로 올린다
- 접근성 테스트에서도 환경 경계는 중요하다

## 9. ARIA snapshot은 구조 회귀 확인용이지 기본값이 아니다

- Playwright의 aria snapshots는 accessibility tree를 YAML 형태로 비교한다.
- 같은 문서는 assertion testing과 snapshot testing의 목적이 다르다고 설명한다.
- targeted assertion은 의도가 명확하고 실패 원인이 좁다.
- snapshot은 더 넓은 구조 회귀를 잡는 데 유리하지만, 과도하게 쓰면 해석과 유지보수가 어려워진다.
- Playwright accessibility testing 문서는 axe `violations` 전체를 snapshot으로 저장하는 방식이 구현 세부 때문에 brittle하다고 경고한다.

정리:

- 기본값은 targeted assertion이다
- aria snapshot은 landmark, heading hierarchy, nav/list 구조처럼 큰 accessibility tree contract가 안정적일 때 쓴다
- 전체 결과 덤프 snapshot은 피한다

## 10. `hidden: true`와 예외 query는 의도를 분명히 해야 한다

- `ByRole` 문서는 `hidden: true`를 주면 accessibility tree에서 제외되는 요소까지 query 결과에 포함된다고 말한다.
- 기본값은 숨겨진 요소를 제외하는 쪽이고, 이는 실제 접근 가능한 트리를 더 가깝게 반영한다.
- [추론] 따라서 `hidden: true`는 background가 `aria-hidden` 처리되었는지, visually hidden helper text가 존재하는지 같이 "숨김 상태 자체"가 요구사항일 때만 쓰는 편이 맞다.

정리:

- 평소에는 기본 visibility/ARIA tree exclusion 규칙을 따른다
- 숨겨진 요소를 일부러 찾는다면 왜 그런지 테스트 이름과 assertion에서 드러나야 한다
- 성능 때문에 `hidden: true`를 기본으로 켜는 것은 접근성 의미를 흐릴 수 있다

## 11. 대표 anti-pattern

- 버튼, 링크, 입력을 전부 `data-testid`로만 찾는 패턴
- `aria-label` 문자열만 비교하고 실제 accessible name 계산 결과는 보지 않는 패턴
- dialog에서 `aria-modal="true"`만 보고 포커스 이동과 Escape 동작은 확인하지 않는 패턴
- axe zero violations만으로 접근성 테스트를 끝냈다고 보는 패턴
- 전체 accessibility tree나 `violations` 배열을 거대한 snapshot으로 묶는 패턴

## 12. 실무용 체크리스트

- 이 요소를 `role + name` 또는 `label`로 찾을 수 있는가
- assertion이 raw DOM 구조가 아니라 semantic outcome을 보고 있는가
- 이 시나리오가 JSDOM으로 충분한가, 아니면 real browser focus/keyboard가 필요한가
- 자동 스캔은 UI가 원하는 상태에 도달한 뒤 필요한 영역만 대상으로 실행되는가
- 이 테스트가 못 잡는 접근성 리스크를 수동 평가 항목으로 분리했는가

## Sources

- https://testing-library.com/docs/queries/about/
- https://testing-library.com/docs/queries/byrole/
- https://testing-library.com/docs/queries/bylabeltext/
- https://playwright.dev/docs/locators
- https://playwright.dev/docs/api/class-locatorassertions
- https://playwright.dev/docs/accessibility-testing
- https://playwright.dev/docs/aria-snapshots
- https://vitest.dev/api/browser/assertions.html
- https://vitest.dev/guide/browser/component-testing
