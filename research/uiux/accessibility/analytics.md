# Accessibility as Aesthetic Quality — 분석

기준 날짜: 2026-04-05

---

## 1. 한줄 결론

- 접근성은 별도 감사 항목이 아니라 화면의 시인성, 안정감, 조작 신뢰도를 끌어올리는 **미감 규칙**이다.
- polished한 UI는 보통 텍스트와 비텍스트 대비가 분명하고, focus가 확실히 보이며, 작은 타겟 때문에 손이 미끄러지지 않고, 확대했을 때도 레이아웃이 무너지지 않는다.
- 즉, 접근성 품질이 높을수록 화면은 더 또렷하고, 덜 불안정하고, 덜 값싸 보인다.

---

## 2. 왜 접근성이 "예쁨"과 연결되는가

- WCAG의 contrast, focus, reflow 기준은 법적 체크리스트처럼 보이지만, 실제로는 "무엇이 보이고", "무엇이 선택되었고", "무엇이 눌리는지"를 분명히 만드는 규칙이다.
- W3C는 reflow의 목표를 "텍스트를 키워도 줄 길이가 늘어나지 않게" 두고, focus-not-obscured의 목표를 "focused item visible"로 설명한다. 즉, 좋은 접근성은 사용자가 헤매지 않게 하는 시각 질서와 거의 같은 말이다.
- GOV.UK가 focus 스타일을 yellow + black 조합과 두꺼운 border로 설계하는 이유도 "규정을 맞추기 위해서"라기보다 어떤 배경에서도 focus가 확실히 보이게 하기 위해서다.

실무 해석:

1. 접근성 결함은 대개 동시에 미감 결함이기도 하다.
2. 시인성이 낮은 UI는 고급스러워 보이지 않는다.
3. 사용자가 확대하거나 키보드로 이동할 때 무너지는 화면은 디테일이 좋은 화면이 아니다.

- 출처: https://www.w3.org/WAI/WCAG21/Understanding/reflow, https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum, https://design-system.service.gov.uk/get-started/focus-states/

---

## 3. 대비와 시인성은 "읽힘"이 아니라 화면 질감의 기본값이다

W3C는 일반 텍스트에 4.5:1, 큰 텍스트에 3:1 대비를 요구한다. 비텍스트 UI에서도 control, icon, border, focus indicator, selected state처럼 **조작과 상태를 구분하는 시각 정보**는 최소 3:1 대비가 필요하다고 설명한다.

이 기준은 접근성뿐 아니라 시각 완성도와 바로 연결된다.

| 대상 | 최소 기준 | 미감 관점 해석 |
|---|---|---|
| 본문/라벨 텍스트 | 4.5:1 | 본문이 흐리지 않고 빠르게 읽혀야 함 |
| 큰 텍스트 | 3:1 | hero/metric도 배경에 묻히지 않아야 함 |
| focus ring / icon / border / state | 3:1 | 조작 가능성, 선택 상태, 경계가 애매하지 않아야 함 |

운영 원칙:

- 대비는 `text on background`만 보지 말고 `border on surface`, `icon on tint`, `focus ring on overlay`까지 본다.
- muted UI라도 식별 정보는 흐리게 만들지 않는다.
- subtle border를 쓰더라도 입력창, 체크박스, 토글 같은 주요 control은 "존재 자체"가 보여야 한다.
- hover는 pointer 위치가 보조해 줄 수 있지만, focus는 시각 신호 자체가 더 강해야 한다.

안티패턴:

- white/gray 계열로만 만든 미니멀 UI라서 input 경계가 거의 안 보인다
- selected state가 같은 색 계열 안에서 1단계만 바뀌어 눈에 띄지 않는다
- focus ring이 얇거나 배경과 섞여 사실상 사라진다

- 출처: https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum, https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast, https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:focus-visible

---

## 4. 좋은 focus는 "있다"가 아니라 즉시 눈에 들어와야 한다

W3C의 Focus Appearance는 가장 쉬운 통과 방법으로 **solid 2 CSS pixel perimeter**를 제시하고, visible change가 클수록 더 잘 보인다고 말한다. MDN은 `:focus-visible`이 브라우저의 heuristic을 따르면서도 focus indicator를 커스터마이즈할 수 있게 해 준다고 설명한다. Atlassian은 focus ring을 컴포넌트 bounding box에서 2px 떨어뜨리고, focus ring radius를 element radius보다 +2px 크게 맞춘다. GOV.UK는 어떤 배경에서도 보이도록 yellow와 black 조합을 쓴다.

실무 규칙:

- 기본값은 `outline`을 지우는 것이 아니라 `더 나은 focus ring`으로 바꾸는 것이다.
- 1px hairline focus는 대부분의 화면에서 약하다. 2px 이상을 기본값으로 두는 편이 안전하다.
- focus ring은 컴포넌트 모서리와 시각적으로 맞아야 "임시 덧칠"처럼 보이지 않는다.
- sticky header, fixed toolbar, bottom sheet 때문에 focused item이 가려지지 않아야 한다.

운영 판단:

| 상황 | 권장 |
|---|---|
| 일반 버튼/필드 | 2px 이상 outline + offset |
| 색이 강한 surface 위 | 이중 ring 또는 outer ring 추가 |
| 둥근 컴포넌트 | component radius와 맞는 ring radius 사용 |
| sticky header가 있는 페이지 | `scroll-margin-top` 또는 safe area 고려 |

- 출처: https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance, https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum, https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:focus-visible, https://design-system.service.gov.uk/get-started/focus-states/, https://atlassian.design/foundations/radius/

---

## 5. target size는 편의 기능이 아니라 조작 품질이다

W3C는 target size minimum을 24 by 24 CSS pixels로 설명하고, undersized target은 주변 간격으로 예외를 만족할 수 있다고 말한다. Android Compose는 `minimumInteractiveComponentSize`가 요소가 더 작게 측정될 경우 **at least 48.dp in size**를 예약한다고 설명한다.

이 차이를 실무에서는 이렇게 해석할 수 있다.

| 기준 | 의미 | 실무 해석 |
|---|---|---|
| 24x24 CSS px | 웹 최소 안전선 | 빽빽한 툴바에서도 최소한의 조작 가능성 |
| 48dp | 터치 친화 기본값 | 모바일/터치 중심 UI의 편안한 기본값 |

운영 원칙:

- icon-only button, pagination arrow, clear button, disclosure control이 특히 위험하다.
- 시각 크기와 hit area를 분리해도 된다. 작은 아이콘이라도 누르는 면적은 넓혀야 한다.
- undersized target을 둘 거면 spacing exception을 만족할 만큼 충분히 떨어뜨려야 한다.
- "미니멀해서 작다"는 이유는 대체로 조작 실패 비용을 사용자에게 넘기는 설계다.

- 출처: https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum, https://developer.android.com/reference/kotlin/androidx/compose/material/package-summary#minimumInteractiveComponentSize(androidx.compose.ui.Modifier)

---

## 6. zoom과 reflow가 깨지지 않아야 레이아웃이 진짜 안정적이다

W3C Reflow는 대부분의 콘텐츠가 **320 CSS pixels width / 400% zoom** 환경에서 two-dimensional scrolling 없이 읽히도록 요구한다. Resize Text는 assistive technology 없이 text를 200 percent까지 키워도 content/functionality loss가 없어야 한다고 말한다. Text Spacing은 line height 1.5, paragraph spacing 2, letter spacing 0.12, word spacing 0.16까지 사용자가 늘려도 깨지지 않아야 한다고 설명한다.

이 규칙은 사실 읽기 좋은 레이아웃의 조건과 거의 같다.

실무 규칙:

- article, settings, form, empty state는 400% zoom에서 single-column으로 접히는지 본다.
- 고정 높이 버튼/필드/카드 안에 text가 잘리는지 확인한다.
- viewport unit으로 text를 강제 키우거나 줄이는 방식은 위험하다.
- text spacing override에 버티지 못하는 tight UI는 이미 기본 리듬도 불안정할 가능성이 크다.

운영 판단:

- 읽기 중심 화면: 한 컬럼으로 스택
- 복잡한 도구 화면: 전체 페이지가 아니라 예외 영역만 2D scrolling 허용
- 데이터 테이블: 테이블 자체는 예외 가능, 그 주변 설명문까지 같이 깨지면 실패

- 출처: https://www.w3.org/WAI/WCAG21/Understanding/reflow, https://www.w3.org/WAI/WCAG21/Understanding/resize-text, https://www.w3.org/WAI/WCAG22/Understanding/text-spacing

---

## 7. hover/focus 추가 콘텐츠는 "예쁜 디테일"일수록 더 엄격해야 한다

W3C는 hover or focus로 나타나는 추가 콘텐츠가 `dismissible`, `hoverable`, `persistent`해야 한다고 설명한다. 즉, tooltip이나 hover card는 예쁜 장식처럼 보여도 실제로는 interaction contract가 분명해야 한다.

실무 규칙:

- hover로 뜨는 정보는 focus로도 접근 가능해야 한다.
- 추가 콘텐츠는 포인터를 위로 옮겨도 사라지면 안 된다.
- 닫기 수단 없이 다른 내용을 가리면 안 된다.
- critical information을 hover-only로 두지 않는다.

이 기준을 지키면 화면이 더 정돈돼 보이는 이유:

- 갑자기 사라지는 요소가 줄어들어 UI가 덜 불안정해 보인다.
- overlay가 본문을 무질서하게 덮지 않는다.
- keyboard와 pointer 경험이 갈라지지 않아 interaction tone이 일관된다.

- 출처: https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus

---

## 8. motion reduction은 안전뿐 아니라 고급스러운 절제이기도 하다

W3C는 interaction-triggered non-essential motion을 끌 수 있어야 한다고 설명한다. MDN은 `prefers-reduced-motion`이 non-essential motion을 줄이거나 대체하려는 사용자 선호를 감지한다고 말한다.

실무 해석:

- motion reduction 대응은 "모든 애니메이션 제거"보다 큰 pan/zoom/scale을 더 차분한 dissolve나 static state로 바꾸는 일에 가깝다.
- 과한 parallax, pulse, zoom이 줄어들면 화면은 더 차분하고 비싸 보이는 경우가 많다.
- 접근성 대응은 종종 장식 과잉을 제거하는 디자인 정제 과정이기도 하다.

- 출처: https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html, https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion

---

## 9. 운영 체크리스트

- [ ] 텍스트 4.5:1, 큰 텍스트 3:1, 비텍스트 식별 정보 3:1을 만족하는가
- [ ] focus ring이 2px 이상 수준으로 충분히 보이고, 배경에 묻히지 않는가
- [ ] focus된 요소 자체가 sticky/fixed UI에 완전히 가려지지 않는가
- [ ] icon button, pagination, close button의 hit area가 충분한가
- [ ] 400% zoom 또는 320px 폭에서 읽기 영역이 한 방향 스크롤로 유지되는가
- [ ] 200% text resize와 text spacing override에 컨텐츠 손실이 없는가
- [ ] tooltip/hover card/inline help가 hover와 focus 모두에서 동작하는가
- [ ] reduced motion 환경에서 비필수 모션이 제거·축소·대체되는가
- [ ] 접근성 대응이 후처리 패치가 아니라 기본 토큰과 레이아웃 규칙으로 들어가 있는가

---

## Sources

- https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum
- https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast
- https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance
- https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum
- https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum
- https://www.w3.org/WAI/WCAG21/Understanding/reflow
- https://www.w3.org/WAI/WCAG21/Understanding/resize-text
- https://www.w3.org/WAI/WCAG22/Understanding/text-spacing
- https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus
- https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html
- https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:focus-visible
- https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion
- https://design-system.service.gov.uk/get-started/focus-states/
- https://atlassian.design/foundations/radius/
- https://developer.android.com/reference/kotlin/androidx/compose/material/package-summary#minimumInteractiveComponentSize(androidx.compose.ui.Modifier)
