# React-상태-분해-원칙 Review QnA

---

## 2026-03-18 (via /review)

### 상태 분류 의사결정 트리 (서버→공유범위→파생→로컬) [first_pass → L1]
**Q**: 새로운 상태값을 만났을 때, 어떤 순서로 분류를 판단하나요? 의사결정 트리의 각 분기 질문과 그 결과를 설명해주세요.
**A**: 1. 서버 상태인지? 2. 2곳 이상에서 사용되는지? → 여러 트리면 전역, 하나의 트리면 3단계+ Context / 1-2단계 props drilling 3. 파생값인지? → 변수로 관리
**Score**: first_pass

### 파생 상태는 상태가 아니다 (useState 금지, useEffect 동기화 불일치 프레임) [retry_pass → L1]
**Q**: 파생 가능한 값을 useState + useEffect로 동기화하면 안 되는 이유는 무엇인가요?
**A**: 불필요한 리렌더링과 깜빡임 발생. useEffect는 브라우저 페인트 후 실행되므로 불일치 프레임이 화면에 노출됨
**Hint**: useEffect가 렌더 사이클에서 어느 시점에 실행되는지 떠올려보세요
**Score**: retry_pass

### 범위 최소화 우선 (소비자 수 기준, 최적화는 정당화가 아님) [retry_pass → L1]
**Q**: zustand의 shallow나 Context의 메모이제이션으로 성능 문제를 해결했더라도, 여전히 상태를 최소 범위에 두어야 하는 이유는 무엇인가요?
**A**: 최적화는 문제 완화이지 예방이 아님. 성능 외에 coupling, cognitive load, store bloat, reusability loss, test complexity는 최적화로 해결 불가
**Hint**: 최적화로 해결되는 것과 해결되지 않는 것이 무엇인지 떠올려보세요
**Score**: retry_pass
