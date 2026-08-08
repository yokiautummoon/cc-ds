# wiki 索引

> 人与 agent 共用的项目知识库。索引常新，页面按需。历史见 `_log.md`，当前进展见 `status/`。
> 模块页 frontmatter 的 `depends_on` 表达有向依赖，正文链接为自由关联。

## 模块

- [查询循环（query loop）](modules/query-loop.md) — query() 发送消息、处理流式响应与工具调用的核心循环；QueryEngine 高层编排
- [API 层](modules/api-layer.md) — Anthropic SDK 流式客户端 + 7 provider（firstParty/bedrock/vertex/foundry/openai/gemini/grok）
- [工具系统](modules/tool-system.md) — Tool 类型定义、注册表、CORE_TOOLS 白名单与延迟工具加载
- [内置工具集](modules/builtin-tools.md) — 60+ 工具实现（文件/Shell/Agent/Web/调度/发现等），`@cc-ds/builtin-tools` 包
- [WebFetch 引擎化重构](modules/web-fetch-engines.md) — http/playwright/tavily 三引擎 + 串行回退 + 内容清洗/抽取管道
- [WebSearch 多适配器](modules/web-search-adapters.md) — Tavily/Brave/Bing/DDG/Exa/Google Image 等适配器统一接口
- [DAG 会话编排](modules/dag-sessions.md) — SQLite 持久化任务编排（DagSessionCreate/DagAppend/DagSessionGet），支持重启恢复
- [记忆系统](modules/memory-system.md) — Recall/Retain 工具 + 共享 memory.db（项目隔离键）
- [上下文过滤](modules/context-filter.md) — 意图驱动的工具输出过滤，低相关分段替换占位符省上下文
- [内容缓存与混合检索](modules/content-cache-hybrid-search.md) — Brotli 内容缓存 + BM25 文本检索与代码图混合
- [MCP 客户端](modules/mcp-client.md) — MCP 客户端库与 MCPTool
- [ACP 协议](modules/acp.md) — ACP agent 实现 + acp-link 代理服务器
- [Remote Control Server](modules/remote-control-server.md) — 自托管 RCS + Web UI（React 19 + Vite + Radix UI）
- [兼容层（OpenAI/Gemini/Grok）](modules/compat-layers.md) — 流适配器模式，第三方 API 转 Anthropic 内部格式
- [Ink UI 框架](modules/ink-framework.md) — 自定义 Ink fork（components/hooks/keybindings/theme）
- [Feature Flag 系统](modules/feature-flags.md) — `feature()` 编译期标志，dev/build 各自默认启用列表
- [构建系统](modules/build-system.md) — Bun.build 代码分割 + Vite 备选管线 + post-build 补丁
- [穷鬼模式](modules/poor-mode.md) — `/poor` 预算模式，跳过 extract_memories 等省 token

## 关键概念

- [span](concepts/span.md) — 跟踪单元（术语定义见 theory 页）
- [context-filter](concepts/context-filter.md) — 意图驱动输出过滤（详见模块页）

## 关键原理

- [WebFetch 回退原理](theory/web-fetch-fallback.md) — 引擎串行回退的触发与顺序逻辑
- [BM25 混合检索原理](theory/bm25-hybrid.md) — TF-IDF/BM25 打分与代码图合并

## 当前进展

- [status](status/index.md) — 当前快照（待办/已知缺口/下一步）

## 实验与基准

- [experiments](experiments/index.md) — 实验记录索引

## 决策

- [decisions](decisions/index.md) — 关键架构决策记录

## 手册

- [runbooks](runbooks/index.md) — 运维手册索引

## 坑

- [pitfalls](pitfalls/index.md) — 常见坑索引

## 参考

- [references](references/index.md) — 来源与文献索引

## 架构

- [architecture](architecture/overview.md) — 总体架构概览
