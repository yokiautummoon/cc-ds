---
tags: [runbook, build, install]
module: 构建系统
parent: build-system
updated: 2026-08-08
---

# 源码构建与运行

> cc-ds 未发布到 npm，**只能从源码构建**。

## 构建

```bash
git clone https://github.com/yokiautummoon/cc-ds.git
cd cc-ds
bun install

bun run dev          # 开发模式（注入 MACRO defines），看到版本号 888 说明正确
bun run build:vite   # 生产构建（代码分割），产物在 dist/
```

## 运行

```sh
./dist/claude      # 主入口（shell，推荐）
./dist/claude-bun  # bun 直连入口（跳过 shell，启动略快）
node dist/cli-node.js   # node 兼容入口
```

## 说明

- 构建用 **Vite**（`build:vite`），产物 `dist/cli.js` + `dist/chunks/`（约 450-550 个 chunk）
- `post-build` 生成 4 个入口 + `cc-ds.env.example` 模板
- dist 被 `.gitignore` 忽略，不上传 git
- 连接参数见 [cc-ds.env 热更新配置](cc-ds-env-config.md)
