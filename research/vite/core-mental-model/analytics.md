# Core Mental Model — 핵심 분석

리서치 기준일: 2026-04-05

## 1. 한 줄 모델

Vite의 핵심 모델은 단순히 "빠른 번들러"가 아니다. 문서 기준으로 Vite는 다음 두 축을 가진 **빌드 도구**다.

- 개발 시: **native ESM 위에 기능을 덧씌운 dev server**
- 배포 시: **프로덕션용 정적 자산을 만드는 build command**

즉, Vite를 이해할 때 가장 먼저 잡아야 할 관점은 "dev와 build가 같은 문제를 다른 방식으로 푼다"는 점이다.

- 출처: `.ref/vite-v8/guide/index.md`, `.ref/vite-v7/guide/index.md`

## 2. 개발 모델의 핵심은 "전체 번들"이 아니라 "의존성 분리 + 온디맨드 제공"

Vite는 개발 서버 시작 시 앱 전체를 먼저 번들하지 않는다. 대신 모듈을 두 종류로 나눈다.

| 구분 | 처리 방식 | 이유 |
|---|---|---|
| Dependencies | 먼저 pre-bundle | CommonJS/UMD 호환, 다중 요청 축소 |
| Source code | 브라우저 요청 시점에 변환/서빙 | 수정 빈도가 높고 전부를 한 번에 읽을 필요가 없음 |

이 분리가 Vite DX의 핵심이다.

- 의존성은 자주 바뀌지 않고, CommonJS/UMD일 수도 있으며, 내부 모듈 수가 많을 수 있다.
- 소스 코드는 자주 바뀌고, 현재 화면에 필요한 파일만 읽어도 개발이 가능하다.
- 따라서 "의존성은 미리 정리하고", "애플리케이션 코드는 브라우저가 요청한 만큼만 즉시 제공"하는 편이 dev startup과 수정 반영 속도에 유리하다.

이 모델 때문에 Vite의 dev 경험은 앱 크기 증가에 덜 민감하다. 병목을 "전체 앱 선행 번들"에서 "필요한 모듈만 처리"로 바꿨기 때문이다.

- 출처: `.ref/vite-v8/guide/why.md`, `.ref/vite-v8/guide/dep-pre-bundling.md`, `.ref/vite-v7/guide/why.md`

## 3. native ESM은 철학이자 구현 제약이다

Vite는 개발 중 브라우저가 native ESM을 이해한다는 사실을 적극적으로 활용한다.

- bare import는 그대로는 브라우저가 이해하지 못하므로 Vite가 감지해서 유효한 URL로 rewrite한다.
- CommonJS/UMD 의존성은 먼저 ESM으로 바꿔야 한다.
- 소스 코드는 ESM 기준으로 작성해야 하며, 브라우저에서 Node.js 모듈을 직접 사용할 수는 없다.

즉 "ESM-first"는 단순한 홍보 문구가 아니라, Vite의 소스 처리 방식과 API 설계 원칙을 결정하는 제약이다. 이 원칙 때문에 Vite는 미래 지향적인 API를 유지하지만, 다른 툴과 완전히 같은 추상화를 제공하지는 않는다.

- 출처: `.ref/vite-v8/guide/features.md`, `.ref/vite-v8/guide/philosophy.md`, `.ref/vite-v7/guide/philosophy.md`

## 4. HMR은 번들 재생성이 아니라 "경계까지의 정밀 무효화"다

Vite의 HMR 사고방식은 "바뀐 파일 때문에 전체 결과물을 다시 만든다"가 아니다.

- 변경 파일이 생기면 해당 모듈과 가장 가까운 HMR boundary까지의 체인만 무효화한다.
- 업데이트는 native ESM 위에서 이루어지므로 전체 페이지 reload 없이 좁은 범위만 반영할 수 있다.
- 그래서 상태를 최대한 보존하면서 빠르게 피드백을 주는 것이 가능하다.

이 모델은 "HMR도 결국 작은 rebuild"라는 기존 번들러 감각과 다르다. Vite의 강점은 업데이트 범위를 작게 유지하는 데 있다.

- 출처: `.ref/vite-v8/guide/features.md`, `.ref/vite-v7/guide/why.md`

## 5. 프로덕션에서는 여전히 번들이 필요하다

Vite가 개발에서 unbundled ESM을 활용한다고 해서, 프로덕션까지 같은 전략을 쓰는 것은 아니다.

- 중첩 import가 많은 unbundled ESM은 production에서 네트워크 round trip 비용이 커진다.
- production은 tree-shaking, lazy-loading, common chunk splitting, 캐시 효율 같은 최적화가 중요하다.
- 그래서 Vite는 build 단계에서 별도의 번들링 경로를 제공한다.

실무적으로는 "개발 모델"과 "배포 모델"을 의도적으로 분리해 이해해야 한다. Vite는 dev에서는 빠른 피드백, prod에서는 최적 산출물을 우선한다.

- 출처: `.ref/vite-v8/guide/why.md`, `.ref/vite-v7/guide/why.md`, `.ref/vite-v8/guide/index.md`, `.ref/vite-v7/guide/index.md`

## 6. v7과 v8의 차이는 "외부 mental model"보다 "내부 파이프라인"에 크다

### v7까지의 기본 그림
- dev 쪽 빠른 처리: esbuild 기반 변환/최적화
- prod 번들링: Rollup
- 결과: 빠르지만 dev와 build 파이프라인이 이원화되어 있었음

### v8의 변화
- Rolldown + Oxc 기반의 더 통합된 toolchain
- dependency pre-bundling, transform, build가 더 일관된 방향으로 수렴
- config 호환 레이어를 두어 기존 설정을 최대한 유지

중요한 점은, **사용자 관점의 1차 mental model은 유지된다**는 것이다.

- 여전히 dev는 native ESM 기반 서버다.
- 여전히 build는 프로덕션 번들을 만든다.
- 하지만 내부 구현은 "esbuild + Rollup + glue code"에서 "Rolldown/Oxc 중심의 통합 파이프라인"으로 이동했다.

따라서 리서치나 실무 판단에서 "Vite는 이제 dev도 완전한 번들 모드로 동작한다"고 이해하면 틀리고, "외부 모델은 유지되지만 내부 일관성이 크게 올라갔다"고 보는 편이 정확하다.

- 출처: `.ref/vite-v8/guide/index.md`, `.ref/vite-v8/guide/why.md`, `.ref/vite-v8/blog/announcing-vite8.md`, `.ref/vite-v7/guide/index.md`, `.ref/vite-v7/guide/why.md`, `.ref/vite-v7/guide/philosophy.md`

## 7. `index.html`은 부수 파일이 아니라 dev entry다

Vite에서는 `index.html`이 `public` 안의 정적 껍데기가 아니라, dev 서버가 읽는 **애플리케이션 entry point**다.

- `index.html` 자체가 source code로 취급된다.
- `<script type="module" src="...">`와 `<link href>`가 module graph에 연결된다.
- URL rebasing도 이 단계에서 처리된다.

이 사고방식을 놓치면, Vite 프로젝트 구조를 기존 CRA/webpack 감각으로 오해하기 쉽다. Vite에서 HTML은 빌드 결과의 템플릿이 아니라 개발 그래프의 시작점이다.

- 출처: `.ref/vite-v8/guide/index.md`, `.ref/vite-v8/guide/features.md`, `.ref/vite-v7/guide/index.md`

## 8. 철학 문서는 사용법보다 "판단 기준"을 제공한다

Vite 철학 문서에서 실제로 중요한 것은 다음 네 가지 판단 기준이다.

| 원칙 | 의미 | 실무 해석 |
|---|---|---|
| Lean extendable core | 코어는 작게, 나머지는 plugin으로 | 기본 제공 안 된다고 해서 결함은 아님 |
| Pushing the modern web | ESM, modern worker, 브라우저 표준 우선 | 레거시 관성보다 현대 웹 가정을 우선 |
| Pragmatic performance | 빠른 네이티브 도구 + JS 유연성의 균형 | "무조건 Rust"가 아니라 병목만 네이티브화 |
| Building frameworks on top | 앱 개발 도구이면서 framework substrate | Vite를 직접 쓰는 앱보다 Vite 위의 프레임워크도 1급 대상 |

이 네 가지를 이해하면, 왜 Vite가 어떤 기능은 코어에 넣고 어떤 기능은 플러그인으로 남기는지, 왜 modern-web 지향 제약을 두는지 설명할 수 있다.

- 출처: `.ref/vite-v8/guide/philosophy.md`, `.ref/vite-v7/guide/philosophy.md`

## 9. 실무용 요약

- Vite는 "빠른 dev server + 최적화된 production build"라는 **이중 모델**로 이해하는 것이 가장 정확하다.
- dev 속도의 핵심은 native ESM 자체보다도, **의존성과 소스코드를 다르게 취급하는 아키텍처**에 있다.
- v8의 본질은 외부 사용법의 급격한 변화보다, **내부 toolchain 통합**과 그로 인한 일관성 향상이다.
- 철학적으로 Vite는 "모든 것을 품는 코어"보다 "작은 코어 + 강한 플러그인/프레임워크 생태계"를 지향한다.
- 따라서 Vite를 도입하거나 확장할 때는 "이 기능을 코어에 기대할지, 플러그인/상위 프레임워크에서 해결할지"를 먼저 판단해야 한다.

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
