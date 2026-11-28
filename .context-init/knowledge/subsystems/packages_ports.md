---
directory: packages/ports
source:
  kind: git
  blob_sha: 03f1fb8a59312c428bd3a45677fd5defd47cfb1f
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

# Подсистема: Ports (L1)

Подсистема `packages/ports` с ключевыми точками входа: packages/ports/package.json, packages/ports/src/index.ts

> **Идентификатор:** `packages_ports`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), packages_ports

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `packages/ports/package.json` | ⭐ Точка входа |
| `packages/ports/src/index.ts` | ⭐ Точка входа |
| `packages/ports/tsconfig.json` | Исходный код |

## 🔑 Ключевой контракт и экспорты
```text
export interface IVaultPort
export interface ICommandPort
export interface ISettingsPort<T = unknown>
export interface INoticePort
export interface IClipboardPort
```

## 🧪 Запуск и тестирование
```bash
rtk pnpm --filter ports test
```
