<p align="center">
  <a href="./README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a>
</p>

# 你好，我是 AthrunChen 👋

专注于构建**零依赖开源开发者工具、主流生态插件（ComfyUI / n8n / Dify / MCP）与在线活文档攻略站**，服务于 **Claude Code**、**Codex CLI**、**Cline**、**Cursor**、**OpenCode**、**DeepChat**、**LibreChat** 及多模态视频/生图/音乐/3D 工作流。

以下全部项目均采用 **MIT / Apache-2.0** 开源协议，免 npm 登录即可通过 `npx -y github:AthrunChen/<repo>`、`git clone` 或 `github.io` 在线站直接使用，原生兼容 OpenAI / Anthropic 协议网关，并预置适配 [Ainestra Cloud](https://ainestracloud.com/zh-hans/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-zh)（[中文开发文档](https://docs.ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-zh) · [7 日实时状态页](https://ainestracloud.com/zh-hans/status/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-zh)）。

---

## 在线旗舰活文档与攻略镜像站（`github.io`）

| 旗舰仓库与在线镜像 | 核心专题 | 主要亮点 |
| --- | --- | --- |
| **[ai-api-pricing-and-coding-agent-handbook](https://github.com/AthrunChen/ai-api-pricing-and-coding-agent-handbook)**（[中文在线站](https://athrunchen.github.io/ai-api-pricing-and-coding-agent-handbook/zh/)） | AI API 实时定价与 Coding Agent 排障省钱 | 定时同步公开 Token/缓存报价、内置交互式月度成本计算器、覆盖 Claude Code / Codex / Cline / DeepChat / MCP 高频排障 |
| **[multimodal-ai-workflow-playbook](https://github.com/AthrunChen/multimodal-ai-workflow-playbook)**（[中文在线站](https://athrunchen.github.io/multimodal-ai-workflow-playbook/zh/)） | 多模态生图 · 异步视频 · 音乐 · 3D 流水线 | 视频先估价再异步指数退避轮询防重扣、主流平台画幅速查表及 ComfyUI / MCP 实战集成 |
| **[mcp-and-agent-gateway-field-guide](https://github.com/AthrunChen/mcp-and-agent-gateway-field-guide)**（[中文在线站](https://athrunchen.github.io/mcp-and-agent-gateway-field-guide/zh/)） | MCP Token 预算与多 Agent 容错路由 | MCP Schema 上下文膨胀 CI 预算红线，LangGraph / Pydantic AI / OpenAI Agents / Vercel AI SDK Python & TS 容错模板 |

---

## 主流生态插件与工作流模板包

| 开源仓库 | 适配生态 | 核心内容 |
| --- | :---: | --- |
| **[comfyui-ainestra-nodes](https://github.com/AthrunChen/comfyui-ainestra-nodes)** | **ComfyUI** | 零额外依赖 5 款自定义节点（提示词扩写、生图 `IMAGE` 张量、视频成本预估、异步视频轮询、免 Key 公开目录）+ 3 套可拖入工作流 JSON |
| **[n8n-nodes-ainestra](https://github.com/AthrunChen/n8n-nodes-ainestra)** | **n8n** | 社区节点与凭据定义 + 5 套免安装即用工作流 JSON 模板（多模型主备容错、批量文章配图、视频估价轮询、每日报价摘要、三模型评测） |
| **[dify-plugin-ainestra](https://github.com/AthrunChen/dify-plugin-ainestra)** | **Dify (LLM)** | **已上架 [Dify 官方插件市场](https://marketplace.dify.ai/plugins/athrunchen/ainestra)**（`v1.2.0`，Apache-2.0）：预置 **20 款前沿热门模型**（Claude 5.6、GPT-6.3/6.2、Gemini 4/3.8、DeepSeek V4.1、GLM 5.3、Kimi K3、Qwen 3.8 Max、MiniMax M3）与多分组路由/容灾 |
| **[dify-plugin-ainestra-multimodal](https://github.com/AthrunChen/dify-plugin-ainestra-multimodal)** | **Dify (多模态)** | 配套多模态工作流工具包（`v1.0.0`，Apache-2.0；[官方市场 PR #4518](https://github.com/langgenius/dify-plugins/pull/4518)）：内置视频+估价、1K-8K 生图、Suno 音乐、3D 网格与状态轮询 6 个节点 |

---

## 精选免安装 CLI 与 MCP 工具（12 个 MIT 仓库）

### Coding Agent 诊断与成本控制

| 仓库 | 解决的核心痛点 | 免安装一键运行 |
| --- | --- | --- |
| **[prompt-cache-radar](https://github.com/AthrunChen/prompt-cache-radar)** | 本地 Anthropic/OpenAI 诊断代理与 MCP，定位 5 大静默破坏 Prompt Cache 的元凶 | `npx -y github:AthrunChen/prompt-cache-radar demo` |
| **[mcp-tool-token-budget](https://github.com/AthrunChen/mcp-tool-token-budget)** | 实时检测 stdio MCP 工具 Schema Token 占用并在 CI 中强制预算门禁 | `npx -y github:AthrunChen/mcp-tool-token-budget demo` |
| **[ai-model-price-bench](https://github.com/AthrunChen/ai-model-price-bench)** | 终端实时多模型价格对比、缓存成本估算与流式 TTFT 实测 | `npx -y github:AthrunChen/ai-model-price-bench pricing` |
| **[coding-agent-env-setup](https://github.com/AthrunChen/coding-agent-env-setup)** | 一键诊断并生成 Claude Code、Codex、OpenCode、CCR、Cline、Gemini CLI 环境配置 | `npx -y github:AthrunChen/coding-agent-env-setup doctor` |

### 大模型网关验收与多框架起步模板

| 仓库 | 解决的核心痛点 | 免安装一键运行 |
| --- | --- | --- |
| **[multi-agent-gateway-starter](https://github.com/AthrunChen/multi-agent-gateway-starter)** | 覆盖 OpenAI Agents、LangGraph、Pydantic AI、Vercel AI 与 Anthropic SDK 的多语言容错模板 | `npx -y github:AthrunChen/multi-agent-gateway-starter demo` |
| **[llm-gateway-smoke](https://github.com/AthrunChen/llm-gateway-smoke)** | 7 通道 OpenAI/Responses/Anthropic/Images 一致性、SSE 首字延迟与容错 CI 冒烟工具 | `npx -y github:AthrunChen/llm-gateway-smoke demo` |
| **[agent-eval-matrix](https://github.com/AthrunChen/agent-eval-matrix)** | 多模型并行评测框架，内置 4 种确定性评分器与高性价比路由建议 | `npx -y github:AthrunChen/agent-eval-matrix demo` |
| **[ainestra-cli](https://github.com/AthrunChen/ainestra-cli)** | 带 `.bak` 自动备份的一键 CLI 配置工具（Codex / Claude Code / Gemini CLI） | `npx -y github:AthrunChen/ainestra-cli --help` |

### 多模态、MCP 与 AI 视频工作流

| 仓库 | 解决的核心痛点 | 免安装一键运行 |
| --- | --- | --- |
| **[ainestra-multimodal-mcp](https://github.com/AthrunChen/ainestra-multimodal-mcp)** | 零依赖 stdio MCP Server（`v1.3.0`，10 个 MCP `2025-03-26` 注解工具；已上架 **[全球官方 MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=AthrunChen)**、**[Glama 评分 A](https://glama.ai/mcp/servers/AthrunChen/ainestra-multimodal-mcp)**、多架构 GHCR Docker 镜像与 `.mcpb`） | `docker run --rm -i ghcr.io/athrunchen/ainestra-multimodal-mcp:latest` |
| **[hyperframes-ai-assets](https://github.com/AthrunChen/hyperframes-ai-assets)** | 面向 HyperFrames 的声明式 AI 视觉素材生成、SHA-256 锁文件缓存与 Agent Skill | `npx -y github:AthrunChen/hyperframes-ai-assets --help` |
| **[toonflow-media-bridge](https://github.com/AthrunChen/toonflow-media-bridge)** | 面向 AI 短剧的文本/生图/视频统一桥接与角色特征锁定幂等渲染 MCP | `npx -y github:AthrunChen/toonflow-media-bridge demo` |
| **[storyboard-asset-kit](https://github.com/AthrunChen/storyboard-asset-kit)** | 适配 HyperFrames、OpenMotion 与 Toonflow 的 AI 视频分镜脚手架与提示词导出器 | `npx -y github:AthrunChen/storyboard-asset-kit --help` |

---

## 上游开源生态贡献

- **已合入上线（7 项官方合入 + 5/5 多架构 GHCR 镜像）**：**[全球官方 MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=AthrunChen)**（**5 个正式在架 MCP 服务**，全套 SHA-256 `.mcpb` 扩展包、**5/5 Glama 收录**及 **5/5 公开 `amd64 + arm64` GHCR 容器镜像**）、**[Dify 官方插件市场](https://marketplace.dify.ai/plugins/athrunchen/ainestra)**（`athrunchen/ainestra`）、**[DeepChat](https://github.com/ThinkInAIXYZ/deepchat/pull/2793)**（原生内置供应商）、**[TensorBlock MCP Index](https://github.com/TensorBlock/awesome-mcp-servers/pull/12232)**、**[Awesome MCP Servers](https://sagargupta.online/awesome-mcp-servers/)**（`#1859`/`#1864`/`#1869` 三连合入）与 **[Awesome Agent Skills](https://sagargupta.online/awesome-skills/?q=HyperFrames%20AI%20Assets)**（`#137`）。
- **审核中上游 PR**：**ToolSDK MCP Registry**（`#2480`/`#2489`）、**Dify 官方市场**（`v1.2.0` `#4521` 与多模态 `#4518`）、**Awesome MCP Servers**（`punkpeye` 与中文 `Awesome-MCP-ZH`）、**LangChain Docs**、**Promptfoo**、**ComfyUI-Manager**、**Awesome n8n Templates**、**models.dev**、**Cline**、**LiteLLM**、**LobeHub**、**Cherry Studio**、**Vercel AI SDK**、**Bifrost**、**LibreChat**、**Claude Code Router**、**9router** 与 **GoModel**。

- 官网与公开模型列表：[ainestracloud.com/zh-hans/](https://ainestracloud.com/zh-hans/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-zh)
- 中文开发文档：[docs.ainestracloud.com](https://docs.ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-zh)
- 7 日实时状态监控：[ainestracloud.com/zh-hans/status/](https://ainestracloud.com/zh-hans/status/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-zh)
