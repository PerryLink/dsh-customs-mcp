# Migration & Consolidation Notice (`dsh-customs-mcp` → `dsh-customs-doc-check`)

> **Status**: Planned consolidation under the PerryLink DSH `0.4.0-alpha.1` A/B/C Three-Tier Operating Model.

## 中文说明

为避免海关报关单证核查能力在多个仓库间重复维护，`dsh-customs-mcp` 将在下一轮生态收敛窗口中合并至统一入口 **`dsh-customs-doc-check`**（已纳入 `dsh-check-pack` `finance` 领域包）。

- **现有 MCP 用户**：当前本地版本保持只读可用；建议新部署优先使用 `dsh-customs-doc-check`。

## English Summary

`dsh-customs-mcp` is scheduled to consolidate into **`dsh-customs-doc-check`** (part of the `dsh-check-pack` `finance` domain pack) to eliminate duplicate customs-checking maintenance.
