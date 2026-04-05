# Core Mental Model — 예제 모음

리서치 기준일: 2026-04-05

## 1. 가장 짧은 요청 흐름 그림

Vite의 기본 흐름은 아래처럼 이해하면 된다.

```text
브라우저 요청 /
  -> Vite가 <root>/index.html 제공
  -> index.html의 <script type="module" src="/src/main.ts"> 해석
  -> /src/main.ts 요청 시 필요한 변환만 수행
  -> main.ts가 import한 bare import는 /node_modules/.vite/deps/... 로 rewrite
  -> 변경 파일이 생기면 해당 모듈과 HMR boundary까지만 갱신
```

핵심은 "처음부터 전체 앱 번들 생성"이 아니라 "HTML을 entry로 삼아 필요한 모듈을 그때그때 처리"한다는 점이다.

- 출처: `.ref/vite-v8/guide/index.md`, `.ref/vite-v8/guide/features.md`

## 2. `index.html`이 소스 코드인 구조

Vite에서는 다음 HTML이 단순 정적 파일이 아니라 개발 그래프의 시작점이다.

```html
<!doctype html>
<html>
  <body>
    <script type="module" src="/src/main.js"></script>
  </body>
</html>
```

이때 Vite는:

- `index.html` 자체를 source로 취급하고
- module script를 기준으로 JavaScript module graph를 시작하며
- CSS, asset URL도 같은 개발 파이프라인 안에서 처리한다

이 구조 때문에 Vite 프로젝트에서 HTML은 CRA식 "public 안의 껍데기"가 아니다.

- 출처: `.ref/vite-v8/guide/index.md`, `.ref/vite-v8/guide/features.md`

## 3. 의존성과 소스코드를 다르게 취급하는 예

예를 들어 앱 코드가 아래처럼 `lodash-es`를 사용한다고 하자.

```js
import { debounce } from 'lodash-es'
import { renderApp } from './app.js'

renderApp()
```

Vite의 mental model은 이렇게 잡으면 된다.

```text
1. 'lodash-es' 같은 bare import를 발견
2. dependency는 pre-bundle 대상이라고 판단
3. 여러 내부 모듈을 하나의 더 효율적인 ESM dependency로 정리
4. 브라우저가 읽을 import URL로 rewrite
5. ./app.js 같은 소스 파일은 요청 시점에 그대로 변환/서빙
```

즉 dependency는 "미리 정리", source는 "온디맨드 처리"가 기본 전략이다.

- 출처: `.ref/vite-v8/guide/dep-pre-bundling.md`, `.ref/vite-v8/guide/features.md`, `.ref/vite-v8/guide/why.md`

## 4. 왜 pre-bundling이 필요한지 보여 주는 예

만약 ESM dependency가 내부적으로 수백 개 파일로 나뉘어 있으면, 브라우저는 첫 로딩 때 많은 요청을 날리게 된다.

```text
import { debounce } from 'lodash-es'
  -> lodash-es 내부 600+ 모듈 요청
  -> 브라우저 쪽 네트워크 혼잡
```

Vite는 이를 개발 시점에 하나의 dependency 모듈로 정리해:

```text
import { debounce } from 'lodash-es'
  -> /node_modules/.vite/deps/lodash-es.js?v=...
  -> 요청 수 감소
```

이 예시는 "native ESM이면 무조건 빠르다"가 아니라, **ESM 위에 어떤 전처리를 얹느냐가 중요하다**는 점을 보여 준다.

- 출처: `.ref/vite-v8/guide/dep-pre-bundling.md`

## 5. HMR 업데이트를 보는 올바른 관점

아래처럼 `Counter.tsx`를 수정했다고 가정하자.

```text
App.tsx
  -> routes/Home.tsx
    -> components/Counter.tsx   // 수정
```

Vite에서는 사고방식이 이렇다.

```text
잘못된 직관:
  Counter.tsx가 바뀌었으니 전체 번들을 다시 만든다

Vite식 직관:
  Counter.tsx와 가장 가까운 HMR boundary까지만 무효화하고
  해당 모듈 교체가 가능하면 페이지 전체 reload 없이 반영한다
```

이 때문에 애플리케이션 규모가 커져도 수정 반영 체감이 덜 나빠진다.

- 출처: `.ref/vite-v8/guide/features.md`, `.ref/vite-v7/guide/why.md`

## 6. dev와 prod를 같은 방식으로 생각하면 생기는 오해

다음 해석은 틀리다.

```text
Vite는 native ESM dev server니까 production도 번들 없이 내보내는 도구다
```

더 정확한 해석은 아래다.

```text
개발:
  빠른 피드백이 목표
  -> native ESM + on-demand serve + HMR

배포:
  최적 산출물이 목표
  -> 번들링 + tree-shaking + code splitting + 캐시 최적화
```

Vite는 둘 중 하나를 포기하지 않고, 단계별로 다른 전략을 적용한다.

- 출처: `.ref/vite-v8/guide/why.md`, `.ref/vite-v8/guide/index.md`, `.ref/vite-v7/guide/why.md`

## 7. v7과 v8의 내부 파이프라인 비교

| 항목 | v7 관점 | v8 관점 | 실무 해석 |
|---|---|---|---|
| dev 핵심 모델 | native ESM dev server | native ESM dev server | 외부 mental model은 유지 |
| dev 쪽 고속 처리 | esbuild 중심 | Rolldown/Oxc 중심으로 이동 | 내부 구현만 크게 변함 |
| prod 번들 | Rollup | Rolldown | build 파이프라인이 통합 방향으로 진화 |
| 철학 | lean core + plugin ecosystem | 동일 | 생태계 중심성 유지 |

이 표에서 중요한 것은 "v8이 완전히 다른 도구가 되었다"가 아니라, **기존 모델을 유지한 채 내부 일관성과 성능 기반을 재편했다**는 점이다.

- 출처: `.ref/vite-v7/guide/index.md`, `.ref/vite-v7/guide/why.md`, `.ref/vite-v7/guide/philosophy.md`, `.ref/vite-v8/guide/index.md`, `.ref/vite-v8/guide/why.md`, `.ref/vite-v8/blog/announcing-vite8.md`

## 8. 철학 문장을 실무 질문으로 바꾸면

### 질문 1
이 기능이 Vite 코어에 꼭 있어야 하나?

```text
기본 사용 사례인가?
  -> 코어 후보

특정 프레임워크/특수 도메인/확장 가능 API로 풀 수 있는가?
  -> 플러그인 후보
```

### 질문 2
왜 Vite는 ESM/modern browser 가정을 강하게 두나?

```text
레거시 호환을 기본값으로 두면
  -> 변환 비용 증가
  -> dev 속도 저하
  -> API가 과거 제약에 묶임
```

즉 Vite 철학은 단지 선언이 아니라, 기능 추가와 API 설계에서 실제 필터로 작동한다.

- 출처: `.ref/vite-v8/guide/philosophy.md`, `.ref/vite-v7/guide/philosophy.md`

## Sources

- 출처: `.ref/vite-v8/guide/index.md`
- 출처: `.ref/vite-v8/guide/why.md`
- 출처: `.ref/vite-v8/guide/philosophy.md`
- 출처: `.ref/vite-v8/guide/features.md`
- 출처: `.ref/vite-v8/guide/dep-pre-bundling.md`
- 출처: `.ref/vite-v8/blog/announcing-vite8.md`
- 출처: `.ref/vite-v7/guide/index.md`
- 출처: `.ref/vite-v7/guide/why.md`
- 출처: `.ref/vite-v7/guide/philosophy.md`
