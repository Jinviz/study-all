# UI/UX Animation — 예제 모음

기준 날짜: 2026-04-04

## 1. 버튼 피드백: 이동은 작게, reduced motion에서는 색상만 남기기

작은 버튼 피드백은 "눌렸다"는 반응만 전달하면 된다. 큰 scale/pulse 대신 짧은 `transform`과 shadow 변화로 충분하다.

```html
<button class="save-button">Save</button>
```

```css
.save-button {
  transition:
    transform 140ms ease-out,
    box-shadow 140ms ease-out,
    background-color 140ms ease-out;
}

.save-button:hover {
  transform: translateY(-1px);
  box-shadow: 0 8px 18px rgb(0 0 0 / 0.12);
}

.save-button:active {
  transform: translateY(0);
  box-shadow: 0 2px 6px rgb(0 0 0 / 0.14);
}

@media (prefers-reduced-motion: reduce) {
  .save-button {
    transition:
      box-shadow 80ms linear,
      background-color 80ms linear;
  }

  .save-button:hover,
  .save-button:active {
    transform: none;
  }
}
```

포인트:

- 이동량은 최소화하고 즉각 반응만 남긴다
- reduced motion에서는 위치 이동을 제거하고 색상/그림자만 유지한다

- 출처: https://developer.mozilla.org/en-US/docs/Web/CSS/%40media/prefers-reduced-motion, https://web.dev/articles/animations-guide

## 2. reduced motion 대체: scale 대신 dissolve 사용

MDN 예시처럼 문제 되는 scale 계열 모션은 opacity 계열로 대체하는 편이 안전하다.

```css
.promo-badge {
  animation: pulse 900ms linear infinite both;
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.08); }
  100% { transform: scale(1); }
}

@media (prefers-reduced-motion: reduce) {
  .promo-badge {
    animation: dissolve 1800ms linear infinite both;
  }
}

@keyframes dissolve {
  0% { opacity: 1; }
  50% { opacity: 0.55; }
  100% { opacity: 1; }
}
```

포인트:

- 같은 "주의 환기" 목적을 유지하면서 vestibular trigger 가능성을 낮춘다
- 제품 전체에서 pulse 계열을 쓴다면 reduced motion variant를 함께 설계해야 한다

- 출처: https://developer.mozilla.org/en-US/docs/Web/CSS/%40media/prefers-reduced-motion, https://web.dev/articles/prefers-reduced-motion

## 3. View Transition API: SPA 전환을 progressive enhancement로 감싸기

route 또는 panel 전환이 실제로 컨텍스트 설명에 도움이 될 때만 사용한다. 지원하지 않거나 reduced motion인 경우에는 즉시 전환한다.

```js
const prefersReducedMotion = window.matchMedia(
  "(prefers-reduced-motion: reduce)"
).matches;

function renderProduct(id) {
  document.querySelector("[data-view='content']").textContent =
    "Product " + id;
}

function navigateProduct(id) {
  const update = () => renderProduct(id);

  if (prefersReducedMotion || !document.startViewTransition) {
    update();
    return;
  }

  document.startViewTransition(update);
}
```

```css
::view-transition-old(root),
::view-transition-new(root) {
  animation-duration: 180ms;
  animation-timing-function: ease-out;
}

@media (prefers-reduced-motion: reduce) {
  ::view-transition-old(root),
  ::view-transition-new(root) {
    animation-duration: 1ms;
  }
}
```

포인트:

- View Transition은 fallback이 있어야 안전하다
- 전환이 목적이 아니라 관계 설명이 목적이다
- reduced motion이면 거의 즉시 전환으로 낮춘다

- 출처: https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API, https://web.dev/blog/same-document-view-transitions-are-now-baseline-newly-available

## 4. WAAPI: 중간 취소와 최종 상태 고정이 필요한 경우

모달, drawer, toast처럼 "재생/취소/역전환"이 필요한 경우 WAAPI가 CSS보다 다루기 쉽다. 최종 상태를 남길 때는 indefinite `fill: forwards`보다 `commitStyles()` 후 정리하는 편이 낫다.

```js
let currentAnimation;

async function openSheet(sheet) {
  currentAnimation?.cancel();

  const animation = sheet.animate(
    [
      { transform: "translateY(12px)", opacity: 0 },
      { transform: "translateY(0)", opacity: 1 }
    ],
    {
      duration: 180,
      easing: "ease-out",
      fill: "both"
    }
  );

  currentAnimation = animation;

  try {
    await animation.finished;
    animation.commitStyles();
  } finally {
    animation.cancel();
    if (currentAnimation === animation) currentAnimation = undefined;
  }
}
```

포인트:

- 새 입력이 들어오면 기존 애니메이션을 취소하고 현재 상태 기준으로 다시 시작
- 최종 상태 유지 때문에 `forwards`를 영구 유지하지 않는다

- 출처: https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API/Using_the_Web_Animations_API

## 5. 전역 reduced motion 신호를 JS 애니메이션에도 연결하기

CSS만으로 제어되지 않는 애니메이션이 있으면 JS에서도 preference 변경을 구독해야 한다.

```js
const mediaQuery = window.matchMedia("(prefers-reduced-motion: reduce)");

function syncMotionPreference() {
  document.getAnimations().forEach((animation) => {
    if (mediaQuery.matches) {
      animation.updatePlaybackRate(0.5);
    } else {
      animation.updatePlaybackRate(1);
    }
  });
}

syncMotionPreference();
mediaQuery.addEventListener("change", syncMotionPreference);
```

주의:

- 모든 애니메이션을 "느리게" 만드는 것이 항상 정답은 아니다
- 비필수 모션은 느리게보다 **제거 또는 대체**가 우선이다
- 이 패턴은 사이트 전체 애니메이션 속도 제어가 필요할 때만 쓴다

- 출처: https://web.dev/articles/prefers-reduced-motion, https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API/Using_the_Web_Animations_API

## 6. Compose: 실제 제거가 필요하면 `AnimatedVisibility`

Android Compose 문서 기준으로, 단순 alpha 애니메이션은 요소가 composition에 남아 접근성 도구가 계속 인식할 수 있다. 보이기/숨기기 의미 자체가 중요하면 `AnimatedVisibility`가 더 안전하다.

```kotlin
var visible by remember { mutableStateOf(true) }

AnimatedVisibility(
    visible = visible,
    enter = fadeIn() + expandVertically(),
    exit = fadeOut() + shrinkVertically()
) {
    FilterPanel()
}
```

반대로 아래 패턴은 "보이지 않는 척"만 하고 실제로는 남아 있을 수 있다.

```kotlin
val alpha by animateFloatAsState(
    targetValue = if (visible) 1f else 0f,
    label = "alpha"
)

Box(
    modifier = Modifier.graphicsLayer { this.alpha = alpha }
) {
    FilterPanel()
}
```

포인트:

- 접근성/포커스/레이아웃까지 함께 사라져야 하면 `AnimatedVisibility`
- 시각적 강조만 필요하면 alpha도 가능하지만 semantics를 따로 확인

- 출처: https://developer.android.com/develop/ui/compose/animation/quick-guide, https://developer.android.com/develop/ui/compose/animation/choose-api

## 7. 안티패턴: `top/left`로 움직이기

web.dev 권장대로 위치 이동은 `top/left`보다 `transform`을 우선한다.

```css
/* Bad */
.toast {
  position: absolute;
  top: 16px;
  left: 16px;
  animation: toast-move 220ms ease-out;
}

@keyframes toast-move {
  from {
    top: -24px;
    opacity: 0;
  }
  to {
    top: 16px;
    opacity: 1;
  }
}
```

```css
/* Good */
.toast {
  position: absolute;
  top: 16px;
  left: 16px;
  animation: toast-enter 220ms ease-out;
}

@keyframes toast-enter {
  from {
    transform: translateY(-24px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}
```

포인트:

- 같은 시각 효과라도 layout 비용이 달라진다
- 성능 문제는 감으로 보지 말고 DevTools로 layout/paint를 확인한다

- 출처: https://web.dev/articles/animations-guide

## Sources

- https://developer.mozilla.org/en-US/docs/Web/CSS/%40media/prefers-reduced-motion
- https://web.dev/articles/prefers-reduced-motion
- https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API
- https://web.dev/blog/same-document-view-transitions-are-now-baseline-newly-available
- https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API/Using_the_Web_Animations_API
- https://developer.android.com/develop/ui/compose/animation/quick-guide
- https://developer.android.com/develop/ui/compose/animation/choose-api
- https://web.dev/articles/animations-guide
