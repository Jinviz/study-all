# UX Principles Review Checklist

research/uiux/uiux/ 에서 추출한 리뷰 기준.
Nielsen 10 Heuristics, Laws of UX, 인지 부하, 접근성.

## Table of Contents

1. [Nielsen 10 Heuristics 요약](#nielsen-10-heuristics-요약)
2. [Laws of UX 분류](#laws-of-ux-분류)
3. [시스템 상태 가시성](#시스템-상태-가시성)
4. [사용자 제어와 자유](#사용자-제어와-자유)
5. [에러 예방과 복구](#에러-예방과-복구)
6. [인지 부하](#인지-부하)
7. [접근성](#접근성)
8. [인터랙션 설계](#인터랙션-설계)
9. [판단 체크리스트](#판단-체크리스트)

---

## Nielsen 10 Heuristics 요약

| # | 이름 | 핵심 | 프론트엔드 구현 예시 |
|---|---|---|---|
| 1 | Visibility of System Status | 시스템 상태를 항상 피드백 | 로딩 스피너, 토스트, progress bar |
| 2 | Match with Real World | 사용자 언어와 현실 세계 관습 사용 | 전문 용어 대신 일상 용어, 자연스러운 순서 |
| 3 | User Control & Freedom | 실수에 대한 "비상구" 제공 | undo/redo, 뒤로가기, 모달 닫기 |
| 4 | Consistency & Standards | 플랫폼/업계 관행 준수 | 디자인 토큰, 컴포넌트 라이브러리 |
| 5 | Error Prevention | 에러 발생 자체를 방지 | 입력 유효성 검사, 삭제 전 확인 다이얼로그 |
| 6 | Recognition over Recall | 기억이 아닌 인식에 의존 | 드롭다운, 자동완성, 최근 항목 표시 |
| 7 | Flexibility & Efficiency | 초보/전문가 모두 지원 | 키보드 단축키, 커스터마이징 |
| 8 | Aesthetic & Minimalist Design | 불필요한 정보 제거 | 핵심 CTA에 집중, 장식 최소화 |
| 9 | Error Recovery | 에러를 평문으로 설명 + 해결책 제시 | "이메일 형식이 올바르지 않습니다" (코드 대신) |
| 10 | Help & Documentation | 필요시 쉽게 찾을 수 있는 도움말 | 인라인 힌트, 툴팁, 검색 가능한 FAQ |

---

## Laws of UX 분류

### 행동 (동작 & 반응)

| 법칙 | 요약 | 디자인 시사점 |
|---|---|---|
| **Fitts's Law** | 타겟 획득 시간 = f(거리, 크기) | 중요 버튼은 크게, 자주 쓰는 액션은 가까이 |
| **Doherty Threshold** | 응답 400ms 미만이면 생산성 급증 | 낙관적 UI, skeleton screen, 비동기 처리 |

### 지각 (시각 — Gestalt)

| 법칙 | 요약 | 디자인 시사점 |
|---|---|---|
| **Proximity** | 가까운 요소는 그룹으로 인식 | 관련 필드 그룹화, 섹션 간 충분한 간격 |
| **Similarity** | 유사한 요소를 같은 그룹으로 인식 | 같은 역할은 같은 스타일, 다른 역할은 시각적 차별화 |
| **Common Region** | 경계를 공유하는 요소를 그룹으로 인식 | 카드, 구분선, 배경색으로 영역 구분 |
| **Praegnanz** | 복잡한 형태를 가장 단순하게 해석 | 단순한 도형/아이콘, 명확한 레이아웃 |
| **Uniform Connectedness** | 시각적으로 연결된 요소는 관련된 것으로 인식 | 선, 화살표, 색상 연결로 관계 표현 |

### 인지 (의사결정 & 인지 부하)

| 법칙 | 요약 | 디자인 시사점 |
|---|---|---|
| **Hick's Law** | 선택지가 많을수록 결정 시간이 로그적으로 증가 | 옵션 수 제한, 단계적 노출(progressive disclosure) |
| **Miller's Law** | 작업 기억 용량은 7+/-2개 | 정보를 5~9개 청크로 그룹화; 선택지 7개 이하 |
| **Cognitive Load** | 인터페이스 운용에 필요한 정신 자원의 총량 | extraneous load 제거, 기존 mental model 활용 |
| **Choice Overload** | 선택지가 과다하면 결정 자체를 회피 | 추천/기본값 제공, 필터링 |

### 시각 (주의 & 강조)

| 법칙 | 요약 | 디자인 시사점 |
|---|---|---|
| **Von Restorff Effect** | 이질적 요소가 가장 잘 기억됨 | CTA 버튼에 대비색, 핵심 정보 시각적 강조 |

### 기억 (기억 & 경험)

| 법칙 | 요약 | 디자인 시사점 |
|---|---|---|
| **Serial Position Effect** | 처음과 마지막 항목을 가장 잘 기억 | 중요한 메뉴를 첫/끝에 배치 |
| **Peak-End Rule** | 절정과 끝의 경험으로 전체를 판단 | 완료 화면/성공 애니메이션에 투자 |
| **Zeigarnik Effect** | 미완료 작업을 더 잘 기억 | 진행 바, 체크리스트로 완료 동기 부여 |
| **Jakob's Law** | 사용자는 다른 사이트에서 익힌 방식을 기대 | 업계 표준 패턴 준수 |
| **Tesler's Law** | 제거 불가능한 최소 복잡성이 존재 | 복잡성을 사용자가 아닌 시스템이 흡수 |
| **Postel's Law** | 받는 것은 관대하게, 보내는 것은 엄격하게 | 입력은 유연하게 수용, 출력은 일관되게 |
| **Pareto Principle** | 80%의 결과는 20%의 원인에서 발생 | 가장 많이 쓰는 20% 기능에 집중 최적화 |

---

## 시스템 상태 가시성

> Nielsen #1: Visibility of System Status

### CRITICAL

- **로딩 상태 피드백 없음** — 비동기 작업(fetch, 제출) 중 사용자에게 아무 시각적 변화 없음. 사용자는 버튼을 다시 누르거나 이탈. → 로딩 인디케이터, 버튼 비활성화, skeleton UI 중 적절한 것 적용.
- **에러 상태 UI 부재** — 에러 발생 시 UI가 변하지 않거나 빈 화면. 사용자는 원인을 알 수 없음. → 에러 메시지 + 복구 액션(재시도, 뒤로가기) 제공.

### WARNING

- **진행률 미표시** — 다단계 프로세스(결제, 설문)에서 현재 위치/전체 단계가 보이지 않음. → 스텝 인디케이터, 프로그레스 바.
- **성공 피드백 부재** — 작업 완료(저장, 삭제) 후 시각적 확인 없음. Peak-End Rule 위반: 마지막 경험이 전체 인상을 결정. → 토스트, 체크마크, 상태 변경 등.
- **배경 작업 미표시** — 업로드, 동기화 등 진행 중인 배경 작업이 보이지 않음. Doherty Threshold: 응답 400ms 미만이면 생산성 급증, 이상이면 반드시 피드백. → 진행률 표시.

---

## 사용자 제어와 자유

> Nielsen #3, #7

### CRITICAL

- **되돌리기 불가** — 삭제/변경 후 undo 방법 없음. 사용자 공포 유발. → 확인 대화상자 또는 undo 토스트.

### WARNING

- **모달 탈출 불가** — ESC 키, 바깥 클릭으로 닫을 수 없는 모달. → ESC + overlay 클릭으로 닫기 제공.
- **긴 작업 취소 불가** — 업로드, 다단계 폼에서 중간 취소 방법 없음. → 취소 버튼 + 부분 저장.
- **키보드 트랩** — focus가 모달/드롭다운 안에 갇혀 빠져나올 수 없음. → focus trap은 모달 내부만, ESC로 해제.

---

## 에러 예방과 복구

> Nielsen #5, #9

### WARNING

- **위험 작업에 경고 없음** — 대량 삭제, 계정 탈퇴 등에 확인 단계 없음. → 확인 대화상자 + 결과 설명.
- **에러 메시지가 기술적** — "Error 500", "null reference" 등 사용자가 이해할 수 없는 메시지. → 원인 + 해결 방법을 일상 언어로.
- **인라인 유효성 검사 미적용** — 폼 제출 후에야 에러 표시. Zeigarnik Effect: 미완료 항목을 즉시 표시하면 완료 동기 부여. → 필드 blur 시 실시간 검증.
- **에러 위치 미표시** — 에러 메시지가 폼 상단에만 표시되고, 문제가 있는 필드가 어딘지 모름. → 에러 필드로 스크롤 + 필드별 에러 메시지.

---

## 인지 부하

> Hick's Law, Miller's Law, Cognitive Load Theory, NNG 프레임워크

인지 부하의 3유형:
- **Intrinsic** — 과제 자체의 고유 복잡성 (제거 불가). 청킹, 단계 분할로 완화.
- **Extraneous** — 과제와 무관한 불필요한 처리 (제거 대상). 장식 제거, 명확한 레이아웃.
- **Germane** — 학습/이해에 투입되는 유익한 처리 (촉진 대상). 패턴 일관성, 점진적 노출.

NNG 3가지 핵심 전략:
1. **시각적 잡음 제거** — 불필요한 링크, 장식, 이미지 삭제
2. **기존 Mental Model 활용** — 사용자가 다른 사이트에서 학습한 레이블/레이아웃 그대로 사용
3. **인지 과제 외부화(Offload)** — 이미지로 텍스트 대체, 기본값 설정, 이전 입력 자동 채움

### WARNING

- **선택지 과다** — 한 화면에 7개 이상의 동등한 선택지 (Miller's Law 임계값: 선택지 7개). Hick's Law: 선택지 수에 로그 비례하여 결정 시간 증가. → 카테고리로 그룹화, 추천/기본값 제시.
- **정보 과다** — 한 화면에 모든 정보/설정을 나열. Miller's Law: 작업 기억은 7+/-2 청크. → Progressive Disclosure: 기본 -> 고급 -> 전문가 단계로 점진적 노출.
- **시각적 계층 부재** — 모든 요소가 동등한 시각적 무게. 사용자가 어디서부터 봐야 할지 모름. → 크기, 색상, 간격으로 계층 만들기. (NNG: 시각적 잡음 제거)
- **일관성 부재** — 같은 기능이 다른 위치/모양. Jakob's Law: 사용자는 다른 사이트에서의 경험을 기반으로 기대함. → 컨벤션 준수, 컴포넌트 재사용. (NNG: 기존 Mental Model 활용)

### INFO

- **Von Restorff 미활용** — 핵심 CTA가 주변 요소와 시각적으로 차별화되지 않음. → 색상, 크기, 여백으로 핵심 요소 강조.
- **Serial Position 미활용** — 중요 항목이 목록 중간에 위치. → 가장 중요한 것을 처음 또는 마지막에 배치.
- **인지 과제 외부화 미적용** — 사용자가 기억/계산해야 하는 정보를 UI에서 보여주지 않음. → 기본값 설정, 이전 입력 자동 채움, 이미지로 텍스트 대체. (NNG: Offload)

---

## 접근성

> WCAG, Keyboard Navigation, Screen Reader, Visual Quality

접근성은 별도 감사가 아니라 시인성, 안정감, 조작 신뢰도를 높이는 미감 규칙이다.

접근성 계층:
- **색상 대비**: 일반 텍스트 4.5:1, 큰 텍스트 3:1, 비텍스트 식별 정보(focus ring/icon/border/state) 3:1
- **키보드 내비게이션**: 모든 인터랙티브 요소에 키보드 접근 가능
- **스크린 리더 호환**: 시맨틱 HTML, ARIA
- **터치/클릭 타겟**: 최소 24×24 CSS px (웹 안전선), 48dp (터치 친화 기본값)
- **Reflow**: 400% zoom / 320px 폭에서 단방향 스크롤 유지
- **텍스트 확대**: 200% resize + text spacing override에 콘텐츠 손실 없음

### CRITICAL

- **키보드 접근 불가** — 인터랙티브 요소(`<div onClick>`, `<span onClick>`)에 키보드로 접근 불가. 사용자의 일부를 완전히 차단. → `<button>`, `<a>` 등 시맨틱 요소 사용, 또는 `role` + `tabIndex` + `onKeyDown`.
- **색상만으로 정보 전달** — 에러를 빨간색만으로 표시하고 아이콘/텍스트 없음. 색각 이상자 접근 불가. → 색상 + 아이콘 + 텍스트로 정보 전달.
- **대비 부족 (텍스트)** — 텍스트와 배경의 명도 대비가 WCAG AA 미만 (일반 텍스트 4.5:1, 큰 텍스트 3:1). → 대비 비율 보장.
- **대비 부족 (비텍스트)** — focus ring, icon, border, selected state 같은 조작/상태 구분 시각 정보의 대비가 3:1 미만. → 대비는 text on background뿐 아니라 border on surface, icon on tint, focus ring on overlay까지 본다.

### WARNING

- **포커스 링 부실** — `outline: none`으로 제거하거나, 1px hairline focus만 제공. 키보드 사용자가 현재 위치를 모름. → 2px 이상 outline + offset 기본값. `:focus-visible`로 커스텀. component radius와 맞는 ring radius 사용. sticky/fixed UI에 가려지지 않도록 `scroll-margin-top` 고려.
- **타겟 사이즈 미달** — icon-only button, pagination arrow, close button 등의 hit area가 24×24px 미만. → 시각 크기와 hit area를 분리해도 되지만, 누르는 면적은 최소 24×24px 보장. 터치 UI는 48dp 권장.
- **alt 텍스트 부재/부적절** — `<img>`에 alt 없거나 "image1.png" 같은 무의미한 값. → 이미지의 의미를 전달하는 텍스트, 장식이면 `alt=""`.
- **ARIA 라벨 누락** — 아이콘 전용 버튼에 텍스트 라벨 없음. 스크린 리더가 "버튼"만 읽음. → `aria-label` 또는 visually hidden 텍스트.
- **폼 라벨 미연결** — `<input>` 에 `<label>` 미연결. 스크린 리더가 필드 목적을 읽을 수 없음. → `<label htmlFor>` 또는 `aria-labelledby`.
- **Reflow 실패** — 400% zoom 또는 320px 폭에서 가로 스크롤 발생하거나 콘텐츠 잘림. → 읽기 중심 화면은 single-column 스택. 고정 높이 안 text 잘림 확인. viewport unit으로 text 강제 조절 지양.
- **텍스트 확대 시 깨짐** — 200% text resize 또는 line-height 1.5/letter-spacing 0.12em override 시 레이아웃 붕괴. → text spacing override에 버티지 못하면 기본 리듬도 불안정할 가능성 큼.
- **hover/focus 콘텐츠 계약 위반** — tooltip, hover card 등 추가 콘텐츠가 dismissible/hoverable/persistent 조건 미충족. → hover로 뜨는 정보는 focus로도 접근 가능, 포인터를 올려도 사라지면 안 됨, 닫기 수단 없이 다른 내용 가리면 안 됨. critical info를 hover-only로 두지 않는다.

---

## 인터랙션 설계

> Fitts's Law, Affordance, Feedback

### WARNING

- **터치 타겟 미달** — 모바일에서 버튼/링크가 44×44px 미만. Fitts's Law: 작은 타겟은 클릭 시간 증가. → 최소 44×44px (Apple HIG), 48×48px (Material).
- **어포던스 부재** — 클릭 가능한 요소가 클릭 가능해 보이지 않음. 커서 변경 없음, hover 효과 없음. → cursor: pointer, hover 스타일, 밑줄(링크).
- **이중 제출 방지 없음** — 버튼 클릭 후 비활성화 없이 중복 제출 가능. → 제출 중 버튼 disabled + 로딩 표시.

### INFO

- **Postel's Law 미적용** — 사용자 입력을 엄격하게만 받음. 전화번호, 우편번호 등에서 포맷이 틀리면 거부. → 입력은 관대하게 수용하고 내부에서 정규화.

---

## 판단 체크리스트

새 UI를 설계하거나 리뷰할 때 점검:

- [ ] 시스템 상태가 사용자에게 보이는가? (Heuristic #1)
- [ ] 선택지가 7개 이하인가? (Miller's Law 임계값: 7개)
- [ ] 중요 타겟이 충분히 크고 가까운가? (Fitts's Law)
- [ ] 응답 시간이 400ms 이내인가? (Doherty Threshold: 400ms)
- [ ] 실수를 되돌릴 수 있는가? (Heuristic #3)
- [ ] 관련 요소가 시각적으로 그룹화되어 있는가? (Gestalt)
- [ ] extraneous cognitive load를 유발하는 장식이 없는가? (NNG: 시각적 잡음 제거)
- [ ] 텍스트 대비 4.5:1, 큰 텍스트 3:1, 비텍스트 식별 정보 3:1을 충족하는가?
- [ ] 키보드만으로 모든 기능 사용 가능한가?
- [ ] focus ring이 2px 이상으로 배경에 묻히지 않는가?
- [ ] 터치/클릭 타겟이 최소 24×24px인가? (모바일은 48dp)
- [ ] 400% zoom / 320px 폭에서 단방향 스크롤로 유지되는가?
- [ ] hover/focus 추가 콘텐츠가 dismissible, hoverable, persistent한가?
- [ ] CTA가 시각적으로 가장 두드러지는가? (Von Restorff)
