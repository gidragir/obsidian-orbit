# 🛠 Справочник команд: obsidian-orbit (L2)

> Автоматически извлечено из конфигурации проекта (TypeScript / JavaScript (Node/Bun/Deno))

## Стандартные команды жизненного цикла

| Задача | Команда |
| :--- | :--- |
| **Сборка** | `rtk pnpm run build` |
| **Тестирование** | `rtk pnpm test` |
| **Линтинг** | `rtk pnpm run lint` |
| **Форматирование** | `rtk pnpm run format` |
| **Запуск** | `rtk pnpm run dev` |

## Пользовательские скрипты и задачи

| Скрипт | Выполняемая команда |
| :--- | :--- |
| `check` | `rtk biome check . && turbo run typecheck test build` |
| `change` | `rtk changeset` |
| `dev` | `rtk tsx scripts/link-vault.ts && turbo run dev` |
| `test` | `rtk vitest run` |
| `release` | `rtk turbo run build && tsx scripts/deploy-downstream.ts` |
| `release:merge` | `rtk tsx scripts/merge-release-pr.ts` |
| `ai:context` | `rtk tsx scripts/generate-ai-context.ts` |
| `runner` | `mise (task runner)` |
| `typecheck` | `rtk turbo run typecheck` |
| `version:bump` | `rtk changeset version && tsx scripts/sync-versions.ts && pnpm install --no-frozen-lockfile` |
| `build` | `rtk turbo run build` |
| `lint` | `rtk biome check --write .` |
| `format` | `rtk biome format --write .` |
| `vault:link` | `rtk tsx scripts/link-vault.ts` |
| `ai:context:all` | `rtk tsx scripts/generate-ai-context.ts --all` |

## Быстрый запуск
```bash
rtk pnpm run build
rtk pnpm test
```
