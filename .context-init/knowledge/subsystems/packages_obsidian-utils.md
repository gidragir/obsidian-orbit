---
directory: packages/obsidian-utils
source:
  kind: git
  blob_sha: 5b130746fb9927978c0527a5ba89edbfff2ca023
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

# Подсистема: Obsidian Utils (L1)

Подсистема `packages/obsidian-utils` с ключевыми точками входа: packages/obsidian-utils/package.json, packages/obsidian-utils/src/index.ts

> **Идентификатор:** `packages_obsidian-utils`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), packages_obsidian-utils

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `packages/obsidian-utils/package.json` | ⭐ Точка входа |
| `packages/obsidian-utils/src/index.test.ts` | Исходный код |
| `packages/obsidian-utils/src/index.ts` | ⭐ Точка входа |
| `packages/obsidian-utils/tsconfig.json` | Исходный код |

## 🔑 Ключевой контракт и экспорты
```text
export interface ParsedWikiLink
export function formatWikiLink(target: string, alias?: string): string
export function parseWikiLink(raw: string): ParsedWikiLink | null
export function sanitizeFileName(name: string): string
export function parseKeyValueFrontmatter(raw: string): Record<string, string>
export function formatCodeBlock( tag: string, content: string, fenceChar: '`' | '~' = '`', minFenceLength = 3 ): string
```

## 🧪 Запуск и тестирование
```bash
rtk pnpm --filter obsidian-utils test
```
