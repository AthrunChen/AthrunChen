<p align="center">
  <strong>English</strong> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a>
</p>

# Hi, I'm AthrunChen 👋

Building **zero-dependency open-source developer tools, ecosystem plugins (ComfyUI / n8n / Dify / MCP), and live AI API playbooks** for modern coding agents (**Claude Code**, **Codex CLI**, **Cline**, **Cursor**, **OpenCode**, **DeepChat**, **LibreChat**) and multimodal creative workflows.

All projects below are **MIT / Apache-2.0 licensed** and work without npm login via `npx -y github:AthrunChen/<repo>`, `git clone`, or live `github.io` mirrors — compatible with OpenAI/Anthropic-compatible gateways and preconfigured for [Ainestra Cloud](https://ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-en) ([Docs](https://docs.ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-en) · [Live 7-Day Status](https://ainestracloud.com/status/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-en)).

---

## Live Flagship Handbooks (`github.io` Mirrors)

| Handbook & Live Mirror | Focus | Highlights |
| --- | --- | --- |
| **[ai-api-pricing-and-coding-agent-handbook](https://github.com/AthrunChen/ai-api-pricing-and-coding-agent-handbook)** ([Live Site](https://athrunchen.github.io/ai-api-pricing-and-coding-agent-handbook/)) | Live LLM Pricing & Coding Agent Troubleshooting | Daily-synced public token/cache pricing, interactive monthly cost calculator, EN+ZH guides for Claude Code, Codex, Cline, DeepChat & MCP |
| **[multimodal-ai-workflow-playbook](https://github.com/AthrunChen/multimodal-ai-workflow-playbook)** ([Live Site](https://athrunchen.github.io/multimodal-ai-workflow-playbook/)) | Image · Async Video · Music · 3D Pipelines | Pre-flight `/v1/videos/estimate`, capped exponential backoff polling, platform aspect-ratio cheat sheet & ComfyUI/MCP integration |
| **[mcp-and-agent-gateway-field-guide](https://github.com/AthrunChen/mcp-and-agent-gateway-field-guide)** ([Live Site](https://athrunchen.github.io/mcp-and-agent-gateway-field-guide/)) | MCP Token Budget & Multi-Agent Routing | CI guardrails for MCP tool-schema overhead, Python/TS failover recipes for LangGraph, Pydantic AI & Vercel AI SDK |

---

## Ecosystem Plugin & Workflow Template Packs

| Repository | Ecosystem | What's Included |
| --- | :---: | --- |
| **[comfyui-ainestra-nodes](https://github.com/AthrunChen/comfyui-ainestra-nodes)** | **ComfyUI** | 5 zero-extra-dependency custom nodes (Prompt Enhancer, Image `IMAGE` tensor, Video Estimate, Async Video Poll, Public Catalog) + 3 drag-and-drop workflows |
| **[n8n-nodes-ainestra](https://github.com/AthrunChen/n8n-nodes-ainestra)** | **n8n** | Community node & credential definitions + 5 zero-install workflow JSON templates (Chat failover, batch covers, async video poll, daily pricing digest, 3-model arena) |
| **[dify-plugin-ainestra](https://github.com/AthrunChen/dify-plugin-ainestra)** | **Dify (LLM)** | **Live on [Official Dify Marketplace](https://marketplace.dify.ai/plugins/athrunchen/ainestra)** (`v1.2.0`, Apache-2.0): **20 frontier models** (Claude 5.6, GPT-6.3/6.2, Gemini 4/3.8, DeepSeek V4.1, GLM 5.3, Kimi K3, Qwen 3.8 Max, MiniMax M3), `route_slug` routing & failover |
| **[dify-plugin-ainestra-multimodal](https://github.com/AthrunChen/dify-plugin-ainestra-multimodal)** | **Dify (Tools)** | Companion Multimodal Workflow Tool Pack (`v1.0.0`, Apache-2.0; [Marketplace PR #4518](https://github.com/langgenius/dify-plugins/pull/4518)): 6 tools for Video + cost quotes, 1K-8K Image, Suno Music, 3D Mesh & resumable polling |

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
| **[ainestra-multimodal-mcp](https://github.com/AthrunChen/ainestra-multimodal-mcp)** | Zero-dep stdio MCP server (`v1.3.0`, 10 MCP `2025-03-26` annotated tools; **[Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=AthrunChen)**, **[Glama Rated A](https://glama.ai/mcp/servers/AthrunChen/ainestra-multimodal-mcp)**, multi-arch GHCR Docker & `.mcpb`) | `docker run --rm -i ghcr.io/athrunchen/ainestra-multimodal-mcp:latest` |
| **[hyperframes-ai-assets](https://github.com/AthrunChen/hyperframes-ai-assets)** | Declarative HTML/manifest AI visual asset generator, SHA-256 lockfile cache, MCP server & Agent Skill for HyperFrames | `npx -y github:AthrunChen/hyperframes-ai-assets --help` |
| **[toonflow-media-bridge](https://github.com/AthrunChen/toonflow-media-bridge)** | Unified Text/Image/Video bridge & MCP server for Toonflow short-drama workflows with character locking & idempotent rendering | `npx -y github:AthrunChen/toonflow-media-bridge demo` |
| **[storyboard-asset-kit](https://github.com/AthrunChen/storyboard-asset-kit)** | AI video storyboard scaffolder, validator & prompt exporter for HyperFrames, OpenMotion & Toonflow | `npx -y github:AthrunChen/storyboard-asset-kit --help` |

---

## Upstream Ecosystem Contributions

- **Merged & Live (7 Official Merges + 5/5 Multi-Arch GHCR Docker)**: **[Official Global MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=AthrunChen)** (**5 live active servers** with SHA-256 `.mcpb` bundles, **5/5 Glama listings**, and **5/5 public `linux/amd64` + `linux/arm64` GHCR Docker images**: `ainestra-multimodal-mcp`, `prompt-cache-radar`, `mcp-tool-token-budget`, `hyperframes-ai-assets`, `toonflow-media-bridge`), **[Official Dify Plugin Marketplace](https://marketplace.dify.ai/plugins/athrunchen/ainestra)** (`athrunchen/ainestra`), **[DeepChat](https://github.com/ThinkInAIXYZ/deepchat/pull/2793)** (native built-in provider), **[TensorBlock MCP Index](https://github.com/TensorBlock/awesome-mcp-servers/pull/12232)**, **[Awesome MCP Servers (Checked)](https://sagargupta.online/awesome-mcp-servers/)** (`#1859`, `#1864`, `#1869`), and **[Awesome Agent Skills (Checked)](https://sagargupta.online/awesome-skills/?q=HyperFrames%20AI%20Assets)** (`#137`).
- **Active Open PRs**: **ToolSDK MCP Registry** (`#2480`, `#2489`), **Dify Marketplace** (`v1.2.0` `#4521` & Multimodal `#4518`), **Awesome MCP Servers** (`punkpeye` & `Awesome-MCP-ZH`), **LangChain Docs**, **Promptfoo**, **ComfyUI-Manager**, **Awesome n8n Templates**, **models.dev**, **Cline**, **LiteLLM**, **LobeHub**, **Cherry Studio**, **Vercel AI SDK**, **Bifrost**, **LibreChat**, **Claude Code Router**, **9router**, and **GoModel**.

- Platform & Models: [ainestracloud.com](https://ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-en)
- API Documentation: [docs.ainestracloud.com](https://docs.ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-en)
- Live 7-Day Status: [ainestracloud.com/status](https://ainestracloud.com/status/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-en)
