---
directory: packages/ui
source:
  kind: git
  blob_sha: b7c06c61b90514e402449c4073ceed9c0272d3f9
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

# Подсистема: Ui (L1)

Подсистема `packages/ui` с ключевыми точками входа: packages/ui/package.json, packages/ui/src/index.ts

> **Идентификатор:** `packages_ui`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), packages_ui

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `packages/ui/package.json` | ⭐ Точка входа |
| `packages/ui/src/dnd/dnd-controller.ts` | Исходный код |
| `packages/ui/src/dnd/drop-zone.ts` | Исходный код |
| `packages/ui/src/dnd/list-drop.test.ts` | Исходный код |
| `packages/ui/src/dnd/list-drop.ts` | Исходный код |
| `packages/ui/src/editor/code-editor.ts` | Исходный код |
| `packages/ui/src/editor/editor-keymaps.ts` | Исходный код |
| `packages/ui/src/editor/editor-theme.ts` | Исходный код |
| `packages/ui/src/editor/editor-toolbar.ts` | Исходный код |
| `packages/ui/src/editor/split-editor-modal.ts` | Исходный код |
| `packages/ui/src/editor/table-menu.ts` | Исходный код |
| `packages/ui/src/index.ts` | ⭐ Точка входа |
| `packages/ui/src/preview/link-handler.ts` | Исходный код |
| `packages/ui/src/splitter/splitter-controller.ts` | Исходный код |
| `packages/ui/src/styles.css` | Исходный код |

## 🔑 Ключевой контракт и экспорты
```text
export interface DndControllerOptions<TId extends string | number, TZone>
export class DndController<TId extends string | number, TZone>
export type DropZone2D = 'top' | 'bottom' | 'left' | 'right' | 'center' export interface DropZone2DThresholds
export function computeDropZone2D( rect: DOMRect |
```

## 🧪 Запуск и тестирование
```bash
rtk pnpm --filter ui test
```
