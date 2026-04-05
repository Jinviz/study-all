# Typography & Editorial Rhythm — 분석

기준 날짜: 2026-04-05

---

## 1. 한줄 결론

- 제품 UI를 "덜 AI스럽게" 만드는 타이포그래피의 핵심은 `멋진 폰트`보다 `역할이 분명한 타입 스케일 + 읽기 길이를 제어한 본문 + 숫자/코드 전용 스타일 분리`다.
- 기본값은 대체로 `주 UI용 sans + 데이터용 mono`가 가장 안전하다. serif나 display 계열은 브랜드/에디토리얼 구간에서 제한적으로 쓰는 편이 좋다.
- 긴 텍스트는 폭과 행간을 통제하지 않으면 바로 싸 보인다. 긴 본문은 폭을 줄이고, body line-height는 넉넉하게, heading line-height는 더 타이트하게 가져가야 한다.

---

## 2. 왜 타이포그래피가 "AI스러움"을 가르는가

- UI가 AI스럽게 보일 때는 대개 `폰트가 이상해서`가 아니라 `모든 텍스트가 비슷한 톤과 밀도`로 보이기 때문이다.
- 같은 sans-serif를 써도 다음이 분리되지 않으면 템플릿 인상이 강해진다.
  - heading vs body
  - body vs label/helper/legal
  - prose vs data/code
- Material 3는 역할 중심으로 `display / headline / title / body / label`을 나누고, 제품에 필요한 일부 스타일만 선택해 쓰라고 설명한다. 즉, 좋은 결과는 폰트보다 먼저 `역할 분리`에서 나온다.

---

## 3. 폰트 패밀리 선택 원칙

### 3-1. 기본값은 sans-serif

- web.dev 접근성 가이드는 흔한 서체가 읽기 속도와 이해도 면에서 유리할 수 있고, 장식적이거나 필기체 같은 서체는 피하라고 말한다.
- Apple도 SF Pro, SF Pro Rounded, SF Mono, New York처럼 역할이 다른 시스템 폰트를 제공하며, 플랫폼 텍스트 스타일과 함께 쓰도록 안내한다.
- 실무 해석:
  - 제품 UI, 설정, 폼, 테이블, 대시보드: `sans-serif`
  - 긴 브랜드 카피, 에디토리얼 섹션, 히어로 한정 강조: 필요 시 `serif` 추가
  - 코드, 로그, 토큰, 숫자 정렬: `mono`

### 3-2. 패밀리는 적게, 역할은 분명하게

- 대부분의 제품 UI는 `UI용 sans 1개 + mono 1개`만으로 충분하다.
- serif를 더하더라도 `브랜드 헤드라인` 또는 `읽는 구간`으로 범위를 제한해야 한다.
- 여러 폰트를 섞어 고급스러워 보이게 하려는 시도는 오히려 AI스러운 "무드보드 조합"처럼 보이기 쉽다.

### 3-3. serif는 분위기용이 아니라 맥락용

- Apple WWDC20 타이포그래피 세션은 `.serif`로 New York, `.monospaced`로 SF Mono 같은 디자인 변형을 직접 고를 수 있다고 설명한다.
- Carbon은 제품 중심 화면에는 productive 스타일을, 더 여유 있고 읽기 중심인 경험에는 expressive 스타일을 권장한다.
- 실무 해석:
  - 작업 중심 화면: sans 중심
  - 읽기 중심 화면: serif 또는 expressive heading 허용
  - 한 화면 안에서는 "왜 이 폰트가 여기 있는가"가 설명돼야 한다

---

## 4. 타입 스케일 설계 원칙

### 4-1. 이름보다 역할이 중요하다

- Material 3의 기본 축은 `display / headline / title / body / label`이다.
- 이 구조의 장점은 텍스트가 "크기"가 아니라 "역할"로 관리된다는 점이다.
- 실무에서는 15개 전부를 다 쓸 필요가 없고, 보통 5~7개면 충분하다.

추천 축:

| 역할 | 쓰는 곳 | 원칙 |
|---|---|---|
| Display | 랜딩 히어로, 핵심 메시지 | 드물게 사용, 브랜드 톤을 가장 강하게 반영 |
| Headline | 섹션 제목, 큰 카드 제목 | body와 확실히 구분되되 남용하지 않음 |
| Title | 패널 제목, 모달 제목, 리스트 그룹 제목 | 제품 UI에서 가장 자주 쓰는 상위 위계 |
| Body | 본문, 설명, 폼 도움말 | 읽기성 우선, line-height 넉넉하게 |
| Label | 버튼, 탭, 배지, 테이블 헤더 | 짧고 빠르게 스캔되게 |

### 4-2. productive vs expressive를 섞어 쓰는 기준

- Carbon은 제품 설계에는 productive 스타일, 마케팅/에디토리얼에는 expressive 스타일을 권장한다.
- 제품 UI에서 expressive를 남용하면 정보 구조보다 분위기가 먼저 튄다.
- 반대로 랜딩이나 읽기 중심 페이지에서 productive만 쓰면 지나치게 사무적이고 차가워진다.

실무 규칙:

- 제품 앱: productive 80~90%, expressive 10~20%
- 마케팅/브랜드 페이지: expressive heading + productive body 조합
- 폼/테이블/설정: expressive 금지에 가깝게 운영

### 4-3. heading-body 대비는 크기만으로 만들지 않는다

- 대비는 아래 요소를 같이 써야 안정적이다.
  - 크기
  - 굵기
  - 행간
  - 폭(measure)
  - 주변 여백
- heading을 무조건 크게만 키우면 싸 보이고, body를 무조건 작게 줄이면 가독성이 깨진다.

---

## 5. 행간, measure, 정렬

### 5-1. 긴 본문 폭은 반드시 제한한다

- web.dev는 긴 단일 컬럼 본문에서 45~75자, 이상적으로 66자 정도를 읽기 좋은 폭으로 소개한다.
- WCAG 2.2 `Visual Presentation`은 줄 폭이 80자 또는 글리프 이하, CJK는 40 이하가 되도록 하는 기준을 제시한다.
- 실무 해석:
  - 영어/숫자 중심 prose: `60~70ch`를 기본값으로 고려
  - 한글 포함 긴 본문: 더 좁게 잡아도 좋다
  - 설명문, empty state, 도움말은 `전체 폭 100%`를 피하는 편이 거의 항상 낫다

### 5-2. line-height는 body와 heading을 다르게 운영한다

- web.dev는 `line-height`에 unitless 값을 쓰라고 권장하고, 긴 본문 예시로 `1.65` 수준을 보여준다.
- WCAG 2.1 `Text Spacing`은 콘텐츠가 `line-height 1.5`, 단락 간격 `2em`, letter spacing `0.12em`, word spacing `0.16em`까지 늘어나도 깨지지 않아야 한다고 설명한다.
- 실무 해석:
  - body: 대개 `1.5~1.7`
  - 짧은 label/button: `1.2~1.4`
  - heading: body보다 더 타이트하게
  - 고정 px line-height보다 unitless line-height가 안전하다

### 5-3. 긴 문단은 좌측 정렬이 기본이다

- WCAG `Visual Presentation`은 텍스트가 양쪽 정렬되지 않아야 한다는 선택 기준을 포함한다.
- 긴 본문을 center align 하거나 justify하면 "디자인은 했는데 읽히지는 않는" 상태가 되기 쉽다.

---

## 6. 숫자, 코드, 데이터용 스타일

### 6-1. 숫자는 body의 일부가 아니라 데이터 UI의 일부다

- MDN `font-variant-numeric`은 숫자 표기 방식을 제어할 수 있다고 설명한다.
- KPI, 가격, 시계, 테이블처럼 열이 맞아야 하는 영역은 `tabular-nums`가 유리하다.
- 실무 규칙:
  - 테이블, 가격표, 잔액, 카운터, 타임코드: `tabular-nums`
  - 일반 본문: 기본 숫자 또는 proportional 숫자 유지

### 6-2. mono는 데이터에만 쓴다

- Apple은 SF Mono 같은 시스템 monospace를 제공한다.
- mono는 코드, 로그, 키, 토큰, ID, 시간처럼 "문자 하나하나를 구분해 읽는" 상황에 맞다.
- 본문 전체를 mono로 쓰면 브랜드보다 도구 느낌이 강해지고, 긴 읽기에는 불리하다.

---

## 7. 실무용 운영 규칙

1. 먼저 폰트를 고르지 말고, `display / title / body / label / mono` 같은 역할표를 만든다.
2. 제품 UI의 기본은 `sans + mono`로 시작한다.
3. serif나 display는 히어로, 에디토리얼, 브랜드 설명처럼 범위를 좁혀 쓴다.
4. 긴 본문은 폭을 제한하고, body line-height는 최소 1.5 전후에서 시작한다.
5. 숫자 정렬이 필요한 영역은 `tabular-nums`를 기본값으로 둔다.
6. label, helper, legal copy를 body와 같은 톤으로 두지 않는다.
7. type scale은 많게가 아니라 적게 써야 고급스럽다.

---

## 8. 안티패턴

- 한 화면에 폰트 패밀리가 3개 이상 섞여 있다
- long-form body가 전체 컨테이너 폭을 그대로 다 쓴다
- heading과 body 차이가 "font-size 2px" 정도밖에 안 난다
- helper text, label, legal copy가 body와 거의 같은 위계다
- 수치 데이터가 proportional 숫자라 열이 흔들린다
- all-caps를 긴 라벨이나 본문에 남용한다
- display font를 폼, 테이블, 설정 패널까지 끌고 들어간다
- line-height를 px로 고정해 사용자 텍스트 간격 확장 시 레이아웃이 깨진다

---

## 9. 판단 체크리스트

- [ ] 이 화면의 텍스트 역할이 `display / title / body / label / mono` 수준으로 분리되어 있는가
- [ ] 본문 폭이 읽기 가능한 범위로 제한되어 있는가
- [ ] body와 heading의 차이가 크기 외 요소로도 구분되는가
- [ ] 숫자/코드가 일반 본문과 다른 스타일 규칙을 가지는가
- [ ] serif/display 사용 범위가 설명 가능한가
- [ ] 텍스트 간격을 늘려도 화면이 깨지지 않는가

---

## Sources

- https://web.dev/learn/design/typography/
- https://web.dev/learn/accessibility/typography
- https://www.w3.org/WAI/WCAG21/Understanding/text-spacing.html
- https://www.w3.org/WAI/WCAG22/Understanding/visual-presentation
- https://developer.android.com/develop/ui/compose/designsystems/material3
- https://developer.apple.com/videos/play/wwdc2020/10175/
- https://carbondesignsystem.com/elements/typography/style-strategies/
- https://developer.mozilla.org/en-US/docs/Web/CSS/font-variant-numeric
