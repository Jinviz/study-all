# Assets, Env, Deploy — 예제 모음

리서치 기준일: 2026-04-05

## 1. import asset과 `public` asset을 구분해서 쓰는 예

```ts
import heroUrl from './assets/hero.png'

document.querySelector('#hero')!.setAttribute('src', heroUrl)
document
  .querySelector('#favicon')!
  .setAttribute('href', '/favicon.ico')
```

이 예제에서 mental model은 아래다.

```text
./assets/hero.png
  -> import graph 안
  -> hashing / optimization / inlining 대상

/favicon.ico
  -> public 디렉터리에서 그대로 복사
  -> exact filename 유지
```

즉 앱 코드가 직접 참조하는 일반 asset은 import가 기본이고, filename 고정 파일만 `public`로 빼는 편이 맞다.

- 출처: `.ref/vite-v8/guide/assets.md`

## 2. asset 소비 방식에 따라 suffix를 고르는 예

```ts
import textureUrl from './texture.bin?url'
import iconDataUrl from './icon.svg?inline'
import shaderSource from './shader.glsl?raw'
import PdfWorker from './pdf.worker.ts?worker'
```

이 네 줄은 파일 종류보다 소비 방식을 선언한다.

```text
?url
  -> URL 문자열이 필요함

?inline
  -> 별도 파일 대신 data URL이 필요함

?raw
  -> 원문 문자열이 필요함

?worker
  -> Worker 생성자 형태가 필요함
```

- 출처: `.ref/vite-v8/guide/assets.md`

## 3. `new URL(..., import.meta.url)`를 안전하게 쓰는 예

```ts
export function getIconUrl(name: 'close' | 'menu') {
  return new URL(`./icons/${name}.svg`, import.meta.url).href
}
```

이 패턴은 정적 분석 가능한 경우에만 build 변환이 안정적으로 붙는다.

반대로 아래처럼 완전히 동적인 경로는 안전하지 않다.

```ts
// build가 이 값을 분석하지 못할 수 있다.
const unsafe = new URL(imagePath, import.meta.url).href
```

그리고 이 패턴은 SSR 일반 해법으로 보면 안 된다.

- 브라우저와 Node.js에서 `import.meta.url` 의미가 다름
- 서버 번들은 최종 client host URL을 모름

- 출처: `.ref/vite-v8/guide/assets.md`

## 4. `.env`와 mode를 함께 쓰는 최소 구조

```dotenv
# .env
VITE_API_ORIGIN=https://api.example.com
VITE_ENABLE_CHAT=false
```

```dotenv
# .env.staging
VITE_API_ORIGIN=https://staging-api.example.com
VITE_ENABLE_CHAT=true
```

```ts
const apiOrigin = import.meta.env.VITE_API_ORIGIN
const enableChat = import.meta.env.VITE_ENABLE_CHAT === 'true'
```

```bash
vite build --mode staging
```

이 예제의 핵심:

- mode가 `staging`이면 `.env.staging`이 generic `.env`보다 우선한다
- env 값은 문자열이므로 boolean/number는 직접 변환해야 한다

- 출처: `.ref/vite-v8/guide/env-and-mode.md`

## 5. `mode`와 `NODE_ENV`를 혼동하지 않는 예

```bash
vite build --mode staging
NODE_ENV=development vite build
NODE_ENV=development vite build --mode staging
```

이 세 명령은 서로 다른 뜻이다.

```text
vite build --mode staging
  -> production build + mode=staging

NODE_ENV=development vite build
  -> development semantics + mode=production

NODE_ENV=development vite build --mode staging
  -> development semantics + mode=staging
```

실무에서는 "staging env 파일을 쓰고 싶다"와 "DEV/PROD 판정을 바꾸고 싶다"를 분리해서 생각해야 한다.

- 출처: `.ref/vite-v8/guide/env-and-mode.md`

## 6. HTML에서 env 상수를 치환하는 예

```html
<title>%VITE_APP_TITLE%</title>
<meta name="api-origin" content="%VITE_API_ORIGIN%" />
<p>mode: %MODE%</p>
```

이 방식은 HTML entry를 앱 설정의 일부로 다룰 때 유용하다.

주의점:

- `%NON_EXISTENT%` 같은 값은 HTML에서 그냥 무시된다
- JS의 `import.meta.env.NON_EXISTENT`처럼 `undefined`로 치환되는 방식과 다르다

- 출처: `.ref/vite-v8/guide/env-and-mode.md`

## 7. TypeScript에서 env 타입을 보강하는 예

```ts
// src/vite-env.d.ts
interface ImportMetaEnv {
  readonly VITE_API_ORIGIN: string
  readonly VITE_ENABLE_CHAT: string
}

interface ImportMeta {
  readonly env: ImportMetaEnv
}
```

이 파일에는 `import`를 넣지 않는 편이 중요하다. import가 들어가면 augmentation이 깨질 수 있다.

- 출처: `.ref/vite-v8/guide/env-and-mode.md`

## 8. repo subpath 정적 배포용 `base` 설정 예

GitHub Pages나 GitLab Pages에서 repo 하위 경로로 서비스할 때는 `base`를 맞춘다.

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  base: '/my-repo/',
})
```

이 설정이 필요한 상황:

- `https://username.github.io/my-repo/`
- `https://group.gitlab.io/my-repo/`

반대로 root domain이나 custom domain이면 기본 `/`를 유지하면 된다.

- 출처: `.ref/vite-v8/guide/static-deploy.md`

## 9. SPA fallback이 필요한 정적 호스팅 예

Firebase 예시는 정적 호스트에서 SPA 새로고침을 처리하는 전형적인 방법을 보여 준다.

```json
{
  "hosting": {
    "public": "dist",
    "rewrites": [
      {
        "source": "**",
        "destination": "/index.html"
      }
    ]
  }
}
```

핵심은 플랫폼 이름이 아니라 이 rewrite 규칙이다.

- 브라우저 주소는 `/settings/profile`
- 실제 정적 파일은 없음
- 호스트가 `/index.html`로 되돌려 주어야 클라이언트 라우터가 이어받을 수 있음

- 출처: `.ref/vite-v8/guide/static-deploy.md`, `.ref/vite-v7/guide/static-deploy.md`

## 10. backend integration에서 dev와 prod 템플릿을 나누는 예

```ts
import { defineConfig } from 'vite'

export default defineConfig({
  server: {
    cors: {
      origin: 'http://my-backend.example.com',
    },
  },
  build: {
    manifest: true,
    rollupOptions: {
      input: '/path/to/main.js',
    },
  },
})
```

개발 시 서버 템플릿은 보통 이렇게 주입한다.

```html
<script type="module" src="http://localhost:5173/@vite/client"></script>
<script type="module" src="http://localhost:5173/main.js"></script>
```

프로덕션에서는 manifest를 읽어 entry script와 CSS를 렌더링한다.

```html
<link rel="stylesheet" href="/{{ cssFile }}" />
<script type="module" src="/{{ manifest[name].file }}"></script>
<link rel="modulepreload" href="/{{ importedChunk.file }}" />
```

여기서 중요한 점:

- dev는 live Vite server를 템플릿에 붙이는 방식
- prod는 `.vite/manifest.json`을 읽는 방식
- 즉 서버 템플릿이 environment에 따라 서로 다른 계약을 가진다

- 출처: `.ref/vite-v8/guide/backend-integration.md`, `.ref/vite-v7/guide/backend-integration.md`

## 11. `vite preview`를 배포 서버로 오해하지 않는 예

```json
{
  "scripts": {
    "build": "vite build",
    "preview": "vite preview --port 8080"
  }
}
```

`preview`는 이 역할까지만 한다.

```text
dist 결과를 로컬에서 확인
  -> base, asset path, build 결과가 깨지지 않는지 검증
```

하지 않는 일:

```text
production web server 역할
운영용 프로세스 관리
플랫폼별 rewrite / CDN / cache 정책 처리
```

- 출처: `.ref/vite-v8/guide/static-deploy.md`, `.ref/vite-v7/guide/static-deploy.md`

## Sources

- 출처: `.ref/vite-v8/guide/assets.md`
- 출처: `.ref/vite-v8/guide/env-and-mode.md`
- 출처: `.ref/vite-v8/guide/static-deploy.md`
- 출처: `.ref/vite-v8/guide/backend-integration.md`
- 출처: `.ref/vite-v7/guide/static-deploy.md`
- 출처: `.ref/vite-v7/guide/backend-integration.md`
