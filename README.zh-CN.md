<p align="center">
  <a href="./README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a>
</p>

# 你好，我是 AthrunChen 👋

专注于构建**零依赖开源开发者工具、主流生态插件（ComfyUI / n8n / Dify / Hermes Agent / SillyTavern / MCP）与在线活文档攻略站**，服务于 **Claude Code**、**Codex CLI**、**Cline**、**Cursor**、**OpenCode**、**DeepChat**、**LibreChat** 及多模态视频/生图/音乐/3D 工作流。

以下全部项目均采用 **MIT / Apache-2.0** 开源协议，免 npm 登录即可通过 `npx -y github:AthrunChen/<repo>`、`git clone` 或 `github.io` 在线站直接使用，原生兼容 OpenAI / Anthropic 协议网关，并预置适配 [Ainestra Cloud](https://ainestracloud.com/zh-hans/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-zh)（[中文开发文档](https://docs.ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-zh) · [7 日实时状态页](https://ainestracloud.com/zh-hans/status/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-zh)）。

---

## 在线旗舰活文档与攻略镜像站（`github.io`）

| 旗舰仓库与在线镜像 | 核心专题 | 主要亮点 |
| --- | --- | --- |
| **[ai-api-pricing-and-coding-agent-handbook](https://github.com/AthrunChen/ai-api-pricing-and-coding-agent-handbook)**（[实测基准站](https://athrunchen.github.io/ai-api-pricing-and-coding-agent-handbook/benchmarks/)） | AI API 实时定价与协议/缓存实测基准 | 10 路协议探活实测、0%–90% 缓存命中成本曲线、Schema.org JSON 数据集与中英文 Coding Agent 排障 |
| **[multimodal-ai-workflow-playbook](https://github.com/AthrunChen/multimodal-ai-workflow-playbook)**（[实测基准站](https://athrunchen.github.io/multimodal-ai-workflow-playbook/benchmarks/)） | 多模态生图 · 异步视频 · 音乐 · 3D 流水线 | 7 路多模态探活实测、视频先估价再轮询防重扣、10 集短剧成本曲线及 ComfyUI/n8n/MCP 实战 |
| **[mcp-and-agent-gateway-field-guide](https://github.com/AthrunChen/mcp-and-agent-gateway-field-guide)**（[实测基准站](https://athrunchen.github.io/mcp-and-agent-gateway-field-guide/benchmarks/)） | MCP 发现栈实测与多 Agent 容错路由 | 8 路 MCP/A2A/llms.txt 实时探活、40 轮工具 Schema 缓存曲线与 LangGraph/Pydantic AI/Vercel AI 模板 |

---

## 主流生态插件与工作流模板包

| 开源仓库 | 适配生态 | 核心内容 |
| --- | :---: | --- |
| **[comfyui-ainestra-nodes](https://github.com/AthrunChen/comfyui-ainestra-nodes)** | **ComfyUI** | **已上架 [ComfyUI-Manager 官方插件库](https://github.com/Comfy-Org/ComfyUI-Manager/pull/3804)**（`v1.1.1`，HTTPS 安全加固）：零额外依赖 7 款自定义节点（LLM 容错、生图、视频估价/轮询、音乐、3D、目录）+ 5 套一键工作流 |
| **[n8n-nodes-ainestra](https://github.com/AthrunChen/n8n-nodes-ainestra)** | **n8n** | **已收录 [Awesome n8n Templates（`27.0K★`，`#486`）](https://github.com/enescingoz/awesome-n8n-templates/pull/486)**（`v1.1.0`）：10 项节点能力（429/5xx 容错、生图/视频/音乐/3D 与 `X-Max-Cost` 上限）+ 7 套一键导入工作流 JSON 模板 |
| **[dify-plugin-ainestra](https://github.com/AthrunChen/dify-plugin-ainestra)** | **Dify (LLM)** | **已上架 [Dify 官方插件市场](https://marketplace.dify.ai/plugins/athrunchen/ainestra)**（`v1.2.0`，[`#4512`](https://github.com/langgenius/dify-plugins/pull/4512)/[`#4521`](https://github.com/langgenius/dify-plugins/pull/4521) 已合入）：预置 **20 款前沿热门模型**（Claude 5.6、GPT-6.3/6.2、Gemini 4/3.8、DeepSeek V4.1、GLM 5.3、Kimi K3、Qwen 3.8 Max、MiniMax M3）与多分组路由/容灾 |
| **[dify-plugin-ainestra-multimodal](https://github.com/AthrunChen/dify-plugin-ainestra-multimodal)** | **Dify (多模态)** | **已上架 [Dify 官方插件市场](https://marketplace.dify.ai/plugins/athrunchen/ainestra_multimodal)**（`v1.0.0`，[`#4518` 已合入](https://github.com/langgenius/dify-plugins/pull/4518)）：内置视频+估价、1K-8K 生图、Suno 音乐、3D 网格与状态轮询 6 节点 + 2 套双插件一键导入 DSL 工作流 |
| **[hermes-provider-ainestra](https://github.com/AthrunChen/hermes-provider-ainestra)** | **Hermes Agent** | **已合入官方 Hermes 插件目录**（`276.7K★` [NousResearch/hermes-agent#177076](https://github.com/NousResearch/hermes-agent/pull/177076) — 一键 `hermes plugins install ainestra`，MIT）：支持路由前缀安全的 `/v1/models` 过滤与多分组上下文解析 |
| **[sillytavern-ainestra-cloud](https://github.com/AthrunChen/sillytavern-ainestra-cloud)** | **SillyTavern `1.20+`** | 官方 Custom Provider API v1 原生扩展（`v1.0.0`，MIT，支持 GitHub URL 一键安装）：内置单分组与多分组聚合 Key（`<route_slug>/<model>`）双配置与隔离式模型名清洗护栏，零密钥落盘 |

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
| **[ainestra-multimodal-mcp](https://github.com/AthrunChen/ainestra-multimodal-mcp)** | 零依赖 stdio MCP Server（`v1.4.0` SSRF 安全加固，10 个 MCP `2025-03-26` 注解工具；已上架 **[全球官方 MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=AthrunChen)**、**[Glama 评分 A](https://glama.ai/mcp/servers/AthrunChen/ainestra-multimodal-mcp)**、ToolSDK、多架构 GHCR Docker 镜像与 `.mcpb`） | `docker run --rm -i ghcr.io/athrunchen/ainestra-multimodal-mcp:latest` |
| **[hyperframes-ai-assets](https://github.com/AthrunChen/hyperframes-ai-assets)** | 面向 HyperFrames 的声明式 AI 视觉素材生成、SHA-256 锁文件缓存与 Agent Skill | `npx -y github:AthrunChen/hyperframes-ai-assets --help` |
| **[toonflow-media-bridge](https://github.com/AthrunChen/toonflow-media-bridge)** | 面向 AI 短剧的文本/生图/视频统一桥接与角色特征锁定幂等渲染 MCP | `npx -y github:AthrunChen/toonflow-media-bridge demo` |
| **[storyboard-asset-kit](https://github.com/AthrunChen/storyboard-asset-kit)** | 适配 HyperFrames、OpenMotion 与 Toonflow 的 AI 视频分镜脚手架与提示词导出器 | `npx -y github:AthrunChen/storyboard-asset-kit --help` |

---

## 上游开源生态贡献

- **已合入上线（29 项官方上游合入 / 20 个外部仓 · 去重累计 972.2K+★ + DR 90+ LangChain 官方文档与 5/5 全球官方 MCP / 多架构 GHCR 镜像）**：**[NousResearch/hermes-agent（276.7K★）](https://github.com/NousResearch/hermes-agent/pull/177076)**（`#177076` 官方插件目录）、**[Claw Code（194K★）](https://github.com/ultraworkers/claw-code/pull/4120)**（`#4120`）、**[MoneyPrinterTurbo（150.9K★）](https://github.com/harry0703/MoneyPrinterTurbo/pull/2003)**（`#2003` 原生供应商）、**[OmniRoute（98.3K★）](https://github.com/cheaper-inference/OmniRoute/pull/24254)**（`#24254` 内置多协议网关）、**[gpt4free（67.3K★）](https://github.com/xtekky/gpt4free/pull/3702)**（`#3702` 原生供应商）、**[中国独立开发者项目列表（63.0K★）](https://github.com/1c7/chinese-independent-developer/pull/2729)**（`#2729`）、**[Fabric（45K★）](https://github.com/danielmiessler/Fabric/pull/2497)**（`#2497` 原生供应商）、**[Awesome n8n Templates（27.0K★）](https://github.com/enescingoz/awesome-n8n-templates/pull/486)**（`#486` 工作流模板）、**[ComfyUI-Manager 官方库（17.2K★）](https://github.com/Comfy-Org/ComfyUI-Manager/pull/3804)**（`#3804` 一键安装）、**[阿里魔搭 FunClip（6.7K★）](https://github.com/modelscope/FunClip/pull/281)**（`#281` 原生预设）、**[DeepChat（6.5K★）](https://github.com/ThinkInAIXYZ/deepchat/pull/2793)**（`#2793` 原生供应商 + **[PublicProviderConf `#86`](https://github.com/ThinkInAIXYZ/PublicProviderConf/pull/86)** 云同步模型目录）、**[OpenConnector（6.5K★）](https://github.com/oomol-lab/open-connector/pull/1227)**（`#1227` 10 项异步多模态工具）、**[nanoMuse（5.0K★）](https://github.com/nano-muse/nanoMuse/pull/1133)**（`#1133` 全平台原生内置供应商）、**[LangChain 官方文档（`#9267`）](https://github.com/langchain-ai/docs/pull/9267)**（Python 与 JS 网关指南已上线 `docs.langchain.com`）、**Dify 官方插件市场双插件在架（[`athrunchen/ainestra` v1.2.0](https://marketplace.dify.ai/plugins/athrunchen/ainestra) + [`athrunchen/ainestra_multimodal`](https://marketplace.dify.ai/plugins/athrunchen/ainestra_multimodal)，`#4512`/`#4521`/`#4518`）**、**[ToolSDK MCP Registry](https://github.com/toolsdk-ai/toolsdk-mcp-registry/pull/2480)**（`#2480`/`#2489`）、**[全球官方 MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=AthrunChen)**（**5 项在架**，全量配备 MCP Prompts / 一键模板 / 客户端配置 + 5/5 Glama + 5/5 多架构 GHCR 镜像）、**TensorBlock**（4 项合入）、**Awesome MCP Servers**（4 项合入）与 **Awesome Agent Skills**（`#137`）。
- **精选审核中上游 PR（14 项高权重目标）**：**[RAGFlow（`95.9K★`，`#24249` 双维护者已 `APPROVED`）](https://github.com/infiniflow/ragflow/pull/24249)**、**[DeepTutor（`69.5K★`，`#4044`）](https://github.com/HKUDS/DeepTutor/pull/4044)**、**[LiteLLM（`66.2K★`，`#61363`）](https://github.com/BerriAI/litellm/pull/61363)**、**[ai-agent-book（`62.3K★`，`#1356`）](https://github.com/bojieli/ai-agent-book/pull/1356)**、**[Cherry Studio（`54.9K★`，`#29920` 维护者已 `APPROVED`）](https://github.com/CherryHQ/cherry-studio/pull/29920)**、**[OpenCodex（`19.2K★`，`#10303`）](https://github.com/lidge-jun/opencodex/pull/10303)**、**[Pipecat（`18.2K★`，`#7728`）](https://github.com/pipecat-ai/pipecat/pull/7728)**、**[avante.nvim（`18.2K★`，`#3511`）](https://github.com/avante-corp/avante.nvim/pull/3511)**、**models.dev（`#17861`）**、**Cline（`#16214`）**、**LobeHub（`#25670`）**、**Promptfoo（`#13545`）**、**Bifrost（`#11674`）** 与 **awesome-mcp-servers（`#24791`）**。

- 官网与公开模型列表：[ainestracloud.com/zh-hans/](https://ainestracloud.com/zh-hans/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-zh) · [隐私政策](https://ainestracloud.com/zh-hans/privacy/) · [服务条款](https://ainestracloud.com/zh-hans/terms/)
- 中文开发文档：[docs.ainestracloud.com](https://docs.ainestracloud.com/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-zh)
- 7 日实时状态监控：[ainestracloud.com/zh-hans/status/](https://ainestracloud.com/zh-hans/status/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-zh)
