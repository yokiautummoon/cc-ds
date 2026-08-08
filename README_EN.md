# cc-ds (Claude Code - DeepSeek)

[**中文**](README.md) | **English**

> Which Claude do you like? The open source one is the best.

**cc-ds** is a deep second-generation fork of the open-source **[CCB (Claude Code Best)](https://github.com/claude-code-best/claude-code)**. It keeps all of CCB's capabilities while adding systematic engineering optimizations for the **DeepSeek V4 Flash** ecosystem and OpenAI protocols.

## What is the original CCB

[CCB (Claude Code Best)](https://github.com/claude-code-best/claude-code) is an open-source restoration of Anthropic's official [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — implementing features that require the official enterprise tier or a Claude account login, and extending with cluster control, ACP, Remote Control, multi-provider compatibility, and more. It's a freely deployable, account-free alternative to Claude Code.

## What cc-ds improves

cc-ds focuses on the **DeepSeek V4 ecosystem and OpenAI protocols**, building on top of CCB:

### 🚀 DeepSeek V4 deep optimization
The request pipeline is tuned layer-by-layer for DeepSeek V4 Flash, maximizing performance and cutting token usage:

- **Maximize cache hit rate** — restructured system prompt to match DeepSeek's cache mechanism; repeated requests hit cache
- **System prompt pruning** — streamlined built-in prompts (intro / doing-tasks / actions de-duplicated and merged) to cut wasted tokens
- **Caveman output compression** — replaces verbose output-efficiency instructions with compact communication rules for terser output
- **Native vLLM Base URL support** — connects out of the box to any vLLM deployment
- **Default fast mode** — low-latency-optimized defaults out of the box

### 🔌 OpenAI-protocol first
cc-ds **natively accepts OpenAI-format base URLs** — any endpoint exposing an OpenAI Chat Completions-compatible interface (DeepSeek, vLLM, Ollama, OpenAI proxies for any model) connects directly, with no Anthropic account required:

```sh
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_BASE_URL=https://your-endpoint/v1
export OPENAI_API_KEY=sk-xxx
export OPENAI_MODEL=your-model-id
cc-ds
```

Full multi-provider support from CCB is preserved (Anthropic direct / Bedrock / Vertex / Foundry / Gemini / Grok), switchable via `/login`.

### ⚙️ Hot-reload env config
The built version reads a `cc-ds.env` next to dist — change connection params without rebuilding. Priority: **env var > env file > built-in default**:

```sh
cp dist/cc-ds.env.example dist/cc-ds.env
# edit dist/cc-ds.env, fill in DEEPSEEK_API_KEY etc., restart to apply
```

### 🛠 Engineering improvements
- **Workflow engine** — workflow orchestration (parallel/pipeline/phase/log), SQLite persistence, restart recovery & resume
- **DAG sessions** — SQLite-persisted task orchestration, automatic multi-step flow
- **Memory system** — Recall/Retain + shared memory.db, /dream auto-organizes
- **Content cache + hybrid search** — Brotli cache + BM25 text & code-graph hybrid
- **Context filtering** — intent-driven output filtering, placeholder substitution for low-relevance segments, big token savings

### ✨ Full CCB features preserved
Claude cluster control, ACP integration (Zed/Cursor), Remote Control self-hosting, Langfuse monitoring, Web Search/WebFetch engines, Poor Mode, Channels notifications, WeChat integration, Voice Mode, Computer Use, Chrome Use — all kept.

---

## ⚡ Quick Start (build from source)

> **Note**: cc-ds is built from source only — it is **not published to npm**. You must compile it from this repository.

Prerequisites: latest [Bun](https://bun.sh/) (>= 1.3.11, run `bun upgrade`)

```bash
git clone https://github.com/yokiautummoon/cc-ds.git
cd cc-ds
bun install

bun run dev          # dev mode — version 888 means it works
bun run build:vite   # build (code splitting, output to dist/)
```

The build output runs on both Bun and Node.js:

```sh
./dist/claude      # launch with nodejs
./dist/claude-bun  # launch with bun
```

```bash
cd /path/to/cc-ds
bun install
bun run dev          # dev mode — version 888 means it works
bun run build:vite   # build (code splitting, output to dist/)
```

The build output runs on both Bun and Node.js — publish to a private registry and run directly.

### Configure connection

Run `cc-ds` and enter `/login` to pick a protocol (OpenAI Compatible / Anthropic Compatible / Gemini / Grok), or set env vars as shown in "OpenAI-protocol first".

## Feature Flags

All feature toggles are enabled via `FEATURE_<FLAG_NAME>=1` environment variables:

```bash
FEATURE_BUDDY=1 FEATURE_FORK_SUBAGENT=1 bun run dev
```

See [`docs/features/`](docs/features/) for details.

## Documentation & Links

- **Online docs**: [cc-ds.agent-aura.top](https://cc-ds.agent-aura.top/) — source in [`docs/`](docs/)
- **Project wiki**: [`wiki/`](wiki/) — modules/concepts/architecture/decisions/runbooks

## License

This project is for educational and research purposes only. All rights to cc-ds belong to [Anthropic](https://www.anthropic.com/).
