---
directory: plugins/vault-renderer/src/core
source:
  kind: git
  blob_sha: 77ef8748a33580d2cd3c6ef64e48ba772112dfd9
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

# Подсистема: Vault Renderer Core (L1)

Модуль и компоненты директории `plugins/vault-renderer/src/core` (15 файлов)

> **Идентификатор:** `plugins_vault-renderer_core`
> **Теги:** TypeScript / JavaScript (Node/Bun/Deno), plugins_vault-renderer_core

## 📁 Точки входа и структура файлов

| Файл | Статус |
| :--- | :--- |
| `plugins/vault-renderer/src/core/bootstrap-sync.test.ts` | Исходный код |
| `plugins/vault-renderer/src/core/bootstrap-sync.ts` | Исходный код |
| `plugins/vault-renderer/src/core/crash-canary.test.ts` | Исходный код |
| `plugins/vault-renderer/src/core/crash-canary.ts` | Исходный код |
| `plugins/vault-renderer/src/core/dag-scheduler.test.ts` | Исходный код |
| `plugins/vault-renderer/src/core/dag-scheduler.ts` | Исходный код |
| `plugins/vault-renderer/src/core/interaction-guard.test.ts` | Исходный код |
| `plugins/vault-renderer/src/core/interaction-guard.ts` | Исходный код |
| `plugins/vault-renderer/src/core/platform-matrix.test.ts` | Исходный код |
| `plugins/vault-renderer/src/core/platform-matrix.ts` | Исходный код |
| `plugins/vault-renderer/src/core/shadow-storage.test.ts` | Исходный код |
| `plugins/vault-renderer/src/core/shadow-storage.ts` | Исходный код |
| `plugins/vault-renderer/src/core/telemetry.test.ts` | Исходный код |
| `plugins/vault-renderer/src/core/telemetry.ts` | Исходный код |
| `plugins/vault-renderer/src/core/types.ts` | Исходный код |

## 🔑 Ключевой контракт и экспорты
```text
export interface ComputeBootstrapParams
export function isBootstrapPhase(phase: StartupPhase): boolean
export function computeBootstrapPluginIds(params: ComputeBootstrapParams): readonly string[]
export function computeFullActivePluginIds(params: ComputeBootstrapParams): readonly string[]
export function isBootstrapInSync( onDiskPlugins: readonly string[], expectedBootstrap: readonly string[] ): boolean
export interface CanaryRecord
export interface CanaryEvaluation
export const CANARY_STORAGE_KEY = 'vault-renderer:crash-canary' export const DEFAULT_CANARY_THRESHOLD = 3 export const DEFAULT_CRASH_TIMEOUT_MS = 60000 // 60 seconds export function parseCanaryRecord(raw: unknown): CanaryRecord
export function evaluateCanaryOnStartup( previousRecord: CanaryRecord, now: number, threshold = DEFAULT_CANARY_THRESHOLD, timeoutMs = DEFAULT_CRASH_TIMEOUT_MS ): CanaryEvaluation
export function markCanarySuccess(now: number): CanaryRecord
```

## 🧪 Запуск и тестирование
```bash
rtk pnpm --filter vault-renderer test
```
