# Environment API — 핵심 분석

리서치 기준일: 2026-04-05

## 1. Environment API는 새 기본 사용법이 아니라 "다중 런타임 앱"을 위한 RC 단계 추상화다

문서가 가장 먼저 밝히는 점은 이것이다.

- Environment API는 release candidate 단계다
- major 사이에서는 안정성을 유지하려고 하지만
- 일부 API는 여전히 experimental로 간주된다
- downstream ecosystem이 충분히 검증한 뒤 미래 major에서 안정화할 계획이다

따라서 이 주제는 "지금 당장 모든 Vite 앱이 써야 하는 표준 사용법"으로 읽으면 안 된다. 기본 SPA/MPA에서는 기존 top-level config만으로 충분하고, Environment API는 **framework author, runtime provider, 복수 런타임 앱**이 dev/build 간극을 메우기 위해 보는 표면에 가깝다.

- 출처: `.ref/vite-v8/guide/api-environment.md`, `.ref/vite-v8/guide/api-environment-plugins.md`, `.ref/vite-v8/guide/api-environment-instances.md`, `.ref/vite-v7/guide/api-environment.md`

## 2. 핵심 문제는 "client/ssr 2분법"으로는 현대 앱을 표현하기 어렵다는 점이다

Vite 5까지는 `client`와 선택적 `ssr` 정도만 암묵적으로 존재했다. Environment API는 이 implicit model을 explicit model로 끌어올린다.

- browser client
- node server
- edge server
- workerd 같은 다른 JS runtime
- React Server Components 같은 추가 graph

문서가 반복해서 말하는 요지는 하나다.

```text
환경 수가 2개를 넘는 순간
  -> ssr boolean 하나로는 부족하다
  -> environment 이름/설정/런타임이 필요하다
```

즉 Environment API는 단순 naming 개선이 아니라, **"이 코드는 어디서 실행되는가"를 Vite 내부 모델로 승격**하는 작업이다.

- 출처: `.ref/vite-v8/guide/api-environment.md`, `.ref/vite-v7/guide/api-environment.md`

## 3. 목표는 build와 dev의 구조를 맞추는 것이다

기존 Vite의 강점은 dev의 속도였지만, 다중 런타임 앱으로 가면 dev와 build의 구조 차이가 커졌다. Environment API는 이 간극을 줄이려 한다.

문서상 dev server는 이제 아래처럼 이해하는 편이 맞다.

```text
공유 HTTP server / middleware / resolved config / plugins pipeline
  + 여러 개의 독립된 dev environment
  + 각 environment에 연결된 실제 실행 runtime
```

브라우저에서는 browser가 코드를 직접 가져가고, 다른 환경에서는 module runner가 변환된 코드를 fetch/evaluate한다. 예시로 Cloudflare Workers runtime은 local miniflare/workerd 쪽에 가깝게 붙을 수 있다.

즉 Environment API의 본질은 config 키 추가가 아니라, **하나의 Vite dev server가 복수 환경을 동시에 근사 실행하는 구조**다.

- 출처: `.ref/vite-v8/guide/api-environment.md`, `.ref/vite-v7/guide/api-environment.md`

## 4. config 모델은 "top-level 기본값 + `environments` 오버라이드"다

이 주제에서 가장 실무적인 부분은 config 상속 규칙이다.

### 4.1 기본 원칙
- 기본 SPA/MPA는 기존 top-level config 그대로 사용
- 내부적으로는 그것이 `client` 환경에 적용됨

### 4.2 복수 환경이 필요하면
- `environments: { ... }`로 명시
- 예: `server`, `edge`, `rsc`

### 4.3 상속 규칙
- 명시적으로 문서화되지 않은 top-level 옵션은 각 environment가 기본값으로 상속
- 다만 `optimizeDeps` 같은 일부 top-level 옵션은 client 전용 기본값으로 남음
- 이런 옵션은 reference에서 `<NonInheritBadge />`로 구분

### 4.4 dev/build 존재 규칙
- dev에는 `client`와 `ssr` 환경이 항상 존재
- build에는 `client`가 항상 존재
- `ssr`는 `environments.ssr` 또는 `build.ssr`로 명시된 경우에만 존재
- SSR 환경 이름을 꼭 `ssr`로 둘 필요는 없음

즉 Environment API config는 "환경별 완전 별도 설정 파일"이 아니라, **공유 기본값 위에 일부 환경만 분기하는 계층형 모델**이다.

- 출처: `.ref/vite-v8/guide/api-environment.md`, `.ref/vite-v7/guide/api-environment.md`

## 5. `Environment` 인스턴스가 module graph와 transform pipeline의 실제 단위다

문서상 dev에서 각 환경은 `DevEnvironment` 인스턴스다. 여기서 중요한 필드는 다음이다.

- `name`
- `hot`
- `moduleGraph`
- `plugins`
- `pluginContainer`
- `config`
- `transformRequest(url)`
- `warmupRequest(url)`

이 구조가 의미하는 바는 분명하다.

- 환경마다 module graph가 분리된다
- 환경마다 plugin pipeline 컨텍스트가 생긴다
- 환경마다 HMR 채널과 transform cache가 있다

즉 Environment API의 핵심 객체는 `ViteDevServer` 자체보다, **그 안에 매달린 environment instance들**이다.

- 출처: `.ref/vite-v8/guide/api-environment-instances.md`, `.ref/vite-v7/guide/api-environment-instances.md`

## 6. Separate module graph는 단순 자료구조 변경이 아니라 API 이동의 근거다

예전 mixed module graph는 client/ssr가 섞여 있어서 `ssr` boolean을 계속 넘겨야 했다. Environment API 이후에는 환경마다 module graph가 분리된다.

이게 중요한 이유:

- 파일 변경 시 환경별 HMR 전략을 분리할 수 있다
- generic graph traversal 알고리즘은 유지하면서도 환경 오염을 줄인다
- `server.moduleGraph` 같은 mixed view API를 점진적으로 밀어낼 수 있다

문서의 migration 방향도 여기서 나온다.

- `server.moduleGraph` -> `environment.moduleGraph`
- `server.transformRequest(...)` -> `environment.transformRequest(...)`
- `server.warmupRequest(...)` -> `environment.warmupRequest(...)`
- `server.pluginContainer` -> `environment.pluginContainer`

즉 per-environment API는 "좋아 보이는 새 API"가 아니라, **mixed graph 시대의 `ssr` boolean 기반 API를 대체하는 구조적 이동**이다.

- 출처: `.ref/vite-v8/guide/api-environment-instances.md`, `.ref/vite-v8/changes/per-environment-apis.md`, `.ref/vite-v7/guide/api-environment-instances.md`

## 7. plugin author 관점의 핵심은 `this.environment`다

Environment API가 plugin author에게 가장 크게 바꾸는 것은 hook context다.

기존:
- `options.ssr` boolean

새 모델:
- `this.environment`

`this.environment`가 주는 이점:

- 현재 환경 이름
- 현재 환경 config
- 현재 환경 module graph
- 현재 환경 transform pipeline 접근

문서는 quick migration으로 `options.ssr` 대신 `this.environment.config.consumer === 'server'`를 쓰는 예를 보여 주지만, 장기적으로는 이름 대신 **consumer, resolve conditions, runtime 특성 같은 세밀한 옵션**을 보라고 권한다.

즉 Environment API의 plugin side 핵심은 "SSR인지 아닌지"에서 **"정확히 어느 환경 컨텍스트인지"**로 시야가 넓어지는 데 있다.

- 출처: `.ref/vite-v8/guide/api-environment-plugins.md`, `.ref/vite-v8/changes/this-environment-in-hooks.md`, `.ref/vite-v7/guide/api-environment-plugins.md`

## 8. plugin용 추가 hook들은 environment-aware 설계를 강제한다

문서상 plugin author를 위한 새 표면은 아래가 핵심이다.

### 8.1 `configEnvironment`
- environment 목록이 모두 정해진 뒤
- 각 환경의 부분 해석된 config를 보고 기본값을 더함

### 8.2 `hotUpdate`
- `handleHotUpdate`의 environment-aware 버전
- 환경마다 순차적으로 호출
- `type: 'create' | 'update' | 'delete'` 추가
- `this.environment.moduleGraph`, `this.environment.hot` 사용

### 8.3 `applyToEnvironment`
- plugin이 어느 환경에 적용될지 결정
- 필요하면 환경마다 다른 plugin instance를 반환

### 8.4 per-environment state
- 같은 plugin instance가 여러 환경에서 공유되므로
- 상태는 `Map<Environment, State>`나 helper로 환경별로 분리해야 함

즉 Environment API는 plugin author에게 "환경별 분기"를 가능하게 하는 동시에, **shared mutable state를 환경 단위로 분리하라**는 새로운 규율을 만든다.

- 출처: `.ref/vite-v8/guide/api-environment-plugins.md`, `.ref/vite-v8/changes/hotupdate-hook.md`, `.ref/vite-v8/changes/shared-plugins-during-build.md`, `.ref/vite-v7/guide/api-environment-plugins.md`

## 9. build에서도 plugin 공유 모델을 dev 쪽으로 맞추려는 움직임이 있다

문서가 설명하는 중요한 배경은, dev와 build의 plugin pipeline이 원래 다르게 동작했다는 점이다.

- dev: plugin 공유
- build: environment별로 분리된 build 실행

이 차이 때문에 framework들은 client/ssr build 사이 상태를 manifest 파일 같은 디스크 산출물로 넘겨야 했다. Environment API는 build도 장기적으로 shared plugin/shared config 모델로 맞추려 한다.

현재는 backward compatibility 때문에 완전 전환이 아니다.

- 기본은 환경별 `ResolvedConfig` 유지
- `builder.sharedConfigBuild = true`로 opt-in 가능
- plugin author는 `sharedDuringBuild = true`로 특정 plugin만 공유 opt-in 가능

즉 Environment API는 dev 쪽만 바꾸는 것이 아니라, **장기적으로 build 파이프라인의 공유/통신 모델도 바꾸려는 시도**다.

- 출처: `.ref/vite-v8/guide/api-environment-plugins.md`, `.ref/vite-v8/changes/shared-plugins-during-build.md`, `.ref/vite-v7/guide/api-environment-plugins.md`

## 10. backward compatibility는 강하게 유지되지만, 문서는 아직 "당장 갈아타라"고 권하지 않는다

이 점이 중요하다. 문서와 change note 모두 future deprecation을 제시하지만, 지금 당장 전면 이행을 권하지는 않는다.

대표 예:

- `server.moduleGraph` 계열 제거는 future flag로 warning만 먼저 제공
- `options.ssr` 제거도 future flag 기반 경고
- `handleHotUpdate` 제거도 future flag 기반 경고
- mixed `server.moduleGraph`와 mixed `handleHotUpdate` 입력도 backward compatibility로 유지

즉 현재 단계의 실무 태도는 아래에 가깝다.

```text
새 앱/프레임워크/런타임 설계에는 적극 참고
기존 일반 앱이나 플러그인은 당장 전면 이행하지 말고
future warn 플래그로 사용 지점을 먼저 식별
```

- 출처: `.ref/vite-v8/guide/api-environment.md`, `.ref/vite-v8/changes/per-environment-apis.md`, `.ref/vite-v8/changes/this-environment-in-hooks.md`, `.ref/vite-v8/changes/hotupdate-hook.md`, `.ref/vite-v7/guide/api-environment.md`

## 11. v7과 v8의 차이는 개념 변경보다 보강된 예시 수준에 가깝다

이번 주제는 v7과 v8 사이 개념 차이가 크지 않다.

- guide 구조와 핵심 설명은 거의 동일
- `per-environment-apis`, `this-environment-in-hooks`, `shared-plugins-during-build` change 문서는 동일
- v8 guide에 Cloudflare Vite plugin 예시와 몇몇 문장 보정이 추가된 정도다

즉 Environment API는 v7에서 안정화된 주제가 아니라, **v7과 v8 모두 같은 RC 문맥을 공유하는 진행 중인 설계**로 보는 편이 맞다.

- 출처: `.ref/vite-v8/guide/api-environment.md`, `.ref/vite-v8/guide/api-environment-plugins.md`, `.ref/vite-v8/guide/api-environment-instances.md`, `.ref/vite-v8/changes/per-environment-apis.md`, `.ref/vite-v7/guide/api-environment.md`, `.ref/vite-v7/guide/api-environment-plugins.md`, `.ref/vite-v7/guide/api-environment-instances.md`, `.ref/vite-v7/changes/per-environment-apis.md`

## 12. 실무용 요약

- Environment API는 일반 앱보다 framework/runtime author를 위한 RC 단계 추상화에 가깝다.
- 핵심 모델은 "공유 dev server + 독립 environment instance + 환경별 runtime/module graph"다.
- plugin author는 `options.ssr`에서 `this.environment` 중심 사고로 옮겨가야 한다.
- 상태와 HMR, plugin 적용 범위는 환경별로 분리해서 설계해야 한다.
- 현재는 future warning으로 사용 지점을 먼저 찾고, 전면 이행은 ecosystem 안정화 속도에 맞추는 편이 안전하다.

## Sources

- 출처: `.ref/vite-v8/guide/api-environment.md`
- 출처: `.ref/vite-v8/guide/api-environment-plugins.md`
- 출처: `.ref/vite-v8/guide/api-environment-instances.md`
- 출처: `.ref/vite-v8/changes/per-environment-apis.md`
- 출처: `.ref/vite-v8/changes/this-environment-in-hooks.md`
- 출처: `.ref/vite-v8/changes/shared-plugins-during-build.md`
- 출처: `.ref/vite-v8/changes/hotupdate-hook.md`
- 출처: `.ref/vite-v7/guide/api-environment.md`
- 출처: `.ref/vite-v7/guide/api-environment-plugins.md`
- 출처: `.ref/vite-v7/guide/api-environment-instances.md`
- 출처: `.ref/vite-v7/changes/per-environment-apis.md`
