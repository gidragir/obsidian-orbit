---
directory: plugins/vault-renderer/src
source:
  kind: git
  blob_sha: 41da80a75cdf40b0f96c8ef03cb7eabb59d517fa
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

# Подсистема: Plugins Vault Renderer Src (L1)

Подсистема `plugins/vault-renderer/src` с ключевыми точками входа: plugins/vault-renderer/src/main.ts

> **Идентификатор:** `plugins_vault-renderer_src`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), plugins_vault-renderer_src

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `plugins/vault-renderer/src/adapters/canary-storage-adapter.ts` | Исходный код |
| `plugins/vault-renderer/src/adapters/community-plugins-adapter.ts` | Исходный код |
| `plugins/vault-renderer/src/adapters/dom-interaction-adapter.ts` | Исходный код |
| `plugins/vault-renderer/src/adapters/obsidian-platform-adapter.ts` | Исходный код |
| `plugins/vault-renderer/src/adapters/obsidian-plugin-adapter.ts` | Исходный код |
| `plugins/vault-renderer/src/adapters/obsidian-plugin-interceptor.ts` | Исходный код |
| `plugins/vault-renderer/src/adapters/obsidian-storage-adapter.ts` | Исходный код |
| `plugins/vault-renderer/src/main.ts` | ⭐ Точка входа |
| `plugins/vault-renderer/src/services/bootstrap-sync-service.ts` | Исходный код |
| `plugins/vault-renderer/src/services/scheduler-service.ts` | Исходный код |
| `plugins/vault-renderer/src/services/shadow-storage-service.ts` | Исходный код |
| `plugins/vault-renderer/src/services/telemetry-service.ts` | Исходный код |
| `plugins/vault-renderer/src/styles.css` | Исходный код |

## 🔑 Ключевой контракт и экспорты
```text
export class CanaryStorageAdapter
export class CommunityPluginsAdapter
export class DomInteractionAdapter
export class ObsidianPlatformAdapter
```

## 🧪 Запуск и тестирование
```bash
rtk pnpm test
```
