# RSC (React Server Components) — 예제 모음

리서치 기준일: 2026-04-04

## 1. Server Component — 빌드 타임 정적 렌더링

라이브러리(marked, sanitize-html)가 클라이언트 번들에 포함되지 않는다.

```jsx
// Server Component — 빌드 타임에 실행
import marked from 'marked';           // 번들에 포함 안 됨
import sanitizeHtml from 'sanitize-html'; // 번들에 포함 안 됨

async function Page({ page }) {
  const content = await file.readFile(`${page}.md`);
  return <div>{sanitizeHtml(marked(content))}</div>;
}

// 클라이언트가 받는 결과:
// <div><!-- 렌더된 HTML --></div>
```

- 출처: `.ref/react/reference/rsc/server-components.md`

## 2. Server Component — DB 직접 접근으로 워터폴 제거

```jsx
// Server Component — 요청 시 실행
import db from './database';

async function Note({ id }) {
  const note = await db.notes.get(id); // 서버에서 직접 DB 접근
  return (
    <div>
      <Author id={note.authorId} />
      <p>{note}</p>
    </div>
  );
}

async function Author({ id }) {
  const author = await db.authors.get(id); // co-located → 빠름
  return <span>By: {author.name}</span>;
}
```

- 출처: `.ref/react/reference/rsc/server-components.md`

## 3. Server + Client 조합 — 인터랙티비티 추가

```jsx
// Server Component
import Expandable from './Expandable';

async function Notes() {
  const notes = await db.notes.getAll();
  return (
    <div>
      {notes.map(note => (
        <Expandable key={note.id}>
          <p>{note.content}</p>
        </Expandable>
      ))}
    </div>
  );
}
```

```jsx
// Client Component
'use client';

import { useState } from 'react';

export default function Expandable({ children }) {
  const [expanded, setExpanded] = useState(false);
  return (
    <div>
      <button onClick={() => setExpanded(!expanded)}>Toggle</button>
      {expanded && children}
    </div>
  );
}
```

- 출처: `.ref/react/reference/rsc/server-components.md`

## 4. Promise 전달 — 서버 생성 → 클라이언트 소비

중요한 데이터(note)는 서버에서 await, 덜 중요한 데이터(comments)는 클라이언트에서 streaming.

```jsx
// Server Component
async function Page({ id }) {
  const note = await db.notes.get(id); // 서버에서 await

  const commentsPromise = db.comments.get(note.id); // await 안 함
  return (
    <div>
      {note}
      <Suspense fallback={<p>Loading Comments...</p>}>
        <Comments commentsPromise={commentsPromise} />
      </Suspense>
    </div>
  );
}
```

```jsx
// Client Component
'use client';
import { use } from 'react';

function Comments({ commentsPromise }) {
  const comments = use(commentsPromise); // 서버에서 시작된 Promise를 이어서 소비
  return comments.map(comment => <p key={comment.id}>{comment.text}</p>);
}
```

- 출처: `.ref/react/reference/rsc/server-components.md`

## 5. 'use client' 경계 — module dependency tree 기준

```jsx
// App.js — Server Component (디렉티브 없음)
import FancyText from './FancyText';              // Server
import InspirationGenerator from './InspirationGenerator'; // Client 경계
import Copyright from './Copyright';               // Server

export default function App() {
  return (
    <>
      <FancyText title text="Get Inspired App" />
      <InspirationGenerator>
        <Copyright year={2004} />  {/* children으로 전달 → Server로 유지 */}
      </InspirationGenerator>
    </>
  );
}
```

```jsx
// InspirationGenerator.js — 'use client' 경계
'use client';

import { useState } from 'react';
import FancyText from './FancyText'; // 전이적 의존 → Client가 됨

export default function InspirationGenerator({ children }) {
  const [index, setIndex] = useState(0);
  // ...
  return (
    <>
      <FancyText text={quote} />  {/* Client Component 사용 */}
      {children}                   {/* Copyright는 Server Component 유지 */}
    </>
  );
}
```

핵심: `Copyright`은 `InspirationGenerator`의 children이지만, module import가 아니므로 Server Component로 남는다.

- 출처: `.ref/react/reference/rsc/use-client.md`

## 6. Server Function — 인라인 정의 (Server Component 내)

```jsx
// Server Component
import Button from './Button';

function EmptyNote() {
  async function createNoteAction() {
    'use server'; // 이 함수만 Server Function
    await db.notes.create();
  }

  return <Button onClick={createNoteAction} />;
}
```

```jsx
// Client Component
'use client';

export default function Button({ onClick }) {
  // onClick은 서버 참조 객체
  // {$$typeof: Symbol.for("react.server.reference"), $$id: 'createNoteAction'}
  return <button onClick={() => onClick()}>Create Empty Note</button>;
}
```

- 출처: `.ref/react/reference/rsc/server-functions.md`

## 7. Server Function — 모듈 레벨 정의 + Client에서 import

```jsx
// actions.js
'use server';

export async function createNote() {
  await db.notes.create();
}

export async function updateName(name) {
  if (!name) return { error: 'Name is required' };
  await db.users.updateName(name);
}
```

```jsx
// Client Component
'use client';
import { createNote } from './actions';

function EmptyNote() {
  return <button onClick={() => createNote()}>Create</button>;
}
```

- 출처: `.ref/react/reference/rsc/server-functions.md`

## 8. form action — Server Function 직접 전달

```jsx
async function requestUsername(formData) {
  'use server';
  const username = formData.get('username');
  // ... DB에 저장
}

export default function App() {
  return (
    <form action={requestUsername}>
      <input type="text" name="username" />
      <button type="submit">Request</button>
    </form>
  );
}
// JS 로드 전에도 form 제출 가능 (progressive enhancement)
```

- 출처: `.ref/react/reference/rsc/use-server.md`

## 9. useActionState — pending 상태 + 반환값

```jsx
// actions.js
'use server';

export default async function requestUsername(prevState, formData) {
  const username = formData.get('username');
  if (canRequest(username)) return 'successful';
  return 'failed';
}
```

```jsx
// UsernameForm.js
'use client';
import { useActionState } from 'react';
import requestUsername from './actions';

function UsernameForm() {
  const [state, submitAction, isPending] = useActionState(requestUsername, null);

  return (
    <form action={submitAction}>
      <input type="text" name="username" disabled={isPending} />
      <button type="submit">Request</button>
      {state && <p>Result: {state}</p>}
    </form>
  );
}
```

- 출처: `.ref/react/reference/rsc/server-functions.md`

## 10. form 외부 호출 — startTransition 필수

```jsx
// actions.js
'use server';

let likeCount = 0;
export default async function incrementLike() {
  likeCount++;
  return likeCount;
}
```

```jsx
// LikeButton.js
'use client';
import { useState, useTransition } from 'react';
import incrementLike from './actions';

function LikeButton() {
  const [isPending, startTransition] = useTransition();
  const [likeCount, setLikeCount] = useState(0);

  const onClick = () => {
    startTransition(async () => {
      const currentCount = await incrementLike();
      setLikeCount(currentCount);
    });
  };

  return (
    <>
      <p>Total Likes: {likeCount}</p>
      <button onClick={onClick} disabled={isPending}>Like</button>
    </>
  );
}
```

- 출처: `.ref/react/reference/rsc/use-server.md`
