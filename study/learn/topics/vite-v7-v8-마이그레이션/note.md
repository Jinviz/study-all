# vite-v7-v8-마이그레이션

> 최초 질문: vite v7과 vite v8의 차이, 실무에서 마이그레이션 가이드
> 일시: 2026-03-24
> Q&A: 4개

---

## 핵심 명제

1. Vite 7의 핵심 변화는 플랫폼 기준 상향과 deprecated 제거다. 왜냐하면 Node 18 지원을 종료하고 `build.target` 기본값과 Sass/기존 hook 패턴을 정리하는 것이 메이저 변경의 중심이기 때문이다. (근거: `ref/vite/docs/guide/migration.md:5`, `ref/vite/docs/guide/migration.md:9`, `ref/vite/packages/vite/CHANGELOG.md:479`)
2. Vite 8의 핵심 변화는 Rolldown/Oxc/Lightning CSS 체계로의 전환이다. 왜냐하면 dependency optimization, JavaScript transform/minify, CSS minify의 기본 엔진이 바뀌며 Vite의 실행 의미가 달라지기 때문이다. (근거: `ref/vite-v8/docs/guide/migration.md:16`, `ref/vite-v8/docs/guide/migration.md:35`, `ref/vite-v8/docs/guide/migration.md:64`, `ref/vite-v8/docs/guide/migration.md:233`, https://vite.dev/blog/announcing-vite8.html)
3. `v7 -> v8`의 가장 큰 리스크는 Node 버전이 아니라 번들 의미 변화다. 왜냐하면 Vite 7과 8의 Node 요구사항은 같지만, Vite 8에서는 CommonJS interop, module resolution, output 옵션 의미가 달라질 수 있기 때문이다. (근거: `ref/vite/docs/guide/migration.md:5`, `ref/vite-v8/docs/guide/migration.md:239`, `ref/vite-v8/docs/guide/migration.md:270`, `ref/vite-v8/docs/guide/migration.md:344`)
4. 복잡한 프로젝트는 `rolldown-vite@7`를 중간 단계로 두는 편이 안전하다. 왜냐하면 Rolldown 전환에서 오는 문제와 Vite 8 자체 변경을 분리해서 진단할 수 있기 때문이다. (근거: `ref/vite/docs/guide/rolldown.md:35`, `ref/vite-v8/docs/guide/migration.md:20`, https://vite.dev/blog/announcing-vite8.html)
5. 실무 마이그레이션은 "최소 변경으로 먼저 부팅" 후 "deprecated 설정을 점진 정리"하는 방식이 효율적이다. 왜냐하면 Vite 8이 `esbuild`/`rollupOptions` 일부를 호환 레이어로 받아주기 때문에 초기 회귀를 줄이면서 설정 이전을 늦출 수 있기 때문이다. (근거: `ref/vite-v8/docs/guide/migration.md:37`, `ref/vite-v8/docs/guide/migration.md:66`, https://vite.dev/blog/announcing-vite8.html)

### 오해 -> 정정

- 오해: `v7 -> v8`의 가장 큰 리스크는 Node 버전 상향이다.
  정정: Node 요구사항은 같고, 실제 리스크는 Rolldown/Oxc 전환으로 인한 번들 의미 변화다.
- 오해: CJS 문제는 우선 fallback 옵션을 넣어 해결하면 된다.
  정정: 먼저 원인을 `CommonJS interop 변화`로 분류하고, fallback은 원인 분리용으로만 쓴다.

## 활용 프레임워크

- Vite 8 업그레이드를 시작할 때 먼저 묻는다: "이 프로젝트는 단순 SPA인가, 아니면 SSR/custom plugin/CJS-heavy 프로젝트인가?"
- 단순 SPA면 `vite@8` 직행을 먼저 시도한다.
- 복잡한 프로젝트면 `rolldown-vite@7`를 중간 단계로 둔다.
- 업그레이드 직후에는 설정을 다 갈아엎지 않고 dev/build/preview부터 확인한다.
- 런타임 CJS 문제가 보이면 interop 변경을 먼저 의심한다.
- 압축 후만 깨지면 Oxc minify를 먼저 의심한다.
- CSS 결과가 바뀌면 Lightning CSS 차이를 먼저 의심한다.
- 예시: 일반 React SPA에서 `vite build`만 느린 경우는 Vite 8 직행 후 성능/회귀를 비교한다.
- 예시: SSR + 사내 플러그인이 있는 서비스는 `rolldown-vite@7`로 1차 검증 후 Vite 8로 넘어간다.

## 이해도

- 리스크 축 설명 — 유형: 개념, 결과: pass, 비고: Rollup/esbuild에서 Rolldown/Oxc로 바뀌는 구조를 핵심 리스크로 인식함
- CJS 문제 진단 — 유형: 적용, 결과: partial, 비고: 원인(CommonJS interop) 대신 임시 완화책(`legacy.inconsistentCjsInterop: true`)을 먼저 답함
- `rolldown-vite@7` 중간 단계 목적 — 유형: 개념, 결과: pass, 비고: 점진적 마이그레이션과 원인 분리 의도를 이해함

**종합**: 대체로 이해

## 실무 문서

- `study/learn/topics/vite-v7-v8-마이그레이션/migration-checklist.md` — 업그레이드 전/중/후 점검 항목
- `study/learn/topics/vite-v7-v8-마이그레이션/migration-guide.md` — 단계별 실행 가이드와 증상별 대응


---

## 2026-03-24 (via /learn)

Vite 7과 8의 차이를 비교하며, Vite 7은 플랫폼 기준 상향과 deprecated 제거, Vite 8은 Rolldown/Oxc/Lightning CSS 전환이 핵심이라는 점을 정리했다. Vite 8의 이점은 성능뿐 아니라 dev/build 엔진 일관성에 있고, 가장 큰 리스크는 Node 버전이 아니라 CommonJS interop와 번들 의미 변화임을 확인했다. 마지막으로 실무용 체크리스트와 단계별 마이그레이션 가이드를 별도 문서로 정리했다.


---

## 2026-03-24 (via /learn)

Vite 7과 8의 차이, Vite 8의 이점과 리스크, `rolldown-vite@7`를 포함한 점진 마이그레이션 전략을 학습했다. 최종 이해도는 대체로 이해이며, 실무용 `migration-checklist.md`와 `migration-guide.md`를 분리 문서로 작성했다.
