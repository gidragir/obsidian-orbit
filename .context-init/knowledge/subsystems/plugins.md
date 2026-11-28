---
directory: plugins
source:
  kind: git
  blob_sha: ca7707eb0c2887b9ac0ce1b2b17d604bf8e03dbe
  commit_sha: 8dc4f0b8e7c90fe4fcfb1121e1f4762a1ef779cf
generated_by:
  component: context-init
  role: init
  model: none
freshness:
  total_entries: 15
  sampled_entries: 15
  unsampled_entries: 0
  pending_child_changes: 0
---

# Подсистема: Plugins (L1)

Подсистема `plugins` с ключевыми точками входа: plugins/html-renderer/package.json, plugins/html-renderer/src/main.ts, plugins/snippet-renderer/package.json, plugins/snippet-renderer/src/main.ts

> **Идентификатор:** `plugins`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), plugins

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `plugins/html-renderer/README.md` | Исходный код |
| `plugins/html-renderer/package.json` | ⭐ Точка входа |
| `plugins/html-renderer/src/main.ts` | ⭐ Точка входа |
| `plugins/html-renderer/src/settings/settings-tab.ts` | Исходный код |
| `plugins/html-renderer/src/styles.css` | Исходный код |
| `plugins/html-renderer/src/ui/html-render-child.ts` | Исходный код |
| `plugins/html-renderer/src/utils/document-builder.test.ts` | Исходный код |
| `plugins/html-renderer/src/utils/document-builder.ts` | Исходный код |
| `plugins/snippet-renderer/README.md` | Исходный код |
| `plugins/snippet-renderer/package.json` | ⭐ Точка входа |
| `plugins/snippet-renderer/src/main.ts` | ⭐ Точка входа |
| `plugins/snippet-renderer/src/styles.css` | Исходный код |
| `plugins/snippet-renderer/src/ui/snippet-render-child.ts` | Исходный код |
| `plugins/snippet-renderer/src/utils/parser.test.ts` | Исходный код |
| `plugins/snippet-renderer/src/utils/parser.ts` | Исходный код |

## 🧪 Запуск и тестирование
```bash
rtk pnpm test
```
