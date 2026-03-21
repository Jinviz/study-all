# 프론트엔드 앱 구조 학습 주제 (2026-03-21)

## 맥락

- 원래 요청: react와 nextjs등 FE 앱에서 "도메인 레이어 - 매핑 - 렌더 레이어" 구조는 무조건 정답일까? 만약 맞다면 어떻게 구조를 잡는게 맞을까? / 만약 아니라면 어떤 구조로 잡아야할까?
- 좁히기 결과: 실무 앱 구조 설계, 데이터 변환 경계, 팀 차원의 아키텍처 기준이 핵심 관심사

## 전체 제안 요약

조사 기준에서 핵심은 `domain -> mapper -> render` 자체보다 아래 원칙에 가깝다.

- 파생 가능한 값은 state/effect보다 render 계산으로 둔다
- 데이터 접근은 가능하면 서버에서 처리한다
- `use client` 경계는 가능한 좁게 유지한다
- 폴더 구조보다 경계 기준과 리뷰 기준을 먼저 합의한다

## 제안한 주제 전체

| #   | 주제                                                                            | 유형    | 태그     | 실행 명령어                                                                                                               |
| --- | ------------------------------------------------------------------------------- | ------- | -------- | ------------------------------------------------------------------------------------------------------------------------- |
| 1   | 레이어보다 경계가 먼저다: React/Next 앱 구조의 판단 기준                        | routine | 실무주의 | `$routine React Next 앱 구조의 판단 기준: 서버/클라이언트/파생 계산 경계`                                                 |
| 2   | API 응답 -> 도메인 모델 -> UI props: 매핑을 어디서 할 것인가                    | routine | 실무주의 | `$routine API 응답에서 UI props까지: React Next 매핑 경계 설계`                                                           |
| 3   | 팀 아키텍처 룰북 만들기: 폴더 구조보다 리뷰 기준을 먼저 합의하기                | routine | 실무주의 | `$routine React Next 팀 아키텍처 룰북: 리뷰 기준과 예외 규칙`                                                             |
| 4   | Next.js App Router에서 Server-First 구조 잡기                                   | routine | 실무주의 | `$routine Next App Router Server-First 구조와 client boundary 설계`                                                       |
| 5   | 왜 `domain -> mapper -> render`를 모든 화면에 강제하면 과설계가 되기 쉬운가?    | learn   | 실무주의 | `$learn React와 Next.js 앱에서 domain -> mapper -> render를 모든 화면에 강제하면 왜 과설계가 되기 쉬운가?`                |
| 6   | React에서 파생 데이터는 왜 state/effect가 아니라 render에서 계산해야 하나?      | learn   | 실무주의 | `$learn React에서 API 응답을 가공한 값은 왜 state/useEffect보다 render 계산으로 두는 편이 맞는가?`                        |
| 7   | Next.js에서 Server Component와 Client Component 사이의 매핑은 어디서 해야 하나? | learn   | 실무주의 | `$learn Next.js App Router에서 서버 데이터 매핑은 Server Component에서 끝내고 Client Component에는 무엇만 넘겨야 하는가?` |
| 8   | 좋은 폴더 구조보다 더 중요한 팀 합의는 무엇인가?                                | learn   | 실무주의 | `$learn React Next 팀에서 폴더 구조보다 먼저 합의해야 할 아키텍처 기준은 무엇인가?`                                       |

## 주제별 메모

### 1. 레이어보다 경계가 먼저다: React/Next 앱 구조의 판단 기준

- 왜 이 주제인가: 폴더와 레이어를 어떤 기준으로 나눌지 막힌 상태에서 가장 먼저 필요한 상위 판단 기준이다.
- 다룰 축:
  - 서버 전용 로직과 브라우저 상호작용 로직 구분
  - 저장해야 할 상태와 render에서 파생 가능한 값 구분
  - 도메인 추상화가 필요한 화면과 과한 추상화가 되는 화면 구분

### 2. API 응답 -> 도메인 모델 -> UI props: 매핑을 어디서 할 것인가

- 왜 이 주제인가: 서버 응답을 어떤 계층에서 정규화하고 어떤 형태로 UI에 전달할지가 핵심 난점이었다.
- 다룰 축:
  - API DTO와 UI View Model의 차이
  - 서버에서 매핑을 끝낼지 클라이언트에서 가공할지
  - 단순 passthrough와 명시적 mapper 분리의 기준

### 3. 팀 아키텍처 룰북 만들기: 폴더 구조보다 리뷰 기준을 먼저 합의하기

- 왜 이 주제인가: 팀 차원의 일관성과 코드 리뷰 기준을 만들고 싶은 목적에 직접 연결된다.
- 다룰 축:
  - 언제 mapper 분리를 요구할지
  - 언제 `use client`를 허용할지
  - 언제 공용 domain abstraction을 만들지

### 4. Next.js App Router에서 Server-First 구조 잡기

- 왜 이 주제인가: React 일반론보다 Next.js App Router의 기본 구조가 이미 server-first이기 때문이다.
- 다룰 축:
  - Server Component 기본값 활용
  - 상호작용 위젯만 Client Component로 내리기
  - 서버 fetch, 직렬화 가능한 props, client boundary 최소화

### 5. 왜 `domain -> mapper -> render`를 모든 화면에 강제하면 과설계가 되기 쉬운가?

- 왜 이 주제인가: 질문 자체를 가장 직접적으로 검토하는 learn 주제다.
- 다룰 축:
  - CRUD 화면과 복잡한 상호작용 화면의 차이
  - 화면별 복잡도에 맞는 구조 차등 적용
  - 불필요한 mapper/domain 분리의 비용

### 6. React에서 파생 데이터는 왜 state/effect가 아니라 render에서 계산해야 하나?

- 왜 이 주제인가: 매핑 레이어 고민이 derived state와 섞여 구조를 과하게 만들기 쉽다.
- 다룰 축:
  - render 계산과 stored state의 구분
  - effect로 동기화할 때 생기는 이중 렌더와 stale state 문제
  - 비용이 큰 계산일 때 `useMemo`를 고려하는 기준

### 7. Next.js에서 Server Component와 Client Component 사이의 매핑은 어디서 해야 하나?

- 왜 이 주제인가: 데이터 변환 경계가 가장 많이 혼란스러운 지점이 서버/클라이언트 경계다.
- 다룰 축:
  - Server Component에서 DTO -> View Model 변환
  - Client Component에는 직렬화 가능한 최소 props만 전달
  - 브라우저 상호작용에 필요한 상태만 클라이언트에 남기기

### 8. 좋은 폴더 구조보다 더 중요한 팀 합의는 무엇인가?

- 왜 이 주제인가: 구조는 결과물이고, 실제로 유지보수성을 좌우하는 것은 팀이 합의한 판단 규칙이다.
- 다룰 축:
  - source of truth
  - 매핑 위치
  - server-only 보호
  - 예외 허용 기준

## 추천 시작점

- 추천 주제: 1번 `레이어보다 경계가 먼저다: React/Next 앱 구조의 판단 기준`
- 이유: `domain layer`를 둘지, 얇은 mapper만 둘지, server fetch + presentational component로 끝낼지를 일관되게 판단하려면 먼저 경계 기준이 필요하다.

## 참고 기준

- React: Keeping Components Pure
- React: You Might Not Need an Effect
- Next.js: `use client`
- Next.js: Production Checklist

## 바로 시작하려면

[x] `$routine React Next 앱 구조의 판단 기준: 서버/클라이언트/파생 계산 경계`

[ ] `$routine API 응답에서 UI props까지: React Next 매핑 경계 설계`
[ ] `$learn React와 Next.js 앱에서 domain -> mapper -> render를 모든 화면에 강제하면 왜 과설계가 되기 쉬운가?`
[ ] `$learn Next.js App Router에서 서버 데이터 매핑은 Server Component에서 끝내고 Client Component에는 무엇만 넘겨야 하는가?`
