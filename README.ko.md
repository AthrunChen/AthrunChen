<p align="center">
  <a href="./README.md">English</a> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <strong>한국어</strong>
</p>

# 안녕하세요, AthrunChen 입니다 👋

최신 코딩 에이전트(**Claude Code**, **Codex CLI**, **Cline**, **Cursor**, **OpenCode**, **DeepChat**, **LibreChat**)와 멀티모달 크리에이티브 워크플로를 위한 **무의존성 오픈소스 개발 도구, 에코시스템 플러그인(ComfyUI / n8n / Dify / Hermes Agent / SillyTavern / MCP), 실시간 AI API 핸드북**을 만들고 있습니다.

아래의 모든 프로젝트는 **MIT / Apache-2.0 라이선스**로 공개되어 있으며, npm 로그인 없이 `npx -y github:AthrunChen/<repo>`, `git clone`, 또는 `github.io` 웹 미러를 통해 바로 실행할 수 있습니다. OpenAI / Anthropic 호환 게이트웨이를 지원하며 [Ainestra Cloud](https://ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ko)([API 문서](https://docs.ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ko) · [7일 실시간 상태](https://ainestracloud.com/status/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ko))에 사전 구성되어 있습니다.

---

## 플래그십 라이브 핸드북 (`github.io` 미러)

| 저장소 및 라이브 사이트 | 핵심 주제 | 주요 특징 |
| --- | --- | --- |
| **[ai-api-pricing-and-coding-agent-handbook](https://github.com/AthrunChen/ai-api-pricing-and-coding-agent-handbook)** ([라이브 벤치마크](https://athrunchen.github.io/ai-api-pricing-and-coding-agent-handbook/benchmarks/)) | AI API 실시간 가격 비교 & 코딩 에이전트 트러블슈팅 | 공개 토큰/캐시 단가 자동 동기화, 월간 비용 계산기, Claude Code / Codex / Cline / DeepChat / MCP 실전 가이드 |
| **[multimodal-ai-workflow-playbook](https://github.com/AthrunChen/multimodal-ai-workflow-playbook)** ([라이브 벤치마크](https://athrunchen.github.io/multimodal-ai-workflow-playbook/benchmarks/)) | 이미지 · 비동기 비디오 · 음악 · 3D 파이프라인 | 사전 비용 견적(`/v1/videos/estimate`), 지수 백오프 비동기 폴링, 화면비 치트시트 및 ComfyUI / MCP 통합 |
| **[mcp-and-agent-gateway-field-guide](https://github.com/AthrunChen/mcp-and-agent-gateway-field-guide)** ([라이브 벤치마크](https://athrunchen.github.io/mcp-and-agent-gateway-field-guide/benchmarks/)) | MCP 토큰 예산 & 멀티 에이전트 라우팅 | MCP 도구 스키마 토큰 폭증 방지 CI 가드레일, LangGraph / Pydantic AI / OpenAI Agents / Vercel AI SDK 페일오버 레시피 |

---

## 에코시스템 플러그인 및 워크플로 템플릿 팩

| 저장소 | 에코시스템 | 포함 내용 |
| --- | :---: | --- |
| **[comfyui-ainestra-nodes](https://github.com/AthrunChen/comfyui-ainestra-nodes)** | **ComfyUI** | **[공식 ComfyUI-Manager 등재 완료](https://github.com/Comfy-Org/ComfyUI-Manager/pull/3804)** (`v1.1.1`, HTTPS 보안 강화): 추가 패키지 없는 커스텀 노드 7종(LLM 429 페일오버·이미지·비디오·음악·3D·카탈로그) + 워크플로 JSON 5종 |
| **[n8n-nodes-ainestra](https://github.com/AthrunChen/n8n-nodes-ainestra)** | **n8n** | **[Awesome n8n Templates(`27.0K★`, `#486`) 등재 완료](https://github.com/enescingoz/awesome-n8n-templates/pull/486)** (`v1.1.0`): 10개 노드 기능(429/5xx 페일오버·이미지·비디오·음악·3D) + 원클릭 가져오기 워크플로 JSON 7종 |
| **[dify-plugin-ainestra](https://github.com/AthrunChen/dify-plugin-ainestra)** | **Dify (LLM)** | **[Dify 공식 마켓플레이스 출시 완료](https://marketplace.dify.ai/plugins/athrunchen/ainestra)** (`v1.2.0`, [`#4512`](https://github.com/langgenius/dify-plugins/pull/4512)/[`#4521`](https://github.com/langgenius/dify-plugins/pull/4521) 병합): **최신 프론티어 20개 모델**(Claude 5.6, GPT-6.3/6.2, Gemini 4/3.8, DeepSeek V4.1, GLM 5.3, Kimi K3, Qwen 3.8 Max, MiniMax M3) 및 페일오버 지원 |
| **[dify-plugin-ainestra-multimodal](https://github.com/AthrunChen/dify-plugin-ainestra-multimodal)** | **Dify (Tools)** | **[Dify 공식 마켓플레이스 출시 완료](https://marketplace.dify.ai/plugins/athrunchen/ainestra_multimodal)** (`v1.0.0`, [`#4518` 병합](https://github.com/langgenius/dify-plugins/pull/4518)): 비디오+비용견적·이미지·Suno 음악·3D·상태 폴링 6개 도구 + 원클릭 DSL 워크플로 2종 |
| **[hermes-provider-ainestra](https://github.com/AthrunChen/hermes-provider-ainestra)** | **Hermes Agent** | **공식 Hermes 플러그인 카탈로그 병합 완료** (`276.7K★` [NousResearch/hermes-agent#177076](https://github.com/NousResearch/hermes-agent/pull/177076) — `hermes plugins install ainestra`, MIT): 라우트 슬러그 안전 `/v1/models` 필터링 지원 |
| **[sillytavern-ainestra-cloud](https://github.com/AthrunChen/sillytavern-ainestra-cloud)** | **SillyTavern `1.20+`** | 공식 Custom Provider API v1 확장(`v1.0.0`, MIT, URL 원클릭 설치): 단일·멀티 그룹(`<route_slug>/<model>`) 듀얼 프로필 + 스코프 격리 모델명 정규화 가드, 코어 외 키 저장 제로 |

---

## 무설치 CLI & MCP 개발 도구 (12개 MIT 저장소)

### 코딩 에이전트 진단 및 비용 최적화

| 저장소 | 해결하는 문제 | 한 줄 실행 |
| --- | --- | --- |
| **[prompt-cache-radar](https://github.com/AthrunChen/prompt-cache-radar)** | Prompt Cache 미스를 유발하는 5가지 숨은 원인을 탐지하는 로컬 진단 프록시 & MCP | `npx -y github:AthrunChen/prompt-cache-radar demo` |
| **[mcp-tool-token-budget](https://github.com/AthrunChen/mcp-tool-token-budget)** | stdio MCP 도구 스키마의 턴당 토큰 소모를 측정하고 CI 예산 기준을 강제 | `npx -y github:AthrunChen/mcp-tool-token-budget demo` |
| **[ai-model-price-bench](https://github.com/AthrunChen/ai-model-price-bench)** | 실시간 멀티 모델 가격표, 캐시 비용 계산 및 스트리밍 TTFT 벤치마크 | `npx -y github:AthrunChen/ai-model-price-bench pricing` |
| **[coding-agent-env-setup](https://github.com/AthrunChen/coding-agent-env-setup)** | Claude Code, Codex, OpenCode, CCR, Cline, Gemini CLI 환경 진단 및 설정 생성기 | `npx -y github:AthrunChen/coding-agent-env-setup doctor` |

### LLM 게이트웨이 검증 및 평가

| 저장소 | 해결하는 문제 | 한 줄 실행 |
| --- | --- | --- |
| **[multi-agent-gateway-starter](https://github.com/AthrunChen/multi-agent-gateway-starter)** | OpenAI Agents, LangGraph, Pydantic AI, Vercel AI, Anthropic SDK 자동 페일오버 스타터 | `npx -y github:AthrunChen/multi-agent-gateway-starter demo` |
| **[llm-gateway-smoke](https://github.com/AthrunChen/llm-gateway-smoke)** | 7개 프로토콜 적합성, SSE TTFT, 페일오버 검증 및 JUnit XML CI 리포트 생성 | `npx -y github:AthrunChen/llm-gateway-smoke demo` |
| **[agent-eval-matrix](https://github.com/AthrunChen/agent-eval-matrix)** | 4종의 결정적 평가기를 갖춘 멀티 모델 비교 평가 하네스 | `npx -y github:AthrunChen/agent-eval-matrix demo` |
| **[ainestra-cli](https://github.com/AthrunChen/ainestra-cli)** | `.bak` 안전 백업을 지원하는 원커맨드 CLI 환경 설정 도구 | `npx -y github:AthrunChen/ainestra-cli --help` |

### 멀티모달 · MCP · AI 비디오 워크플로

| 저장소 | 해결하는 문제 | 한 줄 실행 |
| --- | --- | --- |
| **[ainestra-multimodal-mcp](https://github.com/AthrunChen/ainestra-multimodal-mcp)** | 비디오·음악·3D·이미지·공개 가격 조회 무의존성 stdio MCP(`v1.4.0` SSRF 강화, **[공식 MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=AthrunChen)**, **[Glama A 등급](https://glama.ai/mcp/servers/AthrunChen/ainestra-multimodal-mcp)**, ToolSDK, 멀티아키텍처 GHCR Docker & `.mcpb`) | `docker run --rm -i ghcr.io/athrunchen/ainestra-multimodal-mcp:latest` |
| **[hyperframes-ai-assets](https://github.com/AthrunChen/hyperframes-ai-assets)** | HyperFrames용 선언적 AI 에셋 생성, SHA-256 락파일 캐시, MCP & Agent Skill | `npx -y github:AthrunChen/hyperframes-ai-assets --help` |
| **[toonflow-media-bridge](https://github.com/AthrunChen/toonflow-media-bridge)** | AI 숏폼 드라마용 캐릭터 일관성 유지 및 멱등 렌더링 멀티모달 브리지 MCP | `npx -y github:AthrunChen/toonflow-media-bridge demo` |
| **[storyboard-asset-kit](https://github.com/AthrunChen/storyboard-asset-kit)** | HyperFrames, OpenMotion, Toonflow용 AI 스토리보드 생성·검증 CLI | `npx -y github:AthrunChen/storyboard-asset-kit --help` |

---

## 업스트림 오픈소스 생태계 기여

- **병합 및 공개 완료(공식 병합 28건 / 19개 외부 저장소 · 누적 880.3K+★ + LangChain 공식 문서 & 5/5 공식 MCP / 멀티아키텍처 GHCR)**: **[NousResearch/hermes-agent (276.7K★)](https://github.com/NousResearch/hermes-agent/pull/177076)**, **[Claw Code (194K★)](https://github.com/ultraworkers/claw-code/pull/4120)**, **[MoneyPrinterTurbo (150.9K★)](https://github.com/harry0703/MoneyPrinterTurbo/pull/2003)**, **[gpt4free (67.3K★)](https://github.com/xtekky/gpt4free/pull/3702)**, **[Chinese Independent Developer (63.0K★)](https://github.com/1c7/chinese-independent-developer/pull/2729)**, **[Fabric (45K★)](https://github.com/danielmiessler/Fabric/pull/2497)**, **[Awesome n8n Templates (27.0K★)](https://github.com/enescingoz/awesome-n8n-templates/pull/486)**(`#486`), **[공식 ComfyUI-Manager (17.2K★)](https://github.com/Comfy-Org/ComfyUI-Manager/pull/3804)**, **[ModelScope FunClip (6.7K★)](https://github.com/modelscope/FunClip/pull/281)**, **[DeepChat (6.5K★)](https://github.com/ThinkInAIXYZ/deepchat/pull/2793)**(+ **[PublicProviderConf `#86`](https://github.com/ThinkInAIXYZ/PublicProviderConf/pull/86)**), **[OpenConnector (6.5K★)](https://github.com/oomol-lab/open-connector/pull/1227)**, **[nanoMuse (5.0K★)](https://github.com/nano-muse/nanoMuse/pull/1133)**(`#1133`), **[LangChain 공식 문서 (`#9267`)](https://github.com/langchain-ai/docs/pull/9267)**(Python/JS 게이트웨이 문서 공개), **Dify 공식 마켓플레이스([`athrunchen/ainestra` v1.2.0](https://marketplace.dify.ai/plugins/athrunchen/ainestra) & [`athrunchen/ainestra_multimodal`](https://marketplace.dify.ai/plugins/athrunchen/ainestra_multimodal))**, **[ToolSDK MCP Registry](https://github.com/toolsdk-ai/toolsdk-mcp-registry/pull/2480)**(`#2480`/`#2489`), **[공식 글로벌 MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=AthrunChen)**(활성 서버 5종 Prompts·템플릿·클라이언트 설정 완비 + 5/5 Glama + 5/5 GHCR), TensorBlock(4건), Awesome MCP/Skills(5건).
- **선별 진행 중 PR (15건)**: **[OmniRoute (`97.1K★`, `#24254`)](https://github.com/cheaper-inference/OmniRoute/pull/24254)**, **[RAGFlow (`95.9K★`, `#24249` `APPROVED`)](https://github.com/infiniflow/ragflow/pull/24249)**, **[DeepTutor (`69.5K★`, `#4044`)](https://github.com/HKUDS/DeepTutor/pull/4044)**, **[LiteLLM (`66.2K★`, `#61363`)](https://github.com/BerriAI/litellm/pull/61363)**, **[ai-agent-book (`62.3K★`, `#1356`)](https://github.com/bojieli/ai-agent-book/pull/1356)**, **[Cherry Studio (`54.9K★`, `#29920` `APPROVED`)](https://github.com/CherryHQ/cherry-studio/pull/29920)**, **[OpenCodex (`19.2K★`, `#10303`)](https://github.com/lidge-jun/opencodex/pull/10303)**, **[Pipecat (`18.2K★`, `#7728`)](https://github.com/pipecat-ai/pipecat/pull/7728)**, **[avante.nvim (`18.2K★`, `#3511`)](https://github.com/avante-corp/avante.nvim/pull/3511)**, **models.dev**, **Cline**, **LobeHub**, **Promptfoo**, **Bifrost**, **awesome-mcp-servers**.

- 플랫폼 & 모델 목록: [ainestracloud.com](https://ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ko) · [Privacy Policy](https://ainestracloud.com/privacy/) · [Terms of Service](https://ainestracloud.com/terms/)
- API 문서: [docs.ainestracloud.com](https://docs.ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ko)
- 7일 실시간 상태: [ainestracloud.com/status](https://ainestracloud.com/status/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ko)
