# DeepSeek V4 Cache Optimization + Caveman Integration - Design

## Overview

Optimize cc-ds for DeepSeek V4 Flash: cache hit rate maximization, system prompt pruning, caveman-style output compression, native vLLM base URL support, and default fast mode.

## Architecture

Three independent layers modify the request pipeline:

```
User Input
  → buildSystemPrompt() [pruned + caveman]
    → buildSystemPromptBlocks() [strip Anthropic cache_control for DS]
      → OpenAI-compatible send() [base_url, fast_mode]
        → DeepSeek API / vLLM
```

### Layer 1: System Prompt Pruning + Caveman (src/constants/prompts.ts)

**Changes:**

1. `getSimpleIntroSection()` — collapse to ~2 lines
2. `getSimpleDoingTasksSection()` — merge into `getActionsSection()`, remove overlap
3. `getActionsSection()` — absorb into Doing tasks as a subsection
4. `getOutputEfficiencySection()` — **replace entirely** with caveman aggressive compression rules
5. Remove `getSimpleSystemSection()` bullet redundancy (tool categories, execute flow)

**Caveman fixed instruction** (replaces `getOutputEfficiencySection()`):

```
# Communication style

Respond concise. No filler, no narration, no pleasantries.

- Drop: a/an/the, filler words (just/really/basically/actually/simply),
  hedging, pleasantries (sure/certainly/of course)
- Fragments OK. Short synonyms (big not "extensive", fix not "implement a
  solution for")
- No tool-call narration, no decorative tables/emoji, no dumping raw error
  logs unless asked
- Standard acronyms OK (DB/API/HTTP); never invent abbreviations reader
  can't decode
- Technical terms exact. Code blocks unchanged. Errors quoted exact.

Keep user's language. Compress style, not language.

Does NOT apply to code/commits/PR descriptions — write those normal.
```

### Layer 2: DeepSeek Cache Optimizer (src/services/api/claude.ts)

**Changes:**

1. Detect DeepSeek provider → skip `cache_control` attachment in `buildSystemPromptBlocks()`
2. Ensure all session-variant content stays after `SYSTEM_PROMPT_DYNAMIC_BOUNDARY`
3. Add DeepSeek-specific cache metrics logging in response handler

### Layer 3: Base URL + Fast Mode (src/services/api/openai/)

**Changes:**

1. Add `DEEPSEEK_BASE_URL` + `DEEPSEEK_API_KEY` env var detection — when both set, auto-activate DeepSeek mode
2. Normalize `/v1/chat/completions` suffix in `DEEPSEEK_BASE_URL` for broad compatibility
3. Default `model` to `deepseek-v4-flash[1m]` when DeepSeek configured
4. Default fast mode (no `thinking`) for DeepSeek; enable via `OPENAI_ENABLE_THINKING=1`

## Key env vars

| Variable | Default | Purpose |
|----------|---------|---------|
| `DEEPSEEK_BASE_URL` + `DEEPSEEK_API_KEY` | — | both must be set to activate DeepSeek mode |
| `DEEPSEEK_BASE_URL` | `https://api.deepseek.com/v1` | vLLM or custom endpoint (supports `/v1/chat/completions` suffix) |
| `DEEPSEEK_API_KEY` | — | DeepSeek API key |
| `DEEPSEEK_MODEL` | `deepseek-v4-flash[1m]` | override model name |

## Files to modify

| File | Change |
|------|--------|
| `src/constants/prompts.ts` | Prune sections, replace output efficiency with caveman |
| `src/constants/systemPromptSections.ts` | Add DeepSeek-aware caching flag |
| `src/services/api/claude.ts` | Skip cache_control for DeepSeek |
| `src/services/api/openai/client.ts` | Add DEEPSEEK_BASE_URL support |
| `src/services/api/openai/index.ts` | Default fast mode for DeepSeek |
| `src/utils/model/providers.ts` | Register deepseek provider shortcut |

## Token savings estimate

| Source | Current | After | Savings |
|--------|---------|-------|---------|
| System prompt (static) | ~1200 tokens | ~700 tokens | ~40% |
| Output (per turn) | ~500 tokens | ~150 tokens | ~70% (caveman) |
| Cache hit rate | ~0% (no DS cache optimization) | ~60-80% | 98% cost on input |

## DeepSeek Cache Prefix Units (no query.ts changes needed)

DeepSeek's disk KV cache creates **multiple cache prefix units per request** — one at every "end of user input" and "end of model output" boundary. This means cache hits are **incremental, not all-or-nothing**:

```
[sys] → end of user input → 单元 A
[sys, u1] → end of user input → 单元 B
[sys, u1, a1] → end of model output → 单元 C
[sys, u1, a1, t1] → end of user input → 单元 D
[sys, u1, a1, t1, u2] → end of user input → 单元 E
```

If a tool result (t1) is truncated between turns:
- 单元 A/B/C (system prompt + user msg + assistant) → **still cached** ✓
- 单元 D/E onward (truncated result + later messages) → **miss** ✗

**Compaction operations (`applyToolResultBudget`, `snipCompact`, `microcompact`, `autoCompact`) are left unchanged.** They only invalidate cache for the specific tool result and subsequent messages, while earlier segments (system prompt, earlier turns) remain cached. The context window savings from compaction far outweigh the partial cache loss.

## Generational Pruning (src/query.ts)

Based on OpenCode's proven approach — pruning old tool result content from 3+ turns ago reduces total cost ~30% (OpenCode reports 97-99% cache hit with this strategy).

Added in `query.ts` — when `DEEPSEEK_BASE_URL + DEEPSEEK_API_KEY` are set:

- If conversation has 6+ user messages, check tool results from 3+ generations ago
- Replace large (>300 char) old tool result bodies with `[tool_result: <id>, <first_line>]`
- **Recent 3 generations are untouched** — their cache units remain intact
- Only old tool result content is truncated, message structure is preserved
- System prompt + recent turns' cache prefix units continue to hit

```
Before:  [tool_result] 12KB of file contents from 5 turns ago
After:   [tool_result: read_file, src/main.ts, ...]
```

This is NOT auto-compact — no message removal or summarization, only content truncation. The cache impact is localized to the specific tool result units that get truncated; everything else still hits.

For large tool results (>500 chars), the pruning calls `/usr/bin/dss` (the user's DeepSeek summarization script) for smart compression instead of simple truncation. `dss` sends the content to DeepSeek with a compression system prompt that preserves technical details while removing fluff. Falls back to simple truncation if `dss` is unavailable or fails.

## Exclusions

- No changes to tool implementations
- No Anthropic-only code removal
- No schema/database changes
