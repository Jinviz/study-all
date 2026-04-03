# Web Search & Web Fetch 핵심 포인트

## 개념 / 분류

- Web Search와 Web Fetch는 모두 **server tool**이다. API가 내부에서 실행하고 결과를 돌려준다. client tool처럼 `tool_result`를 보낼 필요 없음. 응답 내 `server_tool_use` 블록의 id는 `srvtoolu_` 접두사를 가진다
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools

- Web Search: Claude가 query를 생성하여 웹을 검색. 결과에서 자동 citation 포함. Claude가 한 턴 안에서 여러 번 반복 검색 가능
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool

- Web Fetch: 특정 URL의 전체 콘텐츠(HTML/PDF)를 가져옴. citation은 선택적. **conversation context에 등장한 URL만** fetch 가능 (보안상 Claude가 임의 URL 생성 불가)
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool

- Web Search + Web Fetch 결합 워크플로우: search로 관련 문서 발견 → fetch로 전문 가져오기 → citation 포함 분석. search 결과 URL이 context에 등장하므로 fetch 가능
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#combined-search-and-fetch

## Tool 버전 / Dynamic Filtering

- Web Search 기본 버전: `web_search_20250305`. Dynamic filtering 없음
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool

- Web Search 최신 버전: `web_search_20260209`. **Dynamic filtering** 지원 — Claude가 코드를 작성·실행하여 검색 결과를 context에 넣기 전에 필터링. 관련 정보만 남기고 나머지 폐기
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#dynamic-filtering-with-opus-46-and-sonnet-46

- Web Fetch 기본 버전: `web_fetch_20250910`. Dynamic filtering 없음
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool

- Web Fetch 최신 버전: `web_fetch_20260209`. **Dynamic filtering** 지원 — fetch한 콘텐츠를 코드로 필터링 후 context에 로드. 대형 문서에서 특정 섹션만 추출 시 유용
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#dynamic-filtering-with-opus-46-and-sonnet-46

- Dynamic filtering은 **code execution tool**이 함께 활성화되어야 동작. Opus 4.6 / Sonnet 4.6 모델에서만 지원
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#dynamic-filtering-with-opus-46-and-sonnet-46

- Dynamic filtering 효과적 용도: 기술 문서 검색, 문헌 리뷰·인용 검증, 기술 리서치, 응답 근거 확인(grounding)
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#dynamic-filtering-with-opus-46-and-sonnet-46

- `_20260209` 버전은 내부적으로 code execution을 쓰므로 **ZDR 비적격**. ZDR이 필요하면 `"allowed_callers": ["direct"]`를 설정하여 dynamic filtering 비활성화
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#zdr-and-allowed-callers

- 주의: 독립 `code_execution` tool과 `_20260209` 버전 web tool을 동시에 쓰면 두 실행 환경이 생겨 모델이 혼란. 하나만 쓰거나 같은 버전으로 통일
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#dynamic-filtering-with-code-execution

## Web Search — 파라미터

- `max_uses` (optional): 요청당 최대 검색 횟수 제한. 초과 시 `max_uses_exceeded` 에러
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#max-uses

- `allowed_domains` (optional): 이 도메인 결과만 포함. `blocked_domains`와 동시 사용 불가
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#domain-filtering

- `blocked_domains` (optional): 이 도메인 결과 제외
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#domain-filtering

- `user_location` (optional): 검색 결과 로컬라이즈. `type`(must be `approximate`), `city`, `region`, `country`, `timezone`(IANA ID) 필드
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#localization

## Web Fetch — 파라미터

- `max_uses` (optional): 요청당 최대 fetch 횟수. 기본값 없음(무제한). 초과 시 `max_uses_exceeded` 에러
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#max-uses

- `allowed_domains` / `blocked_domains` (optional): web search와 동일한 domain filtering 규칙
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#domain-filtering

- `max_content_tokens` (optional): context에 포함할 콘텐츠 최대 토큰 수. 초과 시 truncation. 근사값이라 소폭 차이 가능
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#content-limits

- `citations` (optional): `{"enabled": true}`로 설정 시 Claude가 fetch한 문서에서 구체적 구절을 인용. web search와 달리 **기본 비활성**
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#citations

## Domain Filtering 규칙 (공통)

- 도메인에 HTTP/HTTPS scheme을 포함하지 않는다 (`example.com` O, `https://example.com` X)
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#domain-filtering

- 서브도메인 자동 포함: `example.com`은 `docs.example.com`도 커버
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#domain-filtering

- 특정 서브도메인만 지정 가능: `docs.example.com`은 `api.example.com`을 포함하지 않음
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#domain-filtering

- 서브패스 지원: `example.com/blog`은 `example.com/blog/post-1`도 매칭
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#domain-filtering

- 와일드카드: 도메인당 `*` 1개만, 도메인 뒤 경로에서만 허용. `example.com/*` O, `*.example.com` X
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#domain-filtering

- `allowed_domains`와 `blocked_domains`를 같은 요청에 동시 사용 불가
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#domain-filtering

- 요청 수준 도메인 제한은 Console의 조직 수준 설정을 확장할 수 없고, 더 좁힐 수만 있다
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#domain-filtering

- 유니코드 호모그래프 공격 주의: `аmazon.com`(키릴 문자 а)과 `amazon.com`은 다른 도메인. ASCII 도메인 사용 권장
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#domain-filtering

## Web Fetch — URL Validation

- 보안상 Claude가 임의로 URL을 생성하여 fetch 불가. conversation context에 등장한 URL만 허용
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#url-validation

- 허용 URL 출처: user 메시지, client-side tool result, 이전 web search/web fetch 결과의 URL
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#url-validation

- 컨테이너 기반 server tool(Code Execution, Bash 등) 출력의 URL은 fetch 불가
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#url-validation

- JS로 동적 렌더링되는 웹사이트는 현재 지원 안 됨
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#how-web-fetch-works

- URL 최대 길이 250자. 초과 시 `url_too_long` 에러
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool

## 응답 구조

### Web Search 응답

- 검색 결과 필드: `url`, `title`, `page_age`(마지막 업데이트), `encrypted_content`(multi-turn 시 반드시 그대로 전달)
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#search-results

- Citation 필드: `type`(`web_search_result_location`), `url`, `title`, `encrypted_index`(multi-turn 전달 필수), `cited_text`(최대 150자). citation의 `cited_text`, `title`, `url`은 토큰에 안 잡힘
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#citations

- Citation은 web search에서 **항상 활성화**
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#citations

### Web Fetch 응답

- 결과 필드: `url`, `content`(document 블록), `retrieved_at`(타임스탬프)
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#fetch-results

- PDF는 `base64` 인코딩, `media_type: "application/pdf"`로 반환
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#fetch-results

- Citation(활성 시) 필드: `type`(`char_location`), `document_index`, `document_title`, `start_char_index`, `end_char_index`, `cited_text`
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#response

- Web Fetch는 결과를 캐싱. 항상 최신 버전이 아닐 수 있음
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#fetch-results

## 에러 코드

### Web Search 에러

- `too_many_requests`: rate limit 초과
- `invalid_input`: 잘못된 검색 쿼리 파라미터
- `max_uses_exceeded`: 최대 검색 횟수 초과
- `query_too_long`: 쿼리 최대 길이 초과
- `unavailable`: 내부 에러
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#errors

### Web Fetch 에러

- `invalid_input`: 잘못된 URL 형식
- `url_too_long`: URL 250자 초과
- `url_not_allowed`: domain filtering 또는 모델 제한에 의해 차단
- `url_not_accessible`: HTTP 에러로 콘텐츠 가져오기 실패
- `too_many_requests`: rate limit 초과
- `unsupported_content_type`: 지원하지 않는 콘텐츠 타입 (text, PDF만 지원)
- `max_uses_exceeded`: 최대 fetch 횟수 초과
- `unavailable`: 내부 에러
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#errors

### 에러 처리 방식

- 에러 발생 시에도 API는 HTTP 200을 반환. 에러는 응답 body 내 `web_search_tool_result_error` 또는 `web_fetch_tool_error`로 표현
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#errors

- 에러 발생한 web search는 과금되지 않음
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#usage-and-pricing

## pause_turn

- server tool 사용 시 API가 `pause_turn` stop reason을 반환할 수 있음 — 장시간 실행 중 턴이 일시 중지됨
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#the-server-side-loop-and-pause-turn

- 처리: 일시중지된 응답의 content를 그대로 `assistant` 메시지로 넣고, 같은 tools로 후속 요청을 보내면 Claude가 이어서 진행
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#the-server-side-loop-and-pause-turn

## 가격

- Web Search: **$10 / 1,000 searches** + 검색 결과 토큰 비용(input token으로 계산). 검색 1회 = 결과 수와 무관하게 1 use
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#usage-and-pricing

- Web Fetch: **추가 비용 없음**. fetch한 콘텐츠의 표준 토큰 비용만 부과
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#usage-and-pricing

- 토큰 참고치: 평균 웹페이지(10kB) ~2,500 토큰, 대형 문서 페이지(100kB) ~25,000 토큰, 논문 PDF(500kB) ~125,000 토큰
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#usage-and-pricing

- usage 객체에 `server_tool_use.web_search_requests` / `server_tool_use.web_fetch_requests`로 사용량 추적
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#usage-and-pricing

## 플랫폼 가용성

- Dynamic filtering(`_20260209`): Claude API + Microsoft Azure. Google Vertex AI에서는 기본 버전만 사용 가능
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#dynamic-filtering-with-opus-46-and-sonnet-46

- Web Fetch(dynamic filtering 유무 모두): Claude API + Microsoft Azure
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool#dynamic-filtering-with-opus-46-and-sonnet-46

- Batch API: web search, web fetch 모두 지원. 가격 동일
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#batch-requests

- Streaming: 정상 SSE 스트림에 `server_tool_use` / `web_search_tool_result` / `web_fetch_tool_result` 이벤트 포함. 검색/fetch 실행 중 일시정지 발생
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#streaming

- Prompt caching: tool 정의를 턴 간에 캐싱 가능
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool#prompt-caching

## Claude Code에서의 사용

- Claude Code에서 WebSearch/WebFetch는 built-in tool로 제공. 최신 API 문서, 기술 아티클, 개발 도구 정보 접근에 특히 유용
  - 링크: https://www.anthropic.com/news/web-search-api

- 권한 설정: `settings.json`의 `permissions.deny`에 `"WebFetch"` 추가로 차단 가능. `WebFetch(domain:example.com)` 형태로 도메인별 세밀한 제어 가능
  - 링크: https://code.claude.com/docs/en/settings

- 네트워크 샌드박스: `network.allowManagedDomainsOnly: true`(managed settings)이면 `allowedDomains`와 `WebFetch(domain:...)` allow 규칙의 도메인만 허용
  - 링크: https://code.claude.com/docs/en/settings

- Claude Code에서 WebSearch는 사용자가 최신 정보가 필요할 때 Claude가 자동 판단하여 사용. progressive search로 여러 번 반복 검색하며 리서치 가능
  - 링크: https://www.anthropic.com/news/web-search-api

## Advanced Tool Use와의 관계

- Tool Search Tool: web search/fetch를 포함한 대규모 tool 라이브러리에서 토큰 85% 절감. 50+ tool 시 ~55K 토큰 → ~500 토큰으로 축소
  - 링크: https://www.anthropic.com/engineering/advanced-tool-use

- Programmatic Tool Calling: web search/fetch 결과를 Python 코드로 후처리. 중간 결과가 context를 오염시키지 않음. 복잡한 리서치 태스크에서 토큰 37% 절감
  - 링크: https://www.anthropic.com/engineering/advanced-tool-use

- Tool Use Examples: web search/fetch의 복잡한 파라미터 사용법을 예시로 제공. 정확도 72% → 90% 개선
  - 링크: https://www.anthropic.com/engineering/advanced-tool-use

## 보안 주의

- Web Fetch + 비신뢰 입력 + 민감 데이터 환경 = **데이터 유출 리스크**. 신뢰 환경에서만 사용하거나 비민감 데이터만 처리
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool

- 유출 리스크 완화: web fetch 비활성화, `max_uses` 제한, `allowed_domains`로 안전한 도메인만 허용
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-fetch-tool

- Web Fetch 자체는 ZDR 적격이지만, 웹사이트 운영자가 URL 파라미터를 보유할 수 있음
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/server-tools#zdr-and-allowed-callers

## 타임라인

- 2025-03-20: Claude.ai 웹 검색 글로벌 출시 (유료 플랜, 미국)
  - 링크: https://www.anthropic.com/news/web-search

- 2025-05-07: API 웹 검색 도구 출시 ($10/1K searches)
  - 링크: https://www.anthropic.com/news/web-search-api

- 2025-05-27: 웹 검색 전 플랜·전 세계 확대
  - 링크: https://www.anthropic.com/news/web-search

- 2025-09-10: Web Fetch tool 추가
  - 링크: https://www.anthropic.com/news/web-search-api

- 2025-11-24: Advanced Tool Use (Tool Search, PTC, Examples) beta
  - 링크: https://www.anthropic.com/engineering/advanced-tool-use

- 2026-02-09: Dynamic filtering 버전(`_20260209`) 출시. Opus 4.6 / Sonnet 4.6 지원
  - 링크: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search-tool
