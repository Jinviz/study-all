# Product Teardown & Anti-pattern Library — 예제 모음

기준 날짜: 2026-04-05

---

## 1. teardown 기록 템플릿

```md
# Product teardown

- Product:
- Surface:
- Date observed:

## First 3 seconds
- What reads first:
- What reads second:
- What action is obvious:

## Composition
- Hero / primary workspace:
- Number of dominant ideas:
- Card usage:

## Hierarchy
- Loudest text:
- Supporting text:
- Primary CTA or action:

## Brand signal
- Color:
- Typography:
- Icon / illustration:
- Signature detail:

## States
- Empty:
- Loading:
- Error:
- Selection / focus:

## What works
- 

## What not to copy literally
- 

## Transferable rules
- 
```

- 핵심: 예쁜 포인트 수집이 아니라 구조화된 관찰을 남긴다

---

## 2. Linear teardown 예시

```md
Product: Linear
Surface: issue list + navigation + detail workflow

First 3 seconds
- clear workspace
- dense but readable navigation
- accent is sparse

What works
- hierarchy comes from alignment and typography more than cards
- neutral surfaces keep the workspace calm
- headings have slightly more expression, body stays plain

What not to copy literally
- dark theme itself is not the lesson
- minimal color works because the product already has strong structure

Transferable rules
- remove borders before adding more
- use one accent only for selection or action
- let list density rise only if scan speed stays high
```

- 핵심: Linear의 본질은 스타일이 아니라 low-noise density다
- 출처: Linear redesign article 기반 해석

---

## 3. Notion teardown 예시

```md
Product: Notion
Surface: writing / editing / AI assistance

First 3 seconds
- content is the main actor
- controls appear near context
- AI feels embedded, not bolted on

What works
- one flexible block model supports many workflows
- pre-packaged tools appear at the right moment
- delight comes from reduced friction, not visual spectacle

What not to copy literally
- beige or paper-like styling is not the main insight
- sparse UI only works if the system model is strong

Transferable rules
- start from the most common user action
- place tools near the object being edited
- prefer contextual reveal over permanent control bars
```

- 핵심: Notion의 포인트는 content-first + context-aware controls다
- 출처: Notion AI design article 기반 해석

---

## 4. anti-pattern 교정 예시

### Before

```txt
Hero
- logo
- big headline
- 4 KPI cards
- 6 feature pills
- 3 gradient badges
- 2 screenshots
- 1 testimonial
```

### After

```txt
Hero
- brand
- one headline
- one short supporting sentence
- primary CTA
- one dominant screenshot or photo
```

교정 규칙:

- 첫 화면에서 "설명 장치"를 줄이고 "핵심 신호"만 남긴다
- KPI, badge, testimonial은 다음 section으로 보낸다
- 카드가 interaction을 감싸지 않으면 제거를 우선 검토한다

- 출처: OpenAI anti-pattern guidance

---

## 5. 제품 UI용 anti-pattern 점검표

| 문제 | 흔한 증상 | 수정 방향 |
|---|---|---|
| 카드 모자이크 | 모든 구역이 보더/배경/그림자로 나뉨 | layout, whitespace, divider로 재구성 |
| 장식용 아이콘 | label 없이 아이콘만 많음 | 의미 없는 아이콘 제거, label 우선 |
| 서사 없는 이미지 | 예쁜데 제품/맥락을 설명하지 못함 | real context image로 교체하거나 texture로 격하 |
| 제품 안의 collage | empty/error 외 일반 화면에도 과한 일러스트 | spot 또는 low-fi UI로 낮춤 |
| 강한 카피, 약한 브랜드 | headline만 기억나고 제품명이 남지 않음 | brand hierarchy와 signature detail 강화 |

---

## 6. AI에게 줄 수 있는 teardown prompt 예시

```md
Review this UI using a product teardown lens.

Return:
- first 3-second impression
- composition diagnosis
- hierarchy diagnosis
- what feels product-specific
- what feels generic or AI-like
- 3 transferable rules
- 3 things to remove before redesigning

Do not describe it only as "clean" or "modern".
Name the actual structural reasons.
```

- 핵심: 평가 언어를 추상 감상문이 아니라 구조 진단으로 강제한다

---

## Sources

- https://developers.openai.com/blog/designing-delightful-frontends-with-gpt-5-4
- https://linear.app/now/how-we-redesigned-the-linear-ui
- https://vercel.com/geist/introduction
- https://vercel.com/design
- https://www.notion.com/blog/the-design-thinking-behind-notion-ai
- https://atlassian.design/foundations/illustrations/
