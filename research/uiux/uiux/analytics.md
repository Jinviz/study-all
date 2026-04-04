# UI/UX 핵심 원칙 — 분석

기준 날짜: 2026-04-04

---

## 1. Nielsen 10 Usability Heuristics

Jakob Nielsen이 1994년 정립한 사용성 평가 기준. 249개 사용성 문제 분석 기반.

| # | 이름 | 핵심 | 프론트엔드 적용 |
|---|---|---|---|
| 1 | Visibility of System Status | 시스템 상태를 항상 피드백 | 로딩 스피너, 토스트, progress bar |
| 2 | Match with Real World | 사용자 언어와 현실 세계 관습 사용 | 전문 용어 대신 일상 용어, 자연스러운 순서 |
| 3 | User Control & Freedom | 실수에 대한 "비상구" 제공 | undo/redo, 뒤로가기, 모달 닫기 |
| 4 | Consistency & Standards | 플랫폼·업계 관행 준수 | 디자인 토큰, 컴포넌트 라이브러리 |
| 5 | Error Prevention | 에러 발생 자체를 방지 | 입력 유효성 검사, 삭제 전 확인 다이얼로그 |
| 6 | Recognition over Recall | 기억이 아닌 인식에 의존 | 드롭다운, 자동완성, 최근 항목 표시 |
| 7 | Flexibility & Efficiency | 초보/전문가 모두 지원 | 키보드 단축키, 커스터마이징 |
| 8 | Aesthetic & Minimalist Design | 불필요한 정보 제거 | 핵심 CTA에 집중, 장식 최소화 |
| 9 | Error Recovery | 에러를 평문으로 설명 + 해결책 제시 | "이메일 형식이 올바르지 않습니다" (코드 대신) |
| 10 | Help & Documentation | 필요시 쉽게 찾을 수 있는 도움말 | 인라인 힌트, 툴팁, 검색 가능한 FAQ |

- 출처: https://www.nngroup.com/articles/ten-usability-heuristics/

---

## 2. Laws of UX — 핵심 법칙 분류

### 2-1. 의사결정 & 인지

| 법칙 | 요약 | 디자인 시사점 |
|---|---|---|
| **Hick's Law** | 선택지가 많을수록 결정 시간이 로그적으로 증가 | 옵션 수 제한, 단계적 노출(progressive disclosure) |
| **Miller's Law** | 작업 기억 용량은 7±2개 | 정보를 5~9개 청크로 그룹화 |
| **Cognitive Load** | 인터페이스 운용에 필요한 정신 자원의 총량 | extraneous load 제거, 기존 mental model 활용 |
| **Choice Overload** | 선택지가 과다하면 결정 자체를 회피 | 추천/기본값 제공, 필터링 |

### 2-2. 동작 & 반응

| 법칙 | 요약 | 디자인 시사점 |
|---|---|---|
| **Fitts's Law** | 타겟 획득 시간 = f(거리, 크기) | 중요 버튼은 크게, 자주 쓰는 액션은 가까이 |
| **Doherty Threshold** | 응답 400ms 미만이면 생산성 급증 | 낙관적 UI, skeleton screen, 비동기 처리 |

### 2-3. 시각 지각 (Gestalt)

| 법칙 | 요약 | 디자인 시사점 |
|---|---|---|
| **Proximity** | 가까운 요소는 그룹으로 인식 | 관련 필드 그룹화, 섹션 간 충분한 간격 |
| **Similarity** | 유사한 요소를 같은 그룹으로 인식 | 같은 역할은 같은 스타일, 다른 역할은 시각적 차별화 |
| **Common Region** | 경계를 공유하는 요소를 그룹으로 인식 | 카드, 구분선, 배경색으로 영역 구분 |
| **Prägnanz** | 복잡한 형태를 가장 단순하게 해석 | 단순한 도형·아이콘, 명확한 레이아웃 |
| **Uniform Connectedness** | 시각적으로 연결된 요소는 관련된 것으로 인식 | 선, 화살표, 색상 연결로 관계 표현 |

### 2-4. 기억 & 주의

| 법칙 | 요약 | 디자인 시사점 |
|---|---|---|
| **Serial Position Effect** | 처음과 마지막 항목을 가장 잘 기억 | 중요한 메뉴를 첫/끝에 배치 |
| **Von Restorff Effect** | 이질적 요소가 가장 잘 기억됨 | CTA 버튼에 대비색, 핵심 정보 시각적 강조 |
| **Peak-End Rule** | 절정과 끝의 경험으로 전체를 판단 | 완료 화면/성공 애니메이션에 투자 |
| **Zeigarnik Effect** | 미완료 작업을 더 잘 기억 | 진행 바, 체크리스트로 완료 동기 부여 |

### 2-5. 시스템 복잡성

| 법칙 | 요약 | 디자인 시사점 |
|---|---|---|
| **Tesler's Law** | 어떤 시스템이든 제거 불가능한 최소 복잡성이 존재 | 복잡성을 사용자가 아닌 시스템이 흡수하게 설계 |
| **Postel's Law** | 받는 것은 관대하게, 보내는 것은 엄격하게 | 입력은 유연하게 수용(다양한 날짜 형식 등), 출력은 일관되게 |
| **Jakob's Law** | 사용자는 다른 사이트에서 익힌 방식을 기대 | 업계 표준 패턴 준수 (e.g. 장바구니 아이콘 우상단) |
| **Pareto Principle** | 80%의 결과는 20%의 원인에서 발생 | 가장 많이 쓰는 20% 기능에 집중 최적화 |

- 출처: https://lawsofux.com/

---

## 3. 인지 부하(Cognitive Load) 관리 프레임워크

### 인지 부하의 3유형

| 유형 | 정의 | 대응 |
|---|---|---|
| **Intrinsic** | 과제 자체의 고유 복잡성 (제거 불가) | 청킹, 단계 분할로 완화 |
| **Extraneous** | 과제와 무관한 불필요한 처리 (제거 대상) | 장식 제거, 명확한 레이아웃 |
| **Germane** | 학습·이해에 투입되는 유익한 처리 (촉진 대상) | 패턴 일관성, 점진적 노출 |

### 3가지 핵심 전략 (NNG)

1. **시각적 잡음 제거** — 불필요한 링크, 장식, 이미지 삭제
2. **기존 Mental Model 활용** — 사용자가 다른 사이트에서 학습한 레이블·레이아웃 그대로 사용
3. **인지 과제 외부화(Offload)** — 이미지로 텍스트 대체, 기본값 설정, 이전 입력 자동 채움

- 출처: https://www.nngroup.com/articles/minimize-cognitive-load/

---

## 4. UI 디자인 5대 원칙

### 4-1. 시각적 위계 (Visual Hierarchy)

사용자의 시선 흐름을 제어. 크기, 색상, 대비, 간격, 위치로 중요도 전달.
- 제목 > 부제 > 본문 순서의 타이포그래피
- CTA 버튼은 가장 높은 시각적 무게
- F 패턴(텍스트), Z 패턴(랜딩페이지) 스캔 고려

### 4-2. 일관성 (Consistency)

- **내부 일관성**: 앱 내에서 같은 액션은 같은 모양/동작
- **외부 일관성**: 플랫폼·업계 표준 준수
- 구현: 디자인 토큰(CSS variables), 컴포넌트 라이브러리, hover/active/focus 상태 통일

### 4-3. 어포던스 (Affordance)

요소의 시각적 속성이 사용법을 암시.
- 버튼은 눌릴 수 있게 보여야 함 (그림자, 커서 변화)
- 링크는 색상·밑줄로 구분
- 드래그 가능 요소에 grab 핸들

### 4-4. 피드백 (Feedback)

모든 사용자 액션에 즉각적 응답.
- 시각적: 버튼 눌림 효과, 색상 변화
- 청각적: 알림음 (선택적)
- 촉각적: 모바일 진동 (선택적)
- 정보적: 성공/에러 메시지, 진행 표시

### 4-5. 접근성 (Accessibility)

모든 사용자가 동등하게 이용 가능하도록 설계.
- 색상 대비 비율 4.5:1 이상 (WCAG AA)
- 키보드 내비게이션 가능
- 스크린 리더 호환 (시맨틱 HTML, ARIA)
- 터치 타겟 최소 44×44px (모바일)

- 출처: https://www.lyssna.com/blog/ui-design-principles/, https://www.uxdesigninstitute.com/blog/ux-design-principles-2026/

---

## 5. 판단 체크리스트

새 UI를 설계하거나 리뷰할 때 점검:

- [ ] 시스템 상태가 사용자에게 보이는가? (Heuristic #1)
- [ ] 선택지가 7개 이하인가? (Miller + Hick)
- [ ] 중요 타겟이 충분히 크고 가까운가? (Fitts)
- [ ] 응답 시간이 400ms 이내인가? (Doherty)
- [ ] 실수를 되돌릴 수 있는가? (Heuristic #3)
- [ ] 관련 요소가 시각적으로 그룹화되어 있는가? (Gestalt)
- [ ] extraneous cognitive load를 유발하는 장식이 없는가?
- [ ] 색상 대비가 4.5:1 이상인가? (WCAG AA)
- [ ] 키보드만으로 모든 기능 사용 가능한가?
- [ ] CTA가 시각적으로 가장 두드러지는가? (Von Restorff)
