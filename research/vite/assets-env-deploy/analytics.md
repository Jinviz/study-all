# Assets, Env, Deploy — 핵심 분석

리서치 기준일: 2026-04-05

## 1. 이 주제는 "정적 파일 처리"가 아니라 앱 외부와 연결되는 경계 관리다

`Assets, Env, Deploy`는 겉으로 보면 서로 다른 주제처럼 보이지만, 실제로는 모두 "앱 코드 밖의 것들을 Vite가 어떤 계약으로 다루는가"에 관한 문서다.

- asset: 파일을 import graph 안에 넣을지, 그냥 복사할지
- env: 어떤 값을 client bundle에 노출할지
- deploy: build 결과를 어떤 base/path/server 계약으로 배포할지
- backend integration: build 결과와 서버 템플릿을 어떻게 연결할지

즉 이 주제의 핵심은 기능 목록보다 **어디까지는 Vite graph 안이고, 어디부터는 외부 운영 환경 책임인가**를 구분하는 데 있다.

- 출처: `.ref/vite-v8/guide/assets.md`, `.ref/vite-v8/guide/env-and-mode.md`, `.ref/vite-v8/guide/static-deploy.md`, `.ref/vite-v8/guide/backend-integration.md`

## 2. asset 처리에는 두 경로가 있다: import graph 경로와 `public` 경로

문서 기준으로 asset 처리의 가장 중요한 구분은 아래 두 가지다.

| 경로 | 특징 | 적합한 상황 |
|---|---|---|
| import | Vite가 URL resolve, hashing, inlining, plugin 최적화에 참여 | 앱 코드가 실제로 참조하는 이미지/폰트/미디어 |
| `public` | dev에서는 `/`로 서빙, build에서는 dist 루트로 그대로 복사 | `robots.txt`, exact filename 유지, import 없이 URL만 필요한 파일 |

import 경로로 들어온 asset은 build asset graph 일부가 된다.

- hashed filename 생성 가능
- plugin 최적화 대상
- `assetsInlineLimit` 이하일 때 data URL inline 가능
- CSS `url()`과 Vue SFC template asset도 같은 흐름에 들어감

반대로 `public`은 graph 바깥의 escape hatch다.

- 파일명이 바뀌지 않는다
- import하지 않아도 된다
- source code에서는 `public/icon.png`가 아니라 `/icon.png`처럼 root absolute path로 참조해야 한다

v8 문서는 여기서 한 걸음 더 나가서, 특별한 이유가 없으면 `public`보다 import를 선호하라고 명시한다. 즉 `public`은 편의 기능이 아니라 **의도적으로 graph를 우회하는 선택**으로 보는 편이 맞다.

- 출처: `.ref/vite-v8/guide/assets.md`, `.ref/vite-v7/guide/assets.md`

## 3. import asset은 단순 URL 문자열이 아니라 build graph 위의 계약이다

asset import를 `string URL 하나 반환` 정도로만 이해하면 부족하다. 문서가 말하는 핵심은 asset import가 build graph 안에서 추가 정보와 정책을 끌고 들어온다는 점이다.

- 기본 import: resolved public URL
- `?url`: 자산 목록에 없는 파일도 강제로 URL import
- `?inline` / `?no-inline`: inline 정책을 명시적으로 override
- `?raw`: 파일 내용을 문자열로 import
- `?worker` / `?sharedworker`: 별도 worker chunk 또는 inline worker로 import

즉 asset import는 "파일 읽기"가 아니라, **그 파일을 런타임에서 어떤 형태로 소비할지 선언하는 API**다.

이 관점이 중요하다. 같은 파일도 URL이 필요하면 `?url`, 원문 문자열이 필요하면 `?raw`, 실행 가능한 worker가 필요하면 `?worker`가 된다. 파일 종류보다 소비 방식이 우선이다.

- 출처: `.ref/vite-v8/guide/assets.md`, `.ref/vite-v7/guide/assets.md`

## 4. `new URL(..., import.meta.url)`는 native-friendly이지만, 정적 분석 가능성과 SSR 제약이 있다

`new URL('./img.png', import.meta.url)` 패턴은 Vite가 발명한 문법이 아니라 native ESM 패턴이다. 그래서 dev에서는 Vite가 거의 손대지 않아도 동작한다.

하지만 build에서는 조건이 붙는다.

- URL 문자열이 정적으로 분석 가능해야 한다
- 분석 가능하면 Vite가 import map 형태로 변환해 hashed asset과 연결한다
- 분석 불가능하면 코드가 그대로 남는다
- 이때 target/runtime이 `import.meta.url`을 제대로 지원하지 않으면 런타임 오류로 이어질 수 있다

또 더 중요한 제한이 있다.

- 이 패턴은 SSR에서는 안전한 일반 해법이 아니다
- 브라우저와 Node.js의 `import.meta.url` 의미가 다르고
- 서버 번들은 클라이언트 host URL을 미리 알 수 없기 때문이다

즉 이 패턴은 "asset helper 함수"라기보다 **브라우저 중심 client build 전용 최적 경로**로 보는 편이 정확하다.

- 출처: `.ref/vite-v8/guide/assets.md`, `.ref/vite-v7/guide/assets.md`

## 5. `import.meta.env`는 런타임 config 저장소가 아니라 노출이 제한된 build-time 표면이다

Vite env를 이해할 때 가장 먼저 버려야 할 생각은 "Node 환경변수 전체를 프론트에서 읽는다"는 감각이다. 문서 기준으로 Vite는 일부 상수만 `import.meta.env`로 노출한다.

### 5.1 항상 있는 built-in
- `MODE`
- `BASE_URL`
- `PROD`
- `DEV`
- `SSR`

### 5.2 사용자 env 노출 규칙
- 기본적으로 `VITE_` prefix가 붙은 값만 client 코드로 노출
- 노출값은 자동으로 문자열 처리
- number/boolean처럼 보여도 직접 변환해야 함
- 민감 정보는 절대 `VITE_*`로 노출하면 안 됨

이 설계의 목적은 분명하다.

- 프론트가 읽어야 하는 값만 제한적으로 노출
- build 시 정적 치환으로 tree-shaking 가능
- 실수로 서버 비밀값을 client bundle에 넣는 사고 방지

즉 `import.meta.env`는 "프론트용 공개 설정 표면"이지, secrets vault가 아니다.

- 출처: `.ref/vite-v8/guide/env-and-mode.md`, `.ref/vite-v7/guide/env-and-mode.md`

## 6. `.env` 로딩은 "mode별 layering + 기존 process.env 우선" 규칙으로 읽어야 한다

문서상 `.env` 로딩 규칙은 아래 순서를 갖는다.

- `.env`
- `.env.local`
- `.env.[mode]`
- `.env.[mode].local`

여기서 mode-specific file이 generic file보다 우선한다. 하지만 최상위 우선순위는 따로 있다.

- Vite 실행 시점에 이미 존재하던 `process.env`가 가장 우선한다
- 따라서 CLI에서 `VITE_FOO=123 vite build`처럼 넘긴 값은 `.env`로 덮어쓰이지 않는다

또 운영상 중요 포인트:

- `.env`는 Vite 시작 시 로드되므로 바꾸면 서버 재시작이 필요하다
- Bun은 자체적으로 `.env`를 먼저 읽어 `process.env`에 넣기 때문에 Vite 로딩과 충돌할 수 있다
- `dotenv-expand` 확장이 적용되지만, reverse order expansion에 의존하는 패턴은 다른 도구와 상호운용성이 약하다

즉 env 문제를 디버깅할 때는 "파일이 맞는가"보다 먼저 **현재 mode, 시작 시점의 process.env, 도구체인 자체 env 로딩**을 같이 봐야 한다.

- 출처: `.ref/vite-v8/guide/env-and-mode.md`, `.ref/vite-v7/guide/env-and-mode.md`

## 7. `mode`와 `NODE_ENV`는 별개이며, 서로 다른 질문에 답한다

문서가 반복해서 강조하는 포인트가 이것이다.

- `mode`: 어떤 `.env.[mode]` 파일을 읽고, `import.meta.env.MODE`를 무엇으로 둘지
- `NODE_ENV`: `import.meta.env.PROD` / `DEV` 판정과 일부 런타임 분기에 영향

예를 들어:

- `vite build --mode staging`
  - build는 여전히 production build
  - 하지만 mode는 `staging`
- `NODE_ENV=development vite build`
  - mode는 기본값으로 production
  - 하지만 `PROD` / `DEV` 판정은 development 쪽으로 움직일 수 있음

즉 "staging build"와 "development semantics"는 같은 말이 아니다. 실무에서 이 둘을 섞으면 배포용 번들인데 feature flag는 dev처럼 켜져 있는 혼란이 생긴다.

- 출처: `.ref/vite-v8/guide/env-and-mode.md`, `.ref/vite-v7/guide/env-and-mode.md`

## 8. HTML 상수 치환과 타입 보강은 env를 운영 가능한 표면으로 바꾸는 보조 장치다

Vite는 env를 JS/TS 코드뿐 아니라 HTML에도 주입할 수 있다.

- `%MODE%`
- `%VITE_API_URL%`

이 치환은 HTML entry/template를 build 단계에서 조립할 때 유용하다. 다만 없는 값은 `undefined`로 바뀌는 JS와 달리, HTML에서는 그냥 치환되지 않고 남겨 둔다.

또 타입 안전성 측면에서는 `vite-env.d.ts`에서 `ImportMetaEnv`를 augment해 IDE/TS 검사를 강화할 수 있다.

즉 Vite env는 단순 문자열 주입이 아니라, **HTML entry와 TypeScript 타입 시스템까지 포함한 전체 공개 설정 표면**이다.

- 출처: `.ref/vite-v8/guide/env-and-mode.md`, `.ref/vite-v7/guide/env-and-mode.md`

## 9. 정적 배포의 핵심은 플랫폼 이름보다 `dist`, `base`, fallback의 조합이다

정적 배포 가이드는 플랫폼별 예제가 길지만, 실제로 공통 원칙은 많지 않다.

### 9.1 산출물 기준
- 기본 build 결과물은 `dist`
- 다른 위치를 쓰면 각 플랫폼 가이드에서 그 부분만 치환하면 된다

### 9.2 로컬 검증
- `vite preview`는 build 결과를 로컬에서 확인하는 용도다
- production server 대체제가 아니다

### 9.3 경로 기준
- GitHub Pages, GitLab Pages처럼 repo 하위 경로에 배포하면 `base`를 `/<REPO>/`로 맞춰야 한다
- root domain이나 custom domain이면 기본 `/`를 유지하면 된다

### 9.4 SPA fallback
- 정적 호스트에서 SPA 라우팅을 쓰면, 새로고침 시 `index.html`로 되돌리는 rewrite가 필요하다
- Firebase 예시는 이를 `rewrites`로 직접 보여 준다

즉 정적 배포에서 가장 중요한 질문은 "어느 플랫폼인가"보다 **산출물 디렉터리, 공개 base path, 라우팅 fallback** 세 가지다.

- 출처: `.ref/vite-v8/guide/static-deploy.md`, `.ref/vite-v7/guide/static-deploy.md`

## 10. backend integration의 본질은 manifest를 해시 파일명 lookup이 아니라 dependency graph로 쓰는 것이다

전통적인 서버 템플릿과 Vite를 붙일 때 문서가 요구하는 핵심은 아래 두 단계다.

### 10.1 개발
- 서버 HTML에 `@vite/client`와 app entry script를 직접 주입
- 필요하면 static asset 요청을 Vite server로 proxy
- 아니면 `server.origin`을 설정해 generated asset URL 기준을 맞춤
- React plugin을 쓰면 refresh preamble도 직접 넣어야 할 수 있음

### 10.2 프로덕션
- `build.manifest` 활성화
- HTML 대신 JS entry 중심으로 build input 설정 가능
- `.vite/manifest.json`을 읽어 entry -> CSS -> imported chunk -> modulepreload 순으로 렌더링

여기서 manifest를 단순 파일명 매핑으로만 보면 부족하다. 문서의 `imports`, `dynamicImports`, `css`, `assets` 필드는 실제로 **서버가 preload/link/script 순서를 계산하기 위한 dependency graph** 역할을 한다.

즉 backend integration은 "Vite가 HTML을 다 만들지 않는다"는 전제 아래, **dev에서는 live server 주입 계약**, **prod에서는 manifest 기반 서버 렌더 계약**을 수립하는 작업이다.

- 출처: `.ref/vite-v8/guide/backend-integration.md`, `.ref/vite-v7/guide/backend-integration.md`

## 11. v7 -> v8에서 이 주제의 외부 계약은 대체로 안정적이고, 변화는 안내 밀도 쪽이 크다

이 영역은 build pipeline이나 plugin API에 비해 v7과 v8 차이가 크지 않다. 핵심 규칙은 그대로 유지된다.

- import asset vs `public`
- `VITE_*`만 client 노출
- `mode`와 `NODE_ENV` 구분
- `vite preview`는 로컬 preview 전용
- backend integration은 manifest 중심

그래도 눈에 띄는 차이는 있다.

- v8 `assets` 문서는 `public`보다 import를 일반적으로 선호하라고 더 명시적으로 말한다
- v8 `env` 문서는 secrets 보호 경고를 별도 블록으로 더 분명히 분리한다
- v8 `static-deploy` 문서는 Cloudflare Workers + Vite plugin 같은 현재 생태계 경로를 추가로 다룬다

즉 이 주제에서 v8의 변화는 "규칙 변경"보다 **운영 가이드가 더 명확해진 것**에 가깝다.

- 출처: `.ref/vite-v8/guide/assets.md`, `.ref/vite-v8/guide/env-and-mode.md`, `.ref/vite-v8/guide/static-deploy.md`, `.ref/vite-v7/guide/assets.md`, `.ref/vite-v7/guide/env-and-mode.md`, `.ref/vite-v7/guide/static-deploy.md`

## 12. 실무용 요약

- asset은 기본적으로 import graph 안에 넣고, exact filename/unreferenced file만 `public`로 뺀다.
- `import.meta.env`는 client 공개 설정 표면이며, `VITE_*`는 절대 비밀값 저장소가 아니다.
- env 문제는 `mode`, `.env` layering, 기존 `process.env` 우선순위를 같이 봐야 풀린다.
- 정적 배포는 플랫폼별 암기보다 `dist`, `base`, SPA fallback 조합으로 이해하는 편이 낫다.
- 전통적인 백엔드와 붙일 때 manifest는 단순 lookup table이 아니라 CSS/import/preload 순서를 계산하는 dependency graph다.

## Sources

- 출처: `.ref/vite-v8/guide/assets.md`
- 출처: `.ref/vite-v8/guide/env-and-mode.md`
- 출처: `.ref/vite-v8/guide/static-deploy.md`
- 출처: `.ref/vite-v8/guide/backend-integration.md`
- 출처: `.ref/vite-v7/guide/assets.md`
- 출처: `.ref/vite-v7/guide/env-and-mode.md`
- 출처: `.ref/vite-v7/guide/static-deploy.md`
- 출처: `.ref/vite-v7/guide/backend-integration.md`
