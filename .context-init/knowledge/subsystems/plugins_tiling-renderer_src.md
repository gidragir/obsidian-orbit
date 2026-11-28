---
directory: plugins/tiling-renderer/src
source:
  kind: git
  blob_sha: 19624ce55ad15385fe4543dec2ab539a4fde498a
  commit_sha: 8dc4f0b8e7c90fe4fcfb1121e1f4762a1ef779cf
generated_by:
  component: context-init
  role: init
  model: none
freshness:
  total_entries: 10
  sampled_entries: 10
  unsampled_entries: 0
  pending_child_changes: 0
---

# Подсистема: Plugins Tiling Renderer Src (L1)

Подсистема `plugins/tiling-renderer/src` с ключевыми точками входа: plugins/tiling-renderer/src/main.ts

> **Идентификатор:** `plugins_tiling-renderer_src`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), plugins_tiling-renderer_src

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `plugins/tiling-renderer/src/main.ts` | ⭐ Точка входа |
| `plugins/tiling-renderer/src/services/tiling-sync-service.test.ts` | Исходный код |
| `plugins/tiling-renderer/src/services/tiling-sync-service.ts` | Исходный код |
| `plugins/tiling-renderer/src/settings/settings-tab.ts` | Исходный код |
| `plugins/tiling-renderer/src/settings/settings.test.ts` | Исходный код |
| `plugins/tiling-renderer/src/settings/settings.ts` | Исходный код |
| `plugins/tiling-renderer/src/styles.css` | Исходный код |
| `plugins/tiling-renderer/src/ui/panel-dnd-controller.ts` | Исходный код |
| `plugins/tiling-renderer/src/ui/tiling-panel-renderer.ts` | Исходный код |
| `plugins/tiling-renderer/src/ui/tiling-view.ts` | Исходный код |

## 🔑 Ключевой контракт и экспорты
```text
export class TilingSyncService
export class TilingSettingTab extends DeclarativePluginSettingTab<TilingSettings>
```

## 🧪 Запуск и тестирование
```bash
rtk pnpm test
```
