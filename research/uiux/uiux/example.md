# UI/UX 핵심 원칙 — 예제 모음

기준 날짜: 2026-04-04

---

## 1. Hick's Law — 선택지 줄이기

네비게이션 메뉴에 항목이 많으면 결정 시간이 급증한다. 카테고리로 묶어 단계적으로 노출한다.

```tsx
// 🔴 Bad: 15개 메뉴를 한 번에 노출
<nav>
  <a href="/home">Home</a>
  <a href="/about">About</a>
  <a href="/team">Team</a>
  <a href="/careers">Careers</a>
  <a href="/blog">Blog</a>
  <a href="/news">News</a>
  <a href="/products">Products</a>
  <a href="/pricing">Pricing</a>
  <a href="/docs">Docs</a>
  <a href="/support">Support</a>
  <a href="/faq">FAQ</a>
  <a href="/contact">Contact</a>
  <a href="/privacy">Privacy</a>
  <a href="/terms">Terms</a>
  <a href="/partners">Partners</a>
</nav>

// ✅ Good: 핵심 5개 + 드롭다운으로 그룹화
<nav>
  <a href="/products">Products</a>
  <a href="/pricing">Pricing</a>
  <a href="/docs">Docs</a>
  <Dropdown label="Company">
    <a href="/about">About</a>
    <a href="/team">Team</a>
    <a href="/careers">Careers</a>
    <a href="/partners">Partners</a>
  </Dropdown>
  <Dropdown label="Resources">
    <a href="/blog">Blog</a>
    <a href="/support">Support</a>
    <a href="/faq">FAQ</a>
  </Dropdown>
</nav>
```

- 적용 법칙: Hick's Law, Miller's Law (7±2), Chunking
- 출처: https://lawsofux.com/

---

## 2. Fitts's Law — 버튼 크기와 위치

모바일에서 주요 CTA는 엄지 도달 영역(thumb zone)에 크게 배치한다.

```css
/* 🔴 Bad: 작은 버튼, 화면 상단 배치 */
.cta-bad {
  width: 80px;
  height: 30px;
  font-size: 12px;
  position: fixed;
  top: 10px;
  right: 10px;
}

/* ✅ Good: 충분한 크기, 하단 고정 (thumb zone) */
.cta-good {
  width: 100%;
  max-width: 360px;
  height: 48px;            /* 최소 44px (WCAG) */
  font-size: 16px;
  position: fixed;
  bottom: 16px;
  left: 50%;
  transform: translateX(-50%);
  border-radius: 12px;
}
```

- 적용 법칙: Fitts's Law, 접근성(터치 타겟 44px)
- 출처: https://lawsofux.com/fittss-law/, https://www.nngroup.com/articles/fitts-law/

---

## 3. Visibility of System Status — 로딩/진행 피드백

사용자가 "지금 무슨 일이 일어나고 있는지" 항상 알 수 있어야 한다.

```tsx
// 🔴 Bad: 제출 후 아무 피드백 없음
function SubmitButton() {
  return <button onClick={handleSubmit}>제출</button>;
}

// ✅ Good: 상태별 피드백 제공
function SubmitButton() {
  const [status, setStatus] = useState<'idle' | 'loading' | 'success' | 'error'>('idle');

  return (
    <button
      onClick={async () => {
        setStatus('loading');
        try {
          await handleSubmit();
          setStatus('success');
        } catch {
          setStatus('error');
        }
      }}
      disabled={status === 'loading'}
      aria-busy={status === 'loading'}
    >
      {status === 'idle' && '제출'}
      {status === 'loading' && <><Spinner /> 처리 중...</>}
      {status === 'success' && '✓ 완료'}
      {status === 'error' && '다시 시도'}
    </button>
  );
}
```

- 적용 법칙: Heuristic #1 (Visibility of System Status), Doherty Threshold
- 출처: https://www.nngroup.com/articles/ten-usability-heuristics/

---

## 4. Error Prevention + Recovery — 폼 유효성

에러를 사전에 방지하고, 발생 시 평문으로 해결책을 안내한다.

```tsx
// ✅ Error Prevention: 실시간 유효성 검사 + 명확한 에러 메시지
function EmailInput() {
  const [email, setEmail] = useState('');
  const [error, setError] = useState('');

  const validate = (value: string) => {
    if (!value) return '이메일을 입력해주세요.';
    if (!value.includes('@')) return '@ 기호가 포함된 이메일을 입력해주세요.';
    if (!value.match(/\.\w{2,}$/)) return '올바른 도메인을 입력해주세요. (예: user@example.com)';
    return '';
  };

  return (
    <div>
      <label htmlFor="email">이메일</label>
      <input
        id="email"
        type="email"
        value={email}
        placeholder="user@example.com"    {/* 힌트: Recognition over Recall */}
        onChange={(e) => {
          setEmail(e.target.value);
          setError('');                    {/* 입력 중 에러 초기화 */}
        }}
        onBlur={() => setError(validate(email))}
        aria-invalid={!!error}
        aria-describedby={error ? 'email-error' : undefined}
      />
      {error && (
        <p id="email-error" role="alert" style={{ color: '#d32f2f' }}>
          {error}
        </p>
      )}
    </div>
  );
}
```

- 적용 법칙: Heuristic #5 (Error Prevention), #9 (Error Recovery), #6 (Recognition over Recall)
- 출처: https://www.nngroup.com/articles/ten-usability-heuristics/

---

## 5. Gestalt — 시각적 그룹화

Proximity와 Common Region을 활용한 폼 레이아웃.

```css
/* 관련 필드를 proximity로 그룹화, 섹션 간 간격으로 분리 */

.form-section {
  display: flex;
  flex-direction: column;
  gap: 8px;                /* 같은 그룹 내 요소: 좁은 간격 */
}

.form-section + .form-section {
  margin-top: 32px;        /* 그룹 간: 넓은 간격 (Proximity) */
}

/* Common Region: 배경과 패딩으로 영역 구분 */
.form-group-card {
  background: #f8f9fa;
  border-radius: 8px;
  padding: 16px;
}
```

```tsx
<form>
  {/* 개인 정보 그룹 */}
  <fieldset className="form-group-card">
    <legend>개인 정보</legend>
    <div className="form-section">
      <Input label="이름" />
      <Input label="이메일" />
      <Input label="전화번호" />
    </div>
  </fieldset>

  {/* 배송 정보 그룹 — 32px 간격으로 분리 */}
  <fieldset className="form-group-card">
    <legend>배송 정보</legend>
    <div className="form-section">
      <Input label="주소" />
      <Input label="상세 주소" />
      <Input label="우편번호" />
    </div>
  </fieldset>
</form>
```

- 적용 법칙: Proximity, Common Region, Similarity
- 출처: https://lawsofux.com/law-of-proximity/, https://lawsofux.com/law-of-common-region/

---

## 6. Von Restorff Effect — CTA 강조

동일한 스타일의 요소들 사이에서 CTA만 시각적으로 차별화하면 기억·클릭률이 높아진다.

```tsx
// 가격 카드 3개 중 추천 플랜만 강조
function PricingCards() {
  return (
    <div style={{ display: 'flex', gap: 16 }}>
      <PlanCard
        name="Basic"
        price="$9"
        style={{ border: '1px solid #e0e0e0' }}   // 일반
      />
      <PlanCard
        name="Pro"
        price="$29"
        style={{
          border: '2px solid #1976d2',              // 강조 테두리
          boxShadow: '0 4px 20px rgba(25,118,210,0.15)',
          transform: 'scale(1.05)',                 // 살짝 확대
        }}
        badge="추천"                                // 이질적 요소
      />
      <PlanCard
        name="Enterprise"
        price="$99"
        style={{ border: '1px solid #e0e0e0' }}   // 일반
      />
    </div>
  );
}
```

- 적용 법칙: Von Restorff Effect, Visual Hierarchy
- 출처: https://lawsofux.com/

---

## 7. Progressive Disclosure — 복잡성 단계적 노출

Tesler's Law: 복잡성은 제거 불가하지만, 사용자에게 한 번에 보여줄 필요는 없다.

```tsx
// 🔴 Bad: 고급 설정을 처음부터 전부 노출
function Settings() {
  return (
    <form>
      <Input label="이름" />
      <Input label="이메일" />
      <Select label="언어" />
      <Select label="시간대" />
      <Input label="SMTP 서버" />
      <Input label="SMTP 포트" />
      <Toggle label="2단계 인증" />
      <Input label="API 키" />
      <Select label="웹훅 형식" />
    </form>
  );
}

// ✅ Good: 기본 설정만 보이고, 고급 설정은 접어둠
function Settings() {
  const [showAdvanced, setShowAdvanced] = useState(false);

  return (
    <form>
      {/* 기본 설정: 항상 표시 */}
      <Input label="이름" />
      <Input label="이메일" />
      <Select label="언어" />

      {/* 고급 설정: 필요할 때만 */}
      <button
        type="button"
        onClick={() => setShowAdvanced(!showAdvanced)}
        aria-expanded={showAdvanced}
      >
        고급 설정 {showAdvanced ? '접기' : '펼치기'}
      </button>
      {showAdvanced && (
        <fieldset>
          <Select label="시간대" />
          <Input label="SMTP 서버" />
          <Input label="SMTP 포트" />
          <Toggle label="2단계 인증" />
          <Input label="API 키" />
          <Select label="웹훅 형식" />
        </fieldset>
      )}
    </form>
  );
}
```

- 적용 법칙: Tesler's Law, Hick's Law, Progressive Disclosure
- 출처: https://lawsofux.com/, https://www.nngroup.com/articles/minimize-cognitive-load/

---

## 8. Peak-End Rule — 완료 경험 디자인

사용자는 절정(peak)과 마지막(end) 순간으로 전체 경험을 판단한다.

```tsx
// 결제 완료 화면: "끝"을 기분 좋게 설계
function CheckoutSuccess({ orderNumber }: { orderNumber: string }) {
  return (
    <div style={{ textAlign: 'center', padding: 48 }}>
      {/* 시각적 절정: 성공 애니메이션 */}
      <SuccessAnimation />

      <h1>주문이 완료되었습니다!</h1>
      <p>주문번호: {orderNumber}</p>

      {/* 다음 단계 안내: 불확실성 제거 */}
      <p style={{ color: '#666' }}>
        확인 이메일이 발송되었습니다. 배송은 2~3일 내 시작됩니다.
      </p>

      {/* 명확한 다음 액션 */}
      <div style={{ display: 'flex', gap: 12, justifyContent: 'center', marginTop: 24 }}>
        <Button variant="primary" href="/orders">주문 내역 보기</Button>
        <Button variant="secondary" href="/">쇼핑 계속하기</Button>
      </div>
    </div>
  );
}
```

- 적용 법칙: Peak-End Rule, Visibility of System Status
- 출처: https://lawsofux.com/

---

## 9. Postel's Law — 유연한 입력, 일관된 출력

전화번호 입력: 다양한 형식을 수용하되, 저장/표시는 일관되게.

```tsx
function PhoneInput() {
  const [display, setDisplay] = useState('');

  const normalize = (raw: string): string => {
    // 숫자만 추출
    return raw.replace(/\D/g, '');
  };

  const format = (digits: string): string => {
    // 항상 일관된 형식으로 표시
    if (digits.length <= 3) return digits;
    if (digits.length <= 7) return `${digits.slice(0, 3)}-${digits.slice(3)}`;
    return `${digits.slice(0, 3)}-${digits.slice(3, 7)}-${digits.slice(7, 11)}`;
  };

  return (
    <input
      type="tel"
      value={display}
      placeholder="010-1234-5678"
      onChange={(e) => {
        // 관대하게 받기: 010.1234.5678, 01012345678, 010 1234 5678 모두 수용
        const digits = normalize(e.target.value);
        setDisplay(format(digits));
      }}
    />
  );
}
// "01012345678" → "010-1234-5678"
// "010.1234.5678" → "010-1234-5678"
// "010 1234 5678" → "010-1234-5678"
```

- 적용 법칙: Postel's Law, Error Prevention
- 출처: https://lawsofux.com/

---

## 10. 접근성 — 색상 대비 + 키보드 내비게이션

WCAG AA 기준을 코드 레벨에서 보장하는 패턴.

```css
/* 색상 대비 4.5:1 이상 확보 */
:root {
  --text-primary: #1a1a1a;      /* on white: 14.7:1 ✅ */
  --text-secondary: #595959;    /* on white: 7.0:1  ✅ */
  --text-disabled: #8c8c8c;     /* on white: 3.9:1  ❌ AA 미달 */
  --text-disabled: #767676;     /* on white: 4.5:1  ✅ AA 통과 */
}

/* 포커스 링: 키보드 사용자에게 위치 표시 */
:focus-visible {
  outline: 2px solid #1976d2;
  outline-offset: 2px;
}

/* 마우스 사용자에게는 포커스 링 숨김 */
:focus:not(:focus-visible) {
  outline: none;
}

/* 터치 타겟 최소 크기 */
button, a, input, select {
  min-height: 44px;
  min-width: 44px;
}
```

- 적용 법칙: Accessibility (WCAG AA), Fitts's Law
- 출처: https://www.uxdesigninstitute.com/blog/ux-design-principles-2026/
