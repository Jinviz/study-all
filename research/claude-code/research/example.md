# Web Search & Web Fetch 예제 모음

> 공식 문서에서 발췌한 API 호출, 응답 구조, Claude Code 설정, 결합 패턴 예제

---

## 1. Web Search — 기본 사용 (Python)

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#how-to-use-web-search
```

기본 버전(`web_search_20250305`)으로 최대 5회 검색 제한.

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "What's the weather in NYC?"}],
    tools=[{"type": "web_search_20250305", "name": "web_search", "max_uses": 5}],
)
print(response)
```

---

## 2. Web Search — Dynamic Filtering (Python)

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#dynamic-filtering-with-opus-46-and-sonnet-46
```

`web_search_20260209` 버전. Claude가 코드를 작성·실행하여 검색 결과를 필터링한 뒤 context에 로드. code execution tool이 자동 활성화됨.

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=4096,
    messages=[
        {
            "role": "user",
            "content": "Search for the current prices of AAPL and GOOGL, then calculate which has a better P/E ratio.",
        }
    ],
    tools=[{"type": "web_search_20260209", "name": "web_search"}],
)
print(response)
```

---

## 3. Web Search — Tool 정의 (전체 파라미터)

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#tool-definition
```

```json
{
  "type": "web_search_20250305",
  "name": "web_search",
  "max_uses": 5,
  "allowed_domains": ["example.com", "trusteddomain.org"],
  "blocked_domains": ["untrustedsource.com"],
  "user_location": {
    "type": "approximate",
    "city": "San Francisco",
    "region": "California",
    "country": "US",
    "timezone": "America/Los_Angeles"
  }
}
```

주의: `allowed_domains`와 `blocked_domains`는 동시 사용 불가.

---

## 4. Web Search — 응답 구조

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#response
```

4단계: (1) Claude의 검색 결정 → (2) 검색 쿼리 → (3) 검색 결과 → (4) citation 포함 응답.

```json
{
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "I'll search for when Claude Shannon was born."
    },
    {
      "type": "server_tool_use",
      "id": "srvtoolu_01WYG3ziw53XMcoyKL4XcZmE",
      "name": "web_search",
      "input": {
        "query": "claude shannon birth date"
      }
    },
    {
      "type": "web_search_tool_result",
      "tool_use_id": "srvtoolu_01WYG3ziw53XMcoyKL4XcZmE",
      "content": [
        {
          "type": "web_search_result",
          "url": "https://en.wikipedia.org/wiki/Claude_Shannon",
          "title": "Claude Shannon - Wikipedia",
          "encrypted_content": "EqgfCioIARgB...",
          "page_age": "April 30, 2025"
        }
      ]
    },
    {
      "text": "Claude Shannon was born on April 30, 1916, in Petoskey, Michigan",
      "type": "text",
      "citations": [
        {
          "type": "web_search_result_location",
          "url": "https://en.wikipedia.org/wiki/Claude_Shannon",
          "title": "Claude Shannon - Wikipedia",
          "encrypted_index": "Eo8BCioIAhgB...",
          "cited_text": "Claude Elwood Shannon (April 30, 1916 – February 24, 2001)..."
        }
      ]
    }
  ],
  "usage": {
    "input_tokens": 6039,
    "output_tokens": 931,
    "server_tool_use": {
      "web_search_requests": 1
    }
  },
  "stop_reason": "end_turn"
}
```

---

## 5. Web Search — 에러 응답

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#errors
```

API는 에러 시에도 HTTP 200을 반환. 에러는 body 내에 표현됨.

```json
{
  "type": "web_search_tool_result",
  "tool_use_id": "servertoolu_a93jad",
  "content": {
    "type": "web_search_tool_result_error",
    "error_code": "max_uses_exceeded"
  }
}
```

가능한 error_code: `too_many_requests`, `invalid_input`, `max_uses_exceeded`, `query_too_long`, `unavailable`.

---

## 6. Web Fetch — 기본 사용 (Python)

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#how-to-use-web-fetch
```

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": "Please analyze the content at https://example.com/article",
        }
    ],
    tools=[{"type": "web_fetch_20250910", "name": "web_fetch", "max_uses": 5}],
)
print(response)
```

---

## 7. Web Fetch — Dynamic Filtering (Python)

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#dynamic-filtering-with-opus-46-and-sonnet-46
```

`web_fetch_20260209` 버전. 대형 문서에서 특정 섹션만 코드로 필터링하여 토큰 절약.

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=4096,
    messages=[
        {
            "role": "user",
            "content": "Fetch the content at https://example.com/research-paper and extract the key findings.",
        }
    ],
    tools=[{"type": "web_fetch_20260209", "name": "web_fetch"}],
)
print(response)
```

---

## 8. Web Fetch — Tool 정의 (전체 파라미터)

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#tool-definition
```

```json
{
  "type": "web_fetch_20250910",
  "name": "web_fetch",
  "max_uses": 10,
  "allowed_domains": ["example.com", "docs.example.com"],
  "blocked_domains": ["private.example.com"],
  "citations": {
    "enabled": true
  },
  "max_content_tokens": 100000
}
```

---

## 9. Web Fetch — 응답 구조 (HTML)

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#response
```

```json
{
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "I'll fetch the content from the article to analyze it."
    },
    {
      "type": "server_tool_use",
      "id": "srvtoolu_01234567890abcdef",
      "name": "web_fetch",
      "input": {
        "url": "https://example.com/article"
      }
    },
    {
      "type": "web_fetch_tool_result",
      "tool_use_id": "srvtoolu_01234567890abcdef",
      "content": {
        "type": "web_fetch_result",
        "url": "https://example.com/article",
        "content": {
          "type": "document",
          "source": {
            "type": "text",
            "media_type": "text/plain",
            "data": "Full text content of the article..."
          },
          "title": "Article Title",
          "citations": { "enabled": true }
        },
        "retrieved_at": "2025-08-25T10:30:00Z"
      }
    },
    {
      "text": "the main argument presented is that artificial intelligence will transform healthcare",
      "type": "text",
      "citations": [
        {
          "type": "char_location",
          "document_index": 0,
          "document_title": "Article Title",
          "start_char_index": 1234,
          "end_char_index": 1456,
          "cited_text": "Artificial intelligence is poised to revolutionize healthcare delivery..."
        }
      ]
    }
  ],
  "usage": {
    "input_tokens": 25039,
    "output_tokens": 931,
    "server_tool_use": {
      "web_fetch_requests": 1
    }
  }
}
```

---

## 10. Web Fetch — PDF 응답

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#fetch-results
```

PDF는 base64 인코딩으로 반환.

```json
{
  "type": "web_fetch_tool_result",
  "tool_use_id": "srvtoolu_02",
  "content": {
    "type": "web_fetch_result",
    "url": "https://example.com/paper.pdf",
    "content": {
      "type": "document",
      "source": {
        "type": "base64",
        "media_type": "application/pdf",
        "data": "JVBERi0xLjQKJcOkw7zDtsOfCjIgMCBvYmo..."
      },
      "citations": { "enabled": true }
    },
    "retrieved_at": "2025-08-25T10:30:02Z"
  }
}
```

---

## 11. Web Fetch — 에러 응답

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#errors
```

```json
{
  "type": "web_fetch_tool_result",
  "tool_use_id": "srvtoolu_a93jad",
  "content": {
    "type": "web_fetch_tool_error",
    "error_code": "url_not_accessible"
  }
}
```

가능한 error_code: `invalid_input`, `url_too_long`, `url_not_allowed`, `url_not_accessible`, `too_many_requests`, `unsupported_content_type`, `max_uses_exceeded`, `unavailable`.

---

## 12. Web Search + Web Fetch 결합 (Python)

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#combined-search-and-fetch
```

search로 문서 발견 → fetch로 전문 가져오기 → citation 포함 분석. search 결과 URL이 context에 등장하므로 fetch 가능.

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=4096,
    messages=[
        {
            "role": "user",
            "content": "Find recent articles about quantum computing and analyze the most relevant one in detail",
        }
    ],
    tools=[
        {"type": "web_search_20250305", "name": "web_search", "max_uses": 3},
        {
            "type": "web_fetch_20250910",
            "name": "web_fetch",
            "max_uses": 5,
            "citations": {"enabled": True},
        },
    ],
)
```

Claude 워크플로우: (1) web search로 관련 기사 찾기 → (2) 가장 유망한 결과 선택 → (3) web fetch로 전문 가져오기 → (4) citation 포함 상세 분석 제공.

---

## 13. pause_turn 처리 (Python)

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#the-server-side-loop-and-pause-turn
```

장시간 검색 시 `pause_turn` stop reason 반환. 응답을 그대로 assistant 메시지로 넣고 후속 요청.

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": "Search for comprehensive information about quantum computing breakthroughs in 2025",
        }
    ],
    tools=[{"type": "web_search_20250305", "name": "web_search", "max_uses": 10}],
)

if response.stop_reason == "pause_turn":
    messages = [
        {
            "role": "user",
            "content": "Search for comprehensive information about quantum computing breakthroughs in 2025",
        },
        {"role": "assistant", "content": response.content},
    ]

    continuation = client.messages.create(
        model="claude-opus-4-6",
        max_tokens=1024,
        messages=messages,
        tools=[{"type": "web_search_20250305", "name": "web_search", "max_uses": 10}],
    )
    print(continuation)
else:
    print(response)
```

---

## 14. ZDR 모드 + Dynamic Filtering 비활성화

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#zdr-and-allowed-callers
```

`_20260209` 버전은 내부적으로 code execution을 쓰므로 ZDR 비적격. `allowed_callers: ["direct"]`로 dynamic filtering을 끄면 ZDR 적격.

```json
{
  "type": "web_search_20260209",
  "name": "web_search",
  "allowed_callers": ["direct"]
}
```

---

## 15. Streaming — SSE 이벤트 흐름 (Web Search)

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#streaming
```

```sse
event: message_start
data: {"type": "message_start", "message": {"id": "msg_abc123", "type": "message"}}

event: content_block_start
data: {"type": "content_block_start", "index": 0, "content_block": {"type": "text", "text": ""}}

// Claude의 검색 결정

event: content_block_start
data: {"type": "content_block_start", "index": 1, "content_block": {"type": "server_tool_use", "id": "srvtoolu_xyz789", "name": "web_search"}}

// 검색 쿼리 스트리밍
event: content_block_delta
data: {"type": "content_block_delta", "index": 1, "delta": {"type": "input_json_delta", "partial_json": "{\"query\":\"latest quantum computing breakthroughs 2025\"}"}}

// 검색 실행 중 일시정지

// 검색 결과 스트리밍
event: content_block_start
data: {"type": "content_block_start", "index": 2, "content_block": {"type": "web_search_tool_result", "tool_use_id": "srvtoolu_xyz789", "content": [{"type": "web_search_result", "title": "Quantum Computing Breakthroughs in 2025", "url": "https://example.com"}]}}

// Claude의 citation 포함 응답
```

---

## 16. Usage 객체 — Web Search

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#usage-and-pricing
```

```json
{
  "usage": {
    "input_tokens": 105,
    "output_tokens": 6039,
    "cache_read_input_tokens": 7123,
    "cache_creation_input_tokens": 7345,
    "server_tool_use": {
      "web_search_requests": 1
    }
  }
}
```

---

## 17. Usage 객체 — Web Fetch

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#usage-and-pricing
```

```json
{
  "usage": {
    "input_tokens": 25039,
    "output_tokens": 931,
    "cache_read_input_tokens": 0,
    "cache_creation_input_tokens": 0,
    "server_tool_use": {
      "web_fetch_requests": 1
    }
  }
}
```

---

## 18. Claude Code — WebFetch 차단 (settings.json)

```
link: https://code.claude.com/docs/en/settings
```

`permissions.deny`에 `"WebFetch"` 추가로 모든 web fetch 차단.

```json
{
  "permissions": {
    "deny": [
      "WebFetch",
      "Bash(curl *)",
      "Read(./.env)"
    ]
  }
}
```

---

## 19. Claude Code — WebFetch 도메인별 허용 (settings.json)

```
link: https://code.claude.com/docs/en/settings
```

`WebFetch(domain:example.com)` 형태로 특정 도메인만 허용.

```json
{
  "permissions": {
    "allow": [
      "WebFetch(domain:docs.anthropic.com)",
      "WebFetch(domain:github.com)"
    ],
    "deny": [
      "WebFetch"
    ]
  }
}
```

deny가 먼저 평가되지만 allow에 매칭되면 허용. 규칙은 순서대로 평가: deny → ask → allow.

---

## 20. Claude Code — 네트워크 도메인 제한 (Managed Settings)

```
link: https://code.claude.com/docs/en/settings
```

`network.allowManagedDomainsOnly: true`이면 managed settings의 `allowedDomains`와 `WebFetch(domain:...)` allow 규칙만 적용. 사용자/프로젝트 설정은 무시.

```json
{
  "sandbox": {
    "network": {
      "allowedDomains": ["github.com", "*.npmjs.org"],
      "allowManagedDomainsOnly": true
    }
  }
}
```

---

## 21. TypeScript SDK — Web Search

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#how-to-use-web-search
```

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const response = await client.messages.create({
  model: "claude-opus-4-6",
  max_tokens: 1024,
  messages: [
    {
      role: "user",
      content: "What's the weather in NYC?"
    }
  ],
  tools: [
    {
      type: "web_search_20250305",
      name: "web_search",
      max_uses: 5
    }
  ]
});

console.log(response);
```

---

## 22. Go SDK — Web Search with Dynamic Filtering

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#dynamic-filtering-with-opus-46-and-sonnet-46
```

```go
client := anthropic.NewClient()

response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
    Model:     anthropic.ModelClaudeOpus4_6,
    MaxTokens: 4096,
    Messages: []anthropic.MessageParam{
        anthropic.NewUserMessage(anthropic.NewTextBlock("Search for the current prices of AAPL and GOOGL")),
    },
    Tools: []anthropic.ToolUnionParam{
        {OfWebSearchTool20260209: &anthropic.WebSearchTool20260209Param{}},
    },
})
```

---

## 23. Shell (curl) — Web Search 기본

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#how-to-use-web-search
```

```bash
curl https://api.anthropic.com/v1/messages \
    --header "x-api-key: $ANTHROPIC_API_KEY" \
    --header "anthropic-version: 2023-06-01" \
    --header "content-type: application/json" \
    --data '{
        "model": "claude-opus-4-6",
        "max_tokens": 1024,
        "messages": [
            {
                "role": "user",
                "content": "What is the weather in NYC?"
            }
        ],
        "tools": [{
            "type": "web_search_20250305",
            "name": "web_search",
            "max_uses": 5
        }]
    }'
```

---

## 24. Shell (curl) — Web Fetch with Dynamic Filtering

```
link: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#dynamic-filtering-with-opus-46-and-sonnet-46
```

```bash
curl https://api.anthropic.com/v1/messages \
    --header "x-api-key: $ANTHROPIC_API_KEY" \
    --header "anthropic-version: 2023-06-01" \
    --header "content-type: application/json" \
    --data '{
        "model": "claude-opus-4-6",
        "max_tokens": 4096,
        "messages": [
            {
                "role": "user",
                "content": "Fetch the content at https://example.com/research-paper and extract the key findings."
            }
        ],
        "tools": [{
            "type": "web_fetch_20260209",
            "name": "web_fetch"
        }]
    }'
```
