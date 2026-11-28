---
directory: plugins/tiling-renderer/src/ui
source:
  kind: git
  blob_sha: fb1a739f68f7e6c6407dee63d99f8ad437ebf594
  commit_sha: 8dc4f0b8e7c90fe4fcfb1121e1f4762a1ef779cf
generated_by:
  component: context-init
  role: init
  model: none
freshness:
  total_entries: 3
  sampled_entries: 3
  unsampled_entries: 0
  pending_child_changes: 0
---

# Подсистема: Tiling Renderer Ui (L1)

Модуль и компоненты директории `plugins/tiling-renderer/src/ui` (3 файлов)

> **Идентификатор:** `plugins_tiling-renderer_ui`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), plugins_tiling-renderer_ui

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `plugins/tiling-renderer/src/ui/panel-dnd-controller.ts` | Исходный код |
| `plugins/tiling-renderer/src/ui/tiling-panel-renderer.ts` | Исходный код |
| `plugins/tiling-renderer/src/ui/tiling-view.ts` | Исходный код |

## 🔑 Ключевой контракт и экспорты
```text
export const TILING_DND_MIME = 'application/x-orbit-tiling-panel' const INDICATOR_CLS = 'orbit-tiling-drop-indicator' export type PanelDndController = DndController<string, DropZonePosition> export interface PanelDndOptions
export function createPanelDndController(options: PanelDndOptions): PanelDndController
export interface TilingPanelHost
export class TilingPanelRenderer
export const TILING_VIEW_TYPE = 'orbit-tiling-view' export interface TilingLayoutHost
export class TilingView extends ItemView implements TilingPanelHost
```

## 🧪 Запуск и тестирование
```bash
rtk pnpm --filter tiling-renderer test
```
