# Versioning & Migration — 핵심 분석

리서치 기준일: 2026-04-05

## 1. Vite의 버전 정책은 "고정 일정"보다 "SemVer + 이동하는 지원 창"에 가깝다

Vite 문서는 SemVer를 따른다고 명시하지만, 운영 감각은 단순 `major/minor/patch`보다 조금 더 구체적이다.

- patch: 필요할 때마다, 보통 매주
- minor: 새 기능 포함, 필요할 때마다, 보통 beta 프리릴리스 단계를 거침
- major: 대체로 Node.js EOL 일정에 맞춰 계획되고, alpha/beta 단계를 거침

즉 Vite는 React처럼 "정해진 반기 릴리스" 모델도 아니고, Next.js처럼 framework-driven cadence도 아니다. **Node EOL과 생태계 호환성 검증을 축으로 major를 끊는 도구형 릴리스 모델**에 가깝다.

- 출처: `.ref/vite-v8/releases.md`, `.ref/vite-v7/releases.md`

## 2. 지원 정책은 특정 메이저 번호를 약속하는 LTS가 아니라 "현재 minor 중심"의 moving window다

지원 버전 설명에서 중요한 것은 "현재 지원 major 목록" 자체보다 **지원 범위를 계산하는 규칙**이다.

- current minor: 정기 수정
- previous major의 latest minor + previous minor: 중요 수정과 보안 패치
- second-to-last major의 latest minor + second-to-last minor: 보안 패치
- 그 이전: 미지원

즉 Vite는 장기 LTS 브랜치를 오래 끌기보다, **최근 minor와 최근 두 major의 tail만 관리하는 쪽**에 가깝다.

이 정책 때문에 migration 문서는 부록이 아니라 운영 필수 문서가 된다. 오래 묵힌 뒤 한 번에 점프하기보다, major가 나올 때마다 따라가는 쪽이 비용이 낮다.

- 출처: `.ref/vite-v8/releases.md`, `.ref/vite-v7/releases.md`

## 3. pre-release와 experimental 기능은 "미리 써도 되는 최신판"이 아니라 pin 전제를 가진 별도 채널이다

Vite 문서는 pre-release와 experimental을 명확히 분리하지만, 공통 운영 원칙은 하나다. **둘 다 버전 pin이 전제**다.

### 3.1 pre-release
- minor는 beta 단계를 거침
- major는 alpha + beta 단계를 거침
- production 사용 비권장
- 프리릴리스끼리도 breaking change 가능
- exact version pin 권장

### 3.2 experimental
- stable major 안에 들어와도 unstable
- production에서 쓰더라도 통제된 방식으로만 사용 권장
- minor 사이에서도 변경 가능
- 의존 시 Vite 버전 pin 필요

즉 Vite의 "안정" 기준은 npm tag가 아니라, **stable + non-experimental + migration guide에 흡수된 계약인지**로 보는 편이 맞다.

- 출처: `.ref/vite-v8/releases.md`, `.ref/vite-v7/releases.md`

## 4. deprecation 정책의 핵심은 "minor에서 경고, next major에서 제거"다

Vite는 deprecated feature를 보통 minor에서 먼저 경고하고, 다음 major에서 제거한다. 이 규칙이 중요한 이유는 migration guide의 역할을 설명해 주기 때문이다.

- releases 문서: deprecation lifecycle 정의
- changes 문서: future flag로 미리 경고 surface 제공
- migration guide: 실제 제거/전환 경로를 메이저 업그레이드 시점에 묶어서 공개

즉 migration은 major 발표 날 갑자기 생기는 작업이 아니라, **minor 단계의 경고와 future flag를 통해 미리 드러나는 debt를 회수하는 과정**이다.

- 출처: `.ref/vite-v8/releases.md`, `.ref/vite-v8/changes/index.md`, `.ref/vite-v7/releases.md`, `.ref/vite-v7/changes/index.md`

## 5. v7은 기능 추가 메이저라기보다 "플랫폼 기준선 재설정"에 가까웠다

2025-06-24에 공개된 Vite 7 stable과 `Migration from v6` 문서를 함께 보면, v7의 본질은 새 기능 폭증보다 **기준선 정리**에 있다.

핵심 변화:

- Node.js 18 지원 종료, Node.js 20.19+ / 22.12+ 요구
- Vite 배포를 ESM only로 정리
- 기본 `build.target`을 `'modules'`에서 `'baseline-widely-available'`로 이동
- Sass legacy API 제거
- `splitVendorChunkPlugin` 제거
- 예전 `transformIndexHtml` hook-level interface 제거

여기서 중요한 건 v7이 "아키텍처 교체 메이저"는 아니라는 점이다. 사용자는 주로 **구형 호환층과 오래된 escape hatch를 걷어내는 정리 작업**을 한다.

- 출처: `.ref/vite-v7/guide/migration.md`, `.ref/vite-v7/blog/announcing-vite7.md`

## 6. v7의 또 다른 역할은 `rolldown-vite`를 통한 v8 예행연습 창구를 제공한 것이다

v7의 release post와 `guide/rolldown.md`를 같이 읽으면, v7은 단지 "v6 이후 메이저"가 아니라 **Rolldown 전환을 분리된 실험 패키지로 미리 검증하는 시기**다.

문서상 `rolldown-vite`의 위치는 명확하다.

- `vite`의 drop-in replacement를 지향
- major/minor 버전은 normal Vite와 맞춤
- patch는 동기화되지 않음
- experimental이라 patch 안에서도 breaking change 가능
- 최신 minor만 업데이트 받음

즉 `rolldown-vite`는 안정 배포 채널이 아니라, **"v8에서 깨질 지점을 미리 격리해 보는 중간 단계"**다.

- 출처: `.ref/vite-v7/guide/rolldown.md`, `.ref/vite-v7/blog/announcing-vite7.md`

## 7. v8은 정책 메이저가 아니라 아키텍처 메이저다. 하지만 업그레이드 위험은 특정 가장자리에 몰려 있다

2026-03-12 공개된 Vite 8 stable은 release post에서 이를 "Vite 2 이후 가장 큰 아키텍처 변화"라고 설명한다. 핵심은 이중 체계가 단일 Rolldown/Oxc 체계로 정리된 것이다.

- build bundler: Rollup -> Rolldown
- dep optimizer: esbuild -> Rolldown
- JS transform/minify: esbuild -> Oxc
- CSS minify: Lightning CSS 기본

그런데 release post와 migration guide를 같이 보면, 팀이 의도한 외부 업그레이드 경험은 "대부분의 프로젝트는 compatibility layer 덕분에 큰 수정 없이 올라가게" 하는 데 있다.

따라서 v8 migration은 이렇게 이해하는 편이 정확하다.

```text
평범한 앱
  -> 생각보다 부드럽게 올라갈 수 있음

복잡한 build / plugin / CJS / chunk tuning
  -> 위험이 급격히 커짐
```

- 출처: `.ref/vite-v8/blog/announcing-vite8.md`, `.ref/vite-v8/guide/migration.md`

## 8. v7 -> v8 migration의 첫 질문은 "앱이 Vite default path를 얼마나 벗어났는가"다

v8 migration 문서의 양이 많은 이유는 바뀐 게 많아서가 아니라, **문제가 생길 수 있는 escape hatch가 넓기 때문**이다. 실제 위험 지점은 몇 군데로 모인다.

### 8.1 config alias/rename과 no-op
- `build.rollupOptions` -> `build.rolldownOptions`
- `worker.rollupOptions` -> `worker.rolldownOptions`
- `build.commonjsOptions` -> no-op
- `build.dynamicImportVarsOptions.warnOnError` -> no-op
- `resolve.alias[].customResolver` -> custom plugin의 `resolveId` + `enforce: 'pre'` 권장

### 8.2 optimizer / transform / minify 축
- `optimizeDeps.esbuildOptions`는 호환 레이어를 거치지만 deprecated
- top-level `esbuild`는 `oxc`로 이동하는 방향
- `transformWithEsbuild`는 deprecated, `esbuild`를 직접 설치해야 할 수도 있음
- JS minify는 Oxc, CSS minify는 Lightning CSS 기본

### 8.3 bundler output과 chunking
- `build.rollupOptions.watch.chokidar` 제거
- `output.manualChunks` object form 제거
- function form `manualChunks`도 deprecated
- `output.format: 'system' | 'amd'` 미지원
- `import.meta.url`의 UMD/IIFE polyfill 제거

### 8.4 runtime semantics
- CommonJS default import 해석이 일관되게 바뀜
- externalized `require`는 그대로 `require` 유지
- module format sniffing 제거
- `build()`이 raw error 대신 `BundleError` throw

즉 v8 migration의 핵심은 옵션 이름 몇 개보다 **build/runtime/plugin semantics가 Rolldown 기준으로 재정렬된 것**이다.

- 출처: `.ref/vite-v8/guide/migration.md`

## 9. v7 -> v8에서 사용자별로 가장 먼저 점검해야 할 축은 다르다

문서를 실무 질문으로 바꾸면 대략 네 부류로 나뉜다.

### 9.1 일반 앱 사용자
- Node 버전
- `build.target`
- `esbuild`/`rollupOptions` 경고 유무
- CommonJS import 회귀 여부

### 9.2 build 커스터마이저
- `manualChunks`
- custom output format
- watch/chokidar
- `import.meta.url` 비-ESM output 의존성

### 9.3 plugin author
- `transformWithEsbuild`
- unsupported hooks
- `moduleType: 'js'` 필요 여부
- `build()` 에러 처리

### 9.4 preview adopter (`rolldown-vite`)
- 지금 깨지는 것이 bundler 전환 때문인지
- 아니면 v8 자체 변화 때문인지 분리

그래서 같은 "v7 -> v8 업그레이드"라도, 앱과 플러그인은 체크리스트가 같을 수 없다.

- 출처: `.ref/vite-v8/guide/migration.md`, `.ref/vite-v7/guide/rolldown.md`, `.ref/vite-v8/blog/announcing-vite8.md`

## 10. 가장 현실적인 migration 순서는 "정책 확인 -> 경고 surface 수집 -> 중간 단계 여부 결정 -> edge case 검증"이다

문서들을 합치면 실전 순서는 아래가 가장 안전하다.

1. 현재가 v6 이하면 먼저 v7까지 올린다.
2. Node가 20.19+ / 22.12+인지 확인한다.
3. 현재 config와 plugin에서 deprecated / legacy surface를 찾는다.
4. 프로젝트가 복잡하면 `rolldown-vite` 중간 단계를 거칠지 결정한다.
5. v8으로 올린 뒤 compatibility layer가 자동 변환한 설정에 기대는 부분을 확인한다.
6. build output, CJS interop, chunking, SSR, plugin hook edge case를 다시 검증한다.
7. 임시 fallback과 deprecated 옵션을 가능한 빨리 제거한다.

핵심은 "바로 Vite 8 설치"가 아니라, **현재 프로젝트가 어떤 종류의 debt를 안고 있는지 먼저 드러내는 것**이다.

- 출처: `.ref/vite-v8/guide/migration.md`, `.ref/vite-v8/blog/announcing-vite8.md`, `.ref/vite-v7/guide/migration.md`

## 11. `future` 경고와 migration guide를 같이 쓰면 다음 메이저가 예측 가능해진다

`changes/index.md`는 다음 major를 위한 planned/considering 변경을 모아 둔다. 이 문서가 중요한 이유는 릴리스 이후가 아니라 **릴리스 전 debt 탐지**에 쓰이기 때문이다.

예를 들어 v7과 v8의 breaking changes index는 둘 다 아래 planned 축을 보여 준다.

- `this.environment` in hooks
- HMR `hotUpdate` plugin hook
- SSR using `ModuleRunner` API

즉 지금 당장 다 바꾸라는 뜻은 아니지만, 다음 major에서 실제 migration item이 될 가능성이 높은 항목을 미리 알려 주는 셈이다.

실무적으로는 다음처럼 읽는 편이 맞다.

```text
migration guide
  -> 이번 major에서 당장 처리할 항목

changes + future warning
  -> 다음 major 전에 debt를 수집할 항목
```

- 출처: `.ref/vite-v8/changes/index.md`, `.ref/vite-v7/changes/index.md`

## 12. 실무용 v7 -> v8 체크리스트

- Node가 `20.19+` 또는 `22.12+`인지 먼저 맞춘다.
- 현재가 v6 이하라면 v7 migration을 먼저 끝내고 v8로 간다.
- `build.rollupOptions`, `worker.rollupOptions`, `build.commonjsOptions`, `optimizeDeps.esbuildOptions`, top-level `esbuild` 사용 여부를 찾는다.
- `manualChunks`, custom output format, `watch.chokidar`, `import.meta.url` UMD/IIFE 의존성을 찾는다.
- CommonJS default import 동작이 바뀌어도 괜찮은지 확인한다.
- plugin이 `transformWithEsbuild`, removed/unsupported hook, raw build error 처리에 의존하는지 확인한다.
- 복잡한 프로젝트면 `rolldown-vite`를 중간 단계로 써서 bundler 전환 이슈를 분리한다.
- compatibility layer가 자동 변환해 주더라도, deprecated 설정은 최종적으로 제거한다.

## Sources

- 출처: `.ref/vite-v8/releases.md`
- 출처: `.ref/vite-v8/guide/migration.md`
- 출처: `.ref/vite-v8/blog/announcing-vite8.md`
- 출처: `.ref/vite-v8/changes/index.md`
- 출처: `.ref/vite-v7/releases.md`
- 출처: `.ref/vite-v7/guide/migration.md`
- 출처: `.ref/vite-v7/blog/announcing-vite7.md`
- 출처: `.ref/vite-v7/guide/rolldown.md`
- 출처: `.ref/vite-v7/changes/index.md`
