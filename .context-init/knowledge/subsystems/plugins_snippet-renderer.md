---
directory: plugins/snippet-renderer
source:
  kind: git
  blob_sha: 08b2be7e4c0217d8c8190d813bd49a543b12b0b1
  commit_sha: 8dc4f0b8e7c90fe4fcfb1121e1f4762a1ef779cf
generated_by:
  component: context-init
  role: init
  model: none
freshness:
  total_entries: 13
  sampled_entries: 13
  unsampled_entries: 0
  pending_child_changes: 0
---

# Подсистема: Snippet Renderer (L1)

Подсистема `plugins/snippet-renderer` с ключевыми точками входа: plugins/snippet-renderer/package.json, plugins/snippet-renderer/src/main.ts

> **Идентификатор:** `plugins_snippet-renderer`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), plugins_snippet-renderer

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `plugins/snippet-renderer/CHANGELOG.md` | Исходный код |
| `plugins/snippet-renderer/README.md` | Исходный код |
| `plugins/snippet-renderer/manifest.json` | Исходный код |
| `plugins/snippet-renderer/package.json` | ⭐ Точка входа |
| `plugins/snippet-renderer/src/main.ts` | ⭐ Точка входа |
| `plugins/snippet-renderer/src/styles.css` | Исходный код |
| `plugins/snippet-renderer/src/ui/snippet-render-child.ts` | Исходный код |
| `plugins/snippet-renderer/src/utils/fence.test.ts` | Исходный код |
| `plugins/snippet-renderer/src/utils/fence.ts` | Исходный код |
| `plugins/snippet-renderer/src/utils/parser.test.ts` | Исходный код |
| `plugins/snippet-renderer/src/utils/parser.ts` | Исходный код |
| `plugins/snippet-renderer/tsconfig.json` | Исходный код |
| `plugins/snippet-renderer/versions.json` | Исходный код |

## 🧪 Запуск и тестирование
```bash
rtk pnpm --filter snippet-renderer test
```
