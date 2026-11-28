---
directory: plugins/vault-renderer/src/settings
source:
  kind: git
  blob_sha: 2042112113323327572922e56a864791faf93e07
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

# Подсистема: Vault Renderer Settings (L1)

Модуль и компоненты директории `plugins/vault-renderer/src/settings` (3 файлов)

> **Идентификатор:** `plugins_vault-renderer_settings`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), plugins_vault-renderer_settings

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `plugins/vault-renderer/src/settings/settings-tab.ts` | Исходный код |
| `plugins/vault-renderer/src/settings/settings.test.ts` | Исходный код |
| `plugins/vault-renderer/src/settings/settings.ts` | Исходный код |

## 🔑 Ключевой контракт и экспорты
```text
export interface VaultRendererHost
export class VaultRendererSettingTab extends PluginSettingTab
export const DEFAULT_SETTINGS: VaultRendererSettings =
export function normalizeSettings( loaded: unknown, installedPluginIds: readonly string[], currentlyEnabledPluginIds?: ReadonlySet<string>, currentPlatform?: PlatformType ): VaultRendererSettings
```

## 🧪 Запуск и тестирование
```bash
rtk pnpm --filter vault-renderer test
```
