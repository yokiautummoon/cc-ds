# cc-ds (Claude Code - DeepSeek)

> Which Claude do you like? The open source one is the best.

**cc-ds** 是对开源 **[CCB (Claude Code Best)](https://github.com/claude-code-best/claude-code)** 的深度二次开发版本，在完整保留 CCB 能力的基础上，针对 **DeepSeek V4 Flash** 与 OpenAI 协议生态做了系统性的工程优化。

## 原版 CCB 是什么

[CCB (Claude Code Best)](https://github.com/claude-code-best/claude-code) 是 Anthropic 官方 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 的开源复原工程——实现了官方需要企业版或 Claude 账号登录才能使用的特性，并扩展了群控、ACP、Remote Control、多模型供应商兼容等能力。它是一个可自由部署、不受官方账号限制的 Claude Code 替代品。

## cc-ds 的改良

cc-ds 在 CCB 基础上，核心聚焦 **DeepSeek V4 生态与 OpenAI 协议**做了这些改进：

### 🚀 DeepSeek V4 深度优化
针对 DeepSeek V4 Flash 逐层精调请求管线，最大化性能并压低 token 消耗：

- **缓存命中率最大化** — 重构 system prompt 结构，适配 DeepSeek 缓存机制，重复请求命中缓存
- **系统提示词裁剪** — 精简内置 prompt（intro / doing-tasks / actions 去重合并），减少无效 token
- **Caveman 输出压缩** — 用紧凑通信规则替换冗长的输出效率说明，产出更精简
- **原生 vLLM Base URL 支持** — 开箱即用对接任意 vLLM 部署
- **默认快速模式** — 开箱即为低延迟优化的默认行为

### 🔌 OpenAI 协议优先
cc-ds **原生接受 OpenAI 格式的 baseurl**——任意提供 OpenAI Chat Completions 兼容接口的端点（DeepSeek、vLLM、Ollama、任意模型的 OpenAI 代理）都能直接对接，无需 Anthropic 官方账号：

```sh
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_BASE_URL=https://your-endpoint/v1
export OPENAI_API_KEY=sk-xxx
export OPENAI_MODEL=your-model-id
cc-ds
```

同时完整保留 CCB 的多供应商兼容（Anthropic 直连 / Bedrock / Vertex / Foundry / Gemini / Grok），`/login` 自由切换。

### ⚙️ env 热更新配置
构建版支持 dist 同目录 `cc-ds.env` 免重建改连接参数，优先级：**环境变量 > env 文件 > 内置默认**：

```sh
cp dist/cc-ds.env.example dist/cc-ds.env
# 编辑 dist/cc-ds.env，填入 DEEPSEEK_API_KEY 等，重启即生效
```

### 🛠 工程化改良
- **工作流引擎** — workflow 编排（parallel/pipeline/phase/log），SQLite 持久化，重启恢复与 resume
- **DAG 会话编排** — SQLite 持久化任务编排，多步骤任务自动流转
- **记忆系统** — Recall/Retain + 共享 memory.db，/dream 自动整理
- **内容缓存 + 混合检索** — Brotli 缓存 + BM25 文本检索与代码图混合
- **上下文过滤** — 意图驱动输出过滤，低相关分段替换占位符，显著省 token

### ✨ 完整保留 CCB 特性
Claude 群控、ACP 协议接入（Zed/Cursor）、Remote Control 私有部署、Langfuse 监控、Web Search/WebFetch 多引擎、Poor Mode、Channels 频道通知、微信集成、Voice Mode、Computer Use、Chrome Use 等能力全部保留。

---

## ⚡ 快速开始

### 安装版

```sh
npm i -g cc-ds

# bun 安装比较多问题，推荐 npm 装
# bun i -g cc-ds

cc-ds # 以 nodejs 打开
cc-ds-bun # 以 bun 形态打开
cc-ds update # 更新到最新版本
```

> **安装/更新失败？** 先 `npm rm -g cc-ds` 清理旧版本，再 `npm i -g cc-ds@latest`。

### 源码版

环境要求：最新版 [Bun](https://bun.sh/)（>= 1.3.11，`bun upgrade` 升级）

```bash
cd /path/to/cc-ds
bun install
bun run dev          # 开发模式，看到版本号 888 说明正确
bun run build:vite   # 构建（代码分割，产物在 dist/）
```

构建产物 bun 和 node 都可启动，发布到私有源可直接运行。

### 配置连接

运行 `cc-ds` 后输入 `/login` 选择协议（OpenAI Compatible / Anthropic Compatible / Gemini / Grok），或见上文「OpenAI 协议优先」设置环境变量。

## Feature Flags

所有功能开关通过 `FEATURE_<FLAG_NAME>=1` 环境变量启用：

```bash
FEATURE_BUDDY=1 FEATURE_FORK_SUBAGENT=1 bun run dev
```

各 Feature 详细说明见 [`docs/features/`](docs/features/)。

## 相关文档及网站

- **在线文档**: [cc-ds.agent-aura.top](https://cc-ds.agent-aura.top/) — 文档源码在 [`docs/`](docs/)
- **项目知识库 (wiki)**: [`wiki/`](wiki/) — 模块/概念/架构/决策/手册

## 许可证

本项目仅供学习研究用途。cc-ds 的所有权利归 [Anthropic](https://www.anthropic.com/) 所有。
