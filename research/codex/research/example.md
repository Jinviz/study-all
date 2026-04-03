```md
sources:
  - https://developers.openai.com/codex/cli/features/#web-search
  - https://developers.openai.com/codex/cli/reference/#global-flags
  - https://developers.openai.com/codex/agent-approvals-security/
  - https://developers.openai.com/codex/agent-approvals-security/#version-control
  - https://developers.openai.com/codex/cloud/internet-access/
  - https://developers.openai.com/codex/cloud/#control-internet-access
  - https://developers.openai.com/codex/cloud/environments/#how-codex-cloud-tasks-run
  - https://developers.openai.com/codex/config-reference/#configtoml
  - https://developers.openai.com/codex/security/faq/#does-codex-security-auto-apply-patches
  - https://developers.openai.com/codex/learn/best-practices/#configure-codex-for-consistency
  - https://developers.openai.com/cookbook/examples/codex/secure_quality_gitlab/
  - https://developers.openai.com/cookbook/examples/build_a_coding_agent_with_gpt-5.1/
  - https://developers.openai.com/api/docs/guides/prompt-engineering/#coding
  - https://developers.openai.com/cookbook/examples/gpt-5/gpt-5-1_prompting_guide/#migrating-to-gpt-51
  - https://cdn.openai.com/pdf/6a2631dc-783e-479b-b1a4-af0cfbd38630/how-openai-uses-codex.pdf
  - https://openai.com/index/introducing-codex/
  - https://openai.com/index/harness-engineering/
date: 2026-04-04
note: 아래 예시는 OpenAI 공식 문서와 글에서 보이는 설정, 검증, 운영 패턴을 최소한으로 재구성한 것입니다. 실제 repo에서는 sandbox 범위, allowlist, branch policy, 테스트 명령을 반드시 맞춰야 합니다.
```

# Codex 웹 리서치 / 웹 패치 예제 모음

## 1. 로컬에서 보수적으로 웹 검색만 켜기

```
link: https://developers.openai.com/codex/cli/features/#web-search
link: https://developers.openai.com/codex/agent-approvals-security/
link: https://developers.openai.com/codex/config-reference/#configtoml
```

공식 문서들을 합치면, "웹 검색은 허용하지만 일반 네트워크는 막는" 구성이 로컬 기본값으로 가장 안전합니다.

```toml
web_search = "cached"

[sandbox_workspace_write]
network_access = false
```

해석:
- 최신성이 아주 높지 않은 문서는 cached search로 충분한 경우가 많습니다.
- shell command가 외부로 나가는 것은 막아 두고, 문서 검색만 따로 허용할 수 있습니다.
- 더 최신 정보가 필요하면 이 기본값을 풀지 말고, 한 세션에서만 live search를 켜는 방식이 낫습니다.

---

## 2. live browsing은 일회성 override로 다루기

```
link: https://developers.openai.com/codex/cli/reference/#global-flags
link: https://developers.openai.com/codex/learn/best-practices/#configure-codex-for-consistency
```

OpenAI 문서가 권장하는 운영 패턴은 "기본값은 보수적으로, override는 좁게"입니다.

```text
평소:
- repo config에서는 `web_search = "cached"` 또는 `disabled`

최신 릴리스 노트, 방금 바뀐 문서가 필요한 세션:
- CLI에서 `--search`를 붙여 live browsing만 일시적으로 활성화
```

이 패턴이 좋은 이유:
- repo 전체 기본 정책을 느슨하게 만들지 않습니다.
- 필요했던 작업이 끝나면 다음 세션에는 다시 보수적 기본값으로 돌아갑니다.

---

## 3. cloud task에서 인터넷 접근을 열지 말지 결정하는 체크리스트

```
link: https://developers.openai.com/codex/cloud/internet-access/
link: https://developers.openai.com/codex/cloud/environments/#how-codex-cloud-tasks-run
link: https://developers.openai.com/codex/cloud/#control-internet-access
```

공식 문서 기준으로 재구성한 판단 흐름입니다.

```text
1. setup 단계에서 필요한 의존성 설치만으로 충분한가?
2. agent phase에서 외부 문서/패키지 메타데이터를 실제로 조회해야 하는가?
3. 필요하다면 public internet 전체 대신 domain allowlist로 좁힐 수 있는가?
4. 쓰기/변경 메서드 없이 GET/HEAD/OPTIONS만으로 충분한가?
5. task output과 logs를 사람이 다시 검토할 것인가?
```

메모:
- setup 단계 인터넷과 agent 단계 인터넷은 별개입니다.
- GitHub repo 접근이 있다고 해서 public internet까지 자동으로 열 필요는 없습니다.

---

## 4. patch를 "파일 수정"이 아니라 "검토 가능한 diff"로 다루기

```
link: https://developers.openai.com/codex/agent-approvals-security/#version-control
link: https://developers.openai.com/codex/security/faq/#does-codex-security-auto-apply-patches
```

공식 가이드를 실무 순서로 옮기면 다음과 같습니다.

```text
1. feature branch에서 시작한다.
2. 작업 전 `git status`가 깨끗한지 확인한다.
3. Codex가 만든 변경을 `git diff`로 먼저 읽는다.
4. patch 형태로 저장/검증할 수 있으면 `git apply --check`로 확인한다.
5. 테스트를 실행한다.
6. 사람이 PR처럼 리뷰한 뒤에만 반영한다.
```

핵심:
- 보안 patch도 자동 반영이 기본이 아닙니다.
- Codex 출력은 제안안이고, 최종 책임은 review와 verification에 있습니다.

---

## 5. GitLab SAST 결과를 `.patch`로 이어 붙이는 흐름

```
link: https://developers.openai.com/cookbook/examples/codex/secure_quality_gitlab/
```

공식 cookbook의 핵심 흐름을 축약하면 이렇습니다.

```text
입력:
- gl-sast-report.json
- repo tree / 관련 파일 컨텍스트

중간 산출물:
- security_priority.md
  - 중복 제거
  - exploitability 기준 우선순위
  - 사람이 읽을 수 있는 remediation plan

출력:
- unified git diff
- `.patch` 파일
- `git apply --check` 검증 통과 여부
```

이 예시가 주는 교훈:
- scanner는 탐지의 source of truth로 남깁니다.
- Codex는 맥락 해석, 우선순위, patch 제안 쪽을 맡깁니다.
- schema validation과 diff validation이 없으면 CI 파이프라인에 넣기 어렵습니다.

---

## 6. coding agent의 최소 도구 조합

```
link: https://developers.openai.com/cookbook/examples/build_a_coding_agent_with_gpt-5.1/
```

OpenAI 가이드는 coding agent를 다음 조합으로 설명합니다.

```text
shell
- 파일 탐색, 명령 실행, 테스트

web_search
- 최신 라이브러리 문서, 최근 변경사항, 외부 참고자료

apply_patch
- 작은 수정 diff를 안정적으로 반영

MCP docs server
- 특정 제품 문서를 최신 상태로 조회
```

운영 순서 예시:

```text
1. shell + web_search로 구조와 최신 맥락을 수집한다.
2. 필요한 수정안을 작게 나눈다.
3. apply_patch로 변경한다.
4. shell로 테스트/빌드/린트를 다시 돌린다.
```

---

## 7. patch 검증을 프롬프트 자체에 넣기

```
link: https://developers.openai.com/api/docs/guides/prompt-engineering/#coding
```

OpenAI의 coding prompt 원칙을 그대로 실무 지시문으로 바꾸면 다음과 비슷합니다.

```text
You are a software engineering agent.
- 중요한 tool 호출 전에는 왜 필요한지 짧게 설명한다.
- 변경 후에는 반드시 테스트나 검증 명령을 실행한다.
- apply_patch 결과만 믿지 말고 실제 파일과 테스트 결과를 다시 확인한다.
- TODO를 유지해 미완료 단계를 남기지 않는다.
```

포인트:
- 좋은 patch는 모델 능력만으로 생기지 않습니다.
- 역할, 도구 사용 방식, 검증 규칙을 프롬프트에 구조적으로 넣어야 합니다.

---

## 8. GPT-5.1 계열로 옮길 때 챙길 점

```
link: https://developers.openai.com/cookbook/examples/gpt-5/gpt-5-1_prompting_guide/#migrating-to-gpt-51
```

공식 업그레이드 가이드를 coding agent 관점으로 압축하면:

```text
- persistence를 더 명시한다.
- completeness를 더 명시한다.
- verbosity 기대치를 직접 적는다.
- `apply_patch`는 새 named tool implementation으로 옮긴다.
```

왜 중요한가:
- 모델이 더 짧게 답하려는 경향이 있으면 rollout completeness가 떨어질 수 있습니다.
- patch 도구 인터페이스가 바뀌면 기존 프롬프트/런타임도 함께 맞춰야 합니다.

---

## 9. repo guidance를 같이 설계하기

```
link: https://cdn.openai.com/pdf/6a2631dc-783e-479b-b1a4-af0cfbd38630/how-openai-uses-codex.pdf
link: https://openai.com/index/harness-engineering/
```

OpenAI 실사용 자료를 바탕으로 재구성한 운영 예시입니다.

```text
repo-root/
├── AGENTS.md
├── docs/
│   ├── architecture.md
│   ├── testing.md
│   └── release.md
└── src/
```

이 구조에서 기대하는 효과:
- AGENTS.md가 작업 규칙과 검증 기준을 고정합니다.
- `docs/`가 시스템 맥락을 짧은 파일로 나눠 제공합니다.
- agent는 코드만 읽는 대신 repo의 운영 지식도 같이 읽게 됩니다.

실무 메모:
- 큰 코드베이스일수록 "모델을 바꾸는 것"보다 "repo를 읽기 쉽게 만드는 것"의 효과가 큽니다.

---

## 10. 사람 리뷰를 포함한 agent-first loop

```
link: https://openai.com/index/introducing-codex/
link: https://openai.com/index/harness-engineering/
```

공식 글들을 합치면 agent-first 개발 루프는 대체로 다음 순서입니다.

```text
1. 작업 목표와 제약을 짧게 적는다.
2. Codex가 조사하고 patch를 만든다.
3. 사람은 citations, logs, diff, test 결과를 본다.
4. 리뷰 코멘트로 다시 refine한다.
5. 충분히 검증되면 PR로 올린다.
```

중요한 해석:
- "에이전트가 대신 코딩한다"보다 "에이전트가 먼저 rollout하고 사람은 검토 밀도를 높인다"에 가깝습니다.
- throughput은 auto-merge보다 reviewability와 reproducibility에서 나옵니다.

## 짧은 결론

- OpenAI 공식 자료를 묶어 보면, 웹 리서치는 최소 권한과 출처 추적이 핵심입니다.
- 웹 패치는 patch 자체보다도 branch, diff, validation, human review를 포함한 전체 workflow가 핵심입니다.
- 실전에서는 좋은 프롬프트만큼이나 좋은 repo guidance와 설정 계층이 중요합니다.
