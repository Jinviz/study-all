# Motion (React) — 핵심 분석

기준 날짜: 2026-04-04

---

## 1. 개요

Motion(구 Framer Motion)은 React용 프로덕션급 애니메이션 라이브러리.
- Web Animations API + ScrollTimeline 기반 120fps 성능
- 선언적 API: state/props에 연동된 애니메이션
- 물리(spring) 기본, 시각(tween) 선택적

```bash
npm install motion
```
```tsx
import { motion } from "motion/react"
// Server Components 환경:
import * as motion from "motion/react-client"
```

- 출처: https://motion.dev/docs/react

---

## 2. 핵심 개념: motion 컴���넌트

모든 HTML/SVG 요소에 `motion.` 접두사를 붙이면 애니메이션 props 사용 가능.

### 애니메이션 가능 값

| 카테고리 | 예시 |
|---|---|
| CSS 속성 | `opacity`, `filter`, `background-image` |
| 독립 transform | `x`, `y`, `z`, `scale`, `scaleX/Y`, `rotate`, `rotateX/Y/Z`, `skewX/Y` |
| transform origin | `originX`, `originY`, `originZ` |
| 색상 | hex, rgba, hsla, oklch, oklab, color-mix |
| CSS 변수 | `--custom-var` (⚠️ 항상 paint 트리거) |
| 복합 문자열 | `box-shadow`, `display`, `visibility` |
| SVG | `pathLength`, `attrX`, `attrY` |

### 핵심 props

| Prop | 용도 | 기본 동작 |
|---|---|---|
| `initial` | 초기 상태 | 마운트 시 즉시 적용 |
| `animate` | 목표 상태 | 물리 속성→spring, 시각 속성→tween |
| `exit` | 언마운트 애니메이션 | AnimatePresence 필수 |
| `transition` | 타이밍/물리 설정 | 컨텍스트 인식 자동 선택 |
| `variants` | 이름 기반 애니메이션 상태 | 트리 하위로 자동 전파 |
| `style` | MotionValue 및 독립 transform 지원 | React re-render 없이 갱신 |

- 출처: https://motion.dev/docs/react, https://motion.dev/docs/react-animation

---

## 3. Transition 시스템

### 3-1. 타입별 옵션

| 타입 | 용도 | 핵심 옵션 |
|---|---|---|
| **Tween** | 시간 기반 | `duration`(기본 0.3s), `ease`(easeIn/Out/InOut, cubic bezier 등), `times`(keyframe 위치) |
| **Spring (physics)** | 물리 기반 | `stiffness`(기본 1), `damping`(기본 10, 0=무한 진동), `mass`(기본 1), `velocity`, `restSpeed`/`restDelta` |
| **Spring (duration)** | 기간 기반 스프링 | `bounce`(0~1, 기본 0.25), `visualDuration` |
| **Inertia** | 관성/감속 | `power`(기본 0.8), `timeConstant`(���본 700ms), `min`/`max`, `modifyTarget` |

### 3-2. Orchestration

| 옵션 | 기본값 | 용도 |
|---|---|---|
| `delay` | 0 | 시작 지연 (음수=중간부터 시작) |
| `repeat` | 0 | 반복 횟수 (Infinity=무한) |
| `repeatType` | "loop" | loop / reverse / mirror |
| `repeatDelay` | 0 | 반복 간 대기 |
| `when` | false | "beforeChildren" / "afterChildren" |
| `delayChildren` | 0 | 자식 애니메이션 지연 |

### 3-3. 속성별 개별 transition

```tsx
transition={{
  default: { type: "spring" },
  opacity: { ease: "linear" }
}}
```

### 3-4. 전역 transition 설정

```tsx
<MotionConfig transition={{ duration: 0.3 }}>
  {children}
</MotionConfig>
```

- 출처: https://motion.dev/docs/react-transitions

---

## 4. Variants 시스템

이름 기반 애니메이션 상태. 부모→자식으로 자동 전파(propagation).

### 정적 variants

```tsx
const variants = {
  visible: { opacity: 1 },
  hidden: { opacity: 0 },
}
```

### 동적 variants (custom)

```tsx
const variants = {
  visible: (i: number) => ({
    opacity: 1,
    transition: { delay: i * 0.3 },
  }),
}
<motion.div custom={index} variants={variants} />
```

### Stagger

```tsx
const parent = {
  visible: {
    transition: { delayChildren: stagger(0.1, { from: "last" }) }
  },
}
```

- 출처: https://motion.dev/docs/react-animation

---

## 5. 제스처 (Gestures)

### 제스처 props

| Prop | 트리거 | 콜백 |
|---|---|---|
| `whileHover` | 포인터 진입 | `onHoverStart`, `onHoverEnd` |
| `whileTap` | 눌림 (Enter 키 포함) | `onTapStart`, `onTap`, `onTapCancel` |
| `whileFocus` | `:focus-visible` 포커스 | - |
| `whileDrag` | 드래그 중 | `onDragStart`, `onDrag`, `onDragEnd` |
| `whileInView` | 뷰포트 진입 | - |

### Drag 옵션

| 옵션 | 용도 |
|---|---|
| `drag` | `true` / `"x"` / `"y"` (축 제한) |
| `dragConstraints` | 범위 제한 (px 또는 ref) |
| `dragElastic` | 바운스 탄성 (0~1) |
| `dragMomentum` | 관성 (기본 true) |
| `dragTransition` | inertia 옵션 (power, modifyTarget 등) |

### 전파 제어

```tsx
<motion.div propagate={{ tap: false }}>
```

- 출처: https://motion.dev/docs/react-gestures

---

## 6. Layout 애니메이션

### 원리

CSS `transform`으로 위치/크기 변화를 애니메이션. width/height 직접 변경이 아니므로 layout recalculation 회피.

### ��심 props

| Prop | 용도 |
|---|---|
| `layout` | 레이아웃 변화 자동 애니메이션 |
| `layout="position"` | 위치만 애니메이션 (크기 변화 무시, 종횡비 변경 시 유용) |
| `layoutId` | 서로 다른 컴포넌트 간 공유 전환 |
| `layoutScroll` | 스크롤 가능 컨테이너에 추가 |
| `layoutRoot` | 고정 요소에 추가 (페이지 스크롤 보정) |
| `layoutAnchor` | 애니메이션 기준점 ({x: 0~1, y: 0~1}) |

### LayoutGroup

서로 다른 컴포넌트 트리 간 레이아웃 동기화:

```tsx
<LayoutGroup>
  <Accordion />
  <Accordion />
</LayoutGroup>
```

### 자식 왜곡 보정

부모가 scale 애니메이션 시 자식에도 `layout` 추가하면 왜곡 자동 보정. `border-radius`와 `box-shadow`는 `style`로 설정 시 자동 보정.

### layout transition 분리

```tsx
transition={{
  ease: "linear",
  layout: { duration: 0.3 }
}}
```

### 트러블슈팅

| 문제 | 해��� |
|---|---|
| 애니메이션 안 됨 | `display: inline` 확인, re-render 확인 |
| 콘텐츠 늘어남 | 자식에 `layout` 추가 |
| border 늘어남 | `border` 대신 패딩 부모로 교체 |
| 스크롤바 애니메이션 | `scrollbar-gutter: stable` |
| SVG 깨짐 | SVG는 layout 시스템 없음, attribute 직접 애니메이션 |

### vs View Transitions API

| Motion 우위 | View Transitions 우위 |
|---|---|
| 중단 가능, 상호작용 비차단 | 브라우저 네이티브, 경량 |
| 다중 동시 애니메이션 | 단순 크로스페이드에 적합 |
| 상대 딜레이, 스크롤 보정 지원 | - |

- 출���: https://motion.dev/docs/react-layout-animations

---

## 7. AnimatePresence (Exit 애니메이션)

React에서 언마운트 시 DOM에서 바로 제거되지만, AnimatePresence가 `exit` 애니메이션 완료까지 DOM 유지.

### Mode

| Mode | 동작 |
|---|---|
| `"sync"` (기본) | 입/출 동시 진��� |
| `"wait"` | 퇴장 완료 후 입장 시작 |
| `"popLayout"` | 퇴장 요소를 레이아웃에서 pop, 나머지 즉시 리플로우 |

### 필수 규칙

- 직접 자식마다 고유한 `key` prop 필요
- 배열 인덱스를 key로 사용 금지 → 고유 ID 사용

### 관련 hooks

| Hook | 용도 |
|---|---|
| `useIsPresent()` | 컴포넌트가 아직 트리에 있는지 확인 |
| `usePresenceData()` | `custom` prop 데이터 접근 |
| `usePresence()` | `[isPresent, safeToRemove]` 수동 제어 |

- 출처: https://motion.dev/docs/react-animate-presence

---

## 8. Scroll 애니메이션

### 두 가지 방식

| 방식 | 메커니즘 | 용도 |
|---|---|---|
| **Scroll-triggered** | `whileInView` + IntersectionObserver | fade-in, lazy load |
| **Scroll-linked** | `useScroll` + ScrollTimeline | parallax, progress bar |

### useScroll 반환값

| 값 | 단위 |
|---|---|
| `scrollX`, `scrollY` | px (절대 위치) |
| `scrollXProgress`, `scrollYProgress` | 0~1 (진행률) |

### 성능

- ScrollTimeline → 하드웨어 가속 (지원 브라우저)
- IntersectionObserver → 풀링으로 최소 오버헤드

- 출처: https://motion.dev/docs/react-scroll-animations

---

## 9. MotionValue & Hooks

### MotionValue

애니메이션 값의 상태/속도를 추적하는 signal-like 프리미티브. **React re-render 없이 DOM 직접 갱신.**

| 메서드 | 용도 |
|---|---|
| `get()` | 현재 값 |
| `set()` | 값 설정 (다음 프레임에 배치 렌더) |
| `getVelocity()` | 초당 속도 |
| `on(event, cb)` | `change`, `animationStart` 등 구독 |

### 핵심 hooks

| Hook | 용도 |
|---|---|
| `useMotionValue(init)` | MotionValue 생성 |
| `useTransform(mv, input, output)` | 값 매핑 (예: x → opacity) |
| `useSpring(mv \| value)` | 스프링 물리 기반 MotionValue |
| `useAnimate()` | `[scope, animate]` 반환, 명령형 시퀀스 제어 |
| `useScroll()` | 스크롤 위치 MotionValue |
| `useInView(ref)` | 뷰포트 진입 여부 |
| `useMotionValueEvent(mv, event, cb)` | MotionValue 이벤트 구독 |

### useAnimate

```tsx
const [scope, animate] = useAnimate()
// scope를 DOM 요소에 연결 → selector가 scope 자식만 대상
animate("li", { opacity: 1 }, { duration: 0.5 })
// 시퀀스: await로 순차 실행
await animate(scope.current, { opacity: 1 })
await animate("li", { x: 0 })
```

- 컴포넌트 언마운트 시 자동 정리
- `useInView()`/`usePresence()`와 조합 가능

- 출처: https://motion.dev/docs/react-motion-value, https://motion.dev/docs/react-use-animate

---

## 10. 성능 최적화 체크리스트

- [ ] `transform`과 `opacity`만 애니메이션 (compositor 처리 가능)
- [ ] CSS 변수 애니메이션 회피 (항상 paint 트리거)
- [ ] React state 대신 MotionValue 사용 (re-render 방지)
- [ ] `motion.create()`를 렌더 함수 밖에서 호출
- [ ] layout 애니메이션에서 `layoutDependency`로 측정 빈도 감소
- [ ] 스크롤 애니메이션에 ScrollTimeline 하드웨어 가속 활용
- [ ] `layout="position"`으로 불필요한 크기 애니메이션 회피
