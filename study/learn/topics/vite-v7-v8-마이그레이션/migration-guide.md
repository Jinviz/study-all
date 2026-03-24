# Vite 7 -> 8 Migration Guide

> 목적: Vite 7에서 Vite 8로 업그레이드할 때, 성능 이점은 얻고 회귀 리스크는 통제한다.

---

## 1. 핵심 판단

이번 마이그레이션의 핵심은 설정 문법 변경이 아니라 번들 엔진 전환이다.

- Vite 7의 중심: Node/브라우저 기준 상향, deprecated 제거
- Vite 8의 중심: Rollup + esbuild에서 Rolldown + Oxc + Lightning CSS로 전환

따라서 성공 기준은 "설정이 바뀌었는가"가 아니라 "번들 의미 변화가 통제되었는가"다.

## 2. 권장 경로

```text
단순 SPA
  Vite 7 -> Vite 8

복잡한 프로젝트(SSR / monorepo / custom plugin / heavy CJS)
  Vite 7 -> rolldown-vite@7 -> Vite 8
```

복잡한 프로젝트에서 중간 단계를 권장하는 이유는 문제가 생겼을 때 원인을 분리하기 쉽기 때문이다.

## 3. 0단계: 기준선 확보

업그레이드 전에 아래를 먼저 기록한다.

- `vite dev` 부팅 여부
- `vite build` 성공 여부
- preview 또는 스테이징 주요 플로우
- 빌드 시간
- SSR이면 hydration/서버 렌더링 플로우

이 기준선이 있어야 업그레이드 후 문제를 증상 단위로 비교할 수 있다.

## 4. 1단계: Vite 7 상태 정리

Vite 8로 바로 넘어가기 전에 Vite 7에서 이미 정리할 수 있는 항목을 먼저 제거한다.

- Sass legacy API 의존 제거
- 과거 `transformIndexHtml` hook 형태 제거
- 불필요한 deprecated 옵션 제거
- `manualChunks`, alias, SSR 관련 커스텀 설정 위치 파악

이 단계의 목적은 Vite 8 문제와 기존 기술부채를 분리하는 것이다.

## 5. 2단계: 필요시 `rolldown-vite@7`로 1차 검증

아래 중 하나라도 해당하면 중간 단계를 강하게 권장한다.

- SSR 사용
- custom plugin 존재
- CommonJS 패키지 비중이 큼
- output format / chunk split 커스터마이징이 많음
- monorepo에서 해상도 문제가 자주 있었음

이 단계에서 확인할 것은 "Rolldown 전환만으로도 문제가 생기는가"다.

## 6. 3단계: Vite 8 최소 변경 업그레이드

처음에는 설정을 한꺼번에 새 체계로 바꾸지 않는다.

1. `vite` 버전만 먼저 올린다.
2. dev / build / preview를 돌린다.
3. 경고와 오류를 수집한다.

이유:

- Vite 8은 `optimizeDeps.esbuildOptions`를 `optimizeDeps.rolldownOptions`로 자동 변환한다.
- Vite 8은 `esbuild` 옵션도 `oxc`로 일정 부분 자동 변환한다.

즉, 첫 단계는 "부팅과 동작 확인"이고, 두 번째 단계가 "설정 정리"다.

## 7. 4단계: 증상별 진단 가이드

### A. 빌드는 되는데 런타임에서 CommonJS import가 이상하다

가장 먼저 의심할 것:

- CommonJS interop 변화

임시 분리 방법:

```ts
export default defineConfig({
  legacy: {
    inconsistentCjsInterop: true,
  },
})
```

이 설정은 영구 해결보다 원인 분리에 쓰는 게 맞다.

### B. 빌드 결과가 미묘하게 달라지고 압축 후만 깨진다

가장 먼저 의심할 것:

- Oxc minify 결과 차이

임시 분리 방법:

```ts
export default defineConfig({
  build: {
    minify: 'esbuild',
  },
})
```

### C. CSS 결과가 달라진다

가장 먼저 의심할 것:

- Lightning CSS minify 차이

임시 분리 방법:

```ts
export default defineConfig({
  build: {
    cssMinify: 'esbuild',
  },
})
```

### D. decorators가 깨진다

가장 먼저 의심할 것:

- Oxc가 native decorators lowering을 직접 지원하지 않는 구간

대응:

- Babel 또는 SWC fallback 적용

### E. alias / plugin resolution이 이상하다

가장 먼저 의심할 것:

- `resolve.alias[].customResolver`
- Rolldown 미지원 hook / 옵션

대응:

- `customResolver`를 `resolveId` 플러그인 + `enforce: 'pre'`로 이전
- 오래된 Rollup 전제를 걷어낸다

## 8. 5단계: 설정 정리

업그레이드가 안정화되면 아래를 점진적으로 정리한다.

- `optimizeDeps.esbuildOptions` -> `optimizeDeps.rolldownOptions`
- `esbuild` -> `oxc`
- `build.rollupOptions` -> `build.rolldownOptions`
- `worker.rollupOptions` -> `worker.rolldownOptions`
- `resolve.alias[].customResolver` -> custom plugin

핵심은 "일단 돌아가게 만든 뒤, 경고를 계획적으로 제거한다"이다.

## 9. 6단계: 배포 전 검증

- dev server 정상 동작
- production build 통과
- preview 또는 스테이징 주요 플로우 통과
- SSR이면 hydration mismatch 없음
- CJS import가 많은 페이지 검증
- code splitting 결과 검증
- sourcemap / error reporting 검증

## 10. 업그레이드 후 얻는 것

- 빌드 성능 개선 가능성
- dev / optimizeDeps / build 엔진 통합으로 인한 일관성 향상
- Oxc / Lightning CSS 기반 기본값 현대화
- 향후 플러그인/생태계 방향과의 정렬

## 참고 근거

- `ref/vite/docs/guide/migration.md:3`
- `ref/vite/packages/vite/CHANGELOG.md:479`
- `ref/vite/docs/guide/rolldown.md:35`
- `ref/vite-v8/docs/guide/migration.md:16`
- `ref/vite-v8/docs/guide/migration.md:35`
- `ref/vite-v8/docs/guide/migration.md:64`
- `ref/vite-v8/docs/guide/migration.md:218`
- `ref/vite-v8/docs/guide/migration.md:233`
- `ref/vite-v8/docs/guide/migration.md:239`
- `ref/vite-v8/docs/guide/migration.md:297`
- `ref/vite-v8/docs/guide/migration.md:344`
- https://vite.dev/blog/announcing-vite7.html (2025-06-24)
- https://vite.dev/blog/announcing-vite8.html (2026-03-12)
