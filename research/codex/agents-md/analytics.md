# AGENTS.md

- Codex는 작업을 시작하기 전에 `AGENTS.md`를 읽고, 전역 지침과 프로젝트 지침을 합쳐서 세션 컨텍스트를 구성합니다.
  - 링크: https://developers.openai.com/codex/guides/agents-md/

- 탐색 우선순위가 명확합니다. 전역에서는 `~/.codex/AGENTS.override.md`가 있으면 그것을 우선 사용하고, 없으면 `~/.codex/AGENTS.md`를 봅니다. 프로젝트에서는 루트부터 현재 작업 디렉터리까지 내려오며 각 디렉터리에서 `AGENTS.override.md` -> `AGENTS.md` -> fallback filename 순서로 확인합니다.
  - 링크: https://developers.openai.com/codex/guides/agents-md/#how-codex-discovers-guidance

- 각 디렉터리에서는 최대 1개 파일만 포함되고, 더 현재 디렉터리에 가까운 파일이 앞선 지침을 덮어쓰는 식으로 동작합니다. 즉, "가까운 규칙이 이긴다"가 기본 원리입니다.
  - 링크: https://developers.openai.com/codex/guides/agents-md/#how-codex-discovers-guidance

- 빈 파일은 무시되고, 전체 지침 크기는 `project_doc_max_bytes` 제한을 받습니다. 기본 한도에 걸리면 큰 단일 파일 하나로 버티기보다 디렉터리별로 나누는 편이 권장됩니다.
  - 링크: https://developers.openai.com/codex/guides/agents-md/#how-codex-discovers-guidance
  - 링크: https://developers.openai.com/codex/pricing/#what-can-i-do-to-make-my-usage-limits-last-longer

- Codex는 `/init`으로 시작용 `AGENTS.md`를 생성할 수 있지만, 그대로 두기보다 실제 repo의 빌드/테스트/리뷰 방식에 맞게 수정해야 합니다.
  - 링크: https://developers.openai.com/codex/cli/slash-commands/#generate-agentsmd-with-init
  - 링크: https://developers.openai.com/codex/learn/best-practices/#make-guidance-reusable-with-agentsmd

- 좋은 `AGENTS.md`는 추상적인 원칙집이 아니라, 실제로 반복해서 필요한 작업 규칙을 적는 곳입니다. 특히 repo 구조, 실행 명령, 빌드/테스트/린트, 엔지니어링 컨벤션, 금지 규칙, done 조건이 핵심입니다.
  - 링크: https://developers.openai.com/codex/learn/best-practices/#make-guidance-reusable-with-agentsmd

- 길고 모호한 문서보다 짧고 정확한 문서가 더 낫습니다. 반복 실수가 생길 때만 규칙을 추가하고, 같은 실수를 두 번 하면 `AGENTS.md`를 업데이트하는 피드백 루프로 운영하는 것이 권장됩니다.
  - 링크: https://developers.openai.com/codex/learn/best-practices/#make-guidance-reusable-with-agentsmd
  - 링크: https://developers.openai.com/codex/concepts/customization/#agents-guidance

- 개인 취향과 팀 규칙을 분리하는 것이 중요합니다. 전역 `~/.codex/AGENTS.md`는 말투, 리뷰 스타일, 기본 선호 같은 개인 기본값에 쓰고, repo의 `AGENTS.md`는 팀/코드베이스 규칙에 집중하는 편이 좋습니다.
  - 링크: https://developers.openai.com/codex/concepts/customization/#agents-guidance
  - 링크: https://developers.openai.com/codex/app/settings/#personalization

- repo가 이미 다른 파일명을 쓰고 있으면 fallback filename으로 등록할 수 있습니다. 예를 들어 `TEAM_GUIDE.md`나 `.agents.md`도 Codex 지침 파일로 취급하게 만들 수 있습니다.
  - 링크: https://developers.openai.com/codex/guides/agents-md/#customize-fallback-filenames

- 설정 검증도 공식적으로 제시됩니다. `codex --ask-for-approval never "Summarize the current instructions."` 같은 명령으로 어떤 지침이 실제로 읽혔는지 확인할 수 있고, 필요하면 `~/.codex/log/codex-tui.log`나 세션 로그를 확인합니다.
  - 링크: https://developers.openai.com/codex/guides/agents-md/#verify-your-setup

- GitHub 리뷰에서도 `AGENTS.md`가 직접 쓰입니다. `Review guidelines` 섹션을 두면 Codex가 리뷰 시 그것을 따르고, 변경 파일마다 가장 가까운 `AGENTS.md`가 적용됩니다.
  - 링크: https://developers.openai.com/codex/integrations/github/#customize-what-codex-reviews
  - EX:

    ```md
    ## Review guidelines

    - Don't log PII.
    - Verify that authentication middleware wraps every route.
    ```

- 대형 repo에서는 `AGENTS.md`를 "백과사전"으로 만들지 말고 "목차"처럼 쓰는 편이 낫다는 OpenAI 엔지니어링 실전 사례가 있습니다. 짧은 `AGENTS.md`는 지도 역할만 하고, 더 깊은 지식은 `docs/` 같은 버전 관리되는 문서 체계가 source of truth가 됩니다.
  - 링크: https://openai.com/index/harness-engineering/

- 결국 Codex용 `AGENTS.md`의 핵심은 "세션마다 반복 설명해야 하는 것만, 검증 가능한 형태로, 가장 가까운 디렉터리에 둔다"입니다.
  - 링크: https://developers.openai.com/codex/learn/best-practices/#make-guidance-reusable-with-agentsmd
  - 링크: https://developers.openai.com/codex/concepts/customization/#agents-guidance
