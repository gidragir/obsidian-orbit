---
directory: packages/core
source:
  kind: git
  blob_sha: 981e594c983da2bc1ac945019d983c33fbfb88bf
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

# Подсистема: Core (L1)

Подсистема `packages/core` с ключевыми точками входа: packages/core/package.json, packages/core/src/index.ts

> **Идентификатор:** `packages_core`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), packages_core

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `packages/core/package.json` | ⭐ Точка входа |
| `packages/core/src/array.test.ts` | Исходный код |
| `packages/core/src/index.ts` | ⭐ Точка входа |
| `packages/core/src/markdown.test.ts` | Исходный код |
| `packages/core/src/markdown.ts` | Исходный код |
| `packages/core/src/path.test.ts` | Исходный код |
| `packages/core/src/path.ts` | Исходный код |
| `packages/core/src/settings.test.ts` | Исходный код |
| `packages/core/src/settings.ts` | Исходный код |
| `packages/core/src/tiling-geometry.ts` | Исходный код |
| `packages/core/src/tiling-navigation.test.ts` | Исходный код |
| `packages/core/src/tiling-splitter.test.ts` | Исходный код |
| `packages/core/src/tiling-splitter.ts` | Исходный код |
| `packages/core/src/tiling-tree.test.ts` | Исходный код |
| `packages/core/src/tiling-tree.ts` | Исходный код |

## 🔑 Ключевой контракт и экспорты
```text
export interface ParsedFrontmatter
export interface MarkdownBlock
export function parseFrontmatter(content: string): ParsedFrontmatter
export function extractFrontmatter(content: string): Record<string, string>
export function stripFrontmatter(content: string): string
export function extractCodeBlocks(content: string): ReadonlyArray<MarkdownBlock>
export function findMarkdownBlocks( content: string, blockType?: string ): ReadonlyArray<MarkdownBlock>
```

## 🧪 Запуск и тестирование
```bash
rtk pnpm --filter core test
```
