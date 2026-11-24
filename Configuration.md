**English** | [简体中文](配置与生效方式)

# Configuration and applying changes

| Path relative to the game/server directory | Contents |
| --- | --- |
| `config/kineticcore/kineticarmory/armorsets/<set-id>.json` | One set per file. |
| `config/kineticcore/kineticarmory/armorsets.toml` | Enable switch, potion refresh interval, synchronization, entity filter. |
| `config/kineticcore/kineticarmory/armorsets_client.toml` | Local tooltip preferences. |

Kinetic Armory 26.11.24 moves the TOML files and the old `config/kineticcore/armorsets/` directory into the mod folder. Each user-defined set keeps its filename. A file at the new path takes precedence, and the conflicting old file stays at its previous path.

Editor saves go to the server, persist to disk, and trigger recalculation. The reload operation reloads set definitions and recalculates active sets; `syncOnReload` controls broadcasting updated definitions to clients.

Opening the editor also reads server files. After external edits, reopen/reload through the editor and check the log for failed filenames. Invalid JSON and unsafe set IDs are skipped.

The old standalone armor command registration is a compatibility no-op; use the shared hub for editing. Global configuration saves in a running single-player world recalculate sets; changes outside a world apply at its next load.
