# CLAUDE.md

- 지침이 더 구체적이고 간결할수록 Claude가 더 일관되게 따릅니다.
  - 링크: https://code.claude.com/docs/ko/memory#claude-md-vs-%EC%9E%90%EB%8F%99-%EB%A9%94%EB%AA%A8%EB%A6%AC

- Claude가 모든 세션의 시작 시 읽습니다
  - 링크: https://code.claude.com/docs/ko/memory#claude-md-%ED%8C%8C%EC%9D%BC

- 프로젝트 CLAUDE.md는 ./CLAUDE.md 또는 ./.claude/CLAUDE.md에 저장할 수 있습니다.
  - 링크: https://code.claude.com/docs/ko/memory#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-claude-md-%EC%84%A4%EC%A0%95

- /init을 실행하여 시작 CLAUDE.md를 자동으로 생성합니다. Claude는 코드베이스를 분석하고 발견한 빌드 명령, 테스트 지침 및 프로젝트 규칙이 포함된 파일을 만듭니다. CLAUDE.md가 이미 존재하면 /init은 덮어쓰지 않고 개선 사항을 제안합니다. Claude가 자신에게 발견하지 못할 지침으로 그곳에서 개선합니다.
  CLAUDE_CODE_NEW_INIT=1을 설정하여 대화형 다단계 흐름을 활성화합니다. /init은 설정할 아티팩트를 묻습니다: CLAUDE.md 파일, skills 및 hooks. 그런 다음 subagent로 코드베이스를 탐색하고 후속 질문을 통해 간격을 채우며 파일을 작성하기 전에 검토 가능한 제안을 제시합니다.
  - 링크: https://code.claude.com/docs/ko/memory#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-claude-md-%EC%84%A4%EC%A0%95

- 강제된 구성이 아닌 컨텍스트이기 때문에 지침을 작성하는 방식이 Claude가 얼마나 안정적으로 따르는지에 영향을 미칩니다. 구체적이고 간결하며 잘 구조화된 지침이 가장 잘 작동합니다.
  - 링크: https://code.claude.com/docs/ko/memory#%ED%9A%A8%EA%B3%BC%EC%A0%81%EC%9D%B8-%EC%A7%80%EC%B9%A8-%EC%9E%91%EC%84%B1

- CLAUDE.md 파일당 200줄 이하를 목표로 합니다. 더 긴 파일은 더 많은 컨텍스트를 소비하고 준수를 줄입니다. 지침이 커지면 가져오기를 사용하거나 .claude/rules/ 파일로 분할합니다.
  - 링크: https://code.claude.com/docs/ko/memory#%ED%9A%A8%EA%B3%BC%EC%A0%81%EC%9D%B8-%EC%A7%80%EC%B9%A8-%EC%9E%91%EC%84%B1

- 구성된 섹션이 조밀한 단락보다 따르기 쉽습니다
  - 링크: https://code.claude.com/docs/ko/memory#%ED%9A%A8%EA%B3%BC%EC%A0%81%EC%9D%B8-%EC%A7%80%EC%B9%A8-%EC%9E%91%EC%84%B1

- 검증할 수 있을 정도로 구체적인 지침을 작성
  - 링크: https://code.claude.com/docs/ko/memory#%ED%9A%A8%EA%B3%BC%EC%A0%81%EC%9D%B8-%EC%A7%80%EC%B9%A8-%EC%9E%91%EC%84%B1
  - EX:
    - “코드를 제대로 포맷합니다”보다는 “2칸 들여쓰기 사용”
    - “변경 사항을 테스트합니다”보다는 “커밋하기 전에 npm test 실행”
    - “파일을 정리된 상태로 유지합니다”보다는 “API 핸들러는 src/api/handlers/에 있습니다”

- 모순, 상충이 존재하면 claude-code가 헷갈려함
  - 링크: https://code.claude.com/docs/ko/memory#%ED%9A%A8%EA%B3%BC%EC%A0%81%EC%9D%B8-%EC%A7%80%EC%B9%A8-%EC%9E%91%EC%84%B1

- CLAUDE.md 파일은 @path/to/import 구문을 사용하여 추가 파일을 가져올 수 있습니다. 가져온 파일은 확장되어 참조하는 CLAUDE.md와 함께 시작 시 컨텍스트에 로드됩니다. 가져온 파일은 최대 5개 홉의 깊이로 다른 파일을 재귀적으로 가져올 수 있습니다.
  - 링크: https://code.claude.com/docs/ko/memory#%EC%B6%94%EA%B0%80-%ED%8C%8C%EC%9D%BC-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0
  - EX:

    ```md
    프로젝트 개요는 @README를 참조하고 이 프로젝트의 사용 가능한 npm 명령은 @package.json을 참조합니다.

    # 추가 지침

    - git 워크플로우 @docs/git-instructions.md
    ```

- CLAUDE.md 파일의 블록 수준 HTML 주석(<!-- maintainer notes -->)은 콘텐츠가 Claude의 컨텍스트에 주입되기 전에 제거됩니다.
  - 링크: https://code.claude.com/docs/ko/memory#claude-md-%ED%8C%8C%EC%9D%BC%EC%9D%B4-%EB%A1%9C%EB%93%9C%EB%90%98%EB%8A%94-%EB%B0%A9%EC%8B%9D

- .claude/rules/ 규칙은 모든 세션 또는 일치하는 파일이 열릴 때 컨텍스트에 로드됩니다.
  - 링크: https://code.claude.com/docs/ko/memory#claude/rules/%EB%A1%9C-%EA%B7%9C%EC%B9%99-%EA%B5%AC%EC%84%B1

- 프로젝트의 .claude/rules/ 디렉토리에 마크다운 파일을 배치합니다. 각 파일은 testing.md 또는 api-design.md와 같은 설명적인 파일명으로 한 가지 주제를 다루어야 합니다. 모든 .md 파일은 재귀적으로 발견
  - 링크: https://code.claude.com/docs/ko/memory#%EA%B7%9C%EC%B9%99-%EC%84%A4%EC%A0%95

- 규칙은 paths 필드가 있는 YAML frontmatter를 사용하여 특정 파일로 범위를 지정할 수 있습니다. 이러한 조건부 규칙은 Claude가 지정된 패턴과 일치하는 파일로 작업할 때만 적용됩니다. (glob 패턴을 사용하여)
  - 링크: https://code.claude.com/docs/ko/memory#%EA%B2%BD%EB%A1%9C%EB%B3%84-%EA%B7%9C%EC%B9%99
  - EX:

    ```md
    ---
    paths:
      - "src/api/**/*.ts"
    ---

    # API 개발 규칙

    - 모든 API 엔드포인트는 입력 검증을 포함해야 합니다
    - 표준 오류 응답 형식을 사용합니다
    - OpenAPI 문서 주석을 포함합니다
    ```

- /memory를 실행하여 CLAUDE.md 파일이 로드되는지 확인합니다. 파일이 나열되지 않으면 Claude가 볼 수 없습니다.
  - 링크: https://code.claude.com/docs/ko/memory#claude%EA%B0%80-claude-md%EB%A5%BC-%EB%94%B0%EB%A5%B4%EC%A7%80-%EC%95%8A%EC%8A%B5%EB%8B%88%EB%8B%A4

- 각 줄에 대해 다음을 물어보십시오: “이것을 제거하면 Claude가 실수를 할까?” 그렇지 않으면 삭제하십시오. 부풀려진 CLAUDE.md 파일은 Claude가 실제 지시사항을 무시하게 합니다
  - 링크: https://code.claude.com/docs/ko/best-practices#%ED%9A%A8%EA%B3%BC%EC%A0%81%EC%9D%B8-claude-md-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0
