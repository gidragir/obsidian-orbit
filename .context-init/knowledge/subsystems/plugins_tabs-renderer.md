---
directory: plugins/tabs-renderer
source:
  kind: git
  blob_sha: a91497c81e2d6ab156523808e0246c6f9f91cb70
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

# Подсистема: Tabs Renderer (L1)

Подсистема `plugins/tabs-renderer` с ключевыми точками входа: plugins/tabs-renderer/package.json, plugins/tabs-renderer/src/main.ts

> **Идентификатор:** `plugins_tabs-renderer`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), plugins_tabs-renderer

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `plugins/tabs-renderer/README.md` | Исходный код |
| `plugins/tabs-renderer/package.json` | ⭐ Точка входа |
| `plugins/tabs-renderer/src/main.ts` | ⭐ Точка входа |
| `plugins/tabs-renderer/src/services/editor-service.ts` | Исходный код |
| `plugins/tabs-renderer/src/settings/settings.ts` | Исходный код |
| `plugins/tabs-renderer/src/styles.css` | Исходный код |
| `plugins/tabs-renderer/src/ui/editor/keymaps.ts` | Исходный код |
| `plugins/tabs-renderer/src/ui/editor/tab-editor.ts` | Исходный код |
| `plugins/tabs-renderer/src/ui/editor/table-menu.ts` | Исходный код |
| `plugins/tabs-renderer/src/ui/editor/toolbar.ts` | Исходный код |
| `plugins/tabs-renderer/src/ui/settings/tabs-setting-tab.ts` | Исходный код |
| `plugins/tabs-renderer/src/ui/tabs-view.ts` | Исходный код |
| `plugins/tabs-renderer/src/utils/tabs-parser.test.ts` | Исходный код |
| `plugins/tabs-renderer/src/utils/tabs-parser.ts` | Исходный код |
| `plugins/tabs-renderer/src/utils/tabs-serializer.test.ts` | Исходный код |

## 🔑 Ключевой контракт и экспорты
```text
export class EditorService
export interface TabsSettings
export const DEFAULT_SETTINGS: TabsSettings =
```

## 🧪 Запуск и тестирование
```bash
rtk pnpm --filter tabs-renderer test
```
