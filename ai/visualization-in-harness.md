# 하네스에서의 시각화와 검증

## Source

- 작성일: 2026-03-21
- 관련: harness-engineering.md, demystifying-evals-for-ai-agents.md, harness-case-joseph0926.md
- 참고: OpenAI/Anthropic 2026 공식 블로그, Playwright/Mermaid/Kroki 공식 문서

## 한줄 요약

AI 에이전트가 코드를 수정하면 구조를 시각화하고 변경 이유를 설명하게 하되, 인간은 그 설명이 아니라 근거(테스트, trace, eval)로 검증해야 한다. 시각화 도구는 환경(데스크톱/CLI/서버/웹)에 따라 선택한다.

---

## 1. 왜 시각화가 필요한가

### 2026년의 병목

에이전트 개발에서 병목은 "코드를 얼마나 빨리 짜느냐"가 아니라, 인간이 그 결과를 **얼마나 빨리 이해하고 안전하게 승인하느냐**이다.

PR 하나가 수백 줄만 넘어가도 인간은 금방 막히고, 마이크로서비스, 비동기 이벤트, MCP, 스킬, 서브에이전트가 섞이면 텍스트 출력만으로는 전체 그림이 머릿속에 잘 안 들어온다.

### 2026년 공식 글이 가리키는 방향

| 출처 | 날짜 | 핵심 |
|------|------|------|
| OpenAI, Unrolling the Codex agent loop | 2026-01-23 | 좋은 결과는 좋은 지시 구조에서 시작 |
| OpenAI, Unlocking the Codex harness | 2026-02-04 | 관찰 가능하고 재사용 가능한 실행 루프 |
| OpenAI, Equipping Responses API | 2026-03-11 | 반복 가능하고 안전한 agent workflow |
| Anthropic, Demystifying evals | 2026-01-09 | 자동 eval + 운영 모니터링 + 인간 리뷰 |
| Anthropic, Code Review | 2026-03-09 | agent team이 PR을 병렬 리뷰하지만 최종 승인은 인간 |
| Anthropic, Claude builds visuals | 2026-03-12 | 시각화는 제품 안의 이해 보조 수단 |
| Anthropic, Improving skill-creator | 2026-03-03 | eval, benchmark, A/B 비교로 검증 |

**한 줄 정리**: AI는 산출물을 만들고, 인간은 그 근거를 확인한다.

---

## 2. 시각화 도구 전체 비교

### 방법별 비교표

| 방법 | Node 필요 | 브라우저 필요 | 서버 필요 | 출력 | 회사 환경 | 비고 |
|------|----------|-------------|----------|------|---------|------|
| **mermaid-cli** (`mmdc`) | O | X (headless) | X | SVG/PNG/PDF | ◎ | 가장 단순. `npx mmdc -i d.mmd -o d.svg` |
| **Python mmdc** | X | X | X | SVG | ◎ | `pip install mermaid-cli`. Node/브라우저 완전 불필요 |
| **Kroki** (self-hosted) | X | X | O (Docker) | SVG/PNG | ◎ | 사내 Docker에 올리면 HTTP API로 호출 |
| **Kroki** (public) | X | X | X | SVG/PNG | △ | 외부 API. 보안 정책에 따라 차단 가능 |
| **Playwright MCP** | O | headless | X | Screenshot/DOM | ◎ | `claude mcp add playwright`. HTML 렌더링+캡처 |
| **Playwright CLI** (신규) | O | headless | X | Screenshot | ◎ | MS 최신 권장. MCP보다 토큰 효율적 |
| **Puppeteer MCP** | O | headless | X | Screenshot | ○ | 공식 MCP deprecated → 커뮤니티 대체 |
| **claude-mermaid MCP** | O | O (live reload) | X | 브라우저 렌더링 | ○ | 브라우저 열림. 회사에서 제한 가능 |
| **터미널 이미지 프로토콜** | X | X | X | 터미널 내 이미지 | ○ | iTerm2/Kitty/Sixel. 터미널에 의존 |
| **Claude Desktop 내장** | X | X | X | 인터랙티브 | ◎ | 데스크톱 앱 설치 필요 |
| **claude.ai 내장** | X | O | X | 인터랙티브 | ◎ | 웹 브라우저만 있으면 됨 |

### 도구 상세

#### mermaid-cli (공식)

```bash
# 설치
npm install -g @mermaid-js/mermaid-cli

# 사용
npx mmdc -i diagram.mmd -o diagram.svg
npx mmdc -i diagram.mmd -o diagram.png -w 1200
```

- 내부적으로 headless Chromium 사용하지만 브라우저 UI는 열리지 않음
- SVG, PNG, PDF 출력 지원
- CI/CD 파이프라인에서 사용 가능

#### Python mmdc

```bash
# 설치
pip install mermaid-cli

# 사용
mmdc -i diagram.mmd -o diagram.svg
```

- PhantomJS 기반. Node.js, npm, 브라우저 모두 불필요
- Python만 있으면 동작
- 가장 제약이 적은 환경에서도 사용 가능

#### Kroki (Diagram as a Service)

```bash
# self-hosted (Docker)
docker run -d -p 8000:8000 yuzutech/kroki

# HTTP API 호출
curl -X POST http://localhost:8000/mermaid/svg \
  -H 'Content-Type: text/plain' \
  -d 'graph LR; A-->B; B-->C;' \
  > diagram.svg
```

- Mermaid, PlantUML, GraphViz, D2, DBML 등 20+ 다이어그램 언어 지원
- 사내 Docker에 올리면 완전 오프라인
- HTTP API이므로 어떤 언어/환경에서든 호출 가능

#### Playwright MCP

```bash
# Claude Code에 설치
claude mcp add playwright npx @playwright/mcp@latest
```

- 34개 도구: browser_navigate, browser_click, browser_take_screenshot 등
- 접근성 트리 기반 상호작용 (스크린샷보다 토큰 효율적)
- headless 모드로 브라우저 UI 없이 동작
- HTML 파일 → 렌더링 → 스크린샷 캡처 가능

**Playwright가 다이어그램 도구를 넘어서는 이유:**

```
1. HTML/React 컴포넌트 → 렌더링 → 스크린샷
2. 실행 중인 dev 서버 → 페이지 캡처
3. 비주얼 리그레션 → 이전 vs 현재 비교
4. DOM 접근 → 접근성 트리 기반 검증
```

단순 다이어그램 생성이 아니라 **실제 앱 화면을 캡처하고 검증**까지 가능.

#### 터미널 이미지 프로토콜

| 프로토콜 | 지원 터미널 | 특징 |
|---------|-----------|------|
| iTerm2 Inline Images | iTerm2, WezTerm | `imgcat diagram.svg`로 터미널에 직접 표시 |
| Kitty Graphics Protocol | Kitty, 일부 호환 터미널 | 고해상도, 애니메이션 지원 |
| Sixel | xterm, mlterm, foot | 가장 오래된 프로토콜, 넓은 호환성 |

SSH 환경에서도 터미널이 지원하면 이미지를 터미널 안에서 볼 수 있음.

---

## 3. 환경별 추천 조합

### 환경 A: 데스크톱 앱 설치 가능

```
→ Claude Desktop 내장 Preview + 자동 검증
→ 추가 도구 불필요
→ diff view, 인터랙티브 차트, 라이브 프리뷰 모두 내장
```

### 환경 B: CLI + Node (일반적인 회사 환경)

```
→ Playwright MCP (HTML 렌더링 + 스크린샷 + E2E 검증)
  claude mcp add playwright npx @playwright/mcp@latest

→ mermaid-cli (아키텍처 다이어그램)
  npx mmdc -i diagram.mmd -o diagram.svg

→ 둘 다 headless, 브라우저 UI 불필요
→ 테스트(Playwright E2E)와 시각화를 하나의 도구로 통합 가능
```

### 환경 C: Node 불가, Python만

```
→ Python mmdc
  pip install mermaid-cli

→ Kroki self-hosted (Docker API)
  curl -X POST http://kroki.internal/mermaid/svg -d '...' > diagram.svg

→ 완전 오프라인 가능
```

### 환경 D: 웹 브라우저만 (claude.ai)

```
→ claude.ai 내장 차트/다이어그램
→ 추가 도구 불필요
→ 대화 안에서 인터랙티브 시각화 생성
```

### 환경 E: 완전 격리 (SSH + 최소 터미널)

```
→ Kroki self-hosted (curl로 SVG 요청)
→ 터미널 이미지 프로토콜 (iTerm2 imgcat / Kitty icat)
→ 또는 SVG를 scp로 로컬로 가져와서 확인
```

---

## 4. 하네스에 통합하는 패턴

### 원칙: 스킬에 도구를 하드코딩하지 않는다

환경마다 사용 가능한 도구가 다르므로, `/harness` 스킬에 특정 도구를 하드코딩하면
환경이 바뀔 때마다 스킬을 수정해야 한다.

대신 **프로젝트 `.harness/README.md`에서 시각화 정책을 선언**하고,
스킬은 그 정책을 읽어서 적용한다.

### 시각화 정책 선언 (`.harness/README.md`)

```markdown
## 시각화 정책

아키텍처 변경이 포함된 작업의 VERIFY 게이트에서 시각화를 생성한다.

tool: mermaid-cli
output: svg
path: .harness/<토픽>/diagrams/
```

| 필드 | 값 | 설명 |
|------|---|------|
| `tool` | `mermaid-cli`, `playwright-mcp`, `kroki`, `python-mmdc`, `none` | 환경에 맞는 도구 |
| `output` | `svg`, `png`, `screenshot`, `inline` | 출력 형식 |
| `path` | 다이어그램 저장 경로 | 토픽별 관리 |

### 스킬에서의 적용 위치

```
GATE 6: VERIFY
  1. 검증 명령 실행 (기존)
  2. Acceptance Criteria 확인 (기존)
  3. .harness/README.md의 시각화 정책 확인
     - tool != none이면:
       a. 변경된 구조를 Mermaid 코드로 생성
       b. 지정된 도구로 렌더링
       c. 지정된 경로에 저장
     - tool == none이면: 생략

GATE 7: EXIT
  1~4. 기존 절차
  5. 생성된 다이어그램 경로를 log.md에 기록 (있으면)
```

### Playwright 이중 활용

이미 테스트 전략에 Playwright E2E가 포함된 프로젝트에서는
**테스트 도구와 시각화 도구를 통합**할 수 있다:

```
Playwright
├── E2E 테스트 (VERIFY 게이트)
│   └── 사용자 흐름 검증, 접근성 확인
└── 시각화 (VERIFY 게이트)
    └── 페이지 스크린샷, 비주얼 리그레션
```

하나의 도구로 "검증"과 "시각화"를 모두 처리.

---

## 5. 3계층 스택 정리

### 시각화 레이어 (AI가 구조를 보여준다)

| 도구 | 용도 | 환경 |
|------|------|------|
| Mermaid + mermaid-cli | 아키텍처, 시퀀스, 흐름도 | B, C |
| Playwright MCP | 실제 앱 화면 캡처 | B |
| Kroki | 다중 다이어그램 언어 API | C, E |
| Claude 내장 시각화 | 인터랙티브 차트/다이어그램 | A, D |

### 설명 레이어 (AI가 왜 바꿨는지 말한다)

| 도구 | 용도 |
|------|------|
| Claude Code Output Styles (Explanatory) | 구현 이유와 코드베이스 패턴 설명 |
| Skills / AGENTS.md + docs/ | 반복 설명을 재사용 가능한 지식으로 고정 |
| Subagents (설명 전용) | 아키텍처 요약, 리뷰 전용 에이전트 분리 |
| 태스크 문서 (.harness/<토픽>/tasks/) | 변경 사유와 scope를 사전에 기록 |

### 검증 레이어 (인간이 근거를 확인한다)

| 도구 | 용도 |
|------|------|
| verify.sh + CI | 자동 검증 (lint, typecheck, test, build) |
| Playwright E2E | 사용자 흐름 + 비주얼 리그레션 |
| eval + benchmark | 스킬/에이전트 품질 정량 평가 |
| Code Review (인간) | 최종 승인은 근거 기반 |
| Acceptance Criteria | 태스크 문서에 사전 정의된 검증 기준 |

---

## 6. 운영 규칙

1. 에이전트에게 코드 수정만 시키지 말고, **Mermaid 다이어그램 + 변경 이유 요약 + 리스크 표**를 함께 요구한다.
2. 반복되는 설명은 임시 채팅이 아니라 **Skill이나 docs/** 구조로 남긴다.
3. PR에는 **trace, test 결과, eval 결과, 다이어그램** 중 최소 하나의 근거를 붙인다.
4. 인간 리뷰어는 "설명이 그럴듯한가"가 아니라 **"근거가 충분한가"**를 본다.
5. 예쁜 시각화는 정답이 아니라 **가설**로 취급한다. 정답은 테스트, trace, 런타임 증거가 확인한다.

---

## Sources

### OpenAI
- [Harness engineering](https://openai.com/index/harness-engineering/)
- [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/)
- [Unlocking the Codex harness](https://openai.com/index/unlocking-the-codex-harness/)
- [Equipping the Responses API](https://openai.com/index/equip-responses-api-computer-environment/)

### Anthropic / Claude
- [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- [Bringing Code Review to Claude Code](https://claude.com/blog/code-review)
- [Claude builds visuals](https://claude.com/blog/claude-builds-visuals)
- [Improving skill-creator](https://claude.com/blog/improving-skill-creator-test-measure-and-refine-agent-skills)
- [Claude Code Output Styles](https://code.claude.com/docs/en/output-styles)

### 도구
- [Mermaid CLI](https://github.com/mermaid-js/mermaid-cli)
- [Python mmdc](https://github.com/mohammadraziei/mmdc)
- [Kroki](https://kroki.io/) / [GitHub](https://github.com/yuzutech/kroki)
- [Playwright MCP](https://github.com/microsoft/playwright-mcp)
- [claude-mermaid MCP](https://github.com/veelenga/claude-mermaid)
- [iTerm2 Image Protocol](https://iterm2.com/documentation-images.html)
