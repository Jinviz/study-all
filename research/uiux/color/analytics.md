# Color, Surface & Depth System — 분석

기준 날짜: 2026-04-05

---

## 1. 한줄 결론

- 완성도 높은 UI의 색은 `화려한 accent`보다 `중립 surface 계층 + 의미 기반 토큰 + 검증된 대비`에서 나온다.
- polished한 화면은 대개 neutral이 대부분을 차지하고, accent는 CTA, 선택 상태, 핵심 포인트처럼 좁은 역할에만 쓴다.
- depth는 큰 shadow 하나로 해결되지 않는다. surface tone, border, whitespace, shadow를 함께 써서 계층을 만든다.
- light/dark를 각각 수작업 hex 모음으로 관리하지 말고, semantic role을 먼저 정의한 뒤 theme별 값으로 매핑하는 편이 안정적이다.

---

## 2. 왜 색 체계가 "예쁜 디자인"과 "AI스러운 디자인"을 가르는가

- AI스러운 UI는 색이 많아서가 아니라 `모든 요소가 비슷한 채도와 비슷한 강조 강도`를 가져서 싸 보이는 경우가 많다.
- Carbon은 light theme의 기본을 white/gray 10, dark theme의 기본을 gray 100/gray 90처럼 **dominant neutral background**로 정리하고, 추가 색은 드물게 써야 한다고 설명한다.
- Material 3도 색을 개별 hex가 아니라 `5개의 key color + 13 tone tonal palette + role` 체계로 본다.
- Atlassian은 raw color 대신 semantic token을 사용해야 theme 전환과 상태 표현이 유지된다고 말한다.

핵심 해석:

1. 먼저 브랜드 색을 정하는 게 아니라 neutral ladder를 정해야 한다.
2. accent는 palette의 주인공이 아니라 예외여야 한다.
3. 색은 shade 이름보다 role 이름으로 관리해야 화면 전체가 흔들리지 않는다.

---

## 3. neutral palette가 surface 품질을 결정한다

Material 3는 color scheme의 기초를 5 key colors와 각각의 tonal palette로 설명한다. Carbon은 모든 제품이 light/dark theme를 선택하고, 색은 Carbon token으로 redline해야 한다고 말한다. Tailwind도 기본 팔레트의 모든 색을 50~950까지 11단계로 제공하며, theme variable을 `--color-*`로 정의하면 utility class로 바로 연결된다고 설명한다.

즉, "예쁜 색"을 뽑는 실무 순서는 아래에 가깝다.

| 순서 | 해야 할 일 | 이유 |
|---|---|---|
| 1 | neutral background / surface / text 축 설계 | 대부분의 화면 면적을 차지함 |
| 2 | border / divider / muted text 계층 설계 | 정보 밀도와 정돈감 결정 |
| 3 | brand accent 1개와 보조 accent 범위 제한 | 포인트 남용 방지 |
| 4 | success / warning / danger / info 역할 분리 | 브랜드 색과 상태 색 충돌 방지 |

운영 원칙:

- neutral은 최소 3단계 이상 필요하다. `canvas`, `surface`, `raised surface` 정도는 분리해야 한다.
- border와 text-secondary도 neutral 계열에서 파생해야 안정적이다.
- accent는 기본적으로 `one strong accent + optional secondary accent` 정도가 안전하다.
- background와 text를 모두 중간 명도로 두면 강조축이 사라져 화면이 흐리고 값싸 보이기 쉽다.

- 출처: https://developer.android.com/develop/ui/compose/designsystems/material3, https://carbondesignsystem.com/elements/color/usage, https://tailwindcss.com/docs/colors, https://tailwindcss.com/docs/theme, https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value

---

## 4. semantic color는 "무슨 색인가"보다 "무슨 역할인가"를 먼저 정한다

Atlassian의 token 문서는 color token 이름이 `property`, `role`, `emphasis`, `state` 같은 조합으로 이뤄지고, 의미가 분명한 토큰을 써야 component가 여러 theme에서 재사용된다고 설명한다. Material 3도 `primary`, `onPrimary`, `primaryContainer`, `surface`, `onSurface`, `surfaceVariant`처럼 role 중심으로 체계를 나눈다.

실무에서는 아래처럼 role을 먼저 고정하는 편이 좋다.

| 역할 | 대표 예 | 운영 기준 |
|---|---|---|
| `background` | 앱 바깥 캔버스 | 가장 넓은 면적, 시선 안정용 |
| `surface` | 카드, 패널, 모달 본체 | 콘텐츠를 올리는 기본 판 |
| `surface-raised` | hover card, 팝오버 | base surface보다 분리감 필요 |
| `text-primary` | 제목, 핵심 본문 | 가장 높은 읽기 대비 |
| `text-secondary` | 메타, 설명, 비활성 근처 | 정보 위계 낮춤 |
| `border-subtle` | 구분선, input 외곽 | surface 경계 표현 |
| `accent` | CTA, selected, link | 좁은 범위 강조 |
| `success/warning/danger/info` | 상태 배지, alert, validation | 브랜드 색과 분리된 의미 색 |

안티패턴:

- `blue-500`, `gray-700` 같은 shade 이름이 곧 역할 이름이 되는 것
- brand accent를 success나 selected state까지 겸용하는 것
- hover/pressed/selected/focus를 opacity 한 줄로만 처리하는 것

- 출처: https://atlassian.design/foundations/tokens/design-tokens/, https://developer.android.com/develop/ui/compose/designsystems/material3

---

## 5. surface와 depth는 shadow보다 계층 구조가 먼저다

Material 3는 elevation을 주로 **tonal color overlay**로 표현하고, shadow는 보조적으로 쓴다고 설명한다. dark theme에서도 예전처럼 shadow만으로 elevation을 설명하지 않고 tonal overlay를 사용한다. Atlassian은 dark mode에서 elevation이 shadow보다 **surface color 차이와 그림자 조합**에 더 의존한다고 말한다. Apple은 materials를 겉보기보다 **semantic meaning**에 따라 골라야 한다고 안내한다.

정리하면 depth는 보통 아래 순서로 설계하는 편이 좋다.

1. base surface를 분리한다.
2. 필요한 경우 raised/overlay surface를 한 단계만 더 만든다.
3. border 또는 ring으로 edge를 보정한다.
4. shadow는 마지막에 최소량만 추가한다.

실무 규칙:

- 카드가 많다고 카드마다 큰 shadow를 넣지 않는다.
- section 분리는 whitespace와 background tone 차이로 먼저 해결한다.
- overlay, popover, modal처럼 떠 있어야 하는 것만 shadow를 강하게 쓴다.
- dark theme에서는 shadow가 잘 안 보이므로 surface tone 차이가 더 중요하다.
- "sunken" surface는 제한적으로만 쓰고, 대부분의 depth는 `default / raised / overlay` 3단 정도면 충분하다.

- 출처: https://developer.android.com/develop/ui/compose/designsystems/material3, https://atlassian.design/foundations/elevation/, https://developer.apple.com/design/human-interface-guidelines/materials

---

## 6. accent는 희소할수록 강해진다

Atlassian은 saturated color를 의미 전달과 하이라이트에 쓰고, neutral color를 대부분의 background, text, shape에 적용한다고 설명한다. Material 3의 color system 역시 `primary`, `secondary`, `tertiary`를 제공하지만, 실제 UI에서는 모든 역할을 동시에 크게 쓰지 않는다.

실무 기준:

- accent는 기본 CTA, 현재 선택 항목, 링크, 핵심 데이터 강조에 집중한다.
- 같은 화면에서 saturated accent가 3군데 이상 경쟁하면 집중점이 무너진다.
- badge, pill, chip, chart, icon, link, button이 모두 강한 accent를 쓰면 바로 템플릿 인상이 난다.
- muted accent background와 strong accent foreground를 구분해 써야 한다.

안전한 패턴:

| 상황 | 권장 |
|---|---|
| CTA 버튼 | strong accent fill + high-contrast text |
| selected nav/tab | muted accent surface + accent text/icon |
| info callout | low-chroma surface tint + semantic foreground |
| chart palette | accent 1~2개 + neutral/supportive series |

- 출처: https://carbondesignsystem.com/elements/color/usage, https://developer.android.com/develop/ui/compose/designsystems/material3

---

## 7. contrast는 텍스트만 보는 체크가 아니다

W3C는 일반 텍스트 4.5:1, 큰 텍스트 3:1 대비를 요구한다. Atlassian도 essential UI와 큰 텍스트는 3:1, 작은 텍스트는 4.5:1을 기준으로 본다. Carbon의 component checklist 역시 text 4.5:1, interactive non-text 3:1을 명시한다.

검토 대상:

- text on surface
- icon on surface
- border on surrounding surface
- focus ring on current background
- selected state와 unselected state의 차이
- disabled state가 "안 보임"이 아닌 "덜 강조됨"인지

실무 규칙:

- 색 조합은 component 단위가 아니라 **실제 놓이는 layer pair** 기준으로 본다.
- light theme에서 통과한 조합을 dark theme에 그대로 반전시키면 자주 실패한다.
- border와 shadow를 함께 쓸 때는 border contrast가 실제로 보이는지 따로 본다.
- chart, badge, empty state illustration도 text 외 contrast 이슈가 있다.

- 출처: https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum, https://atlassian.design/foundations/color, https://carbondesignsystem.com/contributing/component-checklist/

---

## 8. OKLCH/HSL은 "보이는 밝기"를 제어하려고 쓰는 도구다

MDN은 CSS `<color>` 값에서 `oklch()`를 지원한다고 설명한다. Tailwind의 기본 palette와 theme variable 예시도 OKLCH를 직접 사용한다. OKLCH의 장점은 perceived lightness를 더 일관되게 다루기 쉬워 tone step을 만들 때 유리하다는 점이다.

실무 해석:

- palette 생성과 tone step 설계는 OKLCH가 유리하다.
- 빠른 프로토타입이나 단순 hue 회전은 HSL이 직관적일 수 있다.
- 최종 시스템은 "어떤 함수로 만들었는가"보다 `tone ladder와 contrast가 일관적인가`가 더 중요하다.

권장 사용처:

| 목적 | 추천 |
|---|---|
| neutral scale, semantic ramp, design token 정의 | OKLCH |
| 간단한 실험, 빠른 hue shift 시도 | HSL |
| 접근성 검증 | 함수가 아니라 실제 contrast 계산 결과 |

- 출처: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value, https://tailwindcss.com/docs/colors, https://tailwindcss.com/docs/theme

---

## 9. 운영 체크리스트

- [ ] neutral surface가 최소 `canvas / surface / raised` 수준으로 나뉘는가
- [ ] 색 이름이 아니라 semantic role 이름으로 관리되는가
- [ ] accent가 CTA, selection, 핵심 강조에만 제한되는가
- [ ] success/warning/danger/info가 브랜드 accent와 분리되는가
- [ ] shadow 없이도 surface hierarchy가 이해되는가
- [ ] dark mode에서 surface 차이와 contrast가 다시 검증되었는가
- [ ] text 4.5:1, large/essential UI 3:1 기준을 충족하는가
- [ ] hover/pressed/selected/focus token이 별도로 설계되어 있는가
- [ ] raw hex나 ad-hoc alpha hack이 시스템 밖으로 새지 않는가

---

## Sources

- https://developer.android.com/develop/ui/compose/designsystems/material3
- https://atlassian.design/foundations/tokens/design-tokens/
- https://atlassian.design/foundations/color
- https://atlassian.design/foundations/elevation/
- https://carbondesignsystem.com/elements/color/usage
- https://carbondesignsystem.com/contributing/component-checklist/
- https://developer.apple.com/design/human-interface-guidelines/materials
- https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value
- https://tailwindcss.com/docs/colors
- https://tailwindcss.com/docs/theme
- https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum
