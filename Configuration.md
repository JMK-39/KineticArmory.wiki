**English** | [简体中文](配置与生效方式)

# Configuration and applying changes

| Path relative to the game/server directory | Contents |
| --- | --- |
| `config/kineticcore/armorsets/<set-id>.json` | One set per file. |
| `config/kineticcore/armorsets.toml` | Enable switch, potion refresh interval, synchronization, entity filter. |
| `config/kineticcore/armorsets_client.toml` | Local tooltip preferences. |

Editor saves go to the server, persist to disk, and trigger recalculation. The reload operation reloads set definitions and recalculates active sets; `syncOnReload` controls broadcasting updated definitions to clients.

Opening the editor also reads server files. After external edits, reopen/reload through the editor and check the log for failed filenames. Invalid JSON and unsafe set IDs are skipped.

The old standalone armor command registration is a compatibility no-op; use the shared hub for editing. Global configuration saves in a running single-player world recalculate sets; changes outside a world apply at its next load.
