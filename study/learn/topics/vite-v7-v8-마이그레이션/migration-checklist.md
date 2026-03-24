# Vite 7 -> 8 Migration Checklist

> 목적: Vite 7 프로젝트를 Vite 8로 올릴 때, Rolldown/Oxc 전환으로 인한 회귀를 사전에 점검한다.
> 기준 버전: Vite 7.0 (2025-06-24), Vite 8.0 (2026-03-12)

---

## 1. 범위 확인

- [ ] 현재 프로젝트가 이미 Vite 7 계열이다.
- [ ] 이번 변경이 앱, SSR 서버, 라이브러리 빌드 중 어디에 해당하는지 정의했다.
- [ ] 업그레이드 성공 기준을 문장으로 적었다.
- [ ] 스테이징 또는 preview 검증 경로가 있다.

## 2. 환경 준비

- [ ] 로컬 Node 버전이 `20.19+` 또는 `22.12+`다.
- [ ] CI의 Node 버전도 동일 범위다.
- [ ] Docker / 배포 런타임의 Node 버전도 동일 범위다.
- [ ] 패키지 매니저 lockfile이 최신 상태다.

## 3. 프로젝트 복잡도 판정

- [ ] SSR을 사용한다.
- [ ] monorepo다.
- [ ] 커스텀 Vite/Rollup 플러그인이 있다.
- [ ] CommonJS 의존성이 많다.
- [ ] `manualChunks` 또는 output 포맷 커스터마이징이 있다.
- [ ] decorators 또는 `emitDecoratorMetadata`를 사용한다.

위 항목 중 2개 이상이면 `vite@7 -> rolldown-vite@7 -> vite@8`의 점진 경로를 우선 검토한다.

## 4. 설정 탐색

- [ ] `optimizeDeps.esbuildOptions` 사용 여부를 확인했다.
- [ ] `esbuild` 옵션 사용 여부를 확인했다.
- [ ] `build.rollupOptions` 사용 여부를 확인했다.
- [ ] `worker.rollupOptions` 사용 여부를 확인했다.
- [ ] `resolve.alias[].customResolver` 사용 여부를 확인했다.
- [ ] `transformWithEsbuild` 의존 코드 또는 플러그인 사용 여부를 확인했다.
- [ ] `vite-tsconfig-paths` 사용 여부를 확인했다.

탐색 명령:

```bash
rg -n "optimizeDeps\.esbuildOptions|transformWithEsbuild|customResolver|manualChunks|vite-tsconfig-paths|build\.rollupOptions|worker\.rollupOptions|build\.minify|cssMinify|esbuild:" .
```

## 5. 업그레이드 전 기준선 확보

- [ ] `vite dev`가 정상 부팅되는지 확인했다.
- [ ] `vite build`가 통과하는지 확인했다.
- [ ] 주요 사용자 플로우를 문서화했다.
- [ ] 번들 시간 또는 빌드 시간을 기록했다.
- [ ] SSR 프로젝트라면 서버 렌더링 및 hydration 기준 플로우를 기록했다.

## 6. 업그레이드 실행

- [ ] 먼저 Vite 7에서 deprecated에 가까운 설정을 정리했다.
- [ ] 필요하면 `rolldown-vite@7`로 1차 검증했다.
- [ ] Vite 8 업그레이드는 처음에 최소 변경으로만 적용했다.
- [ ] dev / build / preview를 모두 실행했다.

## 7. 회귀 진단

- [ ] CJS default import 이상 여부를 확인했다.
- [ ] JS minify 결과 차이를 확인했다.
- [ ] CSS minify 결과 차이를 확인했다.
- [ ] alias / plugin resolution 경고를 확인했다.
- [ ] SSR 외부화된 모듈의 require/import 동작을 확인했다.

## 8. 임시 fallback 사용 시

- [ ] `legacy.inconsistentCjsInterop: true`를 넣었다면 원인 패키지를 기록했다.
- [ ] `build.minify: 'esbuild'`를 넣었다면 Oxc 차이로 분류했다.
- [ ] `build.cssMinify: 'esbuild'`를 넣었다면 Lightning CSS 차이로 분류했다.
- [ ] decorators 때문에 Babel/SWC를 추가했다면 사유를 남겼다.

## 9. 후속 정리

- [ ] `optimizeDeps.esbuildOptions`를 `optimizeDeps.rolldownOptions`로 옮길 계획을 세웠다.
- [ ] `esbuild` 설정을 `oxc`로 옮길 계획을 세웠다.
- [ ] `build.rollupOptions`/`worker.rollupOptions`를 점진적으로 정리할 계획을 세웠다.
- [ ] `customResolver`를 `resolveId` 플러그인으로 교체할 계획을 세웠다.
- [ ] 남겨둔 임시 fallback 제거 일정을 정했다.

## 10. 배포 승인

- [ ] preview 또는 스테이징에서 주요 플로우가 통과했다.
- [ ] CI가 통과했다.
- [ ] 회귀 가능 영역과 fallback 상태가 팀에 공유되었다.
- [ ] 롤백 방법이 문서화되었다.

## 참고 근거

- `ref/vite/docs/guide/migration.md:3`
- `ref/vite/packages/vite/CHANGELOG.md:479`
- `ref/vite/docs/guide/rolldown.md:35`
- `ref/vite-v8/docs/guide/migration.md:16`
- `ref/vite-v8/docs/guide/migration.md:35`
- `ref/vite-v8/docs/guide/migration.md:239`
- `ref/vite-v8/docs/guide/migration.md:344`
- https://vite.dev/blog/announcing-vite7.html (2025-06-24)
- https://vite.dev/blog/announcing-vite8.html (2026-03-12)
