[简体中文](./README.md) · [繁體中文](./README.zh-TW.md) · [English](./README.en.md) · [日本語](./README.ja.md) · [Русский](./README.ru.md)

# Claude Code Source Deep Dive

端末からの入力と SDK からのリクエストは、どこから同じ処理を通るのでしょうか。この非公式の調査ノートでは、Claude Code の 2 つの入口から共通の `query()` ループまでをたどります。

```text
main.tsx ─┬─ launchRepl() → screens/REPL.tsx ─┐
          └─ QueryEngine.ts ──────────────────┴─→ query()
```

インストールやビルドは不要です。以下のリンクは英語版の資料に移動します。各ページから簡体字中国語版も開けます。

## 1 ターンの処理を追う

1. [アーキテクチャ図](./ARCHITECTURE.en.md) — ツールを取得してシステムプロンプトを組み立てる `REPL.tsx` と、メッセージや会話履歴を整える `QueryEngine.ts` を見比べます。
2. [エージェントループ](./MODULES/01-agent-loop-and-teams/README.en.md) — `query.ts` でツールの実行、添付データの追加、停止時のフックを追い、ループが続く条件を確認します。
3. [ツールと MCP](./MODULES/05-tools-mcp-skills-and-plugins/README.en.md) — `Tool.ts` のインターフェースを確認し、`tools.ts` の `assembleToolPool()` が組み込みツールと MCP ツールをどうまとめるかを調べます。

## テーマ別ガイド

[入門編](./SIMPLE/README.en.md) → [8 つのモジュール](./MODULES/README.en.md) → [実装の詳細](./DEEP/README.en.md)

| 疑問 | 読む順番 |
| --- | --- |
| 次のターンに何が残る？ | [コンテキストの圧縮](./MODULES/02-planning-compaction-and-assistant/README.en.md) → [永続メモリ](./MODULES/03-persistent-memory-system/README.en.md) |
| ツールの実行可否はどこで決まる？ | [ツール一覧](./MODULES/05-tools-mcp-skills-and-plugins/README.en.md) → [権限とサンドボックス](./MODULES/06-permissions-sandbox-and-trust/README.en.md) |
| プロンプトはどう組み立てる？ | [プロンプトとスキル](./PROMPTS/README.en.md) → [設定](./MODULES/08-prompts-config-and-other-moats/README.en.md) |
| どの処理に有効化の条件がある？ | [機能フラグ](./FEATURE-FLAGS/README.en.md) → [端末 UI](./MODULES/04-buddy-voice-vim-and-terminal-ui/README.en.md) → [リモートセッションと SDK](./MODULES/07-remote-session-bridge-and-sdk/README.en.md) |

## ソースでの確認方法

このリポジトリに上流のソースは含まれません。[ChinaSiro/claude-code-sourcemap](https://github.com/ChinaSiro/claude-code-sourcemap) のローカルコピーで `restored-src/src/` を開きます。`screens/REPL.tsx` と `QueryEngine.ts` で `query(` を検索し、引数を比較してから `query.ts` の実装を確認してください。

`feature()`、GrowthBook、環境変数による分岐だけでは一般公開の有無は判断できません。次の名称はコード内の文脈に沿って読んでください。

`Buddy` · `KAIROS` · `PROACTIVE` · `voice` · `bridge` · `remote isolation`

[比較メモ](./COMPARISONS/README.en.md) · [事例集（作成中）](./EXAMPLES/README.en.md) · [図表](./ASSETS/README.en.md) · [AI-AGENT](./AI-AGENT/)

[免責事項](./DISCLAIMER.en.md) · [貢献ガイド](./CONTRIBUTING.en.md) · [セキュリティ](./SECURITY.en.md) · [MIT](./LICENSE)
