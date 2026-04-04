# Motion (React) — 예제 모음

기준 날짜: 2026-04-04

---

## 1. 기본 — 마운트 애니메이션

```tsx
import { motion } from "motion/react"

function FadeIn({ children }: { children: React.ReactNode }) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: 0.4 }}
    >
      {children}
    </motion.div>
  )
}
```

- `initial` → `animate`로 전환. 물리 속성(y)은 기본 spring이지만 `duration` 지정 시 tween.
- 출처: https://motion.dev/docs/react

---

## 2. 제스처 — 버튼 인터랙션

```tsx
function AnimatedButton({ children }: { children: React.ReactNode }) {
  return (
    <motion.button
      whileHover={{ scale: 1.05 }}
      whileTap={{ scale: 0.95 }}
      transition={{ type: "spring", stiffness: 400, damping: 17 }}
    >
      {children}
    </motion.button>
  )
}
```

- `whileHover` + `whileTap` 조합으로 네이티브 앱 느낌의 버튼.
- stiffness 높고 damping 적당 → 빠르고 탄력적인 반응.
- 출처: https://motion.dev/docs/react-gestures

---

## 3. Variants + Stagger — 리스트 등장

부모 variant가 자식으로 전파되며, stagger로 순차 등장.

```tsx
import { motion, stagger } from "motion/react"

const container = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: {
      when: "beforeChildren",
      delayChildren: stagger(0.08),
    },
  },
}

const item = {
  hidden: { opacity: 0, y: 20 },
  visible: { opacity: 1, y: 0 },
}

function StaggerList({ items }: { items: string[] }) {
  return (
    <motion.ul variants={container} initial="hidden" animate="visible">
      {items.map((text) => (
        <motion.li key={text} variants={item}>
          {text}
        </motion.li>
      ))}
    </motion.ul>
  )
}
```

- `when: "beforeChildren"` → 부모 먼저 나타난 후 자식 순차 등장.
- 출처: https://motion.dev/docs/react-animation, https://motion.dev/docs/react-transitions

---

## 4. AnimatePresence — 퇴장 애니메이션

```tsx
import { useState } from "react"
import { motion, AnimatePresence } from "motion/react"

function Notification({ id, text }: { id: string; text: string }) {
  return (
    <motion.div
      key={id}
      initial={{ opacity: 0, x: 50 }}
      animate={{ opacity: 1, x: 0 }}
      exit={{ opacity: 0, x: -50 }}
      transition={{ type: "spring", damping: 20 }}
    >
      {text}
    </motion.div>
  )
}

function NotificationStack() {
  const [notifications, setNotifications] = useState<
    { id: string; text: string }[]
  >([])

  return (
    <AnimatePresence mode="popLayout">
      {notifications.map((n) => (
        <Notification key={n.id} {...n} />
      ))}
    </AnimatePresence>
  )
}
```

- `mode="popLayout"` → 퇴장 요소가 레이아웃에서 빠지며 나머지가 즉시 리플로우.
- 고유 `key` 필수 (배열 인덱스 금지).
- 출처: https://motion.dev/docs/react-animate-presence

---

## 5. Layout 애니메이션 — 탭 인디케이터

```tsx
function Tabs({ tabs, activeTab, onSelect }: {
  tabs: string[]
  activeTab: string
  onSelect: (tab: string) => void
}) {
  return (
    <div style={{ display: "flex", gap: 8 }}>
      {tabs.map((tab) => (
        <button
          key={tab}
          onClick={() => onSelect(tab)}
          style={{ position: "relative", padding: "8px 16px" }}
        >
          {tab}
          {activeTab === tab && (
            <motion.div
              layoutId="tab-indicator"
              style={{
                position: "absolute",
                bottom: 0,
                left: 0,
                right: 0,
                height: 2,
                background: "#1976d2",
              }}
              transition={{ type: "spring", bounce: 0.2, duration: 0.4 }}
            />
          )}
        </button>
      ))}
    </div>
  )
}
```

- `layoutId`로 서로 다른 위치의 인디케이터가 공유 전환 애니메이션 수행.
- 출처: https://motion.dev/docs/react-layout-animations

---

## 6. Shared Layout — 카드 ↔ 모달 전환

```tsx
function CardList() {
  const [selected, setSelected] = useState<string | null>(null)

  return (
    <>
      <div style={{ display: "grid", gridTemplateColumns: "repeat(3, 1fr)", gap: 16 }}>
        {items.map((item) => (
          <motion.div
            key={item.id}
            layoutId={`card-${item.id}`}
            onClick={() => setSelected(item.id)}
            style={{ padding: 16, borderRadius: 12, background: "#f5f5f5", cursor: "pointer" }}
          >
            <motion.h3 layoutId={`title-${item.id}`}>{item.title}</motion.h3>
          </motion.div>
        ))}
      </div>

      <AnimatePresence>
        {selected && (
          <motion.div
            layoutId={`card-${selected}`}
            style={{
              position: "fixed",
              top: "10%", left: "10%", right: "10%", bottom: "10%",
              padding: 32, borderRadius: 16, background: "#fff",
              boxShadow: "0 20px 60px rgba(0,0,0,0.3)",
            }}
            onClick={() => setSelected(null)}
          >
            <motion.h3 layoutId={`title-${selected}`}>
              {items.find((i) => i.id === selected)?.title}
            </motion.h3>
            <p>상세 콘텐츠...</p>
          </motion.div>
        )}
      </AnimatePresence>
    </>
  )
}
```

- 카드 → 모달: 같은 `layoutId`로 자연스러운 확대 전환.
- 제목도 별도 `layoutId`로 독립 애니메이션.
- 출처: https://motion.dev/docs/react-layout-animations

---

## 7. Scroll-linked — 읽기 진행 바

```tsx
import { motion, useScroll } from "motion/react"

function ReadingProgress() {
  const { scrollYProgress } = useScroll()

  return (
    <motion.div
      style={{
        position: "fixed",
        top: 0,
        left: 0,
        right: 0,
        height: 3,
        background: "#1976d2",
        transformOrigin: "left",
        scaleX: scrollYProgress,   // MotionValue → re-render 없이 갱신
      }}
    />
  )
}
```

- `scrollYProgress` (0~1)를 `scaleX`에 직접 바인딩.
- ScrollTimeline → 하드웨어 가속.
- 출��: https://motion.dev/docs/react-scroll-animations

---

## 8. Scroll-triggered + Parallax

```tsx
import { motion, useScroll, useTransform } from "motion/react"
import { useRef } from "react"

function ParallaxSection() {
  const ref = useRef(null)
  const { scrollYProgress } = useScroll({
    target: ref,
    offset: ["start end", "end start"],  // 요소가 뷰포트 진입~퇴장
  })
  const y = useTransform(scrollYProgress, [0, 1], [100, -100])

  return (
    <section ref={ref} style={{ position: "relative", overflow: "hidden" }}>
      {/* 배경: 느리게 이동 (패럴랙스) */}
      <motion.img
        src="/bg.jpg"
        style={{ y, position: "absolute", inset: 0 }}
      />
      {/* ��텐츠: 뷰포트 진입 시 페이드인 */}
      <motion.div
        initial={{ opacity: 0, y: 40 }}
        whileInView={{ opacity: 1, y: 0 }}
        viewport={{ once: true }}
        transition={{ duration: 0.6 }}
      >
        <h2>Parallax Section</h2>
      </motion.div>
    </section>
  )
}
```

- `useScroll({ target })` → 특정 요소의 스크롤 진행률 추적.
- `useTransform`으로 진행률을 y 이동 값으로 매핑.
- `viewport={{ once: true }}` → 최초 1회만 트리��.
- 출처: https://motion.dev/docs/react-scroll-animations

---

## 9. MotionValue + useTransform — 커서 추적

React re-render 없이 마우스 위치에 따라 요소가 반응.

```tsx
import { motion, useMotionValue, useTransform, useSpring } from "motion/react"

function CursorFollower() {
  const mouseX = useMotionValue(0)
  const mouseY = useMotionValue(0)

  // 스프링으로 부드러운 추적
  const x = useSpring(mouseX, { stiffness: 300, damping: 30 })
  const y = useSpring(mouseY, { stiffness: 300, damping: 30 })

  // 거리 기반 스케일
  const scale = useTransform(
    [mouseX, mouseY],
    ([mx, my]: number[]) => {
      const dist = Math.sqrt(mx * mx + my * my)
      return 1 + Math.min(dist / 500, 0.3)
    }
  )

  return (
    <div
      onMouseMove={(e) => {
        const rect = e.currentTarget.getBoundingClientRect()
        mouseX.set(e.clientX - rect.left - rect.width / 2)
        mouseY.set(e.clientY - rect.top - rect.height / 2)
      }}
      style={{ position: "relative", width: "100%", height: 400 }}
    >
      <motion.div
        style={{
          x, y, scale,
          width: 60, height: 60, borderRadius: "50%",
          background: "#1976d2",
          position: "absolute", top: "50%", left: "50%",
        }}
      />
    </div>
  )
}
```

- `useMotionValue` → `useSpring` → DOM. React 렌더 사이클 완전 우회.
- `useTransform`에 여러 MotionValue 조합 가능.
- 출��: https://motion.dev/docs/react-motion-value

---

## 10. useAnimate — 명령형 시퀀스

```tsx
import { useAnimate, stagger } from "motion/react"

function SequenceDemo() {
  const [scope, animate] = useAnimate()

  const playSequence = async () => {
    // 1) 제목 등장
    await animate("h2", { opacity: 1, y: 0 }, { duration: 0.4 })
    // 2) 카드 stagger 등장
    await animate(
      ".card",
      { opacity: 1, scale: 1 },
      { delay: stagger(0.1), type: "spring" }
    )
    // 3) CTA 버튼 등장
    await animate(".cta", { opacity: 1 }, { duration: 0.3 })
  }

  return (
    <div ref={scope}>
      <h2 style={{ opacity: 0, transform: "translateY(20px)" }}>Title</h2>
      <div className="card" style={{ opacity: 0, transform: "scale(0.8)" }}>Card 1</div>
      <div className="card" style={{ opacity: 0, transform: "scale(0.8)" }}>Card 2</div>
      <div className="card" style={{ opacity: 0, transform: "scale(0.8)" }}>Card 3</div>
      <button className="cta" style={{ opacity: 0 }} onClick={playSequence}>
        Start
      </button>
    </div>
  )
}
```

- `scope` ref 내부 selector만 대상 (페이지 전체 아님).
- `await`로 순차 실행, `stagger`로 병렬 지연.
- 컴포넌트 언마운트 시 자동 정리.
- 출처: https://motion.dev/docs/react-use-animate

---

## 11. Drag — 스냅 그리드

```tsx
function DragGrid() {
  return (
    <motion.div
      drag
      dragConstraints={{ left: 0, right: 300, top: 0, bottom: 300 }}
      dragElastic={0.1}
      dragTransition={{
        power: 0,
        modifyTarget: (target) => Math.round(target / 50) * 50,  // 50px 그리드 스냅
      }}
      whileDrag={{ scale: 1.1, boxShadow: "0 10px 30px rgba(0,0,0,0.2)" }}
      style={{
        width: 80, height: 80, borderRadius: 12,
        background: "#1976d2", cursor: "grab",
      }}
    />
  )
}
```

- `modifyTarget`으로 관성 끝 위치를 그리드에 스냅.
- `dragElastic: 0.1` → 경계 넘어갈 때 저항감.
- 출처: https://motion.dev/docs/react-gestures

---

## 12. 커스텀 motion 컴포넌트

기존 컴포넌트에 motion 기능을 추가하는 패턴.

```tsx
import { motion } from "motion/react"
import { forwardRef } from "react"

// 기존 컴포넌트 (ref 전달 필수)
const Card = forwardRef<HTMLDivElement, { title: string }>(
  ({ title, ...props }, ref) => (
    <div ref={ref} {...props} style={{ padding: 16, borderRadius: 8, background: "#f5f5f5" }}>
      <h3>{title}</h3>
    </div>
  )
)

// ⚠️ 렌더 함수 밖에서 호출 (안에서 호출하면 매 렌더마다 새 컴포넌트)
const MotionCard = motion.create(Card)

function App() {
  return (
    <MotionCard
      title="Animated Card"
      initial={{ opacity: 0, scale: 0.9 }}
      animate={{ opacity: 1, scale: 1 }}
      whileHover={{ y: -4 }}
    />
  )
}
```

- `forwardRef`로 ref 전달 필수 (React 19에서는 props로 가능).
- `motion.create()`를 **모듈 레벨**에서 호출해야 애니메이션이 깨지지 않음.
- 출처: https://motion.dev/docs/react-motion-component
