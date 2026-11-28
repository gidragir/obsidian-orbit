# ADR 0001: Начальная архитектура и топология obsidian-orbit

- **Статус:** Принято
- **Дата:** 2026-11-01
- **Стек:** TypeScript / JavaScript (Node/Bun/Deno)

## Контекст
Инициализация кодовой базы `obsidian-orbit`. Для обеспечения надежной автономной навигации ИИ-ассистентов зафиксирована трехуровневая модель контекста (OpenViking L0-L2).

## Архитектурные границы подсистем
- **Adapters** (`packages_adapters`): Подсистема `packages/adapters` с ключевыми точками входа: packages/adapters/package.json, packages/adapters/src/index.ts
- **Core** (`packages_core`): Подсистема `packages/core` с ключевыми точками входа: packages/core/package.json, packages/core/src/index.ts
- **Obsidian Utils** (`packages_obsidian-utils`): Подсистема `packages/obsidian-utils` с ключевыми точками входа: packages/obsidian-utils/package.json, packages/obsidian-utils/src/index.ts
- **Ports** (`packages_ports`): Подсистема `packages/ports` с ключевыми точками входа: packages/ports/package.json, packages/ports/src/index.ts
- **Tsconfig** (`packages_tsconfig`): Подсистема `packages/tsconfig` с ключевыми точками входа: packages/tsconfig/package.json
- **Types** (`packages_types`): Подсистема `packages/types` с ключевыми точками входа: packages/types/package.json, packages/types/src/index.ts
- **Ui** (`packages_ui`): Подсистема `packages/ui` с ключевыми точками входа: packages/ui/package.json, packages/ui/src/index.ts
- **Plugins** (`plugins`): Подсистема `plugins` с ключевыми точками входа: plugins/html-renderer/package.json, plugins/html-renderer/src/main.ts, plugins/snippet-renderer/package.json, plugins/snippet-renderer/src/main.ts
- **Html Renderer** (`plugins_html-renderer`): Подсистема `plugins/html-renderer` с ключевыми точками входа: plugins/html-renderer/package.json, plugins/html-renderer/src/main.ts
- **Snippet Renderer** (`plugins_snippet-renderer`): Подсистема `plugins/snippet-renderer` с ключевыми точками входа: plugins/snippet-renderer/package.json, plugins/snippet-renderer/src/main.ts
- **Plugins Tabs Renderer** (`plugins_tabs-renderer`): Подсистема `plugins/tabs-renderer` с ключевыми точками входа: plugins/tabs-renderer/package.json, plugins/tabs-renderer/src/main.ts
- **Tabs Renderer** (`plugins_tabs-renderer`): Подсистема `plugins/tabs-renderer` с ключевыми точками входа: plugins/tabs-renderer/package.json, plugins/tabs-renderer/src/main.ts
- **Plugins Tiling Renderer** (`plugins_tiling-renderer`): Подсистема `plugins/tiling-renderer` с ключевыми точками входа: plugins/tiling-renderer/package.json
- **Tiling Renderer** (`plugins_tiling-renderer`): Подсистема `plugins/tiling-renderer` с ключевыми точками входа: plugins/tiling-renderer/package.json, plugins/tiling-renderer/src/main.ts
- **Plugins Tiling Renderer Src** (`plugins_tiling-renderer_src`): Подсистема `plugins/tiling-renderer/src` с ключевыми точками входа: plugins/tiling-renderer/src/main.ts
- **Tiling Renderer Ui** (`plugins_tiling-renderer_ui`): Модуль и компоненты директории `plugins/tiling-renderer/src/ui` (3 файлов)
- **Plugins Vault Renderer** (`plugins_vault-renderer`): Подсистема `plugins/vault-renderer` с ключевыми точками входа: plugins/vault-renderer/package.json
- **Vault Renderer** (`plugins_vault-renderer`): Подсистема `plugins/vault-renderer` с ключевыми точками входа: plugins/vault-renderer/package.json, plugins/vault-renderer/src/main.ts
- **Vault Renderer Core** (`plugins_vault-renderer_core`): Модуль и компоненты директории `plugins/vault-renderer/src/core` (15 файлов)
- **Vault Renderer Services** (`plugins_vault-renderer_services`): Модуль и компоненты директории `plugins/vault-renderer/src/services` (4 файлов)
- **Vault Renderer Settings** (`plugins_vault-renderer_settings`): Модуль и компоненты директории `plugins/vault-renderer/src/settings` (3 файлов)
- **Plugins Vault Renderer Src** (`plugins_vault-renderer_src`): Подсистема `plugins/vault-renderer/src` с ключевыми точками входа: plugins/vault-renderer/src/main.ts
- **Plugins Vault Renderer Src Core** (`plugins_vault-renderer_src_core`): Модуль и компоненты директории `plugins/vault-renderer/src/core` (15 файлов)
- **Plugins Vault Renderer Src Settings** (`plugins_vault-renderer_src_settings`): Модуль и компоненты директории `plugins/vault-renderer/src/settings` (3 файлов)
- **Scripts** (`scripts`): Модуль и компоненты директории `scripts` (6 файлов)


## Решение
1. `L0_index.json` и `L0_index.md` служат единой точкой входа (Mental Map) с минимальным потреблением токенов.
2. Каждая подсистема изолирована в карточке L1 (`subsystems/*.md`) с перечислением точек входа и сигнатур.
3. Справочник команд L2 (`cli/commands.md`) фиксирует фактические команды сборки и верификации.

## Последствия
- Устраняется необходимость рекурсивного сканирования всего репозитория при каждом промпте.
- Агенты обращаются к точечным карточкам L1 по мере необходимости.
