---
directory: plugins/vault-renderer
source:
  kind: git
  blob_sha: 8235f66437da9a45672c215e9715e276743f65b4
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

# Подсистема: Vault Renderer (L1)

Подсистема `plugins/vault-renderer` с ключевыми точками входа: plugins/vault-renderer/package.json, plugins/vault-renderer/src/main.ts

> **Идентификатор:** `plugins_vault-renderer`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), plugins_vault-renderer

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `plugins/vault-renderer/CHANGELOG.md` | Исходный код |
| `plugins/vault-renderer/README.md` | Исходный код |
| `plugins/vault-renderer/manifest.json` | Исходный код |
| `plugins/vault-renderer/package.json` | ⭐ Точка входа |
| `plugins/vault-renderer/src/adapters/canary-storage-adapter.ts` | Исходный код |
| `plugins/vault-renderer/src/adapters/community-plugins-adapter.ts` | Исходный код |
| `plugins/vault-renderer/src/adapters/dom-interaction-adapter.ts` | Исходный код |
| `plugins/vault-renderer/src/adapters/obsidian-platform-adapter.ts` | Исходный код |
| `plugins/vault-renderer/src/adapters/obsidian-plugin-adapter.ts` | Исходный код |
| `plugins/vault-renderer/src/adapters/obsidian-plugin-interceptor.ts` | Исходный код |
| `plugins/vault-renderer/src/adapters/obsidian-storage-adapter.ts` | Исходный код |
| `plugins/vault-renderer/src/main.ts` | ⭐ Точка входа |
| `plugins/vault-renderer/src/styles.css` | Исходный код |
| `plugins/vault-renderer/tsconfig.json` | Исходный код |
| `plugins/vault-renderer/versions.json` | Исходный код |

## 🧪 Запуск и тестирование
```bash
rtk pnpm --filter vault-renderer test
```
