# Animation Review Checklist

research/uiux/animation/, research/uiux/packages/motion/ 에서 추출한 리뷰 기준.

## Table of Contents

1. [애니메이션 역할](#애니메이션-역할)
2. [접근성 & 안전](#접근성--안전)
3. [성능](#성능)
4. [Motion 라이브러리 패턴](#motion-라이브러리-패턴)

---

## 애니메이션 역할

### WARNING

- **목적 없는 애니메이션** — 시각적 효과만을 위한 애니메이션. 피드백, 연속성, 계층, 상태 전환, 체감 성능 중 어느 역할도 하지 않음. → 애니메이션이 해결하는 UX 문제를 명확히 하거나 제거.
- **과도한 지속 시간** — 전환 애니메이션이 300ms를 초과. 사용자 흐름을 차단. Doherty Threshold: 400ms 이상은 지연으로 인식. → 200-300ms 권장. 마이크로인터랙션은 100-200ms.
- **easing 미적용** — `linear` 또는 easing 없는 애니메이션. 기계적이고 부자연스러움. → 진입: ease-out, 퇴장: ease-in, 이동: ease-in-out. CSS `cubic-bezier` 또는 spring.
- **중단 불가 애니메이션** — 애니메이션 진행 중 사용자 인터랙션으로 중단할 수 없음. → 인터럽트 가능하게 설계 (spring 기반 또는 cancel 지원).

### INFO

- **overshoot 남용** — 모든 요소에 spring bounce 적용. 시각적 피로. → overshoot는 핵심 인터랙션에만 제한적으로.
- **단순 기본 우선** — 복잡한 orchestration이 필요하지 않은 곳에 stagger, 시퀀스 적용. → 단순한 fade/scale을 기본으로.

---

## 접근성 & 안전

### CRITICAL

- **prefers-reduced-motion 미대응** — `@media (prefers-reduced-motion: reduce)` 미적용. 전정기관 장애 사용자에게 발작/어지러움 유발 가능. → transform/position 이동은 opacity 전환으로 대체. 완전 제거가 아닌 대체 제공.
- **자동 반복 모션** — 사용자 트리거 없이 반복되는 애니메이션 (회전, 깜빡임, 스크롤 배너). pause/stop 컨트롤 없음. WCAG 2.2.2 위반. → 5초 이상 자동 모션은 정지 컨트롤 필수. prefers-reduced-motion 시 자동 모션 비활성화.

### WARNING

- **깜빡임(flash)** — 초당 3회 이상 깜빡이는 요소. 광과민성 발작 위험. WCAG 2.3.1. → 초당 3회 미만으로 제한하거나 깜빡임 제거.
- **reduced-motion에서 완전 제거** — `prefers-reduced-motion: reduce` 시 애니메이션을 완전히 제거하면 상태 전환 정보 손실. → 이동/확대를 opacity 전환으로 대체. 정보성 애니메이션은 정적 대안 제공.

---

## 성능

### WARNING

- **transform/opacity 외 속성 애니메이션** — `top`, `left`, `width`, `height`, `margin`, `padding` 애니메이션. 레이아웃 재계산(reflow) 트리거. → `transform`(translate, scale, rotate) + `opacity`만 사용.
- **will-change 남용** — 모든 애니메이션 요소에 `will-change` 적용. GPU 메모리 낭비. → 실제 성능 문제가 있는 요소에만, 애니메이션 직전 추가/직후 제거.
- **JS 애니메이션 오용** — CSS로 충분한 간단한 전환(hover, focus)에 JS 라이브러리 사용. → CSS transition/animation으로 충분하면 CSS 우선. 스크롤 연동, 제스처, 복잡한 시퀀스는 JS(Motion/WAAPI).

---

## Motion 라이브러리 패턴

### WARNING

- **AnimatePresence 미사용** — 조건부 렌더링에서 퇴장 애니메이션 없이 즉시 사라짐. 사용자가 무엇이 변했는지 인지 어려움. → `<AnimatePresence>` + `exit` prop으로 퇴장 애니메이션.
- **layout 애니메이션 미활용** — 목록 순서 변경, 필터링 시 요소가 순간이동. → `layout` prop으로 자연스러운 위치 전환.
- **variants 미사용** — 부모-자식 간 애니메이션 조율이 필요한데 각 요소에 개별 animate 적용. → `variants` + `when: "beforeChildren"` / `staggerChildren`으로 orchestration.

### INFO

- **layoutId 미활용** — 리스트 → 상세 전환에서 공유 요소가 별개로 마운트/언마운트. → `layoutId`로 공유 레이아웃 전환.
- **useInView 미활용** — 스크롤 시 요소 등장에 IntersectionObserver를 수동 설정. → `useInView` 또는 `whileInView`로 간소화.
