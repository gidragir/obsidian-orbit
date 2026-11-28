---
directory: packages/types
source:
  kind: git
  blob_sha: 5a727dce41e053d7bae69fac3f48711c84822cfe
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

# Подсистема: Types (L1)

Подсистема `packages/types` с ключевыми точками входа: packages/types/package.json, packages/types/src/index.ts

> **Идентификатор:** `packages_types`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), packages_types

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `packages/types/package.json` | ⭐ Точка входа |
| `packages/types/src/index.ts` | ⭐ Точка входа |
| `packages/types/tsconfig.json` | Исходный код |

## 🔑 Ключевой контракт и экспорты
```text
export type Result<T, E = Error> = |
export function ok<T>(value: T): Result<T, never>
export function err<E = Error>(error: E): Result<never, E>
export function isOk<T, E>( result: Result<T, E> ): result is
export function isErr<T, E>( result: Result<T, E> ): result is
export interface IFileMeta
export interface HotkeyDefinition
export interface CommandDefinition
export interface NoticeOptions
```

## 🧪 Запуск и тестирование
```bash
rtk pnpm --filter types test
```
