<p align="center">
  <a href="./README.md">English</a> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <strong>日本語</strong> ·
  <a href="./README.ko.md">한국어</a>
</p>

# こんにちは、AthrunChen です 👋

モダンなコーディングエージェント（**Claude Code**、**Codex CLI**、**Cline**、**Cursor**、**OpenCode**、**DeepChat**、**LibreChat**）およびマルチモーダル制作ワークフロー向けの**ゼロ依存オープンソース開発ツール、エコシステムプラグイン（ComfyUI / n8n / Dify / Hermes Agent / SillyTavern / MCP）、最新 AI API ハンドブック**を開発しています。

以下のすべてのプロジェクトは **MIT / Apache-2.0 ライセンス**で公開されており、npm ログイン不要で `npx -y github:AthrunChen/<repo>`、`git clone`、または `github.io` サイトからすぐに利用できます。OpenAI / Anthropic 互換ゲートウェイに対応し、[Ainestra Cloud](https://ainestracloud.com/ja/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ja)（[ドキュメント](https://docs.ainestracloud.com/en/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ja) · [7日間ステータス](https://ainestracloud.com/ja/status/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ja)）向けに事前設定されています。

---

## フラッグシップ・ライブハンドブック（`github.io` ミラー）

| リポジトリ & ライブサイト | テーマ | 主な内容 |
| --- | --- | --- |
| **[ai-api-pricing-and-coding-agent-handbook](https://github.com/AthrunChen/ai-api-pricing-and-coding-agent-handbook)**（[ベンチマーク](https://athrunchen.github.io/ai-api-pricing-and-coding-agent-handbook/benchmarks/)） | AI API 料金比較 & Coding Agent トラブルシューティング | 公開トークン・キャッシュ単価の自動同期、月間コスト計算機、Claude Code / Codex / Cline / DeepChat / MCP 実践ガイド |
| **[multimodal-ai-workflow-playbook](https://github.com/AthrunChen/multimodal-ai-workflow-playbook)**（[ベンチマーク](https://athrunchen.github.io/multimodal-ai-workflow-playbook/benchmarks/)） | 画像・非同期動画・音楽・3D パイプライン | 動画の事前見積り（`/v1/videos/estimate`）、指数バックオフによる非同期ポーリング、アスペクト比早見表、ComfyUI / MCP 連携 |
| **[mcp-and-agent-gateway-field-guide](https://github.com/AthrunChen/mcp-and-agent-gateway-field-guide)**（[ベンチマーク](https://athrunchen.github.io/mcp-and-agent-gateway-field-guide/benchmarks/)） | MCP トークン予算 & マルチエージェント・ルーティング | MCP ツールスキーマの肥大化を防ぐ CI ガードレール、LangGraph / Pydantic AI / OpenAI Agents / Vercel AI SDK 向けフェイルオーバー構成 |

---

## エコシステム・プラグイン & テンプレート集

| リポジトリ | エコシステム | 内容 |
| --- | :---: | --- |
| **[comfyui-ainestra-nodes](https://github.com/AthrunChen/comfyui-ainestra-nodes)** | **ComfyUI** | **[公式 ComfyUI-Manager 掲載済](https://github.com/Comfy-Org/ComfyUI-Manager/pull/3804)**（`v1.1.1`、HTTPS 強化）：追加依存なしのカスタムノード 7 種（LLM 429 フェイルオーバー・画像・動画・音楽・3D・カタログ）＋ワークフロー JSON 5 種 |
| **[n8n-nodes-ainestra](https://github.com/AthrunChen/n8n-nodes-ainestra)** | **n8n** | **[Awesome n8n Templates（`27.0K★`、`#486`）掲載済](https://github.com/enescingoz/awesome-n8n-templates/pull/486)**（`v1.1.0`）：10 操作（429/5xx フェイルオーバー・画像・動画・音楽・3D）＋即実行ワークフロー JSON 7 種 |
| **[dify-plugin-ainestra](https://github.com/AthrunChen/dify-plugin-ainestra)** | **Dify (LLM)** | **[Dify 公式マーケットプレイス公開中](https://marketplace.dify.ai/plugins/athrunchen/ainestra)**（`v1.2.0`、[`#4512`](https://github.com/langgenius/dify-plugins/pull/4512)/[`#4521`](https://github.com/langgenius/dify-plugins/pull/4521) マージ済）：**最先端 20 モデル**（Claude 5.6 / GPT-6.3・6.2 / Gemini 4・3.8 / DeepSeek V4.1 / GLM 5.3 / Kimi K3 / Qwen 3.8 Max / MiniMax M3）＋フェイルオーバー対応 |
| **[dify-plugin-ainestra-multimodal](https://github.com/AthrunChen/dify-plugin-ainestra-multimodal)** | **Dify (Tools)** | **[Dify 公式マーケットプレイス公開中](https://marketplace.dify.ai/plugins/athrunchen/ainestra_multimodal)**（`v1.0.0`、[`#4518` マージ済](https://github.com/langgenius/dify-plugins/pull/4518)）：動画＋見積り・画像・Suno 音楽・3D・ポーリングの 6 ツール＋即実行 DSL 2 種 |
| **[hermes-provider-ainestra](https://github.com/AthrunChen/hermes-provider-ainestra)** | **Hermes Agent** | **公式 Hermes プラグインカタログ登録済**（`276.7K★` [NousResearch/hermes-agent#177076](https://github.com/NousResearch/hermes-agent/pull/177076) — `hermes plugins install ainestra`、MIT）：ルートスラグ安全な `/v1/models` フィルタリング対応 |
| **[sillytavern-ainestra-cloud](https://github.com/AthrunChen/sillytavern-ainestra-cloud)** | **SillyTavern `1.20+`** | 公式 Custom Provider API v1 拡張（`v1.0.0`、MIT、URL ワンクリック導入）：単一・複数グループ（`<route_slug>/<model>`）対応＋スコープ限定モデル名正規化ガード、コア外キー保存ゼロ |

---

## 注目のゼロインストール CLI & MCP ツール（12 MIT リポジトリ）

### Coding Agent 診断・コスト最適化

| リポジトリ | 解決する課題 | ワンライナー実行 |
| --- | --- | --- |
| **[prompt-cache-radar](https://github.com/AthrunChen/prompt-cache-radar)** | Prompt Cache ミスを引き起こす 5 つの要因を特定するローカル診断プロキシ & MCP | `npx -y github:AthrunChen/prompt-cache-radar demo` |
| **[mcp-tool-token-budget](https://github.com/AthrunChen/mcp-tool-token-budget)** | stdio MCP ツールのスキーマ・トークン消費量を監査し CI 予算を強制 | `npx -y github:AthrunChen/mcp-tool-token-budget demo` |
| **[ai-model-price-bench](https://github.com/AthrunChen/ai-model-price-bench)** | マルチモデル公開価格比較、キャッシュコスト試算、ストリーミング TTFT 計測 | `npx -y github:AthrunChen/ai-model-price-bench pricing` |
| **[coding-agent-env-setup](https://github.com/AthrunChen/coding-agent-env-setup)** | Claude Code / Codex / OpenCode / CCR / Cline / Gemini CLI 向け設定診断・自動生成 | `npx -y github:AthrunChen/coding-agent-env-setup doctor` |

### LLM ゲートウェイ検証 & 評価

| リポジトリ | 解決する課題 | ワンライナー実行 |
| --- | --- | --- |
| **[multi-agent-gateway-starter](https://github.com/AthrunChen/multi-agent-gateway-starter)** | OpenAI Agents / LangGraph / Pydantic AI / Vercel AI / Anthropic SDK 向け自動フェイルオーバー付きスターター | `npx -y github:AthrunChen/multi-agent-gateway-starter demo` |
| **[llm-gateway-smoke](https://github.com/AthrunChen/llm-gateway-smoke)** | 7 系統 API 準拠チェック、SSE TTFT、フェイルオーバー検証と JUnit XML 出力 | `npx -y github:AthrunChen/llm-gateway-smoke demo` |
| **[agent-eval-matrix](https://github.com/AthrunChen/agent-eval-matrix)** | 4 種の決定論的採点器を備えたマルチモデル比較評価ハーネス | `npx -y github:AthrunChen/agent-eval-matrix demo` |
| **[ainestra-cli](https://github.com/AthrunChen/ainestra-cli)** | `.bak` 安全バックアップ付きのワンコマンド CLI 環境設定ツール | `npx -y github:AthrunChen/ainestra-cli --help` |

### マルチモーダル・MCP・AI 動画ワークフロー

| リポジトリ | 解決する課題 | ワンライナー実行 |
| --- | --- | --- |
| **[ainestra-multimodal-mcp](https://github.com/AthrunChen/ainestra-multimodal-mcp)** | 動画・音楽・3D・画像・公開価格検索対応のゼロ依存 stdio MCP（`v1.4.0` SSRF 強化、**[公式 MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=AthrunChen)**、**[Glama 評価 A](https://glama.ai/mcp/servers/AthrunChen/ainestra-multimodal-mcp)**、ToolSDK、マルチアーチ GHCR Docker & `.mcpb`） | `docker run --rm -i ghcr.io/athrunchen/ainestra-multimodal-mcp:latest` |
| **[hyperframes-ai-assets](https://github.com/AthrunChen/hyperframes-ai-assets)** | HyperFrames 向けの宣言的 AI 素材生成、SHA-256 キャッシュ、MCP & Agent Skill | `npx -y github:AthrunChen/hyperframes-ai-assets --help` |
| **[toonflow-media-bridge](https://github.com/AthrunChen/toonflow-media-bridge)** | AI ショートドラマ向けキャラクター一貫性維持＆冪等レンダリング MCP ブリッジ | `npx -y github:AthrunChen/toonflow-media-bridge demo` |
| **[storyboard-asset-kit](https://github.com/AthrunChen/storyboard-asset-kit)** | HyperFrames / OpenMotion / Toonflow 向け AI 絵コンテ生成・検証 CLI | `npx -y github:AthrunChen/storyboard-asset-kit --help` |

---

## アップストリーム OSS への貢献

- **マージ・公開済（28 件の公式マージ / 19 外部リポジトリ・累計 880.3K+★＋LangChain 公式ドキュメント & 5/5 公式 MCP / マルチアーチ GHCR）**：**[NousResearch/hermes-agent (276.7K★)](https://github.com/NousResearch/hermes-agent/pull/177076)**、**[Claw Code (194K★)](https://github.com/ultraworkers/claw-code/pull/4120)**、**[MoneyPrinterTurbo (150.9K★)](https://github.com/harry0703/MoneyPrinterTurbo/pull/2003)**、**[gpt4free (67.3K★)](https://github.com/xtekky/gpt4free/pull/3702)**、**[Chinese Independent Developer (63.0K★)](https://github.com/1c7/chinese-independent-developer/pull/2729)**、**[Fabric (45K★)](https://github.com/danielmiessler/Fabric/pull/2497)**、**[Awesome n8n Templates (27.0K★)](https://github.com/enescingoz/awesome-n8n-templates/pull/486)**（`#486`）、**[公式 ComfyUI-Manager (17.2K★)](https://github.com/Comfy-Org/ComfyUI-Manager/pull/3804)**、**[ModelScope FunClip (6.7K★)](https://github.com/modelscope/FunClip/pull/281)**、**[DeepChat (6.5K★)](https://github.com/ThinkInAIXYZ/deepchat/pull/2793)**（＋**[PublicProviderConf `#86`](https://github.com/ThinkInAIXYZ/PublicProviderConf/pull/86)**）、**[OpenConnector (6.5K★)](https://github.com/oomol-lab/open-connector/pull/1227)**、**[nanoMuse (5.0K★)](https://github.com/nano-muse/nanoMuse/pull/1133)**（`#1133`）、**[LangChain 公式ドキュメント (`#9267`)](https://github.com/langchain-ai/docs/pull/9267)**（Python/JS ガイド公開済）、**Dify 公式マーケットプレイス（[`athrunchen/ainestra` v1.2.0](https://marketplace.dify.ai/plugins/athrunchen/ainestra) & [`athrunchen/ainestra_multimodal`](https://marketplace.dify.ai/plugins/athrunchen/ainestra_multimodal)）**、**[ToolSDK MCP Registry](https://github.com/toolsdk-ai/toolsdk-mcp-registry/pull/2480)**（`#2480`/`#2489`）、**[公式グローバル MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=AthrunChen)**（5 サーバー全種 Prompts・テンプレート・設定付＋5/5 Glama＋5/5 GHCR）、TensorBlock（4 件）、Awesome MCP/Skills（5 件）。
- **厳選レビュー中 PR（15 件）**：**[OmniRoute (`97.1K★`, `#24254`)](https://github.com/cheaper-inference/OmniRoute/pull/24254)**、**[RAGFlow (`95.9K★`, `#24249` `APPROVED`)](https://github.com/infiniflow/ragflow/pull/24249)**、**[DeepTutor (`69.5K★`, `#4044`)](https://github.com/HKUDS/DeepTutor/pull/4044)**、**[LiteLLM (`66.2K★`, `#61363`)](https://github.com/BerriAI/litellm/pull/61363)**、**[ai-agent-book (`62.3K★`, `#1356`)](https://github.com/bojieli/ai-agent-book/pull/1356)**、**[Cherry Studio (`54.9K★`, `#29920` `APPROVED`)](https://github.com/CherryHQ/cherry-studio/pull/29920)**、**[OpenCodex (`19.2K★`, `#10303`)](https://github.com/lidge-jun/opencodex/pull/10303)**、**[Pipecat (`18.2K★`, `#7728`)](https://github.com/pipecat-ai/pipecat/pull/7728)**、**[avante.nvim (`18.2K★`, `#3511`)](https://github.com/avante-corp/avante.nvim/pull/3511)**、**models.dev**、**Cline**、**LobeHub**、**Promptfoo**、**Bifrost**、**awesome-mcp-servers**。

- プラットフォーム & モデル一覧：[ainestracloud.com/ja/](https://ainestracloud.com/ja/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ja) · [Privacy Policy](https://ainestracloud.com/privacy/) · [Terms of Service](https://ainestracloud.com/terms/)
- API ドキュメント：[docs.ainestracloud.com/en/](https://docs.ainestracloud.com/en/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ja)
- ライブステータス：[ainestracloud.com/ja/status/](https://ainestracloud.com/ja/status/?utm_source=github&utm_medium=profile&utm_campaign=athrunchen-profile-ja)
