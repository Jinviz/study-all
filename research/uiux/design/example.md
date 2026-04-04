# Design Reference — 예제 모음

기준 날짜: 2026-04-04

---

## 1. Linear 스타일 — 다크 SaaS 랜딩 구조

Linear, Raycast, Vercel 등이 공유하는 패턴.

```
┌────────────────────────────��────────────┐
│  Logo          Nav (3~4개)      CTA     │  ← 최소 네비게이션
├─────────────────────────────────────────┤
│                                         │
│         대형 볼드 헤드라인 (1줄)          │  ← 핵심 메시지 즉시 전달
│         서브 텍스트 (1~2줄)              │
│         [Primary CTA]  [Ghost CTA]      │  ← CTA 최대 2개
│                                         │
│         ┌─────────────────────┐         │
│         │  제품 스크린샷/영상   │         │  ← 히어로 비주얼
│         └─────────────────────┘         │
│                                         │
├─────────────────────────────────────────┤
│  Feature 1    Feature 2    Feature 3    │  ← 수평 그리드 (아이콘 + 짧은 설명)
├─────────────────────────────────────────┤
│                                         │
│  Feature Deep Dive (텍스트 좌 + 이미지 우)│  ← 좌우 교대 배치
│  Feature Deep Dive (이미지 좌 + 텍스트 우)│
│                                         │
├─────────────────────────────────────────┤
│  Social Proof (로고 나열 또는 인용)       │
├─────────────────────────────────────────┤
│  CTA 반복 (헤드라인 + 버튼)              │  ← 마지막 전환 기회
├─────────────────────────────────────────┤
│  Footer (최소한의 링크)                   │
└─────────────────────────────────────────┘
```

- 핵심: 일직선 흐름, 지그재그 최소, 여백 넉넉, CTA 반복
- 출처: https://blog.logrocket.com/ux-design/linear-design/

---

## 2. Linear 스타일 — CSS 토큰 예시

```css
/* Linear 스타일 다크 테마 토큰 */
:root {
  /* 배경 */
  --bg-primary: #0a0a0b;        /* 거의 순수 검정 */
  --bg-elevated: #141416;       /* 카드/패널 */
  --bg-hover: #1c1c1f;          /* 호버 상태 */

  /* 텍스트 */
  --text-primary: #ededef;      /* 본문 */
  --text-secondary: #8b8b8e;    /* 보조 */
  --text-tertiary: #5c5c5f;     /* 비활성 */

  /* 액센트 — 극소량만 사용 */
  --accent: #5e6ad2;            /* Linear 퍼플 */
  --accent-hover: #6e7ae2;

  /* 보더 */
  --border: rgba(255, 255, 255, 0.08);
  --border-hover: rgba(255, 255, 255, 0.15);

  /* 타이포 */
  --font-heading: 'Inter Display', sans-serif;
  --font-body: 'Inter', sans-serif;

  /* 간격 스케일 */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;
  --space-12: 48px;
  --space-16: 64px;
  --space-24: 96px;   /* 섹션 간격 */

  /* 그림자 — 미묘하게 */
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.3);
  --shadow-md: 0 4px 12px rgba(0, 0, 0, 0.4);
  --shadow-lg: 0 12px 40px rgba(0, 0, 0, 0.5);

  /* 글래스 */
  --glass-bg: rgba(255, 255, 255, 0.03);
  --glass-blur: blur(20px);
}
```

- Linear은 HSL 대신 LCH를 사용하지만, CSS 토큰 레벨에서��� hex/rgba로 충분.
- 출처: https://linear.app/now/how-we-redesigned-the-linear-ui

---

## 3. Stripe 스타일 — 그라디언트 메시 히어로

Stripe 홈페이지의 시그니처: 흐르는 그라디언트 배경.

```css
.hero-gradient {
  background: linear-gradient(
    135deg,
    #0a2540 0%,      /* 딥 네이비 */
    #425466 30%,
    #635bff 50%,      /* Stripe 퍼플 */
    #00d4ff 70%,
    #7a73ff 100%
  );
  background-size: 400% 400%;
  animation: gradient-flow 8s ease infinite;
}

@keyframes gradient-flow {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}
```

```tsx
// React + Motion으로 스크롤 연동 그라디언트
function StripeHero() {
  const { scrollYProgress } = useScroll()
  const hue = useTransform(scrollYProgress, [0, 1], [220, 280])

  return (
    <motion.section
      style={{
        background: useMotionTemplate`linear-gradient(135deg, hsl(${hue}, 80%, 15%), hsl(${hue}, 60%, 40%))`,
        minHeight: "100vh",
      }}
    >
      <h1>Payments infrastructure for the internet</h1>
    </motion.section>
  )
}
```

- 출처: https://www.marketermilk.com/blog/best-saas-websites

---

## 4. Apple 스타일 — 스크롤 스토리텔링

Apple 제품 페이지 패턴: 풀스크린 섹션 + 스크롤 연동 콘텐츠 등장.

```tsx
import { motion, useScroll, useTransform } from "motion/react"
import { useRef } from "react"

function ProductShowcase() {
  const ref = useRef(null)
  const { scrollYProgress } = useScroll({
    target: ref,
    offset: ["start end", "end start"],
  })

  const opacity = useTransform(scrollYProgress, [0, 0.3, 0.7, 1], [0, 1, 1, 0])
  const scale = useTransform(scrollYProgress, [0, 0.3], [0.8, 1])
  const y = useTransform(scrollYProgress, [0, 0.3], [60, 0])

  return (
    <section
      ref={ref}
      style={{ minHeight: "100vh", display: "grid", placeItems: "center" }}
    >
      <motion.div style={{ opacity, scale, y, textAlign: "center" }}>
        <h2 style={{ fontSize: "clamp(2rem, 5vw, 4.5rem)", fontWeight: 700 }}>
          A magical new way to interact.
        </h2>
        <p style={{ fontSize: "clamp(1rem, 2vw, 1.5rem)", color: "#86868b" }}>
          All-new design. All-day battery life.
        </p>
        <img src="/product.png" alt="Product" style={{ maxWidth: "80%" }} />
      </motion.div>
    </section>
  )
}
```

- 핵심: 섹션 = 1스크린, 콘텐츠가 스크롤에 따라 "나타남", 대형 타이포 + 여백
- 출처: https://www.awwwards.com/

---

## 5. Vercel/Geist 스타일 — 극단적 미니멀

```css
/* Geist-inspired 토큰 */
:root {
  --geist-bg: #000;
  --geist-fg: #fff;
  --geist-gray-100: #111;
  --geist-gray-200: #333;
  --geist-gray-400: #888;
  --geist-gray-900: #eee;
  --geist-font: 'Geist', system-ui, sans-serif;
  --geist-mono: 'Geist Mono', monospace;
  --geist-radius: 6px;
  --geist-border: 1px solid rgba(255, 255, 255, 0.1);
}

/* Vercel 스타일 카드 */
.card {
  background: var(--geist-gray-100);
  border: var(--geist-border);
  border-radius: var(--geist-radius);
  padding: 24px;
  transition: border-color 0.15s ease;
}
.card:hover {
  border-color: rgba(255, 255, 255, 0.25);
}
```

- 검정/흰색 + 모노스페이스. 장식 0. 콘텐츠 = 디자인.
- 출처: https://vercel.com/design

---

## 6. Notion 스타일 — 콘텐츠 중심 미니멀

```css
/* Notion-inspired 라이트 테마 */
:root {
  --notion-bg: #ffffff;
  --notion-bg-hover: #f7f6f3;
  --notion-text: #37352f;
  --notion-text-secondary: #787774;
  --notion-accent: #2eaadc;
  --notion-font: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;

  /* Notion의 핵심: 넉넉한 여백 */
  --page-padding: max(96px, calc((100vw - 720px) / 2));
  --content-width: 720px;
}

.notion-page {
  max-width: var(--content-width);
  margin: 0 auto;
  padding: 0 var(--page-padding);
  line-height: 1.7;
  font-size: 16px;
  color: var(--notion-text);
}

/* 블록 호버 — 편집 가능성 암시 */
.notion-block:hover {
  background: var(--notion-bg-hover);
  border-radius: 3px;
}
```

- 핵심: 720px 콘텐츠 폭, 여백이 곧 디자인, 호버로 편집 가능성 표현
- 출처: https://www.saasframe.io

---

## 7. Bento Grid 레이아웃 — 2025-2026 트렌드

Apple의 피처 그리드에서 시작, SaaS 랜딩에서 유행.

```tsx
function BentoGrid() {
  return (
    <div
      style={{
        display: "grid",
        gridTemplateColumns: "repeat(4, 1fr)",
        gridTemplateRows: "repeat(2, 240px)",
        gap: 16,
        padding: "0 var(--space-8)",
      }}
    >
      {/* 2x2 대형 카드 */}
      <motion.div
        style={{ gridColumn: "1 / 3", gridRow: "1 / 3", ...cardStyle }}
        whileHover={{ scale: 0.98 }}
      >
        <h3>핵심 기능</h3>
        <img src="/feature-main.png" alt="" />
      </motion.div>

      {/* 2x1 카드 */}
      <motion.div style={{ gridColumn: "3 / 5", ...cardStyle }} whileHover={{ scale: 0.98 }}>
        <h3>성능</h3>
        <p>120fps 애니메이션</p>
      </motion.div>

      {/* 1x1 카드 2개 */}
      <motion.div style={cardStyle} whileHover={{ scale: 0.98 }}>
        <h3>보안</h3>
      </motion.div>
      <motion.div style={cardStyle} whileHover={{ scale: 0.98 }}>
        <h3>통합</h3>
      </motion.div>
    </div>
  )
}

const cardStyle = {
  background: "#141416",
  borderRadius: 16,
  padding: 24,
  border: "1px solid rgba(255,255,255,0.06)",
  overflow: "hidden",
}
```

- 다양한 크기의 카드로 시각적 위계 + 정보 밀도 동시 달성.
- 출처: https://www.orizon.co/blog/10-ui-ux-trends-that-will-shape-2026

---

## 8. DESIGN.md 활용 — 프로젝트에 적용

```markdown
<!-- DESIGN.md 예시: Linear 영감 -->

# DESIGN.md

## Visual Theme & Atmosphere
- Mood: Professional, focused, premium
- Density: Spacious (generous whitespace)
- Dark mode default, light mode secondary

## Color Palette & Roles
| Role       | Dark Mode    | Light Mode   |
|------------|-------------|-------------|
| Background | #0a0a0b     | #ffffff     |
| Surface    | #141416     | #f9f9fb     |
| Text       | #ededef     | #1d1d1f     |
| Secondary  | #8b8b8e     | #6e6e73     |
| Accent     | #5e6ad2     | #5e6ad2     |
| Border     | rgba(255,255,255,0.08) | rgba(0,0,0,0.06) |

## Typography Rules
| Level | Font             | Size  | Weight |
|-------|-----------------|-------|--------|
| H1    | Inter Display   | 48px  | 600    |
| H2    | Inter Display   | 32px  | 600    |
| H3    | Inter Display   | 24px  | 600    |
| Body  | Inter           | 15px  | 400    |
| Small | Inter           | 13px  | 400    |
| Mono  | JetBrains Mono  | 14px  | 400    |

## Component Stylings
- Buttons: height 36px, radius 8px, no uppercase
- Cards: radius 12px, border 1px, hover border brightens
- Inputs: height 36px, radius 8px, border focus → accent

## Do's and Don'ts
- DO: Use accent color sparingly (CTA only)
- DO: Maintain consistent 4px spacing grid
- DON'T: Use more than 2 font weights per surface
- DON'T: Add decorative elements without function
```

- 이 파일을 프로젝트 루트에 두면 Claude Code/Cursor가 참조하여 일관된 UI 생성.
- 출처: https://github.com/VoltAgent/awesome-design-md

---

## 9. 레퍼런스 수집 실전 — Mobbin 활용 패턴

```
시나리오: "SaaS 대시보드의 설정(Settings) 페이지 설계"

1. Mobbin 접속 → "Settings" 검색
2. 필터: Web App → Settings/Preferences
3. 수집 대상 (3~5개):
   - Notion: 사이드바 카테고리 + 단순 폼
   - Linear: 풀 페이지 + 섹션 분리
   - Figma: 탭 네비게이션 + 중첩 설정
   - Slack: 2컬럼 (카테고리 좌 + 설정 우)
   - GitHub: 단일 컬럼 + 아코디언

4. 공통 패턴 추출:
   - 카테고�� 네비게이션 (사이드바 or 탭)
   - 섹션별 카드 분리
   - 저장 버튼은 페이지 하단 or sticky
   - 위험한 설정(삭제 등)은 맨 아래 + 빨간색

5. 우리 제품에 맞는 패턴 선택 → 구현
```

- 출처: https://mobbin.com/
