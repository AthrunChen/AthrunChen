<p align="center">
  <strong>English</strong> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a>
</p>

# Hi, I'm AthrunChen 👋

Building **zero-dependency open-source developer tools, ecosystem plugins (ComfyUI / n8n / Dify / Hermes Agent / SillyTavern / MCP), and live AI API playbooks** for modern coding agents (**Claude Code**, **Codex CLI**, **Cline**, **Cursor**, **OpenCode**, **DeepChat**, **LibreChat**) and multimodal creative workflows.

All projects below are **MIT / Apache-2.0 licensed** and work without npm login via `npx -y github:AthrunChen/<repo>`, `git clone`, or live `github.io` mirrors — compatible with OpenAI/Anthropic-compatible gateways and preconfigured for [Ainestra Cloud](https://ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-en) ([Docs](https://docs.ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-en) · [Live 7-Day Status](https://ainestracloud.com/status/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-en)).

---

## Live Flagship Handbooks (`github.io` Mirrors)

| Handbook & Live Mirror | Focus | Highlights |
| --- | --- | --- |
| **[ai-api-pricing-and-coding-agent-handbook](https://github.com/AthrunChen/ai-api-pricing-and-coding-agent-handbook)** ([Live Benchmarks](https://athrunchen.github.io/ai-api-pricing-and-coding-agent-handbook/benchmarks/)) | Live LLM Pricing & Protocol/Cache Benchmarks | Daily-verified 10-route protocol probes, 0%–90% prompt-cache hit cost curves, Schema.org Dataset JSON & EN+ZH Coding Agent troubleshooting |
| **[multimodal-ai-workflow-playbook](https://github.com/AthrunChen/multimodal-ai-workflow-playbook)** ([Live Benchmarks](https://athrunchen.github.io/multimodal-ai-workflow-playbook/benchmarks/)) | Image · Async Video · Music · 3D Pipelines | Live 7-route multimodal probes, pre-flight `/v1/videos/estimate`, 10-episode short-drama cost curves & ComfyUI/n8n/MCP integration |
| **[mcp-and-agent-gateway-field-guide](https://github.com/AthrunChen/mcp-and-agent-gateway-field-guide)** ([Live Benchmarks](https://athrunchen.github.io/mcp-and-agent-gateway-field-guide/benchmarks/)) | MCP Discovery Benchmarks & Multi-Agent Routing | Live 8-route MCP/A2A/llms.txt probes, 40-turn tool-schema cache cost curves & Python/TS failover recipes for LangGraph, Pydantic AI & Vercel AI SDK |

---

## Ecosystem Plugin & Workflow Template Packs

| Repository | Ecosystem | What's Included |
| --- | :---: | --- |
| **[comfyui-ainestra-nodes](https://github.com/AthrunChen/comfyui-ainestra-nodes)** | **ComfyUI** | **Live in [Official ComfyUI-Manager](https://github.com/Comfy-Org/ComfyUI-Manager/pull/3804)** (`v1.1.1`, HTTPS-hardened): 7 zero-extra-dependency nodes (LLM+429 failover, Image, Video Estimate/Poll, Music, 3D, Catalog) + 5 drag-and-drop workflows |
| **[n8n-nodes-ainestra](https://github.com/AthrunChen/n8n-nodes-ainestra)** | **n8n** | **Merged in [Awesome n8n Templates (`27.0K★`, `#486`)](https://github.com/enescingoz/awesome-n8n-templates/pull/486)** (`v1.1.0`): 10 node operations (429/5xx chat failover, Image, Video, Music, 3D with `X-Max-Cost`) + 7 zero-install 1-click workflow JSON templates |
| **[dify-plugin-ainestra](https://github.com/AthrunChen/dify-plugin-ainestra)** | **Dify (LLM)** | **Live on [Official Dify Marketplace](https://marketplace.dify.ai/plugins/athrunchen/ainestra)** (`v1.2.0`, Apache-2.0; [`#4512`](https://github.com/langgenius/dify-plugins/pull/4512)/[`#4521`](https://github.com/langgenius/dify-plugins/pull/4521) merged): **20 frontier models** (Claude 5.6, GPT-6.3/6.2, Gemini 4/3.8, DeepSeek V4.1, GLM 5.3, Kimi K3, Qwen 3.8 Max, MiniMax M3), `route_slug` routing & failover |
| **[dify-plugin-ainestra-multimodal](https://github.com/AthrunChen/dify-plugin-ainestra-multimodal)** | **Dify (Tools)** | **Live on [Official Dify Marketplace](https://marketplace.dify.ai/plugins/athrunchen/ainestra_multimodal)** (`v1.0.0`, Apache-2.0; [`#4518` merged](https://github.com/langgenius/dify-plugins/pull/4518)): 6 tools (Video + quote, 1K-8K Image, Suno Music, 3D Mesh, polling) + 2 1-click dual-plugin DSL workflows |
| **[hermes-provider-ainestra](https://github.com/AthrunChen/hermes-provider-ainestra)** | **Hermes Agent** | **Merged in Official Hermes Plugin Catalog** (`276.7K★` [NousResearch/hermes-agent#177076](https://github.com/NousResearch/hermes-agent/pull/177076) — `hermes plugins install ainestra`, MIT): route-slug-safe `/v1/models` filtering & multi-group context resolution |
| **[sillytavern-ainestra-cloud](https://github.com/AthrunChen/sillytavern-ainestra-cloud)** | **SillyTavern `1.20+`** | Official Custom Provider API v1 extension (`v1.0.0`, MIT, 1-click GitHub URL install): dual Single-Group & Multi-Group (`<route_slug>/<model>`) profiles + scoped model-slug hygiene guard, zero key storage outside core vault |

---

## Featured Open-Source Tools (12 MIT CLI & MCP Repos)

### Coding-Agent Diagnostics & Cost Control

| Repository | What It Solves | Zero-Install Quick Start |
| --- | --- | --- |
| **[prompt-cache-radar](https://github.com/AthrunChen/prompt-cache-radar)** | Local Anthropic/OpenAI diagnostic proxy & MCP server catching 5 silent prompt-cache bust causes | `npx -y github:AthrunChen/prompt-cache-radar demo` |
| **[mcp-tool-token-budget](https://github.com/AthrunChen/mcp-tool-token-budget)** | Live stdio MCP introspector & `mcpServers` config auditor enforcing CI tool-schema token budgets | `npx -y github:AthrunChen/mcp-tool-token-budget demo` |
| **[ai-model-price-bench](https://github.com/AthrunChen/ai-model-price-bench)** | Real-time multi-model pricing table, prompt-cache cost estimator & live streaming TTFT benchmarker | `npx -y github:AthrunChen/ai-model-price-bench pricing` |
| **[coding-agent-env-setup](https://github.com/AthrunChen/coding-agent-env-setup)** | Config generator & `doctor` for Claude Code, Codex, OpenCode, CCR, Cline, Gemini CLI & HyperFrames | `npx -y github:AthrunChen/coding-agent-env-setup doctor` |

### LLM Gateway Verification & Evaluation

| Repository | What It Solves | Zero-Install Quick Start |
| --- | --- | --- |
| **[multi-agent-gateway-starter](https://github.com/AthrunChen/multi-agent-gateway-starter)** | Polyglot Python/TS starter & CLI for OpenAI Agents SDK, LangGraph, Pydantic AI, Vercel AI SDK & Anthropic SDK with tiered failover | `npx -y github:AthrunChen/multi-agent-gateway-starter demo` |
| **[llm-gateway-smoke](https://github.com/AthrunChen/llm-gateway-smoke)** | 7-lane OpenAI/Responses/Anthropic/Images conformance, SSE TTFT & failover verifier with JUnit XML CI reports | `npx -y github:AthrunChen/llm-gateway-smoke demo` |
| **[agent-eval-matrix](https://github.com/AthrunChen/agent-eval-matrix)** | Multi-model eval harness with 4 deterministic graders (`jsonSchema`, `toolCall`, regex, latency) & best-value routing | `npx -y github:AthrunChen/agent-eval-matrix demo` |
| **[ainestra-cli](https://github.com/AthrunChen/ainestra-cli)** | Non-destructive one-command CLI configurator for Codex, Claude Code & Gemini CLI with `.bak` safety | `npx -y github:AthrunChen/ainestra-cli --help` |

### Multimodal, MCP & AI Video Workflows

| Repository | What It Solves | Zero-Install Quick Start |
| --- | --- | --- |
| **[ainestra-multimodal-mcp](https://github.com/AthrunChen/ainestra-multimodal-mcp)** | Zero-dep stdio MCP server (`v1.4.0` SSRF-hardened, 10 MCP `2025-03-26` annotated tools; **[Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=AthrunChen)**, **[Glama Rated A](https://glama.ai/mcp/servers/AthrunChen/ainestra-multimodal-mcp)**, ToolSDK, multi-arch GHCR Docker & `.mcpb`) | `docker run --rm -i ghcr.io/athrunchen/ainestra-multimodal-mcp:latest` |
| **[hyperframes-ai-assets](https://github.com/AthrunChen/hyperframes-ai-assets)** | Declarative HTML/manifest AI visual asset generator, SHA-256 lockfile cache, MCP server & Agent Skill for HyperFrames | `npx -y github:AthrunChen/hyperframes-ai-assets --help` |
| **[toonflow-media-bridge](https://github.com/AthrunChen/toonflow-media-bridge)** | Unified Text/Image/Video bridge & MCP server for Toonflow short-drama workflows with character locking & idempotent rendering | `npx -y github:AthrunChen/toonflow-media-bridge demo` |
| **[storyboard-asset-kit](https://github.com/AthrunChen/storyboard-asset-kit)** | AI video storyboard scaffolder, validator & prompt exporter for HyperFrames, OpenMotion & Toonflow | `npx -y github:AthrunChen/storyboard-asset-kit --help` |

---

## Upstream Ecosystem Contributions

- **Merged & Live (29 Official Upstream Merges across 20 External Repos · 972.2K+★ Combined + DR 90+ LangChain Official Docs & 5/5 Official MCP Registry / Multi-Arch GHCR Docker)**: **[NousResearch/hermes-agent (276.7K★)](https://github.com/NousResearch/hermes-agent/pull/177076)** (`#177076` official catalog plugin), **[Claw Code (194K★)](https://github.com/ultraworkers/claw-code/pull/4120)** (`#4120`), **[MoneyPrinterTurbo (150.9K★)](https://github.com/harry0703/MoneyPrinterTurbo/pull/2003)** (`#2003` native provider), **[OmniRoute (98.3K★)](https://github.com/cheaper-inference/OmniRoute/pull/24254)** (`#24254` built-in multi-protocol gateway), **[gpt4free (67.3K★)](https://github.com/xtekky/gpt4free/pull/3702)** (`#3702` native provider), **[Chinese Independent Developer (63.0K★)](https://github.com/1c7/chinese-independent-developer/pull/2729)** (`#2729`), **[Fabric (45K★)](https://github.com/danielmiessler/Fabric/pull/2497)** (`#2497` native provider), **[Awesome n8n Templates (27.0K★)](https://github.com/enescingoz/awesome-n8n-templates/pull/486)** (`#486` workflow template), **[Official ComfyUI-Manager (17.2K★)](https://github.com/Comfy-Org/ComfyUI-Manager/pull/3804)** (`#3804` 1-click install), **[ModelScope FunClip (6.7K★)](https://github.com/modelscope/FunClip/pull/281)** (`#281` native preset), **[DeepChat (6.5K★)](https://github.com/ThinkInAIXYZ/deepchat/pull/2793)** (`#2793` native provider + **[PublicProviderConf `#86`](https://github.com/ThinkInAIXYZ/PublicProviderConf/pull/86)** cloud-synced catalog), **[OpenConnector (6.5K★)](https://github.com/oomol-lab/open-connector/pull/1227)** (`#1227` 10-action async multimodal studio), **[nanoMuse (5.0K★)](https://github.com/nano-muse/nanoMuse/pull/1133)** (`#1133` cross-platform built-in provider), **[LangChain Official Docs (`#9267`)](https://github.com/langchain-ai/docs/pull/9267)** (Python & JS gateway docs live on `docs.langchain.com`), **Official Dify Marketplace (2 Live Plugins: [`athrunchen/ainestra` v1.2.0](https://marketplace.dify.ai/plugins/athrunchen/ainestra) + [`athrunchen/ainestra_multimodal`](https://marketplace.dify.ai/plugins/athrunchen/ainestra_multimodal), `#4512`/`#4521`/`#4518`)**, **[ToolSDK MCP Registry](https://github.com/toolsdk-ai/toolsdk-mcp-registry/pull/2480)** (`#2480`, `#2489`), **[Official Global MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=AthrunChen)** (**5 active servers** with MCP Prompts, starter templates & client configs + **5/5 Glama** + **5/5 `amd64+arm64` GHCR Docker images**), **TensorBlock MCP Index** (4 merges), **Awesome MCP Servers** (4 merges), and **Awesome Agent Skills** (`#137`).
- **Curated Active Open PRs (14 High-Authority Targets)**: **[RAGFlow (`95.9K★`, `#24249` `APPROVED`)](https://github.com/infiniflow/ragflow/pull/24249)**, **[DeepTutor (`69.5K★`, `#4044`)](https://github.com/HKUDS/DeepTutor/pull/4044)**, **[LiteLLM (`66.2K★`, `#61363`)](https://github.com/BerriAI/litellm/pull/61363)**, **[ai-agent-book (`62.3K★`, `#1356`)](https://github.com/bojieli/ai-agent-book/pull/1356)**, **[Cherry Studio (`54.9K★`, `#29920` `APPROVED`)](https://github.com/CherryHQ/cherry-studio/pull/29920)**, **[OpenCodex (`19.2K★`, `#10303`)](https://github.com/lidge-jun/opencodex/pull/10303)**, **[Pipecat (`18.2K★`, `#7728`)](https://github.com/pipecat-ai/pipecat/pull/7728)**, **[avante.nvim (`18.2K★`, `#3511`)](https://github.com/avante-corp/avante.nvim/pull/3511)**, **models.dev (`#17861`)**, **Cline (`#16214`)**, **LobeHub (`#25670`)**, **Promptfoo (`#13545`)**, **Bifrost (`#11674`)**, and **awesome-mcp-servers (`#24791`)**.

- Platform & Models: [ainestracloud.com](https://ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-en) · [Privacy Policy](https://ainestracloud.com/privacy/) · [Terms of Service](https://ainestracloud.com/terms/)
- API Documentation: [docs.ainestracloud.com](https://docs.ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-en)
- Live 7-Day Status: [ainestracloud.com/status](https://ainestracloud.com/status/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-en)
