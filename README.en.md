[简体中文](./README.md) · [繁體中文](./README.zh-TW.md) · [English](./README.en.md) · [日本語](./README.ja.md) · [Русский](./README.ru.md)

# Claude Code Source Deep Dive

What code runs in both a terminal session and an SDK request? These unofficial notes trace two paths through Claude Code to the same `query()` loop.

```text
main.tsx ─┬─ launchRepl() → screens/REPL.tsx ─┐
          └─ QueryEngine.ts ──────────────────┴─→ query()
```

This repository contains documentation. You can read it without installing or building anything.

## Trace a single turn

1. [Architecture](./ARCHITECTURE.en.md) — Compare how `REPL.tsx` retrieves tools and assembles the system prompt with how `QueryEngine.ts` prepares messages and transcript state.
2. [Agent loop](./MODULES/01-agent-loop-and-teams/README.en.md) — Follow tool execution, attachments and stop hooks in `query.ts` to see when the loop continues.
3. [Tools and MCP](./MODULES/05-tools-mcp-skills-and-plugins/README.en.md) — Compare the contract in `Tool.ts` with `assembleToolPool()` in `tools.ts`, which combines built-in and MCP tools.

## Reading guide

[Quick tour](./SIMPLE/README.en.md) → [Eight modules](./MODULES/README.en.md) → [Source walkthroughs](./DEEP/README.en.md)

| Question | Read in order |
| --- | --- |
| What survives the next turn? | [Compaction](./MODULES/02-planning-compaction-and-assistant/README.en.md) → [Persistent memory](./MODULES/03-persistent-memory-system/README.en.md) |
| Which tools can run? | [Tool pool](./MODULES/05-tools-mcp-skills-and-plugins/README.en.md) → [Permissions and sandboxing](./MODULES/06-permissions-sandbox-and-trust/README.en.md) |
| How are prompts built? | [Prompts and skills](./PROMPTS/README.en.md) → [Configuration](./MODULES/08-prompts-config-and-other-moats/README.en.md) |
| Which paths are conditional? | [Feature flags](./FEATURE-FLAGS/README.en.md) → [Terminal UI](./MODULES/04-buddy-voice-vim-and-terminal-ui/README.en.md) → [Remote sessions and SDK](./MODULES/07-remote-session-bridge-and-sdk/README.en.md) |

## Check a claim against the source

The upstream source is separate. In a local copy of [ChinaSiro/claude-code-sourcemap](https://github.com/ChinaSiro/claude-code-sourcemap), start in `restored-src/src/`. Search for `query(` in `screens/REPL.tsx` and `QueryEngine.ts`, compare the arguments and check the implementation in `query.ts`.

Checks involving `feature()`, GrowthBook or environment variables do not establish public availability. Interpret these names in their local code context.

`Buddy` · `KAIROS` · `PROACTIVE` · `voice` · `bridge` · `remote isolation`

[Comparisons](./COMPARISONS/README.en.md) · [Examples (in progress)](./EXAMPLES/README.en.md) · [Diagrams](./ASSETS/README.en.md) · [AI-AGENT](./AI-AGENT/)

[Disclaimer](./DISCLAIMER.en.md) · [Contributing](./CONTRIBUTING.en.md) · [Security](./SECURITY.en.md) · [MIT](./LICENSE)
