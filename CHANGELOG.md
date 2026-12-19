# Changelog

## 0.1.2 — 2026-12-19

- Serialize `connect()` and re-check plugin lifecycle and dependency instances after async I/O to prevent double-wrapping `Remotely Save` and `Remember cursor position` methods (which caused sync calls to abort with "同步或进度核对正在进行" / "Remotely Save 未确认成功" and froze the status bar).
- Tag installed wrappers with a non-enumerable symbol so reconnecting unwraps to the original dependency method, and prompt for an Obsidian restart if an unmarked legacy 0.1.1 wrapper remains in memory.
- Filter `updateLastSyncMsg` callbacks by active sync trigger and start timestamp so Remotely Save's 30-second idle status-bar refresh timer cannot poison an active sync with historical failure timestamps.
- Distinguish explicit sync failures from missing completion callbacks in bridge error messages.

## 0.1.1 — 2026-10-17

- Show a two-second in-app notice after successful synchronization or manual position restoration.
- Combine synchronization and immediate restoration into a single completion notice.
- Preserve existing error and conflict alerts, and indicate changes pending the next upload.

## 0.1.0 — 2026-10-17

- Initial desktop release connecting Remember cursor position and Remotely Save.
- Per-device files and local device identities for multi-computer reading progress.
- Latest actual reading timestamp wins; manual resolution for equal-time conflicts.
- Pre-sync export, post-sync validation, local backups, and protection for reading during synchronization.
- Simplified Chinese settings, local export verification, and optional immediate restoration.

Back up your reading positions and review the README before enabling it.
