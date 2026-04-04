# Design Reference — 어떤 디자인을 레퍼런스 삼을 것인가

기준 날짜: 2026-04-04

---

## 1. 레퍼런스 사이트 — 용도별 분류

어디에서 찾느냐보다 **무엇을 찾느냐**에 따라 사이트를 다르게 쓴다.

### 1-1. UX 리서치용 (실제 프로덕션 앱)

실제 출시된 앱의 스크린과 플로우. 컨셉이 아닌 실전.

| 사이트 | 특징 | 쓰는 시점 |
|---|---|---|
| [Mobbin](https://mobbin.com/) | 실제 앱 스크린샷, 플로우(회원가입·결제·온보딩)별 분류 | "회원가입 플로우 어떻게 짜지?" |
| [SaaSFrame](https://www.saasframe.io) | SaaS 웹사이트 + 인앱 UI, Notion·Linear·Figma 등 | "대시보드 레이아웃 레퍼런스" |
| [SaaS Interface](https://saasinterface.com/) | SaaS 앱 내부 UI/UX 패턴 | "설정 페이지 패턴 비교" |
| [SaaSUI](https://www.saasui.design/) | SaaS UI 디자인 패턴 라이브러리 | "테이블·필터 패턴 비교" |

### 1-2. 비주얼 인스피레이션용 (크리에이티브)

시각적 임팩트, 실험적 인터랙션, 트렌드 파악.

| 사이트 | 특징 | 쓰는 시점 |
|---|---|---|
| [Godly](https://godly.website/) | 1000+ 핸드큐레이션, 애니메이션 프리뷰, 카테고리 필터 | "와우 팩터 있는 랜딩 만들 때" |
| [Awwwards](https://www.awwwards.com/) | 심사 기반 어워드 (디자인·개발·콘텐츠·사용성) | "업계 최고 수준 벤치마킹" |
| [Dribbble](https://dribbble.com/) | 디자이너 커뮤니티, UI 컨셉·트렌드 | "특정 UI 요소 시각적 변형 탐색" |
| [Land-Book](https://land-book.com/) | 랜딩페이지 특화 큐레이션 | "랜딩 페이지 레이아웃 비교" |

### 1-3. 사용 전략

```
1. 기능 설계 단계 → Mobbin / SaaSFrame (실사례 플로우)
2. 시각 방향 결정 → Godly / Awwwards (비주얼 무드)
3. 컴포넌트 디테일 → Dribbble / SaaSUI (특정 UI 요소)
```

- 출처: https://godly.website/, https://mobbin.com/, https://www.saasframe.io, https://land-book.com/, https://www.awwwards.com/

---

## 2. "예쁘다"고 평가받는 제품 — 티어별 정리

### Tier 1: "디자인이 곧 브랜드" — 제품 전체가 레퍼런스

| 제품 | 왜 참고할 만한가 | 핵심 포인트 |
|---|---|---|
| **Linear** | SaaS 다크모드의 표준. 모든 요소가 정밀 캘리브레이션 | LCH 컬러, Inter Display, 순차 레이아웃, 절제된 액센트 |
| **Stripe** | 문서·대시보드·랜딩 모두 일관된 최고 수준 | 그라디언트 애니메이션, 타이포 위계, 코드 예시 통합 |
| **Vercel** | 개발자 도구 미니멀리즘의 정점 | Geist 디자인 시스템, 검정/흰색 + 모노, 성능=미학 |
| **Apple** | 제품 페이지 스크롤 스토리텔링의 교과서 | 풀스크린 히어로, 스크롤 연동 애니메이션, 여백 활용 |
| **Raycast** | 개발자 도구인데 감성적. 랜딩이 브랜드 매니페스토 | 그라디언트 오버레이, 모션 큐, 미니멀 카피 |

### Tier 2: "특정 영역에서 최고" — 해당 기능 설계 시 필수 참고

| 제품 | 강점 영역 | 핵심 포인트 |
|---|---|---|
| **Notion** | 콘텐츠 중심 UI, 블록 에디터, 미니멀 | 여백이 곧 디자인, 텍스트 위계, 커스터마이징 |
| **Figma** | 복잡한 도구의 직관적 UI, 협업 | 컨텍스트 메뉴, 패널 레이아웃, 실시간 커서 |
| **Arc Browser** | 레트로-퓨처리스틱, 대담한 색감 | 사이드바 내비게이션, 컬러 시스템, 브랜드=커뮤니티 |
| **Superhuman** | 이메일 클라이언트인데 럭셔리 | 키보드 퍼스트, 속도=미학, 스플릿 뷰 |
| **Loom** | 비디오 UI, 공유 경험 | 비디오 플레이어 오버레이, 트림 UI |
| **Spotify** | 음악 UI, 색상 추출, 카드 레이아웃 | 앨범 아트 기반 다이나믹 컬러, 수평 스크롤 |

### Tier 3: "디자인 시스템이 레퍼런스" — 시스템적으로 배울 것

| 시스템 | 제공자 | 특징 |
|---|---|---|
| **Material Design 3** | Google | 가장 포괄적, Figma 킷 공식 제공, 토큰 기반 |
| **Human Interface Guidelines** | Apple | iOS/macOS 네이티브 표준, Liquid Glass (iOS 26) |
| **Fluent 2** | Microsoft | 크로스 플랫폼 React 컴포넌트 |
| **Geist** | Vercel | 미니멀 개발자 도구 미학 |
| **Radix UI** | WorkOS | 비스타일 프리미티브, Linear·Vercel 등이 사용 |

- 출처: https://blog.logrocket.com/ux-design/linear-design/, https://www.uxpin.com/studio/blog/best-design-system-examples/, https://www.awwwards.com/

---

## 3. "Linear 스타일" — 현재 SaaS/DevTool에서 가장 영향력 있는 디자인 언어

### 왜 중요한가

Linear의 디자인이 하나의 장르가 됨. Stripe, Raycast, Vercel, GitHub 등이 유사한 방향.

### 핵심 특성

| 요소 | 상세 |
|---|---|
| **레이아웃** | 일직선 순차 흐름, 지그재그 없음, 한 방향 스캔 |
| **컬러** | 다크모드 기본, 모노크롬 + 극소수 액센트, LCH 컬러 스페이스 |
| **타이포** | 볼드·대형 헤딩 (Inter Display 등), 크리에이티브 폰트 선택 |
| **간격** | 넉넉한 여백, CTA·네비 최소화 |
| **이펙트** | 글래스모피즘, 미묘한 그림자, 그라디언트 메시 |
| **모션** | 절제된 마이크로인터랙션, 의미 있는 전환만 |

### 왜 효과적인가

- **인지 부하 감소**: 단일 방향 스캔 + 최소 선택지
- **전환율 향상**: 낮은 마찰, 효율적 흐름
- **접근성 자연 충족**: 높은 대비, 깔끔한 위계
- **기술적 성능**: 시각 복잡성 낮음 → 빠른 로딩

### Linear의 기술적 디테일

- **컬러 시스템**: HSL 대신 LCH 사용 → 지각적 균일 (같은 밝기가 실제로 같아 보임)
- **테마 생성**: 배경·텍스트·액센트 3색만 설정 → 보더·엘리베이션 색상 자동 생성
- **타이포**: 헤딩=Inter Display, 본문=Inter
- **밝기 대비**: 라이트모드에서는 텍스트·아이콘을 더 어둡게, 다크모드에서는 더 밝게

- 출처: https://blog.logrocket.com/ux-design/linear-design/, https://linear.app/now/how-we-redesigned-the-linear-ui

---

## 4. DESIGN.md — AI 코딩 에이전트를 위한 디자인 시스템

### 개념

프로젝트에 `DESIGN.md`를 넣으면 AI 코딩 에이전트(Claude Code, Cursor 등)가 읽고 일관된 UI 생성.

### 구조 (9 섹션)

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

### 활용 방법

```
1. 레퍼런스 제품 선택 (예: Linear)
2. awesome-design-md에서 해당 DESIGN.md 복사
3. 프로젝트 루트에 배치
4. AI 코딩 에이전트가 참조하여 일관된 스타일 유지
```

- 출처: https://github.com/VoltAgent/awesome-design-md

---

## 5. Figma UI Kit — 개발과 직결되는 것만

| 킷 | 비용 | 적합한 경우 |
|---|---|---|
| **Untitled UI** | 무료(기본)/유료 | SaaS·웹앱 범용. 10,000+ 컴포넌트, Variables 활용 |
| **Material Design 3** | 무료 | Android/Google 생태계. M3 Expressive (2025) |
| **Apple iOS 26 Kit** | 무료 | iOS 네이티브. Liquid Glass 포함. Apple 공식 |
| **shadcn/ui** | 무료 | Tailwind + React. 코드와 1:1 매칭, 번역 갭 없음 |
| **Radix Themes** | 무료 | 접근성 우선, 비스타일 프리미티브 |

### 선택 기준

```
웹앱 (React + Tailwind) → shadcn/ui 킷 + Untitled UI 레퍼런스
iOS 네이티브 → Apple iOS 26 Kit
안드로이드 → Material Design 3
디자인 시스템 구축 → Untitled UI 구조 참고
```

- 출처: https://www.untitledui.com/blog/figma-ui-kits

---

## 6. 에이전시/개인 — 포트폴리오 수준의 퀄리티가 필요할 때

### 주목할 에이전시

| 에이전시 | 특징 | 포트폴리오 클라이언트 |
|---|---|---|
| **Ramotion** | 디자인 시스템 + 브랜딩 | Mozilla, Salesforce, Adobe, Netflix |
| **Clay** | 풀서비스 디지털 에이전시 | 스타트업~엔터프라이즈 |
| **Basement Studio** | 실험적·몰입형 웹사이트 | Three.js/WebGL 중심 |
| **Immersive Garden** | 인터랙티브·3D | Awwwards 2025 E-commerce of the Year |

### 주목할 개인

| 이름 | 역할 | 왜 주목 |
|---|---|---|
| **Rauno Freiberg** | Design Engineer @ Vercel | "코드로 그리는" 인터랙션, 극도의 디테일 폴리시 |
| **Bruno Simon** | Creative Developer | 3D/WebGL 포트폴리오 (Awwwards SOTM 2026.01) |

- 출처: https://clay.global/blog/top-web-design-agencies, https://ui.land/interviews/rauno-freiberg, https://www.awwwards.com/annual-awards-2025/

---

## 7. 상황별 레퍼런스 가이드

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

## 8. 레퍼런스 수집 워크플로우

```
1. 목표 정의 — "무엇을 만드는가" (대시보드? 랜딩? 앱?)
2. 실사례 수집 — Mobbin / SaaSFrame에서 같은 유형의 플로우 3~5개 캡처
3. 비주얼 무드 — Godly / Awwwards에서 시각 방향 2~3개 선별
4. 디테일 — Dribbble에서 특정 컴포넌트(모달, 카드, 테이블) 변형 수집
5. 시스템 — DESIGN.md 또는 Figma 킷으로 토큰·컴포넌트 규격 확정
6. 구현 — shadcn/ui 등 코드 기반 컴포넌트로 시작, 레퍼런스에 맞게 커스텀
```
