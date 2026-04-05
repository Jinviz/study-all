# Plugin API — 핵심 분석

리서치 기준일: 2026-04-05

## 1. Vite plugin은 "dev용 확장"과 "build용 번들러 plugin"을 한 객체로 묶는 인터페이스다

Vite plugin을 이해할 때 핵심은, 이것이 전용 dev server hook 모음이 아니라 **dev와 build를 가로지르는 공통 plugin 표면**이라는 점이다.

- v7: Rollup plugin interface를 Vite가 확장
- v8: Rolldown plugin interface를 Vite가 확장
- 목표는 둘 다 같다: 한 번 쓴 plugin이 dev와 build 양쪽에서 동작하게 하는 것

즉 plugin API의 최소 mental model은 아래다.

```text
하나의 plugin 객체
  -> dev에서는 plugin container가 호출
  -> build에서는 Rollup/Rolldown이 호출
  -> 필요한 지점만 Vite 전용 hook으로 보강
```

이 관점을 놓치면 `configureServer` 같은 Vite 전용 hook과 `resolveId`/`transform` 같은 bundler hook을 따로따로 이해하게 되는데, 실제 plugin 설계는 둘을 한 객체 안에서 조합하는 방식이다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 2. plugin authoring의 출발점은 "새 plugin이 필요한가"와 "어느 생태계 이름을 쓸 것인가"다

문서는 plugin을 만들기 전에 먼저 기존 기능과 커뮤니티 plugin을 확인하라고 권한다. 그 다음 판단이 naming과 배포 범위다.

### 2.1 호환 plugin이면 bundler 생태계 prefix를 우선
- v7 문맥: `rollup-plugin-*`
- v8 문맥: `rolldown-plugin-*`

### 2.2 Vite 전용이면 `vite-plugin-*`
- Vite specific hook을 쓰는 경우
- dev server나 HTML transform에 의존하는 경우

### 2.3 framework 전용이면 framework prefix를 포함
- `vite-plugin-vue-*`
- `vite-plugin-react-*`
- `vite-plugin-svelte-*`

즉 naming은 브랜딩 문제가 아니라, **이 plugin이 어느 추상화 계층에서 재사용 가능한지**를 사용자에게 미리 알려 주는 계약이다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 3. `plugins` 설정 표면은 단일 plugin보다 "preset flattening"까지 포함한다

사용자 입장에서 plugin은 `plugins: []` 배열에 넣는 객체처럼 보이지만, 문서는 여기서 두 가지 중요한 규칙을 명시한다.

- falsy plugin은 무시된다
- 여러 plugin을 묶은 preset 배열도 내부에서 평탄화된다

즉 framework integration이 플러그인 1개처럼 보이더라도, 실제로는 여러 plugin을 preset 형태로 감싸는 패턴이 자연스럽다. 이 점은 Vite plugin API가 "낱개 plugin 나열"만이 아니라 **기능 묶음을 조합 가능한 config 표면**으로 설계되어 있음을 보여 준다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 4. Universal hooks를 이해할 때는 "dev도 build hook을 부르지만, 번들 출력 단계는 아니다"를 기억해야 한다

문서상 dev server는 plugin container를 만들어 build hooks 일부를 호출한다.

### 4.1 server start 시 1회
- `options`
- `buildStart`

### 4.2 각 module request마다
- `resolveId`
- `load`
- `transform`

### 4.3 server close 시
- `buildEnd`
- `closeBundle`

하지만 중요한 제외가 있다.

- `moduleParsed`는 dev에서 호출되지 않는다
- output generation hooks는 dev에서 호출되지 않는다

즉 dev는 bundler hook을 흉내 내는 게 아니라, **요청 단위 변환에 필요한 최소 build hook 집합만 실행**한다. 그래서 bundle output에 강하게 결합된 plugin은 dev에서 자연스럽게 깨질 수 있다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 5. Vite specific hooks는 bundler hook으로 표현되지 않는 경계를 담당한다

문서에서 다루는 Vite specific hook은 여섯 개가 핵심이다.

| hook | 역할 |
|---|---|
| `config` | raw config를 읽고 부분 병합/직접 수정 |
| `configResolved` | 최종 resolved config를 저장하고 분기 기준 확보 |
| `configureServer` | dev server middleware/ws/watcher/moduleGraph 접근 |
| `configurePreviewServer` | preview server용 middleware 개입 |
| `transformIndexHtml` | HTML entry 전용 변환 |
| `handleHotUpdate` | custom HMR 전략 제어 |

이 여섯 개를 한 줄로 요약하면 아래와 같다.

```text
설정 전후
  -> config / configResolved

서버 개입
  -> configureServer / configurePreviewServer

entry / HMR 개입
  -> transformIndexHtml / handleHotUpdate
```

즉 Vite specific hook은 "Rollup/Rolldown에 없는 부가 기능"이 아니라, **Vite가 bundler 바깥에서 책임지는 영역의 공식 개입 지점**이다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 6. `config`와 `configResolved`는 쓰임새가 다르다: 수정은 전자, 판단 기준 저장은 후자

둘은 자주 함께 쓰이지만 책임이 다르다.

### `config`
- raw user config + CLI merge 결과를 받음
- partial config 반환이 권장 경로
- 직접 mutation은 병합으로 안 될 때만 사용
- 여기서 plugin을 주입해도 이미 user plugins가 resolve된 뒤라 효과 없음

### `configResolved`
- 최종 resolved config를 읽는 단계
- 보통 외부 변수에 저장해 다른 hook에서 사용
- `command === 'serve'` / `build` 분기 기준 확보

즉 `config`는 "설정 바꾸기", `configResolved`는 "최종 세계 상태 기억하기"다. 이 둘을 섞으면 plugin이 예상보다 늦거나 이른 시점에 동작하게 된다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 7. `configureServer`와 `configurePreviewServer`는 middleware 삽입 지점이자 런타임 핸들 획득 지점이다

이 두 hook의 실무 가치는 단순 middleware 추가보다 크다.

### 공통점
- internal middleware 설치 전 호출
- 함수를 반환하면 post-middleware로 설치 가능

### `configureServer`에서 얻을 수 있는 것
- `server.middlewares`
- `server.ws`
- `server.watcher`
- `server.moduleGraph`

중요한 제약:

- `configureServer`는 production build에서는 호출되지 않는다
- 따라서 다른 hook에서 저장한 `server`를 쓰려면 존재 여부를 반드시 guard해야 한다

또 v7 migration 문서는 `configureServer` / `configurePreviewServer`보다 먼저 일부 middleware가 적용되도록 바뀌었음을 언급한다. 즉 plugin author는 "내 middleware가 truly first인가?"를 막연히 가정하면 안 된다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`, `.ref/vite-v7/guide/migration.md`

## 8. `transformIndexHtml`는 HTML entry를 소스 코드처럼 다루는 전용 hook이다

이 hook은 Vite 철학을 가장 잘 보여 주는 API 중 하나다. HTML을 단순 정적 템플릿이 아니라 entry 파일로 보기 때문이다.

핵심 포인트:

- 반환값은 string, tags 배열, 또는 `{ html, tags }`
- `order: 'pre' | 'post'`를 줄 수 있다
- `order: 'pre'`는 HTML 처리 전에 적용되므로, 이후 Vite plugin pipeline을 타야 하는 script 주입에 적합하다
- framework가 entry HTML을 직접 다루면 이 hook이 호출되지 않을 수 있다

또 v7 migration에서 중요한 차이가 있다.

- 예전 hook-level `enforce` / `transform` 형태는 제거
- object hook의 `order`와 `handler`를 써야 한다

즉 `transformIndexHtml`는 단순 문자열 치환 API가 아니라, **HTML을 Vite pipeline 안에 삽입하는 시점 제어 API**다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`, `.ref/vite-v7/guide/migration.md`

## 9. `handleHotUpdate`는 HMR을 black box가 아니라 조절 가능한 전략으로 노출한다

`handleHotUpdate`는 파일 변경 시 영향을 받는 module 목록과 서버 핸들을 받아, plugin이 HMR 전략 자체를 조절하게 해 준다.

가능한 선택:

- 영향받는 `modules`를 좁혀 정확도 올리기
- 빈 배열 반환 + full reload
- 빈 배열 반환 + custom event를 client에 보내 완전 custom handling

여기서 `read()`가 별도 제공되는 이유도 중요하다. 일부 시스템에서는 파일 변경 이벤트가 너무 빨라 직접 파일을 읽으면 빈 내용을 볼 수 있기 때문이다. Vite는 plugin이 이 OS/editor 타이밍 차이를 직접 처리하지 않게 완충층을 준다.

즉 `handleHotUpdate`는 "파일이 바뀌면 다시 그려라"가 아니라, **module graph invalidation과 ws event를 plugin이 조정하는 전략 hook**이다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 10. ordering은 두 층이다: plugin `enforce`와 hook `order`

Vite plugin 순서를 읽을 때 흔한 실수는 `enforce` 하나만 보는 것이다. 문서는 두 층을 분리한다.

### 10.1 plugin 레벨 순서
- Alias
- user `pre`
- Vite core
- user default
- Vite build
- user `post`
- Vite post build

### 10.2 hook 레벨 순서
- 각 object hook의 `order` 속성이 별도로 적용
- `transformIndexHtml`의 `order`도 이 층에 속함

즉 "왜 이 plugin이 먼저 실행되지?"를 풀 때는 **plugin placement**와 **hook execution order**를 따로 봐야 한다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 11. compatibility 판단 기준은 "unbundled dev에서도 의미가 남는가"다

문서는 많은 Rollup/Rolldown plugin이 Vite에서 그대로 동작할 수 있다고 말하지만, 전부는 아니다. 기준은 대체로 하나다.

- dev의 unbundled request pipeline에서도 hook 의미가 살아 있는가

실무 판단 기준:

- `moduleParsed`에 의존하지 말 것
- bundle phase와 output phase hook의 강한 결합이 약할 것
- build-only로만 의미가 있으면 `build.rollupOptions.plugins` / `build.rolldownOptions.plugins`로 옮길 것

v8에서는 여기서 한 걸음 더 나간다.

- Rolldown powered Vite 기준으로 설명
- `build.rolldownOptions.plugins`를 build-only 경로로 권장
- plugin이 Rolldown specific option에 강하게 기대면 dev에선 맞지 않을 수 있음

즉 compatibility는 "문법이 맞는가"보다 **dev/build 양쪽 실행 모델을 모두 견딜 수 있는가**의 문제다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 12. virtual module, path normalization, hook filters는 plugin 품질을 좌우하는 운영 디테일이다

이 셋은 부록처럼 보이지만, 실제 plugin 품질에 직접 영향이 크다.

### 12.1 virtual module
- user-facing id는 `virtual:`
- internal resolved id는 `\0`
- 실제 파일에서 파생된 submodule에는 `\0`를 남발하면 sourcemap이 깨질 수 있음

### 12.2 path normalization
- resolved id 비교 전 `normalizePath()` 필요
- 특히 Windows 경로 구분자 차이를 흡수하는 데 중요

### 12.3 hook filters
- filter object로 hook 호출 자체를 줄일 수 있음
- backward compatibility를 위해 handler 안에서도 한 번 더 검사하는 게 권장

즉 좋은 plugin은 기능만 맞는 게 아니라, **id namespace, cross-platform path 비교, 불필요한 hook 호출 억제**까지 챙겨야 한다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v7/guide/api-plugin.md`

## 13. v8에서 plugin author가 체감하는 가장 큰 변화는 Rolldown 전환과 그 부수 효과다

문서상 v8의 plugin-author 차이는 아래가 핵심이다.

### 13.1 새 정보 표면
- `this.meta.viteVersion`
- `this.meta.rolldownVersion`
- build output의 `viteMetadata.importedCss`
- build output의 `viteMetadata.importedAssets`

### 13.2 migration 시 주의점
- 다른 module type을 JS로 바꾸면 `moduleType: 'js'`가 필요할 수 있음
- `resolve.alias[].customResolver`는 deprecated, `resolveId` + `enforce: 'pre'` 권장
- `import.meta.hot.accept`에 URL 전달은 더 이상 지원되지 않음
- Rolldown 미지원 hook (`shouldTransformCachedModule`, `resolveImportMeta`, `renderDynamicImport`, `resolveFileUrl`)이 있음
- 일부 parallel hook이 Rolldown에서는 sequential처럼 동작

즉 v8의 변화는 "plugin 이름 몇 개 바뀜"이 아니라, **bundler 기반이 Rolldown으로 바뀌며 plugin이 기대할 수 있는 context와 제약이 달라진 것**이다.

- 출처: `.ref/vite-v8/guide/api-plugin.md`, `.ref/vite-v8/guide/migration.md`

## 14. 실무용 요약

- Vite plugin은 dev request pipeline과 build bundler pipeline을 하나의 객체로 연결하는 인터페이스다.
- 핵심 Vite hook은 `config`, `configResolved`, `configureServer`, `transformIndexHtml`, `handleHotUpdate`다.
- ordering 문제는 `enforce`와 hook `order`를 분리해서 봐야 한다.
- build-only 의미만 있는 plugin은 `build.rollupOptions.plugins`/`build.rolldownOptions.plugins` 쪽으로 분리하는 편이 안전하다.
- v8에서는 Rolldown 전환 때문에 `moduleType`, `rolldownVersion`, unsupported hooks 같은 plugin-author 전용 migration 포인트를 반드시 확인해야 한다.

## Sources

- 출처: `.ref/vite-v8/guide/api-plugin.md`
- 출처: `.ref/vite-v8/guide/migration.md`
- 출처: `.ref/vite-v7/guide/api-plugin.md`
- 출처: `.ref/vite-v7/guide/migration.md`
