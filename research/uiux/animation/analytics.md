# UI/UX Animation — 핵심 분석

기준 날짜: 2026-04-04

## 1. 애니메이션의 역할: 장식보다 맥락 전달

애니메이션은 "예쁘게 보이기 위한 효과"보다 아래 역할을 수행할 때 가치가 크다.

- **반응성**: 사용자의 입력이 받아들여졌다는 즉각적 피드백
- **연속성**: 화면 상태가 어떻게 바뀌었는지 공간적으로 설명
- **위계**: 무엇이 열리고, 닫히고, 선택되었는지 우선순위 전달
- **상태 전달**: 로딩, 완료, 실패, 동기화 같은 비동기 상태를 체감 가능하게 표현
- **지각된 성능**: 콘텐츠가 "어디서 왔는지"를 보여 줘 인지 부하와 로딩 체감 비용을 낮춤

실무 판단 기준:

- 애니메이션을 제거해도 정보 구조와 상호작용이 그대로 이해된다면, 그 애니메이션은 **장식성**이 크다.
- 장식성 애니메이션은 reduced motion 대응 시 가장 먼저 줄이거나 제거한다.
- 반대로 전환 관계를 설명하는 애니메이션은 **짧고 단순한 형태로 축소**해서 유지하는 편이 낫다.

- 출처: https://developer.apple.com/videos/play/wwdc2018/803/, https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API, https://web.dev/articles/prefers-reduced-motion

## 2. 좋은 애니메이션의 공통 원칙

### 2-1. 즉각 반응하고 중간에 끊을 수 있어야 한다

Apple은 fluid interface의 핵심을 "response"와 "constant redirection"으로 설명한다. 입력 지연이 있으면 인터페이스가 도구처럼 느껴지지 않고, 사용자가 마음을 바꿨을 때 기존 애니메이션이 끝날 때까지 기다리게 하면 사고 흐름이 끊긴다.

- 클릭, 탭, 드래그 직후 시각적 변화가 시작되어야 한다
- 애니메이션 중 재입력 시 기존 진행을 이어받거나 취소하고 새 상태로 재계산해야 한다
- "끝날 때까지 잠금"보다 "현재 상태에서 재출발"이 더 자연스럽다

- 출처: https://developer.apple.com/videos/play/wwdc2018/803/

### 2-2. 연속성은 인지 부하를 줄인다

MDN은 View Transition API의 목적을 "인지 부하 감소, 컨텍스트 유지, 지각된 로딩 지연 감소"로 설명한다. 즉, 전환은 단순 이동 효과가 아니라 **이전 상태와 다음 상태의 관계 설명**이어야 한다.

- 카드 클릭 후 상세 화면이 뜰 때, 어디서 출발했는지 보여 준다
- 필터 변경 후 리스트가 재배열될 때, 무엇이 사라지고 남았는지 드러낸다
- 탭/패널 전환 시 전체 페이지를 흔들기보다 바뀐 영역만 강조한다

- 출처: https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API

### 2-3. 기본값은 단순해야 하고, 과한 탄성은 예외다

Apple은 스프링 계열 모션을 튜닝할 때 기본 출발점으로 **100% damping, no overshoot**를 권장한다. 바운스는 "항상 더 좋은 재미 요소"가 아니라, 실제 제스처에 관성이 있거나 추가 affordance를 전달할 때만 기능적으로 쓴다.

- 기본은 overshoot 없는 짧은 전환
- 바운스는 swipe-dismiss, drag-release처럼 운동량이 있는 제스처에서만 검토
- 탭, hover, 토글 같은 정지형 입력에는 과한 탄성이 오히려 방해가 된다

- 출처: https://developer.apple.com/videos/play/wwdc2018/803/

### 2-4. duration보다 response와 easing을 먼저 본다

Apple은 elastic behavior를 설명할 때 duration보다 **response**와 **damping** 관점이 유용하다고 말한다. 웹에서도 같은 원칙이 통한다. 실무에서는 "몇 ms인가?"보다 아래를 먼저 결정하는 편이 안전하다.

- 이 모션이 즉시 반응해야 하는가
- 사용자의 입력을 따라가야 하는가
- 위치 이동인지, opacity 변화인지, 상태 강조인지
- 전환이 끝났을 때 어떤 상태가 남아야 하는가

실무 추론:

- 미세 상호작용은 짧고, route/modal 전환은 조금 더 길게
- 크고 복잡한 이동보다 opacity/transform 조합이 안정적
- 동일한 목적의 애니메이션은 제품 전반에서 일관된 response/easing 계열을 유지

위 항목은 Apple의 response/damping 관점과 web.dev의 성능 가이드를 결합한 운영 원칙이다.

- 출처: https://developer.apple.com/videos/play/wwdc2018/803/, https://web.dev/articles/animations-guide

## 3. 접근성과 안전성

### 3-1. reduced motion은 옵션이 아니라 기본 계약이다

MDN과 web.dev는 `prefers-reduced-motion`을 통해 사용자가 **비필수 모션을 줄이거나 제거**하길 원한다는 신호를 제공한다고 설명한다. W3C는 상호작용으로 유발되는 비필수 애니메이션은 끌 수 있어야 한다고 명시한다.

- 웹: `@media (prefers-reduced-motion: reduce)`를 기본 대응선으로 사용
- 앱: OS의 Reduce Motion / Remove animations 설정을 존중
- 제품 차원: 사이트/앱 내부의 "모션 줄이기" 토글이 있으면 더 안전

- 출처: https://developer.mozilla.org/en-US/docs/Web/CSS/%40media/prefers-reduced-motion, https://web.dev/articles/prefers-reduced-motion, https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html

### 3-2. 제거보다 대체가 더 중요하다

reduced motion은 "모든 애니메이션 제거"와 동일하지 않다. MDN은 scaling 애니메이션을 dissolve로 바꾸는 예시를 제공한다. W3C도 essential motion은 허용하지만 unnecessary motion은 줄이거나 끄라고 설명한다.

권장 대체 패턴:

| 원래 패턴 | 위험 | reduced motion 대체 |
|---|---|---|
| parallax, zoom, large pan | vestibular trigger 가능성 | 정적 배치 + fade |
| card fly-to-cart | 공간 이동이 과함 | 색상/배지/카운트 변화 |
| scale pulse CTA | 주의 끌기 목적이지만 자극적 | border/highlight/opacity |
| fullscreen page flip | 방향 감각 피로 | 짧은 dissolve 또는 즉시 전환 |

- 출처: https://developer.mozilla.org/en-US/docs/Web/CSS/%40media/prefers-reduced-motion, https://web.dev/articles/prefers-reduced-motion, https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html

### 3-3. 자동 이동과 flashing은 별도 규칙이 있다

W3C 기준:

- 자동으로 시작되고 5초 이상 지속되는 moving/blinking/scrolling 정보는 **pause, stop, hide** 수단이 필요하다
- 1초에 3회 초과 flashing은 피해야 한다
- flashing은 사용자가 끄기 전에 발작 유발이 가능하므로 "나중에 끄게 하자"로 해결되지 않는다

운영 원칙:

- 무한 루프 decorative animation은 기본 금지에 가깝게 본다
- skeleton, marquee, ticker, autoplay motion은 중지 수단 또는 종료 시점을 둔다
- loading indicator도 장기 지속 시 정적 progress text나 percentage를 함께 제공한다

- 출처: https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html, https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html

### 3-4. 보이지 않게 만드는 것과 제거하는 것은 다르다

Android Compose 문서는 alpha 애니메이션만 적용하면 요소가 composition과 layout 공간에 남아 screen reader가 여전히 인식할 수 있다고 설명한다. 실제로 "사라지는 것처럼 보이게" 할지, "실제로 제거"할지 구분이 필요하다.

- 시맨틱/포커스/스크린리더 대상도 함께 제거해야 하면 `AnimatedVisibility` 계열이 적합
- 단순 시각 강조만 필요하면 opacity 변화만으로 충분할 수 있음
- 웹에서도 `opacity: 0`만으로는 focusable/accessible state가 남을 수 있으므로 DOM/ARIA/state를 함께 설계해야 함

- 출처: https://developer.android.com/develop/ui/compose/animation/quick-guide

## 4. 성능 규칙

### 4-1. `transform`과 `opacity`를 기본값으로 둔다

web.dev는 고성능 CSS 애니메이션의 기본 권장 속성으로 `transform`과 `opacity`를 제시한다. 같은 문서에서 layout/paint를 유발하는 속성은 가능하면 피하라고 안내한다.

- 이동: `top/left`보다 `transform: translate(...)`
- 확대/축소: `width/height`보다 `transform: scale(...)`
- 나타남/사라짐: `display` 토글 직전/직후를 제외하면 `opacity`

- 출처: https://web.dev/articles/animations-guide

### 4-2. `will-change`는 마지막 수단에 가깝다

web.dev는 `will-change`가 새 레이어 생성에 도움 될 수 있지만, 다른 성능 문제를 만들 수 있으므로 조기 최적화 수단으로 쓰지 말라고 경고한다.

- 렌더링 문제를 실제로 관찰했을 때만 적용
- 항상 변할 요소에만 짧게 부여
- 변화가 끝나면 제거

- 출처: https://web.dev/articles/animations-guide

### 4-3. CSS와 JS 중 무엇이 빠른가보다, 어떤 제어가 필요한가가 중요하다

MDN은 대부분의 경우 CSS 기반 애니메이션과 `requestAnimationFrame()` 기반 JS 애니메이션 사이에 본질적 성능 차이가 크지 않다고 설명한다. 따라서 선택 기준은 "무엇이 더 빠르다"보다 **누가 상태를 제어해야 하는가**다.

| 상황 | 우선 선택 | 이유 |
|---|---|---|
| hover/focus/open/close 같은 단순 상태 전환 | CSS transition | 선언적이고 유지보수 비용이 낮음 |
| 반복적이고 미리 정의된 장면 전환 | CSS keyframes | 구조가 단순함 |
| 재생/일시정지/속도/역재생/중간 취소 필요 | WAAPI | playback 제어가 쉬움 |
| gesture-driven, physics-like, state coupling 필요 | JS/WAAPI/앱 런타임 API | 입력과 실시간으로 결합 가능 |

- 출처: https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/CSS_JavaScript_animation_performance, https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API/Using_the_Web_Animations_API

### 4-4. 성능은 체감이 아니라 도구로 본다

web.dev는 DevTools로 layout, paint, dropped frames를 확인하라고 권장한다.

- 렌더링 요약에 Rendering 비용이 뜨는지 확인
- paint flashing으로 불필요한 repaint 영역 확인
- FPS meter로 dropped frames 비율 확인

문서형 리서치 기준 운영 원칙:

- "느려 보인다"보다 "무슨 단계에서 비용이 났는지"를 먼저 확인
- route transition 문제는 layout/paint/composite 중 어디에서 손실이 발생하는지 분리

- 출처: https://web.dev/articles/animations-guide

## 5. 구현 선택 가이드

### 5-1. 웹

| 목적 | 우선 수단 | 비고 |
|---|---|---|
| 버튼/필드/토글 상태 변화 | CSS transition | 가장 싼 기본값 |
| staged animation, looping motif | CSS keyframes | decorative loop는 최소화 |
| 재생 제어, 중간 취소, 속도 변경 | WAAPI | `play()`, `pause()`, `reverse()`, `updatePlaybackRate()` |
| SPA/MPA 화면 전환 | View Transition API | progressive enhancement 전제 |
| reduced motion 대응 | `prefers-reduced-motion` | CSS와 JS 모두 연결 |

MDN은 View Transition API가 SPA와 MPA 모두에서 서로 다른 view 간 애니메이션 전환을 쉽게 만들 수 있게 해 준다고 설명한다. 또한 web.dev는 same-document view transitions가 **2025-10-14 기준 Baseline Newly Available**이라고 밝혔다.

운영 원칙:

- route 전환 전체를 애니메이션하기 전에, 정말 컨텍스트 설명이 필요한지 먼저 검토
- 지원 여부가 불안정한 기능은 fallback 없는 필수 UX로 두지 않음
- reduced motion 사용자는 transition duration을 사실상 제거하거나 dissolve 수준으로 축소

- 출처: https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API, https://web.dev/blog/same-document-view-transitions-are-now-baseline-newly-available

### 5-2. 앱

Android Compose 문서는 use case별로 API를 고르라고 안내한다.

| 목적 | 권장 API 예 |
|---|---|
| 등장/퇴장 | `AnimatedVisibility` |
| content switch | `AnimatedContent`, `Crossfade` |
| size 변화 | `Modifier.animateContentSize` |
| 독립 속성 변화 | `animate*AsState` |
| 다중 속성 동기 전환 | `updateTransition` |
| gesture-driven animation | `Animatable` + `animateTo()` / `snapTo()` |
| art-based animation | `AnimatedVectorDrawable`, 필요 시 Lottie |

실무적으로는 웹과 동일하게 "전환의 의미"가 먼저고, API는 그다음이다.

- 출처: https://developer.android.com/develop/ui/compose/animation/quick-guide, https://developer.android.com/develop/ui/compose/animation/choose-api

## 6. 리뷰 체크리스트

- [ ] 이 모션은 상태 변화나 관계 설명에 실제로 기여하는가?
- [ ] 제거했을 때 UX가 유지된다면 decorative motion으로 분류했는가?
- [ ] 입력 직후 반응이 시작되고, 중간에 끊거나 방향 전환할 수 있는가?
- [ ] 큰 pan/zoom/parallax 대신 더 안전한 대체 표현을 검토했는가?
- [ ] `prefers-reduced-motion` 또는 플랫폼 motion preference를 존중하는가?
- [ ] 5초 이상 자동 이동/깜박임 콘텐츠에 pause/stop/hide가 있는가?
- [ ] flashing이 1초 3회를 넘지 않는가?
- [ ] 이동/등장/퇴장에 `transform`/`opacity`를 우선 사용했는가?
- [ ] `will-change`를 근거 없이 상시 적용하지 않았는가?
- [ ] DOM/시맨틱 제거가 필요한데 단순 `opacity: 0`로 끝내지 않았는가?

## Sources

- https://developer.apple.com/videos/play/wwdc2018/803/
- https://developer.android.com/develop/ui/compose/animation/quick-guide
- https://developer.android.com/develop/ui/compose/animation/choose-api
- https://web.dev/articles/prefers-reduced-motion
- https://developer.mozilla.org/en-US/docs/Web/CSS/%40media/prefers-reduced-motion
- https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html
- https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html
- https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html
- https://web.dev/articles/animations-guide
- https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/CSS_JavaScript_animation_performance
- https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API/Using_the_Web_Animations_API
- https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API
- https://web.dev/blog/same-document-view-transitions-are-now-baseline-newly-available
