# Codex 웹 리서치 / 웹 패치 핵심 포인트

## 웹 리서치 / 웹 검색 / 인터넷 접근

- [Codex CLI features / Web search](https://developers.openai.com/codex/cli/features/#web-search)의 핵심은 "웹 검색과 일반 네트워크 접근을 분리해서 다룬다"입니다. 기본값은 OpenAI가 유지하는 인덱스를 쓰는 `cached` 검색이고, 최신성이 필요할 때만 `--search` 또는 `web_search = "live"`로 live browsing을 켭니다. 검색 결과는 transcript와 `codex exec --json`에도 남기 때문에 나중에 출처를 다시 확인할 수 있습니다.
  - 링크: https://developers.openai.com/codex/cli/features/#web-search

- [Codex CLI reference / Global flags](https://developers.openai.com/codex/cli/reference/#global-flags)는 `--search`를 "한 번만 live browsing을 열고 싶을 때" 쓰는 일회성 override로 봐야 한다는 점을 분명히 합니다. repo 기본 설정을 느슨하게 풀기보다, 필요한 세션에만 일시적으로 live search를 여는 운영이 더 안전합니다.
  - 링크: https://developers.openai.com/codex/cli/reference/#global-flags

- [Agent approvals & security](https://developers.openai.com/codex/agent-approvals-security/)는 로컬 Codex에서 네트워크 접근이 기본적으로 꺼져 있고, sandbox, approval policy, network access가 서로 다른 축이라는 점을 설명합니다. 특히 web search는 넓은 의미의 인터넷 접근과 별도 제어가 가능하므로, 외부 문서 조회만 허용하고 임의의 네트워크 호출은 막는 구성이 가능합니다.
  - 링크: https://developers.openai.com/codex/agent-approvals-security/

- [Agent internet access](https://developers.openai.com/codex/cloud/internet-access/)는 cloud task의 agent phase 인터넷 접근을 열 때 가장 중요한 기준을 제시합니다. setup 단계는 의존성 설치 때문에 기본적으로 인터넷을 쓰지만, agent phase는 기본 off이고, 정말 필요할 때만 domain allowlist와 `GET`/`HEAD`/`OPTIONS` 같은 제한된 메서드로 열어야 합니다. 문서가 강조하는 위험은 prompt injection, 데이터 유출, 악성 패키지, 라이선스 제한 콘텐츠입니다.
  - 링크: https://developers.openai.com/codex/cloud/internet-access/

- [Cloud environments / How Codex cloud tasks run](https://developers.openai.com/codex/cloud/environments/#how-codex-cloud-tasks-run)는 cloud patch workflow의 뼈대를 가장 압축해서 보여줍니다. 컨테이너 생성과 repo checkout, setup/maintenance script 실행, 인터넷 정책 적용, agent loop, 최종 answer와 diff/PR follow-up까지가 하나의 task lifecycle로 연결됩니다.
  - 링크: https://developers.openai.com/codex/cloud/environments/#how-codex-cloud-tasks-run

- [Codex cloud / Control internet access](https://developers.openai.com/codex/cloud/#control-internet-access)는 Codex web/cloud surface에서 public internet을 언제 켜야 하는지 정리한 entry point입니다. GitHub repo를 읽는 권한과 public internet 접근은 다른 문제이므로, 외부 문서나 레지스트리 확인이 없으면 public internet은 닫아 두는 쪽이 기본값이어야 한다는 흐름입니다.
  - 링크: https://developers.openai.com/codex/cloud/#control-internet-access

- [Configuration Reference](https://developers.openai.com/codex/config-reference/#configtoml)는 실제 운영 키를 확인하는 기준 문서입니다. `web_search`, `profiles.<name>.web_search`, `sandbox_workspace_write.network_access`, `tools.web_search`를 조합하면 전역 기본값, profile별 override, sandbox 내 네트워크 허용, 특정 tool 비활성화를 분리해서 다룰 수 있습니다.
  - 링크: https://developers.openai.com/codex/config-reference/#configtoml

- [Codex app features / Web search](https://developers.openai.com/codex/app/features/#web-search)는 app에서도 cached search와 live browsing을 나눠서 제공한다는 점을 보여줍니다. 핵심은 "최신 웹 자료 조회"를 위해 항상 전체 인터넷 권한을 줄 필요는 없다는 점입니다.
  - 링크: https://developers.openai.com/codex/app/features/#web-search

- [Codex IDE extension features / Web search](https://developers.openai.com/codex/ide/features/#web-search)는 IDE extension에서도 같은 패턴이 유지된다는 점을 확인시켜 줍니다. 즉, 에디터 안에서 외부 문서를 확인하더라도 shell command가 곧바로 광범위한 네트워크 권한을 갖는 것은 아닙니다.
  - 링크: https://developers.openai.com/codex/ide/features/#web-search

- [Best practices / Configure Codex for consistency](https://developers.openai.com/codex/learn/best-practices/#configure-codex-for-consistency)는 설정 계층을 운영 관점에서 정리합니다. 개인 기본값은 `~/.codex/config.toml`, repo 공통 제약은 `.codex/config.toml`, 실험적인 변경은 CLI flag로 덮어쓰는 구조가 권장됩니다. 그리고 trusted repo가 아니면 approval과 sandbox를 먼저 조이고, 필요할 때만 완화하라고 권장합니다.
  - 링크: https://developers.openai.com/codex/learn/best-practices/#configure-codex-for-consistency

## 웹 패치 / 코드 패치 / diff 워크플로우

- [Introducing Codex](https://openai.com/index/introducing-codex/)는 Codex를 "코드를 읽고, 수정하고, 실행하는 소프트웨어 엔지니어링 에이전트"로 소개합니다. 이 글의 patch 관점 핵심은 Codex가 큰 코드베이스에서 cleaner patch를 만들도록 최적화되었고, 사용자는 citations, terminal logs, test 결과를 보고 작업을 검토할 수 있다는 점입니다. 또한 2025년 6월 3일 업데이트로 task execution 중 internet access 지원이 추가되었다는 점이 명시됩니다.
  - 링크: https://openai.com/index/introducing-codex/

- [Agent approvals & security / Version control](https://developers.openai.com/codex/agent-approvals-security/#version-control)는 patch를 다루는 기본 운영 원칙을 분명히 합니다. feature branch에서 작업하고, clean `git status`를 유지하고, `git diff`와 `git apply` 같은 patch-oriented workflow를 선호하며, 최종 변경은 PR처럼 리뷰하고 검증해야 한다는 가이드입니다.
  - 링크: https://developers.openai.com/codex/agent-approvals-security/#version-control

- [Codex Security FAQ / Does Codex Security auto-apply patches?](https://developers.openai.com/codex/security/faq/#does-codex-security-auto-apply-patches)는 보안 remediation 영역의 경계를 명확히 합니다. Codex가 제안한 patch는 recommendation이지 자동 반영이 아니며, 사람의 검토와 PR 흐름이 계속 필요합니다.
  - 링크: https://developers.openai.com/codex/security/faq/#does-codex-security-auto-apply-patches

- [Automating Code Quality and Security Fixes with Codex CLI on GitLab](https://developers.openai.com/cookbook/examples/codex/secure_quality_gitlab/)는 가장 실전적인 patch pipeline 예시입니다. 기존 scanner가 탐지를 담당하고, Codex는 SAST 결과를 사람이 읽을 수 있는 우선순위 계획으로 바꾼 뒤 unified diff를 생성합니다. 중요한 포인트는 이 patch를 `.patch` 파일로 저장하고 `git apply --check`로 검증해, LLM 출력이 바로 배포 경로로 들어가지 않도록 guardrail을 거는 점입니다.
  - 링크: https://developers.openai.com/cookbook/examples/codex/secure_quality_gitlab/

- [Build a coding agent with GPT-5.1](https://developers.openai.com/cookbook/examples/build_a_coding_agent_with_gpt-5.1/)는 최신 coding agent의 최소 도구 조합을 보여줍니다. `shell`로 코드베이스를 다루고, `web_search`로 최신 정보를 가져오고, `apply_patch`로 수정을 넣고, MCP로 최신 문서를 붙이는 방식입니다. 이 가이드의 메시지는 "생성"보다 "작업"에 가깝게 에이전트를 설계하라는 데 있습니다.
  - 링크: https://developers.openai.com/cookbook/examples/build_a_coding_agent_with_gpt-5.1/

- [Prompt engineering / Coding](https://developers.openai.com/api/docs/guides/prompt-engineering/#coding)은 patch 품질을 높이는 범용 원칙을 정리합니다. 역할을 명확히 주고, tool-use 예시를 제공하고, 테스트를 강제하고, TODO와 preamble로 rollout을 구조화하라는 것입니다. 특히 `apply_patch`류 도구는 "Done" 메시지만 보고 신뢰하면 안 되고, 실제 파일과 테스트로 다시 검증해야 한다는 경고가 중요합니다.
  - 링크: https://developers.openai.com/api/docs/guides/prompt-engineering/#coding

- [GPT-5.1 Prompting Guide / Migrating to GPT-5.1](https://developers.openai.com/cookbook/examples/gpt-5/gpt-5-1_prompting_guide/#migrating-to-gpt-51)는 모델 업그레이드 시 patch workflow가 어떻게 바뀌는지 짚습니다. coding agent라면 `apply_patch`를 새 named tool implementation으로 옮기고, persistence와 completeness를 더 명시적으로 요구해야 한다는 조언이 핵심입니다.
  - 링크: https://developers.openai.com/cookbook/examples/gpt-5/gpt-5-1_prompting_guide/#migrating-to-gpt-51

## OpenAI 실사용 / 엔지니어링 / 학습 자료

- [How OpenAI uses Codex](https://cdn.openai.com/pdf/6a2631dc-783e-479b-b1a4-af0cfbd38630/how-openai-uses-codex.pdf)는 OpenAI 내부 실사용 관점을 담은 자료입니다. 코드 이해, 대규모 리팩터링, 테스트 보강, 디버깅 같은 반복적이지만 시간이 많이 드는 작업에 Codex를 붙이고, 좋은 environment setup과 repo guidance, 필요한 경우의 internet access가 error rate를 낮춘다고 설명합니다.
  - 링크: https://cdn.openai.com/pdf/6a2631dc-783e-479b-b1a4-af0cfbd38630/how-openai-uses-codex.pdf

- [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)는 agent-first 조직 운영 글입니다. 핵심 메시지는 AGENTS.md, docs tree, review loop, PR discipline 같은 "주변 운영 장치"가 Codex 성능을 크게 좌우한다는 점입니다. 즉, 좋은 모델만으로 throughput이 나오지 않고, repo를 에이전트가 읽기 쉬운 구조로 바꾸는 작업이 같이 필요합니다.
  - 링크: https://openai.com/index/harness-engineering/

- [Codex for Builders](https://academy.openai.com/public/clubs/builders-etkn1/resources/codex-for-builders)는 제품 surface를 한 번에 정리한 학습 허브입니다. Codex app, CLI, web, IDE, GitHub integration을 연결해서 보여주므로 "어디서 무엇을 할 수 있는가"를 빠르게 맵핑할 때 유용합니다.
  - 링크: https://academy.openai.com/public/clubs/builders-etkn1/resources/codex-for-builders

- [Introduction to Codex](https://academy.openai.com/en/public/videos/introduction-to-codex-2026-03-02)는 입문 세션입니다. Codex가 무엇인지, 실제 workflow에 어떻게 들어가는지, 일상 작업 속도를 어떻게 높이는지를 beginner-friendly하게 설명하므로 개념적 진입점으로 좋습니다.
  - 링크: https://academy.openai.com/en/public/videos/introduction-to-codex-2026-03-02

- [Codex for Software Engineers](https://academy.openai.com/public/videos/codex-for-software-engineers-2026-03-13)는 실무자 관점의 사용 예시를 제공합니다. 코드 생성보다 더 중요한 활용처로 디버깅, 테스트, 큰 코드베이스 탐색, 리팩터링 보조를 강조하는 점이 특징입니다.
  - 링크: https://academy.openai.com/public/videos/codex-for-software-engineers-2026-03-13

- [Codex for Admins and IT](https://academy.openai.com/en/public/videos/codex-for-admins-and-it-2026-03-26)는 조직 도입 관점의 자료입니다. 관리자는 권한, 운영 정책, 팀 확산 방식, 안전한 기본 설정을 어떻게 잡을지에 초점을 맞춰 봐야 한다는 점을 보여줍니다.
  - 링크: https://academy.openai.com/en/public/videos/codex-for-admins-and-it-2026-03-26

- [Codex 101: Introduction and Onboarding](https://academy.openai.com/en/public/clubs/builders-etkn1/resources/codex-101-introduction-and-onboarding-2026-03-18)는 최신 온보딩 자료입니다. 단일 입문 페이지가 아니라 이후 102, 103, hands-on workshop으로 이어지는 학습 경로의 시작점 역할을 합니다.
  - 링크: https://academy.openai.com/en/public/clubs/builders-etkn1/resources/codex-101-introduction-and-onboarding-2026-03-18

## 짧은 결론

- Codex의 웹 리서치는 "전체 인터넷 허용"이 아니라 "검색과 네트워크를 분리해 최소한으로 연다"는 운영 원칙이 핵심입니다.
- Codex의 웹 패치는 "자동 반영"이 아니라 "diff 생성 -> 검증 -> 사람 리뷰 -> PR" 흐름으로 이해해야 합니다.
- OpenAI의 실사용 자료를 묶어 보면, 모델 자체보다도 environment setup, repo guidance, AGENTS.md, branch discipline 같은 주변 장치가 성능과 안전성을 크게 좌우합니다.
