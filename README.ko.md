<p align="center">
  <a href="./README.md">English</a> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <strong>한국어</strong>
</p>

# 안녕하세요, AthrunChen 입니다 👋

최신 코딩 에이전트(**Claude Code**, **Codex CLI**, **Cline**, **Cursor**, **OpenCode**, **DeepChat**, **LibreChat**)와 멀티모달 크리에이티브 워크플로를 위한 **무의존성 오픈소스 개발 도구, 에코시스템 플러그인(ComfyUI / n8n / Dify / MCP), 실시간 AI API 핸드북**을 만들고 있습니다.

아래의 모든 프로젝트는 **MIT / Apache-2.0 라이선스**로 공개되어 있으며, npm 로그인 없이 `npx -y github:AthrunChen/<repo>`, `git clone`, 또는 `github.io` 웹 미러를 통해 바로 실행할 수 있습니다. OpenAI / Anthropic 호환 게이트웨이를 지원하며 [Ainestra Cloud](https://ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ko)([API 문서](https://docs.ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ko) · [7일 실시간 상태](https://ainestracloud.com/status/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ko))에 사전 구성되어 있습니다.

---

## 플래그십 라이브 핸드북 (`github.io` 미러)

| 저장소 및 라이브 사이트 | 핵심 주제 | 주요 특징 |
| --- | --- | --- |
| **[ai-api-pricing-and-coding-agent-handbook](https://github.com/AthrunChen/ai-api-pricing-and-coding-agent-handbook)** ([라이브 사이트](https://athrunchen.github.io/ai-api-pricing-and-coding-agent-handbook/)) | AI API 실시간 가격 비교 & 코딩 에이전트 트러블슈팅 | 공개 토큰/캐시 단가 자동 동기화, 월간 비용 계산기, Claude Code / Codex / Cline / DeepChat / MCP 실전 가이드 |
| **[multimodal-ai-workflow-playbook](https://github.com/AthrunChen/multimodal-ai-workflow-playbook)** ([라이브 사이트](https://athrunchen.github.io/multimodal-ai-workflow-playbook/)) | 이미지 · 비동기 비디오 · 음악 · 3D 파이프라인 | 사전 비용 견적(`/v1/videos/estimate`), 지수 백오프 비동기 폴링, 화면비 치트시트 및 ComfyUI / MCP 통합 |
| **[mcp-and-agent-gateway-field-guide](https://github.com/AthrunChen/mcp-and-agent-gateway-field-guide)** ([라이브 사이트](https://athrunchen.github.io/mcp-and-agent-gateway-field-guide/)) | MCP 토큰 예산 & 멀티 에이전트 라우팅 | MCP 도구 스키마 토큰 폭증 방지 CI 가드레일, LangGraph / Pydantic AI / OpenAI Agents / Vercel AI SDK 페일오버 레시피 |

---

## 에코시스템 플러그인 및 워크플로 템플릿 팩

| 저장소 | 에코시스템 | 포함 내용 |
| --- | :---: | --- |
| **[comfyui-ainestra-nodes](https://github.com/AthrunChen/comfyui-ainestra-nodes)** | **ComfyUI** | 추가 패키지 설치 없는 커스텀 노드 5종(프롬프트 고도화, 이미지 `IMAGE` 텐서 생성, 비디오 견적, 비동기 비디오 생성, 공개 모델 카탈로그) + 즉시 실행 워크플로 JSON 3종 |
| **[n8n-nodes-ainestra](https://github.com/AthrunChen/n8n-nodes-ainestra)** | **n8n** | 커뮤니티 노드 정의 + 바로 가져오기 가능한 n8n 워크플로 JSON 5종(자동 페일오버 채팅, 블로그 커버 배치 생성, 비디오 견적·폴링, 일간 가격 리포트, 3모델 병렬 평가) |
| **[dify-plugin-ainestra](https://github.com/AthrunChen/dify-plugin-ainestra)** | **Dify (LLM)** | **[Dify 공식 마켓플레이스 출시 완료](https://marketplace.dify.ai/plugins/athrunchen/ainestra)** (`v1.2.0`, Apache-2.0): **최신 프론티어 20개 모델**(Claude 5.6, GPT-6.3/6.2, Gemini 4/3.8, DeepSeek V4.1, GLM 5.3, Kimi K3, Qwen 3.8 Max, MiniMax M3) 및 페일오버 지원 |
| **[dify-plugin-ainestra-multimodal](https://github.com/AthrunChen/dify-plugin-ainestra-multimodal)** | **Dify (Tools)** | 멀티모달 워크플로 도구 팩(`v1.0.0`, Apache-2.0; [Marketplace PR #4518](https://github.com/langgenius/dify-plugins/pull/4518)): 비디오+비용견적·이미지·Suno 음악·3D·상태 폴링 6개 도구 |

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
| **[ainestra-multimodal-mcp](https://github.com/AthrunChen/ainestra-multimodal-mcp)** | 비디오·음악·3D·이미지·공개 가격 조회 무의존성 stdio MCP(`v1.3.0`, **[공식 MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=AthrunChen)**, **[Glama A 등급](https://glama.ai/mcp/servers/AthrunChen/ainestra-multimodal-mcp)**, 멀티아키텍처 GHCR Docker & `.mcpb`) | `docker run --rm -i ghcr.io/athrunchen/ainestra-multimodal-mcp:latest` |
| **[hyperframes-ai-assets](https://github.com/AthrunChen/hyperframes-ai-assets)** | HyperFrames용 선언적 AI 에셋 생성, SHA-256 락파일 캐시, MCP & Agent Skill | `npx -y github:AthrunChen/hyperframes-ai-assets --help` |
| **[toonflow-media-bridge](https://github.com/AthrunChen/toonflow-media-bridge)** | AI 숏폼 드라마용 캐릭터 일관성 유지 및 멱등 렌더링 멀티모달 브리지 MCP | `npx -y github:AthrunChen/toonflow-media-bridge demo` |
| **[storyboard-asset-kit](https://github.com/AthrunChen/storyboard-asset-kit)** | HyperFrames, OpenMotion, Toonflow용 AI 스토리보드 생성·검증 CLI | `npx -y github:AthrunChen/storyboard-asset-kit --help` |

---

## 업스트림 오픈소스 생태계 기여

- **병합 및 공개 완료(공식 병합 7건 + 5/5 멀티아키텍처 GHCR 이미지)**: **[공식 글로벌 MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=AthrunChen)** (**활성 MCP 서버 5종**, SHA-256 `.mcpb`, **5/5 Glama 등재**, **5/5 공개 `amd64 + arm64` GHCR Docker 이미지**), **[Dify 공식 플러그인 마켓플레이스](https://marketplace.dify.ai/plugins/athrunchen/ainestra)**, **[DeepChat](https://github.com/ThinkInAIXYZ/deepchat/pull/2793)** (네이티브 기본 프로바이더), **[TensorBlock MCP Index](https://github.com/TensorBlock/awesome-mcp-servers/pull/12232)**, **[Awesome MCP Servers](https://sagargupta.online/awesome-mcp-servers/)**(`#1859`/`#1864`/`#1869`), **[Awesome Agent Skills](https://sagargupta.online/awesome-skills/?q=HyperFrames%20AI%20Assets)**(`#137`).
- **진행 중 PR**: **ToolSDK MCP Registry**(`#2480`/`#2489`), **Dify 마켓플레이스**(`v1.2.0` `#4521` & 멀티모달 `#4518`), **Awesome MCP Servers**(`punkpeye` / `Awesome-MCP-ZH`), **LangChain Docs**, **Promptfoo**, **ComfyUI-Manager**, **Awesome n8n Templates**, **models.dev**, **Cline**, **LiteLLM**, **LobeHub**, **Cherry Studio**, **Vercel AI SDK**, **Bifrost**, **LibreChat**, **Claude Code Router**, **9router**, **GoModel**.

- 플랫폼 & 모델 목록: [ainestracloud.com](https://ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ko)
- API 문서: [docs.ainestracloud.com](https://docs.ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ko)
- 7일 실시간 상태: [ainestracloud.com/status](https://ainestracloud.com/status/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ko)
