[简体中文](./README.md) · [繁體中文](./README.zh-TW.md) · [English](./README.en.md) · [日本語](./README.ja.md) · [Русский](./README.ru.md)

# Claude Code Source Deep Dive

在終端機輸入訊息和透過 SDK 傳送訊息，兩者共用哪些程式碼？這份非官方研究筆記從 Claude Code 的兩個入口追到共用的 `query()` 迴圈。

```text
main.tsx ─┬─ launchRepl() → screens/REPL.tsx ─┐
          └─ QueryEngine.ts ──────────────────┴─→ query()
```

這裡收錄研究文件，閱讀時無須安裝或建置。以下連結通往英文版，各頁可切換至簡體中文。

## 追蹤一輪對話

1. [架構圖](./ARCHITECTURE.en.md) — 比較 `REPL.tsx` 如何讀取工具並組合系統提示詞，以及 `QueryEngine.ts` 如何整理訊息與工作階段紀錄。
2. [代理程式迴圈](./MODULES/01-agent-loop-and-teams/README.en.md) — 在 `query.ts` 中追蹤工具執行、附件插入與停止鉤子，找出迴圈繼續的條件。
3. [工具與 MCP](./MODULES/05-tools-mcp-skills-and-plugins/README.en.md) — 對照 `Tool.ts` 的工具介面與 `tools.ts` 的 `assembleToolPool()`，看內建工具如何與 MCP 工具合併。

## 依主題選讀

[快速入門](./SIMPLE/README.en.md) → [八個模組](./MODULES/README.en.md) → [深入閱讀原始碼](./DEEP/README.en.md)

| 問題 | 閱讀順序 |
| --- | --- |
| 下一輪會保留哪些資訊？ | [上下文壓縮](./MODULES/02-planning-compaction-and-assistant/README.en.md) → [持久記憶](./MODULES/03-persistent-memory-system/README.en.md) |
| 誰決定工具能否執行？ | [工具清單](./MODULES/05-tools-mcp-skills-and-plugins/README.en.md) → [權限與沙箱](./MODULES/06-permissions-sandbox-and-trust/README.en.md) |
| 提示詞如何產生？ | [提示詞與技能](./PROMPTS/README.en.md) → [設定](./MODULES/08-prompts-config-and-other-moats/README.en.md) |
| 哪些路徑有啟用條件？ | [功能開關](./FEATURE-FLAGS/README.en.md) → [終端機介面](./MODULES/04-buddy-voice-vim-and-terminal-ui/README.en.md) → [遠端工作階段與 SDK](./MODULES/07-remote-session-bridge-and-sdk/README.en.md) |

## 如何核對原始碼

本儲存庫未包含上游原始碼。若已有 [ChinaSiro/claude-code-sourcemap](https://github.com/ChinaSiro/claude-code-sourcemap) 的本機副本，請在 `restored-src/src/` 下的 `screens/REPL.tsx` 和 `QueryEngine.ts` 搜尋 `query(`，比較傳入的引數，再到 `query.ts` 核對實作。

光靠 `feature()`、GrowthBook 或環境變數檢查，無法判斷功能是否已公開推出。請依所在分支解讀下列名稱。

`Buddy` · `KAIROS` · `PROACTIVE` · `voice` · `bridge` · `remote isolation`

[比較筆記](./COMPARISONS/README.en.md) · [範例（撰寫中）](./EXAMPLES/README.en.md) · [圖表索引](./ASSETS/README.en.md) · [AI-AGENT](./AI-AGENT/)

[免責聲明](./DISCLAIMER.en.md) · [貢獻指南](./CONTRIBUTING.en.md) · [安全政策](./SECURITY.en.md) · [MIT](./LICENSE)
