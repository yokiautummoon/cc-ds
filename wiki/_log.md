# 变更日志

## [2026-08-06] ingest | 首次初始化骨架

- 创建 wiki 骨架与全部占位页。
- 索引新增模块：WebFetch 引擎化重构、WebSearch 多适配器（Tavily/Brave/Bing/DDG/Exa/Google Image）、DAG 会话编排、记忆系统（Recall/Retain）、context-filter 上下文过滤、contentCache/hybridSearch、穷鬼模式。
- 基于 CLAUDE.md 架构知识收录既有核心模块（query-loop、api-layer、tool-system、builtin-tools、acp、rcs、compat-layers、ink-framework、feature-flags、build-system）。
- 同步更新 CLAUDE.md 概要节（新增）。

## [2026-08-06] 全局改名 claude-code-best → cc-ds

- workspace scope：`@claude-code-best/*` → `@cc-ds/*`（agent-tools / builtin-tools / mcp-client / weixin / workflow-engine 5 包）
- 根包名：`claude-code-best` → `cc-ds`；bin：`ccb`/`ccb-bun` → `cc-ds`/`cc-ds-bun`（删除 `claude-code-best` 别名）
- 用户可见品牌："Claude Code" → "cc-ds"（欢迎语、边框标题、onboarding、prompt 文本等）
- README.md / README_EN.md 标题更新
- 保留未改：外部 GitHub URL（PRODUCT_URL、badge、issue 模板）、`CLAUDE_CODE_*` 环境变量、`settings.ccbMode` 配置键、dist 产物入口名（用户指示暂不改）

## [2026-08-07] env 配置热更新方案

- `scripts/post-build.ts`：移除硬编码 DeepSeek API Key（原 `sk-DB0q...`，曾随 git 泄露风险）
- 生成入口（dist/claude shell + dist/claude-bun）启动时加载同目录 `cc-ds.env`（若存在），热更新配置
- 生成 `cc-ds.env.example` 配置模板（dist 被 gitignore，不上传）
- 配置优先级：环境变量 > cc-ds.env > 内置默认（BASE_URL/MODEL）
## [2026-08-07] ingest | cc-ds.env 配置 runbook + gitignore 补忽略
