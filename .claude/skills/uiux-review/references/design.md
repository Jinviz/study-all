# Design Review Checklist

research/uiux/design/, research/uiux/packages/tailwindcss/, research/uiux/ai/, research/uiux/typography/, research/uiux/color/, research/uiux/brand/, research/uiux/teardown/ 에서 추출한 리뷰 기준.

## Table of Contents

1. [시각적 계층](#시각적-계층)
2. [디자인 토큰 & 일관성](#디자인-토큰--일관성)
3. [색상 & 다크모드](#색상--다크모드)
4. [타이포그래피](#타이포그래피)
5. [간격 & 레이아웃](#간격--레이아웃)
6. [Tailwind 패턴](#tailwind-패턴)
7. [레퍼런스 사이트](#레퍼런스-사이트)
8. [제품 레퍼런스 (티어별)](#제품-레퍼런스-티어별)
9. [Linear 스타일 분석](#linear-스타일-분석)
10. [DESIGN.md (AI 코딩 에이전트용)](#designmd-ai-코딩-에이전트용)
11. [에이전시 & 개인 포트폴리오](#에이전시--개인-포트폴리오)
12. [상황별 레퍼런스 가이드](#상황별-레퍼런스-가이드)
13. [브랜드 표현](#브랜드-표현)
14. [Teardown & 안티패턴](#teardown--안티패턴)
15. [AI 디자인 운영 원칙](#ai-디자인-운영-원칙)

---

## 시각적 계층

### WARNING

- **계층 부재** — 모든 텍스트가 동일한 크기/무게. 사용자가 어디서부터 읽어야 할지 모름. Gestalt Prägnanz: 단순하고 명확한 구조를 선호. → 제목/본문/보조 텍스트의 크기, 무게, 색상 차별화.
- **CTA 미분화** — 1차 액션과 2차 액션이 시각적으로 동등. Von Restorff: 차별화된 요소가 기억에 남음. → 1차 CTA는 filled, 2차는 outlined/ghost.
- **그룹화 부재** — 관련 요소가 시각적으로 묶이지 않음. Gestalt Proximity/Common Region: 가까이 있거나 같은 영역의 요소는 관련된 것으로 인식. → 카드, 구분선, 여백으로 관련 요소 그룹화.

---

## 디자인 토큰 & 일관성

### WARNING

- **매직 넘버** — 간격, 색상, 폰트 크기에 하드코딩된 값 사용 (`padding: 13px`, `color: #3a7bd5`). → 디자인 토큰(CSS 변수, theme, Tailwind @theme) 사용.
- **토큰 불일치** — 같은 역할의 색상/간격이 파일마다 다른 값. → 토큰 팔레트에서만 선택. 새 값이 필요하면 토큰에 추가.
- **컴포넌트 불일치** — 같은 기능(버튼, 입력, 카드)이 위치마다 다른 스타일. → 공유 컴포넌트로 추출.

### INFO

- **디자인 시스템 문서 부재** — 토큰, 컴포넌트, 패턴의 문서화 없음. DESIGN.md 부재. → DESIGN.md 작성 권장 (색상, 타이포, 간격, 컴포넌트, 패턴, 제약조건).

---

## 색상 & 다크모드

완성도 높은 UI의 색은 화려한 accent보다 **neutral surface 계층 + semantic 토큰 + 검증된 대비**에서 나온다.

색 설계 순서:
1. neutral background/surface/text 축 (화면 면적 대부분)
2. border/divider/muted text 계층 (정보 밀도·정돈감)
3. brand accent 1개 + 보조 accent 범위 제한
4. success/warning/danger/info 역할 분리

Semantic role 기준:

| 역할 | 대표 예 | 기준 |
|---|---|---|
| background | 앱 캔버스 | 시선 안정, 가장 넓은 면적 |
| surface / surface-raised | 카드, 패널, 팝오버 | 콘텐츠를 올리는 판 |
| text-primary / text-secondary | 제목, 본문 / 메타, 설명 | 읽기 대비 계층 |
| border-subtle | 구분선, input 외곽 | surface 경계 표현 |
| accent | CTA, selected, link | 좁은 범위 강조 |
| success/warning/danger/info | 상태 배지, alert | 의미 색 (브랜드와 분리) |

### CRITICAL

- **대비 부족** — 텍스트와 배경의 대비가 WCAG AA 미만. → 일반 텍스트 4.5:1, 큰 텍스트 3:1 이상. light에서 통과한 조합을 dark에 반전 시 자주 실패 — 별도 검증 필수.

### WARNING

- **neutral surface 미분리** — background와 surface가 같은 색. 카드, 패널, 모달의 계층이 없음. → 최소 canvas/surface/raised 3단계 분리. dark mode에서는 shadow보다 surface tone 차이가 더 중요.
- **accent 과다** — 같은 화면에 saturated accent가 3군데 이상 경쟁. badge, pill, icon, button이 모두 강한 accent. → accent는 CTA, 현재 선택, 링크, 핵심 데이터에 집중. muted accent background와 strong accent foreground 구분.
- **shade 이름이 역할 이름** — `blue-500`, `gray-700` 같은 이름으로 직접 사용. → semantic role 이름으로 관리 (background, surface, accent, danger 등). hover/pressed/selected/focus 토큰도 별도 설계.
- **다크모드 미대응** — 다크모드 선호 사용자에게 밝은 화면 강제. → `prefers-color-scheme` 또는 수동 토글 지원.
- **하드코딩된 색상** — `color: white`, `background: #000`으로 다크모드 전환 시 깨짐. → 시맨틱 토큰 사용 (`--color-bg`, `--color-text`).
- **색상 역할 혼용** — brand accent를 success나 selected state까지 겸용. → 역할별 색상 토큰 분리 (primary, success, warning, error, info).
- **depth를 shadow만으로 해결** — 카드마다 큰 shadow. → section 분리는 whitespace + background tone 차이로 먼저. shadow는 overlay/popover/modal처럼 떠 있어야 하는 것에만. dark에서 shadow는 잘 안 보이므로 surface tone이 핵심.

---

## 타이포그래피

타이포의 핵심은 멋진 폰트보다 **역할이 분명한 타입 스케일 + 읽기 길이 제어 + 숫자/코드 전용 분리**다.

역할 기반 축 (Material 3 기반):

| 역할 | 쓰는 곳 | 원칙 |
|---|---|---|
| Display | 랜딩 히어로, 핵심 메시지 | 드물게, 브랜드 톤 최대 |
| Headline/Title | 섹션·패널·모달 제목 | body와 확실히 구분, 남용 금지 |
| Body | 본문, 설명, 폼 도움말 | 읽기성 우선, line-height 넉넉 |
| Label | 버튼, 탭, 배지, 테이블 헤더 | 짧고 빠르게 스캔 |
| Mono | 코드, 로그, 토큰, ID, 시간 | 문자 하나하나를 구분해 읽는 상황 |

### WARNING

- **역할 분리 부재** — heading, body, label, helper, legal copy가 모두 비슷한 톤과 밀도. → display/title/body/label/mono 수준으로 역할 분리. 스케일은 5~7개면 충분.
- **글꼴 크기 스케일 부재** — 자의적 폰트 크기 나열 (13px, 15px, 17px, 21px). → 조화 스케일 사용 (예: 12, 14, 16, 20, 24, 32).
- **행간(line-height) 미설정** — 기본 line-height로 본문 텍스트가 빽빽함. → body 1.5~1.7, label/button 1.2~1.4, heading은 body보다 타이트하게. unitless 값 사용.
- **본문 폭 미제한** — long-form body가 전체 컨테이너 폭을 그대로 사용. 가독성 저하. → 60~70ch로 제한 (한글은 더 좁게). 설명문, empty state, 도움말도 전폭 100% 지양.
- **과도한 글꼴 종류** — 3종 이상의 글꼴 패밀리 사용. → 기본은 sans + mono. serif/display는 히어로·에디토리얼 등 범위를 좁혀 사용.
- **heading-body 대비가 크기만** — heading을 무조건 크게 키우면 싸 보임. → 크기 + 굵기 + 행간 + 폭(measure) + 주변 여백을 함께 써서 대비.
- **숫자 정렬 미처리** — 테이블, 가격, 카운터에서 proportional 숫자로 열이 흔들림. → 정렬이 필요한 영역은 `font-variant-numeric: tabular-nums`.
- **productive/expressive 혼용** — 제품 UI 전체에 expressive heading 남용. → 제품 앱은 productive 80~90%, 마케팅은 expressive heading + productive body. 폼/테이블/설정에서 expressive 금지.

---

## 간격 & 레이아웃

### WARNING

- **간격 스케일 부재** — 자의적 padding/margin 값. → 4px 또는 8px 기반 간격 스케일.
- **컨텐츠 너비 미제한** — 텍스트가 화면 전체 너비에 걸침. 가독성 저하 (65-75자/줄 권장). → `max-width` 설정.
- **반응형 미대응** — 데스크톱 레이아웃만 존재. 모바일에서 가로 스크롤 또는 잘림. → breakpoint별 레이아웃 조정.

---

## Tailwind 패턴

### WARNING

- **동적 클래스 결합** — `bg-${color}-500` 같은 런타임 문자열 보간. Tailwind의 정적 분석에 감지 안 됨. → 정적 클래스 맵 (`const colorMap = { red: 'bg-red-500', blue: 'bg-blue-500' }`).
- **@apply 남용** — 유틸리티를 추출하여 커스텀 CSS에 대량 적용. Tailwind의 이점(colocation, 삭제 용이성) 상실. → 반복되면 컴포넌트로 추출. @apply는 base layer 리셋에만.

### INFO

- **커스터마이징 우선순위 미준수** — `@theme` 토큰 정의 없이 arbitrary value `[13px]`를 반복 사용. → `@theme`에 토큰 등록 후 유틸리티로 사용.
- **@source 미설정** — 모노레포에서 다른 패키지의 클래스가 빌드에 포함되지 않음. → `@source "../packages/**/*.tsx"` 설정.

---

## 레퍼런스 사이트

### UX 리서치용 (실제 프로덕션 앱)

| 사이트 | 특징 | 쓰는 시점 |
|---|---|---|
| Mobbin | 실제 앱 스크린샷, 플로우별 분류 | "회원가입 플로우 어떻게 짜지?" |
| SaaSFrame | SaaS 웹사이트 + 인앱 UI | "대시보드 레이아웃 레퍼런스" |
| SaaS Interface | SaaS 앱 내부 UI/UX 패턴 | "설정 페이지 패턴 비교" |
| SaaSUI | SaaS UI 디자인 패턴 라이브러리 | "테이블/필터 패턴 비교" |

### 비주얼 인스피레이션용 (크리에이티브)

| 사이트 | 특징 | 쓰는 시점 |
|---|---|---|
| Godly | 1000+ 핸드큐레이션, 애니메이션 프리뷰, 카테고리 필터 | "와우 팩터 있는 랜딩 만들 때" |
| Awwwards | 심사 기반 어워드 (디자인/개발/콘텐츠/사용성) | "업계 최고 수준 벤치마킹" |
| Dribbble | 디자이너 커뮤니티, UI 컨셉/트렌드 | "특정 UI 요소 시각적 변형 탐색" |
| Land-Book | 랜딩페이지 특화 큐레이션 | "랜딩 페이지 레이아웃 비교" |

### 사용 전략

```
1. 기능 설계 단계 -> Mobbin / SaaSFrame (실사례 플로우)
2. 시각 방향 결정 -> Godly / Awwwards (비주얼 무드)
3. 컴포넌트 디테일 -> Dribbble / SaaSUI (특정 UI 요소)
```

---

## 제품 레퍼런스 (티어별)

### Tier 1: "디자인이 곧 브랜드" -- 제품 전체가 레퍼런스

| 제품 | 왜 참고할 만한가 | 핵심 포인트 |
|---|---|---|
| **Linear** | SaaS 다크모드의 표준. 모든 요소가 정밀 캘리브레이션 | LCH 컬러, Inter Display, 순차 레이아웃, 절제된 액센트 |
| **Stripe** | 문서/대시보드/랜딩 모두 일관된 최고 수준 | 그라디언트 애니메이션, 타이포 위계, 코드 예시 통합 |
| **Vercel** | 개발자 도구 미니멀리즘의 정점 | Geist 디자인 시스템, 검정/흰색 + 모노, 성능=미학 |
| **Apple** | 제품 페이지 스크롤 스토리텔링의 교과서 | 풀스크린 히어로, 스크롤 연동 애니메이션, 여백 활용 |
| **Raycast** | 개발자 도구인데 감성적. 랜딩이 브랜드 매니페스토 | 그라디언트 오버레이, 모션 큐, 미니멀 카피 |

### Tier 2: "특정 영역에서 최고" -- 해당 기능 설계 시 필수 참고

| 제품 | 강점 영역 | 핵심 포인트 |
|---|---|---|
| **Notion** | 콘텐츠 중심 UI, 블록 에디터, 미니멀 | 여백이 곧 디자인, 텍스트 위계, 커스터마이징 |
| **Figma** | 복잡한 도구의 직관적 UI, 협업 | 컨텍스트 메뉴, 패널 레이아웃, 실시간 커서 |
| **Arc Browser** | 레트로-퓨처리스틱, 대담한 색감 | 사이드바 내비게이션, 컬러 시스템, 브랜드=커뮤니티 |
| **Superhuman** | 이메일 클라이언트인데 럭셔리 | 키보드 퍼스트, 속도=미학, 스플릿 뷰 |
| **Loom** | 비디오 UI, 공유 경험 | 비디오 플레이어 오버레이, 트림 UI |
| **Spotify** | 음악 UI, 색상 추출, 카드 레이아웃 | 앨범 아트 기반 다이나믹 컬러, 수평 스크롤 |

### Tier 3: "디자인 시스템이 레퍼런스" -- 시스템적으로 배울 것

| 시스템 | 제공자 | 특징 |
|---|---|---|
| **Material Design 3** | Google | 가장 포괄적, Figma 킷 공식 제공, 토큰 기반 |
| **Human Interface Guidelines** | Apple | iOS/macOS 네이티브 표준, Liquid Glass (iOS 26) |
| **Fluent 2** | Microsoft | 크로스 플랫폼 React 컴포넌트 |
| **Geist** | Vercel | 미니멀 개발자 도구 미학 |
| **Radix UI** | WorkOS | 비스타일 프리미티브, Linear/Vercel 등이 사용 |

---

## Linear 스타일 분석

Linear의 디자인이 하나의 장르가 됨. Stripe, Raycast, Vercel, GitHub 등이 유사한 방향.

### 핵심 특성

| 요소 | 상세 |
|---|---|
| **레이아웃** | 일직선 순차 흐름, 지그재그 없음, 한 방향 스캔 |
| **컬러** | 다크모드 기본, 모노크롬 + 극소수 액센트, LCH 컬러 스페이스 |
| **타이포** | 볼드/대형 헤딩 (Inter Display 등), 크리에이티브 폰트 선택 |
| **간격** | 넉넉한 여백, CTA/네비 최소화 |
| **이펙트** | 글래스모피즘, 미묘한 그림자, 그라디언트 메시 |
| **모션** | 절제된 마이크로인터랙션, 의미 있는 전환만 |

### 왜 효과적인가

- **인지 부하 감소**: 단일 방향 스캔 + 최소 선택지
- **전환율 향상**: 낮은 마찰, 효율적 흐름
- **접근성 자연 충족**: 높은 대비, 깔끔한 위계
- **기술적 성능**: 시각 복잡성 낮음 -> 빠른 로딩

### 기술적 디테일

- **컬러 시스템**: HSL 대신 LCH 사용 -> 지각적 균일 (같은 밝기가 실제로 같아 보임)
- **테마 생성**: 배경/텍스트/액센트 3색만 설정 -> 보더/엘리베이션 색상 자동 생성
- **타이포**: 헤딩=Inter Display, 본문=Inter
- **Geist 디자인 시스템**: Vercel의 미니멀 개발자 도구 미학

---

## DESIGN.md (AI 코딩 에이전트용)

프로젝트에 `DESIGN.md`를 넣으면 AI 코딩 에이전트(Claude Code, Cursor 등)가 읽고 일관된 UI 생성.

### 9 섹션 구조

| 섹션 | 내용 |
|---|---|
| 1. Visual Theme & Atmosphere | 무드, 밀도, 디자인 철학 |
| 2. Color Palette & Roles | 시맨틱 네이밍, hex 값, 기능별 역할 |
| 3. Typography Rules | 폰트 패밀리, 위계 테이블 |
| 4. Component Stylings | 버튼, 카드, 인풋, 네비게이션 + 상태 |
| 5. Layout Principles | 간격 스케일, 그리드, 여백 철학 |
| 6. Depth & Elevation | 그림자 시스템, 서피스 위계 |
| 7. Do's and Don'ts | 디자인 가드레일, 안티패턴 |
| 8. Responsive Behavior | 브레이크포인트, 터치 타겟, 접힘 전략 |
| 9. Agent Prompt Guide | 색상 레퍼런스, 바로 사용할 프롬프트 |

### 사용 가능 브랜드 (50+)

- **DevTool**: Linear, Vercel, Cursor, Raycast, Supabase, Sentry, Resend, Warp
- **SaaS**: Notion, Figma, Stripe, Intercom, Airtable, Cal.com, Zapier
- **Enterprise**: Apple, Spotify, Airbnb, Uber, BMW, NVIDIA, SpaceX
- **AI**: Claude, OpenAI(xAI), Replicate, ElevenLabs, Mistral AI

---

## 에이전시 & 개인 포트폴리오

### 주목할 에이전시

| 에이전시 | 특징 | 포트폴리오 클라이언트 |
|---|---|---|
| **Ramotion** | 디자인 시스템 + 브랜딩 | Mozilla, Salesforce, Adobe, Netflix |
| **Clay** | 풀서비스 디지털 에이전시 | 스타트업~엔터프라이즈 |
| **Basement Studio** | 실험적/몰입형 웹사이트 | Three.js/WebGL 중심 |

### 주목할 개인

| 이름 | 역할 | 왜 주목 |
|---|---|---|
| **Rauno Freiberg** | Design Engineer @ Vercel | "코드로 그리는" 인터랙션, 극도의 디테일 폴리시 |
| **Bruno Simon** | Creative Developer | 3D/WebGL 포트폴리오 |

---

## 상황별 레퍼런스 가이드

| 만드는 것 | 1순위 레퍼런스 | 2순위 |
|---|---|---|
| **SaaS 대시보드** | Linear, Notion, Figma | SaaSFrame, SaaSUI |
| **개발자 도구** | Vercel, Raycast, Cursor | Stripe Docs |
| **랜딩 페이지** | Apple 제품 페이지, Stripe 홈 | Godly, Land-Book |
| **모바일 앱** | Mobbin (실사례) | Apple HIG, Material 3 |
| **이커머스** | Shopify, Airbnb | Awwwards E-commerce |
| **마케팅 사이트** | Arc Browser, Loom | Awwwards SOTD |
| **실험적/3D** | Bruno Simon, Basement Studio | Awwwards, Godly |
| **AI 제품** | Claude, ElevenLabs, Replicate | awesome-design-md AI 카테고리 |

---

## 브랜드 표현

브랜드 표현은 로고를 붙이는 일이 아니라 **반복되는 시각 언어**를 만드는 일이다.

6-layer 브랜드 표현 모델:

| 층 | 질문 |
|---|---|
| Visual thesis | 이 제품의 분위기는 무엇인가 (차갑고 정밀 / 따뜻하고 환대적 / 실험적) |
| Visual anchor | 첫 화면에서 가장 먼저 기억될 것은 무엇인가 (실사, 3D, 데이터 캔버스) |
| Shape language | 어떤 형태가 반복되는가 (radius, stroke, silhouette 규칙) |
| Icon language | 아이콘의 성격 (outline/filled 전환 규칙, platform 일관성) |
| Illustration & imagery | 이미지가 어떤 역할을 하는가 (서사 vs 장식) |
| Signature detail | 디테일에서 무엇이 반복되는가 (1~2개, 반복 빈도와 일관성) |

### WARNING

- **브랜드 강도 미분리** — 랜딩/마케팅과 제품 UI가 같은 강도. → 랜딩은 브랜드 전면, 제품 UI는 배경음악 수준. 같은 브랜드라도 맥락별 강도 분리.
- **visual anchor 부재** — 첫 화면에 gradient/glass/glow만 있고 실제 맥락을 보여주는 anchor 없음. → 이미지가 없어도 의미가 유지되면 그건 장식. Imagery must do narrative work.
- **shape language 불일치** — 카드마다 radius, stroke가 다름. → form/radius/stroke를 규칙으로 관리. 한 제품 안에서 계속 바뀌면 잡탕 인상.
- **아이콘 규칙 부재** — 선택/기본/강조 상태에서 아이콘 전환 규칙 없음. product icon, brand icon, file icon이 같은 톤으로 혼재. → 스타일 1개 + 사용 규칙 1세트. filled=selected, regular=default 같은 일관된 규칙.
- **장식 이미지/일러스트 남발** — product UI에 collage, decorative-only illustration, fake 3D object. → empty/error/onboarding처럼 이유 있는 상태에만. 일반 flow에서는 icon, copy, ambient pattern으로 충분.
- **headline 강하고 brand 약함** — 잘 만든 카피 랜딩이지만 제품 인상이 안 남음. → brand/product name이 first viewport에서 unmistakable. signature detail이 headline 밖에서도 반복.

---

## Teardown & 안티패턴

좋은 제품을 참고하려면 스크린샷이 아니라 **왜 이렇게 보이는가**를 분해해야 한다.

Teardown 7축:

| 축 | 무엇을 본다 |
|---|---|
| Composition | 첫 화면 구조, dominant visual, 한 개의 강한 아이디어 유무 |
| Hierarchy | 가장 큰 텍스트, 보조문장, CTA, 정보 밀도 |
| Surface & Density | 카드 사용량, 경계선, background tone, whitespace |
| Navigation & Action | nav 수, filter, primary action, 다음 행동 인지 속도 |
| Copy | 제품 언어 vs 마케팅 문구 |
| Brand Signal | 로고를 가려도 이 제품 계열임을 느낄 수 있는가 |
| Motion & State | 정적인 예쁨이 아니라 작동감이 있는가 |

### WARNING — 안티패턴

- **Generic SaaS first impression** — 첫 화면이 카드 모자이크, KPI strip, badge cluster. → 첫 화면 purpose를 1개로 줄이고, dominant visual 1개만 남기고, interaction container가 아닌 카드는 제거 검토.
- **Stacked cards everywhere** — 정보 계층이 아니라 구획만 많아짐. → section, grid, divider, whitespace로 먼저 해결. interaction 없는 표면은 plain layout.
- **Decorative imagery without narrative** — 장식 texture만으로 first viewport의 main idea가 될 수 없음. → 이미지가 실제 맥락/감정을 보여주는지 확인. 아니면 texture/pattern 수준으로 낮춤.
- **Ornamental icons** — 스캔 속도를 개선하지 않는 장식 아이콘. → 아이콘 없이도 정보 전달이 동일하면 제거 또는 역할 재정리.
- **과도한 일러스트** — product experience에서 cognitive load 증가. → empty/error/onboarding 상태에만. 일반 flow에서는 icon+copy로 충분한지 먼저 확인.

---

## AI 디자인 운영 원칙

### 공통 공식

좋은 결과 = 디자인 시스템 + 시각 레퍼런스 + 기존 코드 패턴 + 명시적 검증

### 레퍼런스 제공 순서

1. 기존 코드/디자인 시스템 (기존 앱 수정 시 가장 먼저)
2. Figma나 구조화된 디자인 데이터 (스크린샷보다 강한 레퍼런스)
3. 스크린샷과 무드보드 (빠른 프로토타입/방향 탐색)
4. 다중 이미지 세트 (구조 1장 + 스타일 1장 + 디테일 1장)

### "스크린샷만 주면 부족한 이유" 4요소 체크리스트

스크린샷만으로는 부족하다. 아래 4가지가 함께 있어야 한다:
- **visual**: 스크린샷, 무드보드, Figma frame
- **structure**: 기존 파일, 디자인 시스템, 컴포넌트 경로
- **behavior**: hover, loading, empty, validation, keyboard
- **validation**: 어떤 화면이 되면 성공인지, 무엇을 비교할지

### 안티패턴 체크리스트 (OpenAI 기반)

"AI스러운 디자인"은 모델 문제가 아니라 입력 문제인 경우가 많다:
- [ ] 첫 화면에 카드, KPI, 배지, 보조 정보가 동시에 몰려 있다 (dashboard-card mosaics)
- [ ] 모든 영역에 두꺼운 보더 적용 (thick borders on every region)
- [ ] 정보 구조보다 gradient/glass/glow가 먼저 눈에 들어온다 (decorative gradients)
- [ ] 여러 개의 경쟁하는 액센트 컬러 사용 (multiple competing accent colors)
- [ ] 장식 아이콘이 많지만 스캔 속도는 빨라지지 않는다 (ornamental icons)
- [ ] 브랜드 고유성보다 헤드라인/장식이 더 강하다
- [ ] 제품 UI인데 홈페이지 히어로 카피처럼 말한다

### 스크린샷 준비 규칙

- 스크린샷은 하나만 던지기보다 역할을 나눠 붙이는 것이 좋다
- 작은 텍스트/상태 배지가 중요한 UI는 원본 해상도 유지
- "무엇을 베끼고, 무엇을 바꾸고, 무엇은 절대 건드리지 말아야 하는지" 분리
