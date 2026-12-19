[简体中文](./README.md) · [繁體中文](./README.zh-TW.md) · [English](./README.en.md) · [日本語](./README.ja.md) · [Русский](./README.ru.md)

# Claude Code Source Deep Dive

在终端输入一句话，与通过 SDK 发送同一条消息，两种方式会用到哪些相同的代码？这份非官方研究笔记沿着 Claude Code 的两个入口，追到它们共用的 `query()` 循环。

```text
main.tsx ─┬─ launchRepl() → screens/REPL.tsx ─┐
          └─ QueryEngine.ts ──────────────────┴─→ query()
```

这里收录研究文档，阅读无需安装或构建。

## 跟踪一轮对话

1. [架构图](./ARCHITECTURE.md) — 对照 `REPL.tsx` 如何读取工具和组装系统提示词，以及 `QueryEngine.ts` 如何准备消息与会话记录。
2. [智能体循环](./MODULES/01-agent-loop-and-teams/README.md) — 在 `query.ts` 中追踪工具执行、附件注入与停止钩子，找出循环继续的条件。
3. [工具与 MCP](./MODULES/05-tools-mcp-skills-and-plugins/README.md) — 对照 `Tool.ts` 中的工具接口与 `tools.ts` 中的 `assembleToolPool()`，看内建工具如何与 MCP 工具合并。

## 按问题选读

[快速入门](./SIMPLE/README.md) → [八个模块](./MODULES/README.md) → [源码精读](./DEEP/README.md)

| 问题 | 阅读顺序 |
| --- | --- |
| 下一轮还能看到什么？ | [上下文压缩](./MODULES/02-planning-compaction-and-assistant/README.md) → [持久记忆](./MODULES/03-persistent-memory-system/README.md) |
| 谁决定工具能否执行？ | [工具池](./MODULES/05-tools-mcp-skills-and-plugins/README.md) → [权限与沙箱](./MODULES/06-permissions-sandbox-and-trust/README.md) |
| 提示词如何生成？ | [提示词与技能](./PROMPTS/README.md) → [配置](./MODULES/08-prompts-config-and-other-moats/README.md) |
| 哪些路径有启用条件？ | [功能开关](./FEATURE-FLAGS/README.md) → [终端界面](./MODULES/04-buddy-voice-vim-and-terminal-ui/README.md) → [远程会话与 SDK](./MODULES/07-remote-session-bridge-and-sdk/README.md) |

## 如何核对源码

本仓库不含上游源码。若有 [ChinaSiro/claude-code-sourcemap](https://github.com/ChinaSiro/claude-code-sourcemap) 的本地副本，可在其 `restored-src/src/` 下搜索 `screens/REPL.tsx` 与 `QueryEngine.ts` 中的 `query(`，对照调用参数，再到 `query.ts` 核对实现。

仅凭 `feature()`、GrowthBook 或环境变量检查，无法判断功能是否已公开发布。请结合所在分支理解以下名称。

`Buddy` · `KAIROS` · `PROACTIVE` · `voice` · `bridge` · `remote isolation`

[对比笔记](./COMPARISONS/README.md) · [示例（编写中）](./EXAMPLES/README.md) · [图表索引](./ASSETS/README.md) · [AI-AGENT](./AI-AGENT/)

[免责声明](./DISCLAIMER.md) · [贡献指南](./CONTRIBUTING.md) · [安全政策](./SECURITY.md) · [MIT](./LICENSE)
