# 2026-03-21-react-next-server-client-derived-boundary Review QnA

---

## 2026-03-22 (via /project-review)

### Server-first, client-leaf boundary in App Router [first_pass → L1]
**Q**: App Router에서 컴포넌트 구조를 잡을 때 기본값은 무엇인가요? 그리고 어떤 경우에만 작은 leaf를 Client Component로 내려야 하나요?
**A**: App Router에서 컴포넌트의 기본값은 서버 컴포넌트입니다. 클라이언트 컴포넌트 바운더리로 선언하기 위해서는 컴포넌트 최상단에 "use client" 디렉티브가 필요하고, 이 지시자가 선언된 컴포넌트 ~ 하위 컴포넌트 트리는 전체가 클라이언트 컴포넌트가 되기때문에, 꼭 클라이언트 컴포넌트여야하는 부분(인터렉션, useXXX 훅 필요등등..)을 최대한 leaf하게 내려서 선언해야합니다
**Score**: first_pass

### use client is a module graph boundary, not a single component flag [first_pass → L1]
**Q**: 'use client'를 상위 layout 전체에 붙이지 말고 가능한 아래쪽 작은 leaf에만 둬야 하는 이유를 한 문장 또는 두 문장으로 설명해보세요.
**A**: 1번 문제에서 설명했듯, "use client" 지시자는 "이 컴포넌트는 클라이언트 컴포넌트입니다."가 아니라 "이 컴포넌트부터 클라이언트 컴포넌트 바운더리입니다."라는 지시자이기때문입니다. 즉, "use client" 지시자가 있는 컴포넌트 ~ 하위 컴포넌트 트리 전체가 클라이언트 컴포넌트가 되기때문에, 꼭 클라이언트 컴포넌트가 아니여도되는 컴포넌트들도 클라이언트 컴포넌트로 선언되어 서버 컴포넌트의 이점을 못 누릴수있습니다.
**Score**: first_pass

### pathname/searchParams belong to page props or client navigation hooks because layouts can go stale [first_pass → L1]
**Q**: 왜 pathname이나 searchParams를 layout에서 직접 소유하면 안 되고, page의 prop이나 작은 Client Component의 navigation hook 쪽으로 미뤄야 하나요?
**A**: App router에서의 layout은 페이지 전환(네비게이션)시에도 상태를 유지하기 떄문입니다. 만약 이러한 layout에 pathname이나 searchParams를 허용하면, 최신 상태가 중요한 url 상태가 stale한 상태를 받을수있을 위험이 존재합니다.
**Score**: first_pass

### Derived values should be calculated during render instead of synchronized state/effects [first_pass → L1]
**Q**: props나 기존 state로 바로 계산할 수 있는 값을 굳이 또 state로 저장하고 useEffect로 동기화하지 말아야 하는 이유를 설명해보세요.
**A**: 파생값으로 계산될수있는 값은 상태로 만들지 않는게 좋습니다. 왜냐하면 상태로 관리하는 순간 문제에서 언급한것처럼 useEffect로 동기화를 해야하는데, useEffect의 경우 렌더 후 실행되므로 아래와 같은 문제 가능성이 존재합니다. A state가 의존성으로 있는 useEffect안에 setB() 존재 -> 렌더 -> 현재 B state 값으로 화면에 렌더링 -> useEffect 실행 -> A state 변경되어 B state 값 바뀜 -> 리렌더 -> 사용자 입장에서는 화면 깜빡임같은 불편함에 노출됨
**Score**: first_pass

### Filter pages fit the pattern: page searchParams -> server fetch -> small client input [first_pass → L1]
**Q**: 검색 입력이 있는 /products 같은 필터 페이지를 App Router에서 설계할 때, 왜 기본 패턴을 page searchParams -> server fetch -> small client input으로 두는 것이 좋나요?
**A**: 클라이언트 컴포넌트여야하는 부분이 input 관련 부분만인데, 이를 위해 page 전체를 클라이언트 컴포넌트로 선언하면 비효율적이기때문입니다. 따라서 fetch나 searchParams는 서버 컴포넌트에서 수행한 후 props로 내려주고 input을 위한 useXXX훅등은 클라이언트 컴포넌트로 처리한느게 좋습니다.
**Score**: first_pass
