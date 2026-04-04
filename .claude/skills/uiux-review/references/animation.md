# Animation Review Checklist

research/uiux/animation/, research/uiux/packages/motion/ 에서 추출한 리뷰 기준.

## Table of Contents

1. [애니메이션 역할](#애니메이션-역할)
2. [접근성 & 안전](#접근성--안전)
3. [성능](#성능)
4. [구현 선택 가이드](#구현-선택-가이드)
5. [Motion 라이브러리 패턴](#motion-라이브러리-패턴)

---

## 애니메이션 역할

애니메이션의 5가지 역할:
- **반응성**: 사용자의 입력이 받아들여졌다는 즉각적 피드백
- **연속성**: 화면 상태가 어떻게 바뀌었는지 공간적으로 설명
- **위계**: 무엇이 열리고, 닫히고, 선택되었는지 우선순위 전달
- **상태 전달**: 로딩, 완료, 실패, 동기화 같은 비동기 상태를 체감 가능하게 표현
- **지각된 성능**: 콘텐츠가 "어디서 왔는지"를 보여 줘 인지 부하와 로딩 체감 비용을 낮춤

### WARNING

- **목적 없는 애니메이션** — 시각적 효과만을 위한 애니메이션. 반응성, 연속성, 위계, 상태 전달, 지각된 성능 중 어느 역할도 하지 않음. → 애니메이션이 해결하는 UX 문제를 명확히 하거나 제거.
- **응답 타이밍 지연** — 클릭, 탭, 드래그 직후 시각적 변화가 시작되지 않음. 사용자는 입력이 무시되었다고 느낌. → 입력 직후 시각적 변화 시작, 애니메이션 중 재입력 시 기존 진행을 이어받거나 새 상태로 재계산.
- **과도한 지속 시간** — 미세 상호작용은 짧고(100-200ms), route/modal 전환은 조금 더 길게(200-300ms). Doherty Threshold: 400ms 이상은 지연으로 인식. → duration보다 response와 easing을 먼저 결정.
- **easing 미적용** — `linear` 또는 easing 없는 애니메이션. 기계적이고 부자연스러움. → 진입: ease-out, 퇴장: ease-in, 이동: ease-in-out. CSS `cubic-bezier` 또는 spring.
- **중단 불가 애니메이션** — 애니메이션 진행 중 사용자 인터랙션으로 중단할 수 없음. → 인터럽트 가능하게 설계 (spring 기반 또는 cancel 지원). "끝날 때까지 잠금"보다 "현재 상태에서 재출발"이 더 자연스럽다.

### INFO

- **overshoot 남용** — 모든 요소에 spring bounce 적용. 시각적 피로. → overshoot는 핵심 인터랙션에만 제한적으로.
- **단순 기본 우선** — 복잡한 orchestration이 필요하지 않은 곳에 stagger, 시퀀스 적용. → 단순한 fade/scale을 기본으로.

---

## 접근성 & 안전

### CRITICAL

- **prefers-reduced-motion 미대응** — reduced motion은 옵션이 아니라 기본 계약이다. W3C는 상호작용으로 유발되는 비필수 애니메이션은 끌 수 있어야 한다고 명시. `@media (prefers-reduced-motion: reduce)` 미적용 시 전정기관 장애 사용자에게 발작/어지러움 유발 가능. → 웹: `@media (prefers-reduced-motion: reduce)` 기본 대응. 앱: OS의 Reduce Motion 설정 존중. 제품 차원: 사이트/앱 내부 "모션 줄이기" 토글 권장.
- **자동 반복 모션** — 사용자 트리거 없이 반복되는 애니메이션 (회전, 깜빡임, 스크롤 배너). pause/stop 컨트롤 없음. WCAG 2.2.2 위반. → 5초 이상 자동 모션은 정지 컨트롤 필수. prefers-reduced-motion 시 자동 모션 비활성화.

Reduced motion 대체 패턴 표:

| 원래 패턴 | 위험 | reduced motion 대체 |
|---|---|---|
| parallax, zoom, large pan | vestibular trigger 가능성 | 정적 배치 + fade (dissolve) |
| card fly-to-cart | 공간 이동이 과함 | 색상/배지/카운트 변화 (color change) |
| scale pulse CTA | 주의 끌기 목적이지만 자극적 | border/highlight/opacity |
| fullscreen page flip | 방향 감각 피로 | 짧은 dissolve 또는 즉시 전환 |

### WARNING

- **깜빡임(flash)** — 초당 3회 이상 깜빡이는 요소. 광과민성 발작 위험. WCAG 2.3.1. → 초당 3회 미만으로 제한하거나 깜빡임 제거.
- **reduced-motion에서 완전 제거** — `prefers-reduced-motion: reduce` 시 애니메이션을 완전히 제거하면 상태 전환 정보 손실. 제거보다 대체가 더 중요하다. → 이동/확대를 opacity 전환으로 대체. 정보성 애니메이션은 정적 대안 제공.

---

## 성능

성능은 체감이 아니라 도구로 본다:
- DevTools Rendering 탭에서 layout/paint 비용 확인
- paint flashing으로 불필요한 repaint 영역 확인
- FPS meter로 dropped frames 비율 확인
- "느려 보인다"보다 "무슨 단계에서 비용이 났는지"를 먼저 확인

### WARNING

- **transform/opacity 외 속성 애니메이션** — `top`, `left`, `width`, `height`, `margin`, `padding` 애니메이션. 레이아웃 재계산(reflow) 트리거. → `transform`(translate, scale, rotate) + `opacity`만 사용.
- **will-change 남용** — `will-change`는 마지막 수단에 가깝다. 모든 애니메이션 요소에 적용하면 GPU 메모리 낭비, 다른 성능 문제 유발 가능. → 렌더링 문제를 실제로 관찰했을 때만 적용, 항상 변할 요소에만 짧게 부여, 변화가 끝나면 제거.
- **CSS vs JS 선택 오류** — 성능 차이보다 제어 필요성이 선택 기준이다.

CSS vs JS 결정 프레임워크:

| 상황 | 우선 선택 | 이유 |
|---|---|---|
| hover/focus/open/close 같은 단순 상태 전환 | CSS transition | 선언적이고 유지보수 비용이 낮음 |
| 반복적이고 미리 정의된 장면 전환 | CSS keyframes | 구조가 단순함 |
| 재생/일시정지/속도/역재생/중간 취소 필요 | WAAPI | playback 제어가 쉬움 |
| gesture-driven, physics-like, state coupling 필요 | JS/WAAPI/앱 런타임 API | 입력과 실시간으로 결합 가능 |

---

## 구현 선택 가이드

### 웹

| 목적 | 우선 수단 | 비고 |
|---|---|---|
| 버튼/필드/토글 상태 변화 | CSS transition | 가장 싼 기본값 |
| staged animation, looping motif | CSS keyframes | decorative loop는 최소화 |
| 재생 제어, 중간 취소, 속도 변경 | WAAPI | `play()`, `pause()`, `reverse()`, `updatePlaybackRate()` |
| SPA/MPA 화면 전환 | View Transition API | progressive enhancement 전제 |
| reduced motion 대응 | `prefers-reduced-motion` | CSS와 JS 모두 연결 |

### 앱 (Android Compose)

| 목적 | 권장 API 예 |
|---|---|
| 등장/퇴장 | `AnimatedVisibility` |
| content switch | `AnimatedContent`, `Crossfade` |
| size 변화 | `Modifier.animateContentSize` |
| 독립 속성 변화 | `animate*AsState` |
| 다중 속성 동기 전환 | `updateTransition` |
| gesture-driven animation | `Animatable` + `animateTo()` / `snapTo()` |

---

## Motion 라이브러리 패턴

### WARNING

- **AnimatePresence 미사용** — 조건부 렌더링에서 퇴장 애니메이션 없이 즉시 사라짐. 사용자가 무엇이 변했는지 인지 어려움. → `<AnimatePresence>` + `exit` prop으로 퇴장 애니메이션.
- **layout 애니메이션 미활용** — 목록 순서 변경, 필터링 시 요소가 순간이동. → `layout` prop으로 자연스러운 위치 전환.
- **variants 미사용** — 부모-자식 간 애니메이션 조율이 필요한데 각 요소에 개별 animate 적용. → `variants` + `when: "beforeChildren"` / `staggerChildren`으로 orchestration.

### INFO

- **layoutId 미활용** — 리스트 → 상세 전환에서 공유 요소가 별개로 마운트/언마운트. → `layoutId`로 공유 레이아웃 전환.
- **useInView 미활용** — 스크롤 시 요소 등장에 IntersectionObserver를 수동 설정. → `useInView` 또는 `whileInView`로 간소화.
