# React Actions & Forms — 예제 모음

리서치 기준일: 2026-04-04

## 1. `<form action>`와 `formAction`으로 submit 경로를 나눈다

기본 저장은 draft로, 별도 버튼은 publish로 보낼 수 있다.

```jsx
async function saveDraft(formData) {
  await api.saveDraft({
    title: formData.get('title'),
  });
}

async function publishPost(formData) {
  await api.publish({
    title: formData.get('title'),
  });
}

function Editor() {
  return (
    <form action={saveDraft}>
      <input name="title" defaultValue="Hello" />
      <button type="submit">Save draft</button>
      <button type="submit" formAction={publishPost}>
        Publish
      </button>
    </form>
  );
}
```

- 함수형 `action`과 `formAction`은 POST로 처리된다.
- 위 예제처럼 uncontrolled input을 쓰면 성공 후 field가 자동 reset될 수 있다.

- 출처: `.ref/react/reference/react-dom/components/form.md`, `.ref/react/reference/react-dom/components/input.md`

## 2. `useActionState`로 서버 결과와 pending을 함께 관리한다

마지막 제출 결과를 화면에 남겨야 하면 `useActionState`가 맞다.

```jsx
import { useActionState } from 'react';

async function requestInvite(previousState, formData) {
  const email = formData.get('email');

  if (!email?.includes('@')) {
    return { status: 'error', message: '유효한 이메일이 필요합니다.' };
  }

  await api.requestInvite(email);
  return { status: 'success', message: '초대 요청을 보냈습니다.' };
}

const initialState = { status: 'idle', message: null };

function InviteForm() {
  const [state, submitAction, isPending] = useActionState(
    requestInvite,
    initialState,
  );

  return (
    <form action={submitAction}>
      <input name="email" type="email" />
      <button type="submit" disabled={isPending}>
        {isPending ? 'Sending...' : 'Request invite'}
      </button>
      {state.message && <p>{state.message}</p>}
    </form>
  );
}
```

- `requestInvite`는 `previousState`를 첫 인자로 받는다.
- 여러 번 제출되면 React가 순차적으로 처리한다.

- 출처: `.ref/react/reference/react/useActionState.md`

## 3. `useFormStatus`는 form을 직접 그리는 컴포넌트 바깥에서 읽는다

같은 컴포넌트에서 `<form>`을 렌더하면서 `useFormStatus`를 바로 호출하면 원하는 상태를 못 읽을 수 있다.

```jsx
import { useFormStatus } from 'react-dom';

// 🔴 Bad
function BadForm() {
  const { pending } = useFormStatus();

  return (
    <form action={saveDraft}>
      <button disabled={pending}>Save</button>
    </form>
  );
}

// ✅ Good
function SubmitButton() {
  const { pending } = useFormStatus();
  return <button type="submit" disabled={pending}>{pending ? 'Saving...' : 'Save'}</button>;
}

function GoodForm() {
  return (
    <form action={saveDraft}>
      <input name="title" />
      <SubmitButton />
    </form>
  );
}
```

- `useFormStatus`는 부모 form만 추적한다.
- 디자인 시스템 submit button을 만들 때 특히 유용하다.

- 출처: `.ref/react/reference/react-dom/hooks/useFormStatus.md`

## 4. `useOptimistic`는 임시 메시지를 즉시 그린다

사용자가 submit하자마자 목록에 임시 항목을 넣고, 실제 응답이 오면 source of truth가 따라오게 만든다.

```jsx
import { useOptimistic } from 'react';

function Thread({ messages, sendMessage }) {
  const [optimisticMessages, addOptimisticMessage] = useOptimistic(
    messages,
    (currentMessages, newText) => [
      ...currentMessages,
      { text: newText, sending: true },
    ],
  );

  async function submitAction(formData) {
    const text = formData.get('message');
    addOptimisticMessage(text);
    await sendMessage(formData);
  }

  return (
    <>
      <ul>
        {optimisticMessages.map((message, index) => (
          <li key={index}>
            {message.text}
            {message.sending ? ' (Sending...)' : ''}
          </li>
        ))}
      </ul>

      <form action={submitAction}>
        <input name="message" />
        <button type="submit">Send</button>
      </form>
    </>
  );
}
```

- `addOptimisticMessage`는 Action 안에서 호출한다.
- 성공 후에는 부모의 실제 `messages`가 갱신되어 optimistic state와 합쳐진다.

- 출처: `.ref/react/reference/react/useOptimistic.md`, `.ref/react/reference/react-dom/components/form.md`

## 5. Server Function에 `bind`로 추가 인자를 고정한다

product id처럼 서버가 꼭 알아야 하는 값은 hidden field 대신 `bind`로 붙일 수 있다.

```jsx
async function addToCart(productId, formData) {
  'use server';

  const quantity = Number(formData.get('quantity') ?? 1);
  await updateCart(productId, quantity);
}

function AddToCartForm({ productId }) {
  const addProductToCart = addToCart.bind(null, productId);

  return (
    <form action={addProductToCart}>
      <input name="quantity" type="number" min="1" defaultValue="1" />
      <button type="submit">Add to cart</button>
    </form>
  );
}
```

- Server Function을 form에 직접 넘기면 JS가 늦게 로드돼도 제출이 가능하다.
- 입력은 여전히 신뢰하지 말고 서버에서 다시 검증해야 한다.

- 출처: `.ref/react/reference/react-dom/components/form.md`, `.ref/react/reference/rsc/use-server.md`

## 6. `permalink`는 hydration 전 제출의 도착 URL을 고정한다

RSC 페이지에서 같은 form이 여러 feed item에 반복될 때, 제출 후 어느 canonical URL로 이동할지 고정해야 할 수 있다.

```jsx
'use client';

import { useActionState } from 'react';
import toggleLike from './actions';

function LikeForm({ initialState, permalink }) {
  const [state, formAction, isPending] = useActionState(
    toggleLike,
    initialState,
    permalink,
  );

  return (
    <form action={formAction}>
      <button type="submit" disabled={isPending}>
        {isPending ? 'Liking...' : `Like ${state.count}`}
      </button>
    </form>
  );
}
```

- 이 패턴은 progressive enhancement가 필요한 RSC 환경에서만 의미가 크다.
- destination page에도 같은 form 구성과 동일한 `permalink`가 있어야 상태가 이어진다.

- 출처: `.ref/react/reference/react/useActionState.md`

## 7. `await` 뒤의 state update는 한 번 더 `startTransition`으로 감싼다

현재 React 문서 기준으로, async Action 안에서 `await` 뒤에 실행되는 state update는 다시 Transition으로 표시하는 편이 안전하다.

```jsx
import { useState, useTransition } from 'react';

function SaveButton() {
  const [isPending, startTransition] = useTransition();
  const [savedId, setSavedId] = useState(null);

  function handleClick() {
    startTransition(async () => {
      const result = await api.save();

      startTransition(() => {
        setSavedId(result.id);
      });
    });
  }

  return (
    <button onClick={handleClick} disabled={isPending}>
      {isPending ? 'Saving...' : savedId ? `Saved #${savedId}` : 'Save'}
    </button>
  );
}
```

- 이 caveat를 놓치면 pending UI나 non-blocking 의도가 어긋날 수 있다.
- component 밖이면 standalone `startTransition`을 쓴다.

- 출처: `.ref/react/reference/react/useTransition.md`, `.ref/react/reference/react/startTransition.md`
