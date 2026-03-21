# context-vs-selector-store — Transcript

> 일시: 2026-03-21

---

## Q1. `$learn context는 언제 쓰고 언제 selector 기반 store로 끊어야 하는가?`

핵심 답변:

- `Context`는 "공유 값 전달"에 쓰고, selector 기반 store는 "자주 바뀌는 공유 상태를 좁게 구독"해야 할 때 쓴다.
- 더 본질적으로는 `값 vs 상태`보다 `broadcast 전달 vs selective subscription`의 차이로 보는 편이 정확하다.
- `theme`, `locale`, 현재 사용자, `dispatch`, store reference처럼 공통 환경/API는 `Context`가 자연스럽고, `todos[id]`, `metrics.cpu`, `notifications.unreadCount`처럼 consumer마다 slice가 다른 경우는 selector store가 자연스럽다.
- React 공식 문서 기준으로 `useContext`는 context 변경 시 consumer를 다시 렌더하고, external store는 `subscribe`/`getSnapshot`으로 연결된다.

## Q2. `가장 큰 차이는 "자주 바뀌는"과 "값 vs 상태"군요. 왜 "업데이트 빈도가 낮다"처럼 추상적으로 말하나요? "공통 환경/API"만으로는 차이가 약하고, Context를 잘게 자르는 것보다 selector store의 이점은 뭔가요?`

핵심 답변:

- 더 본질적인 차이는 `값 vs 상태`가 아니라 `broadcast 전달 vs selective subscription`이다.
- "업데이트 빈도"를 숫자로 고정하지 않는 이유는, 같은 변경 횟수라도 consumer 수, 트리 무게, interaction critical path에 따라 비용이 달라지기 때문이다.
- `Context`는 "하위 트리 전체가 거의 같은 의미로 공유하는 것"에 강하고, selector store는 "같은 상태 원본에서 각 컴포넌트가 서로 다른 slice를 읽는 것"에 강하다.
- React Redux도 store 전달은 Context로 하고, 실제 데이터 읽기는 `useSelector`로 한다.
- Context를 쪼개는 것은 방송 채널 수를 늘리는 방식이고, selector store는 같은 상태 원본에서 consumer마다 다른 조회를 거는 방식이라 더 세밀하다.

## Q3. `consumer들이 함께 영향받기 쉽습니다는 왜 가능성처럼 말했나요? 위 예시는 "하나의 값을 공유"와 "하나의 값을 기반으로 각 컴포넌트가 다룬다"로 이해하면 되나요? 구독 단위가 더 세밀하다는 말이 잘 이해되지 않습니다.`

핵심 답변:

- 더 정확히는 "같은 context를 읽는 consumer는 provider의 `value`가 바뀌면 영향을 받는다"이다.
- 다만 provider 아래 전체 subtree가 무조건 대상은 아니고, `그 context를 실제로 읽는 consumer`가 대상이므로 범위를 과장하지 않기 위해 느슨하게 표현했다.
- `Context`는 "하나의 값"보다 "하나의 전달 묶음"을 공유한다고 보는 편이 정확하다.
- `Context` 예시에서 `value={{ cpu, unread }}`라면 `unread`만 바뀌어도 `value` 전체가 새 묶음이 되므로 `cpu`만 읽는 consumer도 같은 context 변경 영향권에 들어간다.
- selector store에서는 `useStore((s) => s.cpu)`, `useStore((s) => s.unread)`처럼 consumer마다 다른 selector 결과를 기준으로 구독 단위를 나눌 수 있다.

## Q4. `네`

핵심 답변:

- 같은 대시보드 요구사항을 `Context 하나`, `Context 3개 분리`, `selector store`로 나란히 비교했다.
- `Context 하나`는 전달은 쉽지만 `value` 묶음이 커서 구독 단위가 크다.
- `Context 분리`는 `NotificationContext`, `ActionsContext`처럼 채널을 늘려 범위를 줄일 수 있지만, `cpu`, `memory`처럼 더 세밀한 slice가 많아질수록 Provider와 Hook이 늘어난다.
- selector store는 같은 상태 원본을 유지하면서도 `cpu`, `memory`, `unread`, `refresh`를 consumer별로 선택해 구독하므로 row/entity/metric 단위 화면에 자연스럽다.

## Q5. `하나의 "전달 단위"를 공유한다는 말을 더 쉬운 말로 이해시켜줄 수 있나요? Context value를 useMemo로 메모이제이션하지 않나요? 그거랑은 별개의 문제인가요?`

핵심 답변:

- `전달 단위`는 쉬운 말로 `한 묶음`, `한 덩어리`, `한 상자`라고 설명했다.
- React는 `value={{ currentUser, login }}`를 `currentUser`와 `login`으로 따로 추적하기보다 `value`라는 한 묶음으로 아래에 내려보낸다.
- `useMemo`/`useCallback`은 부모 리렌더 때 새 객체/새 함수를 매번 만드는 바람에 생기는 "불필요한 흔들림"을 줄여준다.
- 하지만 `value` 묶음 내부의 일부 필드가 실제로 바뀌면 memoized object도 새로 만들어지므로, 부분 구독 문제 자체는 해결하지 못한다.
- 한 문장으로 정리하면 "`useMemo`는 Context의 쓸데없는 value churn을 줄이고, selector store는 Context가 잘 못하는 부분 구독을 해결한다"였다.

## Q6. `네 비교와 체크표까지 보여주세요`

핵심 답변:

- `useMemo한 Context = 같은 상자를 덜 자주 새로 포장`
- `selector store = 상자 전체가 아니라 필요한 물건만 꺼내 보게 함`
- `useMemo`는 `value` 참조 안정화 문제를 해결하지만, `value` 내부 일부 필드 변경 시 consumer별 부분 구독은 해결하지 못한다.
- 체크표로 정리한 기준:
  - 공유 축이 몇 개 안 되고 모두가 같은 의미로 쓰면 `Context`
  - 소비자마다 slice가 다르고 동적 entity/row 단위 구독이 많으면 selector store
  - `Context`를 성능 때문에 계속 쪼개고 있다면 selector store 전환 신호

## 이해도 체크포인트

질문 1: 틀린 설명 하나를 고르기

1. `Context`는 provider 아래 전체 subtree를 무조건 다시 렌더한다.
2. selector store는 consumer마다 다른 slice를 선택해서 구독할 수 있다.
3. Context를 여러 개로 나누면 broadcast 범위를 줄일 수 있다.

사용자 답변: `1: 값이 변하지 않았거나, 값 소비하는 컴포넌트가 아니면 리렌더 x`

평가: pass. `provider 아래 전체 subtree`가 아니라 `그 context를 읽는 consumer`가 대상이라는 핵심을 정확히 잡았다.

질문 2: `100개 row가 있는 테이블에서 각 row는 rows[rowId]만 읽고, row별로 자주 업데이트된다.` 어떤 쪽이 더 자연스러운가?

사용자 답변: `selector store`

평가: pass. `특정 값만 읽고 자주 변경`된다는 이유로 selector store를 정확히 골랐다.

## 최종 이해도 확인

### 질문 1. `Context value`를 `useMemo`로 감싸는 것이 해결하는 문제와, 여전히 해결하지 못하는 문제를 각각 한 줄씩 쓰기

사용자 답변:

> useMemo의 메모제이션은 부모 리렌더시 value의 참조값을 안정시켜 리렌더를 방지하는것, 하지만 value 내부의 값이 바뀌어 소비자들이 리렌더되는건 막지 못함 -> useMemo가 메모제이션하는건 value의 참조값, 각 내부의 값들이 아니기때문

평가: pass. `참조 안정화`와 `부분 구독 불가`를 정확히 분리했다.

### 질문 2. `DashboardContext value={{ cpu, unread }}`에서 `CpuCard`는 `cpu`만 읽고 `Bell`은 `unread`만 읽는다. `unread`만 바뀌면 `CpuCard`는 왜 여전히 context 변경 영향권에 들어갈 수 있는가?

사용자 답변:

> value가 업데이트되기 때문

평가: pass. 보충하면 "`unread`만 바뀌어도 `value` 전체 reference가 새로 만들어지기 때문"이다.

### 질문 3. `200개 row가 있는 grid에서 각 row는 rows[rowId]만 읽고 자주 갱신된다` 상황에서 `Context 분할`보다 `selector store`가 더 자연스러운 이유를 한 줄로 쓰기

사용자 답변:

> 특정 값만 읽어야하고, 자주 갱신되므로 -> 만약 Context라면 엄청 많이 슬라이드하거나 그렇지 안으면 row[rowId] 하나만 바뀌어도 200개를 소비하는 각 컴포넌트 전부 리렌더

평가: pass. 동적 slice 구독과 과도한 Context 분할/광범위 영향의 문제를 함께 짚었다.
