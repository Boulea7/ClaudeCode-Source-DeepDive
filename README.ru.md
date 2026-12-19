[简体中文](./README.md) · [繁體中文](./README.zh-TW.md) · [English](./README.en.md) · [日本語](./README.ja.md) · [Русский](./README.ru.md)

# Claude Code Source Deep Dive

Где сходятся пути обработки запросов из терминала и из SDK? В этих неофициальных заметках о Claude Code мы проследим оба пути до общего цикла `query()`.

```text
main.tsx ─┬─ launchRepl() → screens/REPL.tsx ─┐
          └─ QueryEngine.ts ──────────────────┴─→ query()
```

Для чтения не нужно ничего устанавливать или собирать. Ссылки ведут на английские страницы, где можно переключиться на упрощённый китайский.

## Как проследить один ход диалога

1. [Схема архитектуры](./ARCHITECTURE.en.md) — Сравните, как `REPL.tsx` получает список инструментов и собирает системный промпт, а `QueryEngine.ts` подготавливает сообщения и историю сеанса.
2. [Цикл агента](./MODULES/01-agent-loop-and-teams/README.en.md) — Проследите в `query.ts` вызовы инструментов, добавление вложений и обработчики остановки. Выясните, когда цикл продолжается.
3. [Инструменты и MCP](./MODULES/05-tools-mcp-skills-and-plugins/README.en.md) — Сопоставьте интерфейс из `Tool.ts` с функцией `assembleToolPool()` из `tools.ts`, которая объединяет встроенные инструменты и инструменты MCP.

## Что читать дальше

[Краткий обзор](./SIMPLE/README.en.md) → [Восемь модулей](./MODULES/README.en.md) → [Разбор исходного кода](./DEEP/README.en.md)

| Вопрос | Порядок чтения |
| --- | --- |
| Что сохранится к следующему ходу? | [Сжатие контекста](./MODULES/02-planning-compaction-and-assistant/README.en.md) → [Долговременная память](./MODULES/03-persistent-memory-system/README.en.md) |
| Какие инструменты можно вызвать? | [Набор инструментов](./MODULES/05-tools-mcp-skills-and-plugins/README.en.md) → [Права доступа и песочница](./MODULES/06-permissions-sandbox-and-trust/README.en.md) |
| Как формируется промпт? | [Промпты и навыки](./PROMPTS/README.en.md) → [Настройки](./MODULES/08-prompts-config-and-other-moats/README.en.md) |
| Какие ветви зависят от флагов? | [Флаги функций](./FEATURE-FLAGS/README.en.md) → [Интерфейс терминала](./MODULES/04-buddy-voice-vim-and-terminal-ui/README.en.md) → [Удалённые сеансы и SDK](./MODULES/07-remote-session-bridge-and-sdk/README.en.md) |

## Как проверить выводы по исходному коду

Исходный код хранится отдельно. В локальной копии [ChinaSiro/claude-code-sourcemap](https://github.com/ChinaSiro/claude-code-sourcemap) откройте каталог `restored-src/src/`. Найдите `query(` в файлах `screens/REPL.tsx` и `QueryEngine.ts`, сравните аргументы и сверьте их с реализацией в `query.ts`.

Проверки `feature()`, GrowthBook и переменных окружения сами по себе не подтверждают доступность функции для всех. Значение следующих имён зависит от контекста в коде.

`Buddy` · `KAIROS` · `PROACTIVE` · `voice` · `bridge` · `remote isolation`

[Сравнения](./COMPARISONS/README.en.md) · [Примеры (в работе)](./EXAMPLES/README.en.md) · [Схемы](./ASSETS/README.en.md) · [AI-AGENT](./AI-AGENT/)

[Оговорки](./DISCLAIMER.en.md) · [Как внести вклад](./CONTRIBUTING.en.md) · [Безопасность](./SECURITY.en.md) · [MIT](./LICENSE)
