---
directory: plugins/html-renderer
source:
  kind: git
  blob_sha: 9e90234ccdf65b7b4f6de95eb421c961a324921a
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

# Подсистема: Html Renderer (L1)

Подсистема `plugins/html-renderer` с ключевыми точками входа: plugins/html-renderer/package.json, plugins/html-renderer/src/main.ts

> **Идентификатор:** `plugins_html-renderer`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), plugins_html-renderer

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `plugins/html-renderer/CHANGELOG.md` | Исходный код |
| `plugins/html-renderer/README.md` | Исходный код |
| `plugins/html-renderer/package.json` | ⭐ Точка входа |
| `plugins/html-renderer/src/main.ts` | ⭐ Точка входа |
| `plugins/html-renderer/src/services/content-loader.ts` | Исходный код |
| `plugins/html-renderer/src/services/theme-service.ts` | Исходный код |
| `plugins/html-renderer/src/settings/settings-tab.ts` | Исходный код |
| `plugins/html-renderer/src/settings/settings.ts` | Исходный код |
| `plugins/html-renderer/src/styles.css` | Исходный код |
| `plugins/html-renderer/src/ui/html-render-child.ts` | Исходный код |
| `plugins/html-renderer/src/utils/document-builder.test.ts` | Исходный код |
| `plugins/html-renderer/src/utils/document-builder.ts` | Исходный код |
| `plugins/html-renderer/src/utils/sandbox.test.ts` | Исходный код |
| `plugins/html-renderer/src/utils/source-parser.test.ts` | Исходный код |
| `plugins/html-renderer/src/utils/source-parser.ts` | Исходный код |

## 🔑 Ключевой контракт и экспорты
```text
export class ContentLoader
```

## 🧪 Запуск и тестирование
```bash
rtk pnpm --filter html-renderer test
```
