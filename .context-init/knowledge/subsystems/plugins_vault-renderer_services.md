---
directory: plugins/vault-renderer/src/services
source:
  kind: git
  blob_sha: d5a730e51699d3dafbef88c1834095d8d40eeb9a
  commit_sha: 8dc4f0b8e7c90fe4fcfb1121e1f4762a1ef779cf
generated_by:
  component: context-init
  role: init
  model: none
freshness:
  total_entries: 4
  sampled_entries: 4
  unsampled_entries: 0
  pending_child_changes: 0
---

# Подсистема: Vault Renderer Services (L1)

Модуль и компоненты директории `plugins/vault-renderer/src/services` (4 файлов)

> **Идентификатор:** `plugins_vault-renderer_services`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), plugins_vault-renderer_services

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `plugins/vault-renderer/src/services/bootstrap-sync-service.ts` | Исходный код |
| `plugins/vault-renderer/src/services/scheduler-service.ts` | Исходный код |
| `plugins/vault-renderer/src/services/shadow-storage-service.ts` | Исходный код |
| `plugins/vault-renderer/src/services/telemetry-service.ts` | Исходный код |

## 🔑 Ключевой контракт и экспорты
```text
export class BootstrapSyncService
export class SchedulerService
export class ShadowStorageService
export class TelemetryService
```

## 🧪 Запуск и тестирование
```bash
rtk pnpm --filter vault-renderer test
```
