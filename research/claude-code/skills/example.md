# Skills 예제 모음

> 공식 문서에서 발췌한 실제 SKILL.md 예제, 디렉토리 구조, 코드 패턴

---

## 1. 기본 스킬 — Reference 타입

```
link: https://code.claude.com/docs/en/skills#types-of-skill-content
```

API 컨벤션처럼 Claude가 현재 작업에 적용할 지식. 인라인으로 실행되어 대화 컨텍스트와 함께 사용.

```yaml
---
name: api-conventions
description: API design patterns for this codebase
---

When writing API endpoints:
- Use RESTful naming conventions
- Return consistent error formats
- Include request validation
```

---

## 2. 기본 스킬 — Task 타입

```
link: https://code.claude.com/docs/en/skills#types-of-skill-content
```

단계별 지시가 있는 작업 스킬. `disable-model-invocation: true`로 사용자만 호출.

```yaml
---
name: deploy
description: Deploy the application to production
context: fork
disable-model-invocation: true
---

Deploy the application:
1. Run the test suite
2. Build the application
3. Push to the deployment target
```

---

## 3. 코드 설명 스킬 (개인용)

```
link: https://code.claude.com/docs/en/skills#create-your-first-skill
```

`~/.claude/skills/explain-code/SKILL.md`에 저장. 모든 프로젝트에서 사용 가능.

```yaml
---
name: explain-code
description: Explains code with visual diagrams and analogies. Use when explaining how code works, teaching about a codebase, or when the user asks "how does this work?"
---

When explaining code, always include:

1. **Start with an analogy**: Compare the code to something from everyday life
2. **Draw a diagram**: Use ASCII art to show the flow, structure, or relationships
3. **Walk through the code**: Explain step-by-step what happens
4. **Highlight a gotcha**: What's a common mistake or misconception?

Keep explanations conversational. For complex concepts, use multiple analogies.
```

---

## 4. GitHub 이슈 해결 스킬 ($ARGUMENTS 사용)

```
link: https://code.claude.com/docs/en/skills#pass-arguments-to-skills
```

`/fix-issue 123`으로 호출하면 `$ARGUMENTS`가 `123`으로 치환.

```yaml
---
name: fix-issue
description: Fix a GitHub issue
disable-model-invocation: true
---

Fix GitHub issue $ARGUMENTS following our coding standards.

1. Read the issue description
2. Understand the requirements
3. Implement the fix
4. Write tests
5. Create a commit
```

---

## 5. 위치별 인자 ($ARGUMENTS[N] / $N)

```
link: https://code.claude.com/docs/en/skills#pass-arguments-to-skills
```

`/migrate-component SearchBar React Vue` → `$0`=SearchBar, `$1`=React, `$2`=Vue

```yaml
---
name: migrate-component
description: Migrate a component from one framework to another
---

Migrate the $0 component from $1 to $2.
Preserve all existing behavior and tests.
```

---

## 6. 동적 컨텍스트 주입 (`` !`command` ``)

```
link: https://code.claude.com/docs/en/skills#inject-dynamic-context
```

셸 명령이 먼저 실행되고 출력이 프롬프트에 삽입됨. Claude는 최종 결과만 봄.

```yaml
---
name: pr-summary
description: Summarize changes in a pull request
context: fork
agent: Explore
allowed-tools: Bash(gh *)
---

## Pull request context
- PR diff: !`gh pr diff`
- PR comments: !`gh pr view --comments`
- Changed files: !`gh pr diff --name-only`

## Your task
Summarize this pull request...
```

---

## 7. 읽기 전용 스킬 (도구 제한)

```
link: https://code.claude.com/docs/en/skills#restrict-tool-access
```

```yaml
---
name: safe-reader
description: Read files without making changes
allowed-tools: Read Grep Glob
---
```

---

## 8. 서브에이전트 리서치 스킬 (context: fork)

```
link: https://code.claude.com/docs/en/skills#run-skills-in-a-subagent
```

Explore 에이전트에서 격리 실행. 메인 대화 컨텍스트를 오염시키지 않음.

```yaml
---
name: deep-research
description: Research a topic thoroughly
context: fork
agent: Explore
---

Research $ARGUMENTS thoroughly:

1. Find relevant files using Glob and Grep
2. Read and analyze the code
3. Summarize findings with specific file references
```

---

## 9. 세션 로깅 스킬 (${CLAUDE_SESSION_ID})

```
link: https://code.claude.com/docs/en/skills#available-string-substitutions
```

```yaml
---
name: session-logger
description: Log activity for this session
---

Log the following to logs/${CLAUDE_SESSION_ID}.log:

$ARGUMENTS
```

---

## 10. 디렉토리 구조 — 기본

```
link: https://code.claude.com/docs/en/skills#automatic-discovery-from-nested-directories
```

```
my-skill/
├── SKILL.md           # 메인 지시 (필수)
├── template.md        # Claude가 채울 템플릿
├── examples/
│   └── sample.md      # 기대 형식 예시
└── scripts/
    └── validate.sh    # Claude가 실행할 스크립트
```

---

## 11. 디렉토리 구조 — 프로젝트 레벨

```
link: https://code.claude.com/docs/en/memory#organize-rules-with-clauderules
```

```
your-project/
├── .claude/
│   ├── CLAUDE.md
│   └── skills/
│       ├── deploy/
│       │   └── SKILL.md
│       ├── review-pr/
│       │   └── SKILL.md
│       └── fix-issue/
│           └── SKILL.md
```

---

## 12. Progressive Disclosure — 도메인별 구조

```
link: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#progressive-disclosure-patterns
```

사용자가 매출 지표를 물으면 Claude는 `reference/sales.md`만 읽음. 다른 파일은 토큰 0.

```
bigquery-skill/
├── SKILL.md (overview and navigation)
└── reference/
    ├── finance.md (revenue, billing metrics)
    ├── sales.md (opportunities, pipeline)
    ├── product.md (API usage, features)
    └── marketing.md (campaigns, attribution)
```

```markdown
# BigQuery Data Analysis

## Available datasets

**Finance**: Revenue, ARR, billing → See [reference/finance.md](reference/finance.md)
**Sales**: Opportunities, pipeline, accounts → See [reference/sales.md](reference/sales.md)
**Product**: API usage, features, adoption → See [reference/product.md](reference/product.md)
**Marketing**: Campaigns, attribution, email → See [reference/marketing.md](reference/marketing.md)

## Quick search

Find specific metrics using grep:

```bash
grep -i "revenue" reference/finance.md
grep -i "pipeline" reference/sales.md
```
```

---

## 13. Progressive Disclosure — 고수준 가이드 + 참조

```
link: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#progressive-disclosure-patterns
```

SKILL.md에 핵심만, 상세는 별도 파일로 분리. Claude가 필요 시에만 읽음.

````yaml
---
name: pdf-processing
description: Extracts text and tables from PDF files, fills forms, and merges documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.
---

# PDF Processing

## Quick start

Extract text with pdfplumber:
```python
import pdfplumber
with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```

## Advanced features

**Form filling**: See [FORMS.md](FORMS.md) for complete guide
**API reference**: See [REFERENCE.md](REFERENCE.md) for all methods
**Examples**: See [EXAMPLES.md](EXAMPLES.md) for common patterns
````

---

## 14. 워크플로우 + 체크리스트 패턴

```
link: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#use-workflows-for-complex-tasks
```

복잡한 작업을 단계로 분해하고, Claude가 복사하여 진행 체크할 수 있는 체크리스트 제공.

````markdown
## PDF form filling workflow

Copy this checklist and check off items as you complete them:

```
Task Progress:
- [ ] Step 1: Analyze the form (run analyze_form.py)
- [ ] Step 2: Create field mapping (edit fields.json)
- [ ] Step 3: Validate mapping (run validate_fields.py)
- [ ] Step 4: Fill the form (run fill_form.py)
- [ ] Step 5: Verify output (run verify_output.py)
```

**Step 1: Analyze the form**
Run: `python scripts/analyze_form.py input.pdf`
This extracts form fields and their locations, saving to `fields.json`.

**Step 2: Create field mapping**
Edit `fields.json` to add values for each field.

**Step 3: Validate mapping**
Run: `python scripts/validate_fields.py fields.json`
Fix any validation errors before continuing.

**Step 4: Fill the form**
Run: `python scripts/fill_form.py input.pdf fields.json output.pdf`

**Step 5: Verify output**
Run: `python scripts/verify_output.py output.pdf`
If verification fails, return to Step 2.
````

---

## 15. 피드백 루프 패턴

```
link: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#implement-feedback-loops
```

검증기 실행 → 오류 수정 → 반복. 출력 품질을 크게 향상.

```markdown
## Document editing process

1. Make your edits to `word/document.xml`
2. **Validate immediately**: `python ooxml/scripts/validate.py unpacked_dir/`
3. If validation fails:
   - Review the error message carefully
   - Fix the issues in the XML
   - Run validation again
4. **Only proceed when validation passes**
5. Rebuild: `python ooxml/scripts/pack.py unpacked_dir/ output.docx`
6. Test the output document
```

---

## 16. 템플릿 패턴 — 엄격한 형식

```
link: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#template-pattern
```

````markdown
## Report structure

ALWAYS use this exact template structure:

```markdown
# [Analysis Title]

## Executive summary
[One-paragraph overview of key findings]

## Key findings
- Finding 1 with supporting data
- Finding 2 with supporting data
- Finding 3 with supporting data

## Recommendations
1. Specific actionable recommendation
2. Specific actionable recommendation
```
````

---

## 17. 예시 패턴 — 입출력 쌍

```
link: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#examples-pattern
```

````markdown
## Commit message format

Generate commit messages following these examples:

**Example 1:**
Input: Added user authentication with JWT tokens
Output:
```
feat(auth): implement JWT-based authentication

Add login endpoint and token validation middleware
```

**Example 2:**
Input: Fixed bug where dates displayed incorrectly in reports
Output:
```
fix(reports): correct date formatting in timezone conversion

Use UTC timestamps consistently across report generation
```

Follow this style: type(scope): brief description, then detailed explanation.
````

---

## 18. 조건부 워크플로우 패턴

```
link: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#conditional-workflow-pattern
```

```markdown
## Document modification workflow

1. Determine the modification type:

   **Creating new content?** → Follow "Creation workflow" below
   **Editing existing content?** → Follow "Editing workflow" below

2. Creation workflow:
   - Use docx-js library
   - Build document from scratch
   - Export to .docx format

3. Editing workflow:
   - Unpack existing document
   - Modify XML directly
   - Validate after each change
   - Repack when complete
```

---

## 19. 자유도 LOW — 특정 스크립트 실행

```
link: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#set-appropriate-degrees-of-freedom
```

깨지기 쉽고 일관성이 중요한 작업. 정확한 명령 지정.

````markdown
## Database migration

Run exactly this script:

```bash
python scripts/migrate.py --verify --backup
```

Do not modify the command or add additional flags.
````

---

## 20. Description 작성 — Good vs Bad

```
link: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#writing-effective-descriptions
```

Good:

```yaml
description: Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.
```

```yaml
description: Analyze Excel spreadsheets, create pivot tables, generate charts. Use when analyzing Excel files, spreadsheets, tabular data, or .xlsx files.
```

```yaml
description: Generate descriptive commit messages by analyzing git diffs. Use when the user asks for help writing commit messages or reviewing staged changes.
```

Bad:

```yaml
description: Helps with documents
```

```yaml
description: Processes data
```

```yaml
description: Does stuff with files
```

---

## 21. 간결성 — Good vs Bad

```
link: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#concise-is-key
```

Good (~50 토큰):

````markdown
## Extract PDF text

Use pdfplumber for text extraction:

```python
import pdfplumber

with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```
````

Bad (~150 토큰):

```markdown
## Extract PDF text

PDF (Portable Document Format) files are a common file format that contains
text, images, and other content. To extract text from a PDF, you'll need to
use a library. There are many libraries available for PDF processing, but
pdfplumber is recommended because it's easy to use and handles most cases well.
First, you'll need to install it using pip. Then you can use the code below...
```

---

## 22. 스크립트 에러 처리 — Good vs Bad

```
link: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#solve-dont-punt
```

Good — 에러를 직접 처리:

```python
def process_file(path):
    """Process a file, creating it if it doesn't exist."""
    try:
        with open(path) as f:
            return f.read()
    except FileNotFoundError:
        print(f"File {path} not found, creating default")
        with open(path, "w") as f:
            f.write("")
        return ""
    except PermissionError:
        print(f"Cannot access {path}, using default")
        return ""
```

Bad — Claude에게 떠넘김:

```python
def process_file(path):
    # Just fail and let Claude figure it out
    return open(path).read()
```

---

## 23. 매직 넘버 — Good vs Bad

```
link: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#solve-dont-punt
```

Good — 자기 설명적:

```python
# HTTP requests typically complete within 30 seconds
# Longer timeout accounts for slow connections
REQUEST_TIMEOUT = 30

# Three retries balances reliability vs speed
# Most intermittent failures resolve by the second retry
MAX_RETRIES = 3
```

Bad — 이유 불명:

```python
TIMEOUT = 47  # Why 47?
RETRIES = 5  # Why 5?
```

---

## 24. 파일 참조 깊이 — Good vs Bad

```
link: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#avoid-deeply-nested-references
```

Bad — 너무 깊음 (Claude가 부분 읽기할 수 있음):

```markdown
# SKILL.md → advanced.md → details.md → 실제 정보
```

Good — 1단계 깊이:

```markdown
# SKILL.md

**Basic usage**: [instructions in SKILL.md]
**Advanced features**: See [advanced.md](advanced.md)
**API reference**: See [reference.md](reference.md)
**Examples**: See [examples.md](examples.md)
```

---

## 25. 시각적 출력 생성 — Codebase Visualizer

```
link: https://code.claude.com/docs/en/skills#generate-visual-output
```

번들 스크립트로 인터랙티브 HTML 생성. Claude가 오케스트레이션 담당.

```
~/.claude/skills/codebase-visualizer/
├── SKILL.md
└── scripts/
    └── visualize.py
```

````yaml
---
name: codebase-visualizer
description: Generate an interactive collapsible tree visualization of your codebase. Use when exploring a new repo, understanding project structure, or identifying large files.
allowed-tools: Bash(python *)
---

# Codebase Visualizer

Generate an interactive HTML tree view that shows your project's file structure with collapsible directories.

## Usage

Run the visualization script from your project root:

```bash
python ~/.claude/skills/codebase-visualizer/scripts/visualize.py .
```

This creates `codebase-map.html` in the current directory and opens it in your default browser.

## What the visualization shows

- **Collapsible directories**: Click folders to expand/collapse
- **File sizes**: Displayed next to each file
- **Colors**: Different colors for different file types
- **Directory totals**: Shows aggregate size of each folder
````

---

## 26. API에서 Skills 사용 (Python)

```
link: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/quickstart
```

```python
import anthropic

client = anthropic.Anthropic()

response = client.beta.messages.create(
    model="claude-opus-4-6",
    max_tokens=4096,
    betas=["code-execution-2025-08-25", "skills-2025-10-02"],
    container={
        "skills": [
            {"type": "anthropic", "skill_id": "pptx", "version": "latest"}
        ]
    },
    messages=[
        {
            "role": "user",
            "content": "Create a presentation about renewable energy with 5 slides",
        }
    ],
    tools=[{"type": "code_execution_20250825", "name": "code_execution"}],
)
```

---

## 27. Agent SDK에서 Skills 사용

```
link: https://platform.claude.com/docs/en/agent-sdk/skills
```

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions

async def main():
    options = ClaudeAgentOptions(
        cwd="/path/to/project",
        setting_sources=["user", "project"],  # Skills 로드를 위해 필수
        allowed_tools=["Skill", "Read", "Write", "Bash"],
    )

    async for message in query(
        prompt="Help me process this PDF document", options=options
    ):
        print(message)

asyncio.run(main())
```

**주의**: `setting_sources`를 설정하지 않으면 Skills가 로드되지 않음 (가장 흔한 실수).

---

## 28. MCP 도구 참조 — 정규화된 이름 필수

```
link: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#mcp-tool-references
```

```markdown
Use the BigQuery:bigquery_schema tool to retrieve table schemas.
Use the GitHub:create_issue tool to create issues.
```

서버 접두사 없이 도구 이름만 쓰면 "tool not found" 에러 발생.

---

## 29. Evaluation 구조 예시

```
link: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#build-evaluations-first
```

```json
{
  "skills": ["pdf-processing"],
  "query": "Extract all text from this PDF file and save it to output.txt",
  "files": ["test-files/document.pdf"],
  "expected_behavior": [
    "Successfully reads the PDF file using an appropriate PDF processing library or command-line tool",
    "Extracts text content from all pages in the document without missing any pages",
    "Saves the extracted text to a file named output.txt in a clear, readable format"
  ]
}
```
