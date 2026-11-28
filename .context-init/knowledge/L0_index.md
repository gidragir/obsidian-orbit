# 🗺 Карта архитектуры: obsidian-orbit (L0)

> **Стек:** TypeScript / JavaScript (Node/Bun/Deno) | **Обновлено:** 2026-11-01
> **Описание:** Author: **gidragir**

## 🚪 Точки входа (Root Entrypoints)
- `package.json`
- `mise.toml`

## ⚡️ Быстрые команды
```bash
# Сборка
rtk pnpm run build

# Тесты
rtk pnpm test

# Линтер
rtk pnpm run lint

# Запуск
rtk pnpm run dev

```

## 🧩 Каталог подсистем (L1)

| Подсистема | Роль / Назначение | Точки входа | L1 Карточка |
| :--- | :--- | :--- | :--- |
| **Adapters** | Подсистема `packages/adapters` с ключевыми точками входа: packages/adapters/package.json, packages/adapters/src/index.ts | `packages/adapters/package.json, packages/adapters/src/index.ts` | [subsystems/packages_adapters.md](subsystems/packages_adapters.md) |
| **Core** | Подсистема `packages/core` с ключевыми точками входа: packages/core/package.json, packages/core/src/index.ts | `packages/core/package.json, packages/core/src/index.ts` | [subsystems/packages_core.md](subsystems/packages_core.md) |
| **Obsidian Utils** | Подсистема `packages/obsidian-utils` с ключевыми точками входа: packages/obsidian-utils/package.json, packages/obsidian-utils/src/index.ts | `packages/obsidian-utils/package.json, packages/obsidian-utils/src/index.ts` | [subsystems/packages_obsidian-utils.md](subsystems/packages_obsidian-utils.md) |
| **Ports** | Подсистема `packages/ports` с ключевыми точками входа: packages/ports/package.json, packages/ports/src/index.ts | `packages/ports/package.json, packages/ports/src/index.ts` | [subsystems/packages_ports.md](subsystems/packages_ports.md) |
| **Tsconfig** | Подсистема `packages/tsconfig` с ключевыми точками входа: packages/tsconfig/package.json | `packages/tsconfig/package.json` | [subsystems/packages_tsconfig.md](subsystems/packages_tsconfig.md) |
| **Types** | Подсистема `packages/types` с ключевыми точками входа: packages/types/package.json, packages/types/src/index.ts | `packages/types/package.json, packages/types/src/index.ts` | [subsystems/packages_types.md](subsystems/packages_types.md) |
| **Ui** | Подсистема `packages/ui` с ключевыми точками входа: packages/ui/package.json, packages/ui/src/index.ts | `packages/ui/package.json, packages/ui/src/index.ts` | [subsystems/packages_ui.md](subsystems/packages_ui.md) |
| **Plugins** | Подсистема `plugins` с ключевыми точками входа: plugins/html-renderer/package.json, plugins/html-renderer/src/main.ts, plugins/snippet-renderer/package.json, plugins/snippet-renderer/src/main.ts | `plugins/html-renderer/package.json, plugins/html-renderer/src/main.ts, plugins/snippet-renderer/package.json, plugins/snippet-renderer/src/main.ts` | [subsystems/plugins.md](subsystems/plugins.md) |
| **Html Renderer** | Подсистема `plugins/html-renderer` с ключевыми точками входа: plugins/html-renderer/package.json, plugins/html-renderer/src/main.ts | `plugins/html-renderer/package.json, plugins/html-renderer/src/main.ts` | [subsystems/plugins_html-renderer.md](subsystems/plugins_html-renderer.md) |
| **Snippet Renderer** | Подсистема `plugins/snippet-renderer` с ключевыми точками входа: plugins/snippet-renderer/package.json, plugins/snippet-renderer/src/main.ts | `plugins/snippet-renderer/package.json, plugins/snippet-renderer/src/main.ts` | [subsystems/plugins_snippet-renderer.md](subsystems/plugins_snippet-renderer.md) |
| **Plugins Tabs Renderer** | Подсистема `plugins/tabs-renderer` с ключевыми точками входа: plugins/tabs-renderer/package.json, plugins/tabs-renderer/src/main.ts | `plugins/tabs-renderer/package.json, plugins/tabs-renderer/src/main.ts` | [subsystems/plugins_tabs-renderer.md](subsystems/plugins_tabs-renderer.md) |
| **Tabs Renderer** | Подсистема `plugins/tabs-renderer` с ключевыми точками входа: plugins/tabs-renderer/package.json, plugins/tabs-renderer/src/main.ts | `plugins/tabs-renderer/package.json, plugins/tabs-renderer/src/main.ts` | [subsystems/plugins_tabs-renderer.md](subsystems/plugins_tabs-renderer.md) |
| **Plugins Tiling Renderer** | Подсистема `plugins/tiling-renderer` с ключевыми точками входа: plugins/tiling-renderer/package.json | `plugins/tiling-renderer/package.json` | [subsystems/plugins_tiling-renderer.md](subsystems/plugins_tiling-renderer.md) |
| **Tiling Renderer** | Подсистема `plugins/tiling-renderer` с ключевыми точками входа: plugins/tiling-renderer/package.json, plugins/tiling-renderer/src/main.ts | `plugins/tiling-renderer/package.json, plugins/tiling-renderer/src/main.ts` | [subsystems/plugins_tiling-renderer.md](subsystems/plugins_tiling-renderer.md) |
| **Plugins Tiling Renderer Src** | Подсистема `plugins/tiling-renderer/src` с ключевыми точками входа: plugins/tiling-renderer/src/main.ts | `plugins/tiling-renderer/src/main.ts` | [subsystems/plugins_tiling-renderer_src.md](subsystems/plugins_tiling-renderer_src.md) |
| **Tiling Renderer Ui** | Модуль и компоненты директории `plugins/tiling-renderer/src/ui` (3 файлов) | `-` | [subsystems/plugins_tiling-renderer_ui.md](subsystems/plugins_tiling-renderer_ui.md) |
| **Plugins Vault Renderer** | Подсистема `plugins/vault-renderer` с ключевыми точками входа: plugins/vault-renderer/package.json | `plugins/vault-renderer/package.json` | [subsystems/plugins_vault-renderer.md](subsystems/plugins_vault-renderer.md) |
| **Vault Renderer** | Подсистема `plugins/vault-renderer` с ключевыми точками входа: plugins/vault-renderer/package.json, plugins/vault-renderer/src/main.ts | `plugins/vault-renderer/package.json, plugins/vault-renderer/src/main.ts` | [subsystems/plugins_vault-renderer.md](subsystems/plugins_vault-renderer.md) |
| **Vault Renderer Core** | Модуль и компоненты директории `plugins/vault-renderer/src/core` (15 файлов) | `-` | [subsystems/plugins_vault-renderer_core.md](subsystems/plugins_vault-renderer_core.md) |
| **Vault Renderer Services** | Модуль и компоненты директории `plugins/vault-renderer/src/services` (4 файлов) | `-` | [subsystems/plugins_vault-renderer_services.md](subsystems/plugins_vault-renderer_services.md) |
| **Vault Renderer Settings** | Модуль и компоненты директории `plugins/vault-renderer/src/settings` (3 файлов) | `-` | [subsystems/plugins_vault-renderer_settings.md](subsystems/plugins_vault-renderer_settings.md) |
| **Plugins Vault Renderer Src** | Подсистема `plugins/vault-renderer/src` с ключевыми точками входа: plugins/vault-renderer/src/main.ts | `plugins/vault-renderer/src/main.ts` | [subsystems/plugins_vault-renderer_src.md](subsystems/plugins_vault-renderer_src.md) |
| **Plugins Vault Renderer Src Core** | Модуль и компоненты директории `plugins/vault-renderer/src/core` (15 файлов) | `-` | [subsystems/plugins_vault-renderer_src_core.md](subsystems/plugins_vault-renderer_src_core.md) |
| **Plugins Vault Renderer Src Settings** | Модуль и компоненты директории `plugins/vault-renderer/src/settings` (3 файлов) | `-` | [subsystems/plugins_vault-renderer_src_settings.md](subsystems/plugins_vault-renderer_src_settings.md) |
| **Scripts** | Модуль и компоненты директории `scripts` (6 файлов) | `-` | [subsystems/scripts.md](subsystems/scripts.md) |

## 📋 Инварианты и правила проекта
- Строгая типизация (`TypeScript strict: true`) обязательна, запрещен `any`.
- Все зависимости фиксируются строго в lockfile (`pnpm-lock.yaml` / `bun.lock`).
- Форматирование и линтинг через `rtk biome / rtk prettier` без отключения проверок.
