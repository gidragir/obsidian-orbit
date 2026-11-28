---
directory: plugins/tiling-renderer
source:
  kind: git
  blob_sha: 67510ec9ace9fc423d2b31a6a1ae378ef79c6a07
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

# Подсистема: Tiling Renderer (L1)

Подсистема `plugins/tiling-renderer` с ключевыми точками входа: plugins/tiling-renderer/package.json, plugins/tiling-renderer/src/main.ts

> **Идентификатор:** `plugins_tiling-renderer`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), plugins_tiling-renderer

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `plugins/tiling-renderer/CHANGELOG.md` | Исходный код |
| `plugins/tiling-renderer/README.md` | Исходный код |
| `plugins/tiling-renderer/manifest.json` | Исходный код |
| `plugins/tiling-renderer/package.json` | ⭐ Точка входа |
| `plugins/tiling-renderer/src/main.ts` | ⭐ Точка входа |
| `plugins/tiling-renderer/src/services/tiling-sync-service.test.ts` | Исходный код |
| `plugins/tiling-renderer/src/services/tiling-sync-service.ts` | Исходный код |
| `plugins/tiling-renderer/src/settings/settings-tab.ts` | Исходный код |
| `plugins/tiling-renderer/src/settings/settings.test.ts` | Исходный код |
| `plugins/tiling-renderer/src/settings/settings.ts` | Исходный код |
| `plugins/tiling-renderer/src/styles.css` | Исходный код |
| `plugins/tiling-renderer/tsconfig.json` | Исходный код |
| `plugins/tiling-renderer/versions.json` | Исходный код |

## 🧪 Запуск и тестирование
```bash
rtk pnpm --filter tiling-renderer test
```
