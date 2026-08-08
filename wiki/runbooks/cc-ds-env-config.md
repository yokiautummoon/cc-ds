---
tags: [runbook, env, config]
module: 构建系统
parent: build-system
updated: 2026-08-07
---

# cc-ds.env 热更新配置

## 作用

dist 入口（`dist/claude` shell、`dist/claude-bun` JS）启动时读取**同目录** `cc-ds.env`，
注入 DeepSeek 默认连接参数（API Key / 模型）。无需重新构建即可改配置。

## 优先级

`环境变量` > `cc-ds.env` > 内置默认值（`DEEPSEEK_API_KEY=""`、`DEEPSEEK_MODEL=deepseek-v4-flash`、`OPENAI_MODEL=deepseek-v4-flash`）。

加载用 `??=` 赋值——**不覆盖**已存在的环境变量。

## 使用步骤

1. 构建：`bun run build:vite`（post-build 自动生成 `dist/cc-ds.env.example` 模板）
2. 复制模板：`cp dist/cc-ds.env.example dist/cc-ds.env`
3. 编辑 `dist/cc-ds.env`，填入 `DEEPSEEK_API_KEY=sk-xxx`
4. 运行 `dist/claude` 即可生效

## 安全

- `dist/` 在 `.gitignore`（第 3 行），`cc-ds.env` 也已加入 `.gitignore`（根目录防误传）
- 不要把真实 key 写进 `scripts/post-build.ts` 或任何源码（曾发生过 `sk-DB0q...` 硬编码，已移除）
- 旧 key 未进入过 git 历史（976 提交全量 grep 零命中），可放心推送
