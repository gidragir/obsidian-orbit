---
directory: packages/adapters
source:
  kind: git
  blob_sha: 5364b2df5ff758391e395fb1e9e7eefac31afb5a
  commit_sha: 8dc4f0b8e7c90fe4fcfb1121e1f4762a1ef779cf
generated_by:
  component: context-init
  role: init
  model: none
freshness:
  total_entries: 11
  sampled_entries: 11
  unsampled_entries: 0
  pending_child_changes: 0
---

# Подсистема: Adapters (L1)

Подсистема `packages/adapters` с ключевыми точками входа: packages/adapters/package.json, packages/adapters/src/index.ts

> **Идентификатор:** `packages_adapters`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), packages_adapters

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `packages/adapters/package.json` | ⭐ Точка входа |
| `packages/adapters/src/clipboard.ts` | Исходный код |
| `packages/adapters/src/command.ts` | Исходный код |
| `packages/adapters/src/debounced-file-sync.ts` | Исходный код |
| `packages/adapters/src/declarative-setting-tab.ts` | Исходный код |
| `packages/adapters/src/editor.ts` | Исходный код |
| `packages/adapters/src/index.ts` | ⭐ Точка входа |
| `packages/adapters/src/notice.ts` | Исходный код |
| `packages/adapters/src/settings.ts` | Исходный код |
| `packages/adapters/src/vault.ts` | Исходный код |
| `packages/adapters/tsconfig.json` | Исходный код |

## 🔑 Ключевой контракт и экспорты
```text
export class ClipboardAdapter implements IClipboardPort
export class ObsidianCommandAdapter implements ICommandPort
export interface DebouncedWorkspaceFileAdapterOptions
export class DebouncedWorkspaceFileAdapter
```

## 🧪 Запуск и тестирование
```bash
rtk pnpm --filter adapters test
```
