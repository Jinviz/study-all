```md
sources:

- https://nextjs.org/docs/app/guides/authentication
- https://nextjs.org/docs/app/guides/data-security
- https://nextjs.org/docs/app/api-reference/file-conventions/proxy
- https://authjs.dev/concepts/session-strategies
- https://authjs.dev/guides/role-based-access-control
- https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- https://www.rfc-editor.org/rfc/rfc6750
- https://www.rfc-editor.org/rfc/rfc7519

date: 2026.04.05
```

# 인증/인가 아키텍처 예시 모음

이 문서는 세션 전략, route guard, RSC/App Router auth 흐름을 예시 중심으로 재구성한 synthesis다.

## 1. 전체 구조 예시

가장 무난한 구조는 아래에 가깝다.

```text
proxy.ts
  optimistic route redirect / static route protection

lib/
  session.ts
  dal.ts
  dto.ts
  policies.ts

app/
  dashboard/page.tsx
  ui/AdminActions.tsx
  actions/posts.ts
  api/admin/route.ts
```

레이어 역할:

```text
cookie/session transport
  -> verifySession()
    -> authorization policy
      -> DTO shaping
        -> page / leaf / action / route
```

핵심:

- Proxy는 redirect만 담당
- DAL은 secure check를 담당
- 모든 entrypoint가 같은 policy 함수를 공유

## 2. stateless cookie session 예시

세션 payload는 최소 식별자만 둔다.

```ts
// lib/session.ts
import 'server-only';

import { SignJWT, jwtVerify } from 'jose';
import { cookies } from 'next/headers';

const secretKey = new TextEncoder().encode(process.env.SESSION_SECRET);

type SessionPayload = {
  sub: string;
  role: 'user' | 'admin';
  exp?: number;
};

export async function createSession(payload: SessionPayload) {
  const token = await new SignJWT(payload)
    .setProtectedHeader({ alg: 'HS256', typ: 'JWT' })
    .setIssuedAt()
    .setExpirationTime('7d')
    .sign(secretKey);

  const cookieStore = await cookies();
  cookieStore.set('session', token, {
    httpOnly: true,
    secure: true,
    sameSite: 'lax',
    path: '/',
    maxAge: 60 * 60 * 24 * 7,
  });
}

export async function readSession() {
  const token = (await cookies()).get('session')?.value;
  if (!token) return null;

  try {
    const { payload } = await jwtVerify(token, secretKey, {
      algorithms: ['HS256'],
    });
    return payload as SessionPayload;
  } catch {
    return null;
  }
}
```

이 구조가 의미하는 것:

- cookie 안에는 최소 ID/role만 존재
- 민감한 사용자 프로필은 별도 DAL에서 읽음
- 브라우저 JS는 token에 접근하지 못함

## 3. database session 예시

강제 로그아웃, 동시 기기 제한, admin revoke가 필요하면 DB session이 낫다.

```ts
// lib/session.ts
import 'server-only';

import { cookies } from 'next/headers';
import { db } from '@/lib/db';

export async function createDatabaseSession(userId: string) {
  const expiresAt = new Date(Date.now() + 7 * 24 * 60 * 60 * 1000);
  const { id: sessionId } = await db.session.create({
    data: { userId, expiresAt },
    select: { id: true },
  });

  const cookieStore = await cookies();
  cookieStore.set('session', sessionId, {
    httpOnly: true,
    secure: true,
    sameSite: 'lax',
    path: '/',
    expires: expiresAt,
  });
}

export async function readDatabaseSession() {
  const sessionId = (await cookies()).get('session')?.value;
  if (!sessionId) return null;

  return db.session.findUnique({
    where: { id: sessionId },
    select: {
      id: true,
      expiresAt: true,
      user: {
        select: { id: true, role: true, teamId: true },
      },
    },
  });
}
```

잘 맞는 경우:

- sign out everywhere
- active device 제한
- role 변경 즉시 반영
- audit trail 필요

## 4. privilege change 시 session 재발급 예시

권한 상승이나 로그인 직후에는 session을 교체한다.

```ts
export async function elevateToAdmin(userId: string) {
  await db.user.update({
    where: { id: userId },
    data: { role: 'admin' },
  });

  await deleteSession();
  await createDatabaseSession(userId);
}
```

핵심:

- 기존 세션을 계속 재사용하지 않음
- role 변경과 session lifecycle을 함께 다룸

## 5. Proxy는 optimistic pre-filter 예시

Proxy에서는 DB를 보지 않고 cookie만 읽는다.

```ts
// proxy.ts
import { NextRequest, NextResponse } from 'next/server';
import { readSession } from '@/lib/session';

const protectedRoutes = ['/dashboard', '/settings'];
const publicRoutes = ['/login', '/signup', '/'];

export default async function proxy(req: NextRequest) {
  const path = req.nextUrl.pathname;
  const session = await readSession();

  const isProtected = protectedRoutes.some((route) => path.startsWith(route));
  const isPublic = publicRoutes.includes(path);

  if (isProtected && !session?.sub) {
    return NextResponse.redirect(new URL('/login', req.nextUrl));
  }

  if (isPublic && session?.sub) {
    return NextResponse.redirect(new URL('/dashboard', req.nextUrl));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/((?!api|_next/static|_next/image|.*\\.png$).*)'],
};
```

주의:

- 이건 redirect UX 개선용이다
- 실제 권한 보장은 아니다

## 6. DAL + policy + DTO 예시

secure check는 DAL 안에서 한다.

```ts
// lib/dal.ts
import 'server-only';

import { cache } from 'react';
import { redirect } from 'next/navigation';
import { readDatabaseSession } from '@/lib/session';
import { db } from '@/lib/db';

export const verifySession = cache(async () => {
  const session = await readDatabaseSession();
  if (!session || session.expiresAt < new Date()) {
    redirect('/login');
  }

  return {
    userId: session.user.id,
    role: session.user.role,
    teamId: session.user.teamId,
  };
});

export async function canEditPost(postId: string) {
  const viewer = await verifySession();
  const post = await db.post.findUnique({
    where: { id: postId },
    select: { authorId: true, teamId: true },
  });

  if (!post) return false;
  if (viewer.role === 'admin') return true;
  return post.authorId === viewer.userId || post.teamId === viewer.teamId;
}
```

```ts
// lib/dto.ts
import 'server-only';

import { verifySession } from './dal';
import { db } from '@/lib/db';

export async function getProfileDTO(userId: string) {
  const viewer = await verifySession();
  const user = await db.user.findUnique({
    where: { id: userId },
    select: {
      id: true,
      username: true,
      phoneNumber: true,
      teamId: true,
    },
  });

  return {
    id: user.id,
    username: user.username,
    phoneNumber:
      viewer.role === 'admin' || viewer.teamId === user.teamId
        ? user.phoneNumber
        : null,
  };
}
```

핵심:

- 권한 판정은 resource 기준
- DTO는 노출 필드를 최소화
- page나 component는 DAL 함수만 호출

## 7. page와 leaf component에서의 auth 예시

layout이 아니라 page/leaf에서 체크한다.

```tsx
// app/dashboard/page.tsx
import { verifySession } from '@/lib/dal';
import { getDashboardDTO } from '@/lib/dashboard-dto';

export default async function DashboardPage() {
  const session = await verifySession();
  const dashboard = await getDashboardDTO(session.userId);

  return (
    <>
      <h1>{dashboard.title}</h1>
      <AdminActions />
    </>
  );
}
```

```tsx
// app/ui/AdminActions.tsx
import { verifySession } from '@/lib/dal';

export default async function AdminActions() {
  const session = await verifySession();

  if (session.role !== 'admin') {
    return null;
  }

  return (
    <div>
      <button>Delete User</button>
      <button>Edit Billing Plan</button>
    </div>
  );
}
```

이 패턴의 의미:

- UI 숨김은 render-time gate
- 그래도 action/route에서 다시 검증해야 함

## 8. Server Action 재검증 예시

```ts
// app/actions/posts.ts
'use server';

import { z } from 'zod';
import { canEditPost, verifySession } from '@/lib/dal';
import { db } from '@/lib/db';
import { revalidatePath } from 'next/cache';

const updatePostSchema = z.object({
  postId: z.string(),
  title: z.string().min(1),
});

export async function updatePostAction(formData: FormData) {
  const input = updatePostSchema.parse({
    postId: formData.get('postId'),
    title: formData.get('title'),
  });

  await verifySession();

  if (!(await canEditPost(input.postId))) {
    return { ok: false, reason: 'forbidden' };
  }

  await db.post.update({
    where: { id: input.postId },
    data: { title: input.title },
  });

  revalidatePath('/dashboard');
  return { ok: true };
}
```

핵심:

- 입력 검증
- 인증 재검증
- resource authorization
- 최소 결과만 반환

## 9. Route Handler 재검증 예시

```ts
// app/api/admin/users/[id]/route.ts
import { verifySession } from '@/lib/dal';
import { db } from '@/lib/db';

export async function DELETE(
  _request: Request,
  { params }: { params: Promise<{ id: string }> },
) {
  const session = await verifySession();
  const { id } = await params;

  if (session.role !== 'admin') {
    return new Response(null, { status: 403 });
  }

  await db.user.delete({ where: { id } });
  return new Response(null, { status: 204 });
}
```

원칙:

- Route Handler는 public API처럼 취급
- 401/403을 분리
- URL param도 신뢰하지 않음

## 10. client context는 편의 계층일 뿐 보안 경계가 아니다

Client Component에서 session 표시가 필요하면 최소 정보만 노출한다.

```tsx
'use client';

import { createContext, useContext } from 'react';

type SessionView = {
  userId: string | null;
  role: 'user' | 'admin' | null;
};

const SessionContext = createContext<SessionView>({
  userId: null,
  role: null,
});

export function SessionProvider({
  value,
  children,
}: {
  value: SessionView;
  children: React.ReactNode;
}) {
  return (
    <SessionContext.Provider value={value}>
      {children}
    </SessionContext.Provider>
  );
}

export function useSessionView() {
  return useContext(SessionContext);
}
```

주의:

- client context 값은 UX용
- 서버 권한 판정의 근거가 아님

## 11. 추천 조합

```text
브라우저 세션
- 기본: cookie-backed session
- 기본 payload: sub, role, exp 정도만

route gate
- Proxy: optimistic redirect
- page/leaf: render-time check

secure gate
- DAL: verifySession + policy
- Server Action / Route Handler: always re-authorize

data exposure control
- DTO + server-only + optional taint
```

한 줄 요약:

로그인 정보는 중앙화하고, 권한 판정은 분산된 entrypoint마다 다시 수행하는 구조가 맞다.
