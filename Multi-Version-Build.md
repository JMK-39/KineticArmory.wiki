**English** | [简体中文](多版本构建)

# Multi-version build

Run Gradle on Java 21 and use `gradlew buildAll`; Forge 1.20.1 / NeoForge 1.21.1 / NeoForge 26.1.2 use Java 17 / 21 / 25 toolchains (Gradle 9.8.0, Stonecutter 0.9.8, ModDevGradle 2.0.148). Enabled nodes: `1.20.1-forge`, `1.21.1-neoforge`, `26.1.2-neoforge`. Release names are `kineticarmory-<loader>-<minecraft>-<version>.jar`; `output_mods_dir` is relative to the repository root when not absolute. Fixed mod dependencies prefer the `libs` directory beside Gradle's user home. Core dependencies must match the node's loader and Minecraft version. `-Pkineticcore_version=<version>` pins the core version.

Build all three enabled nodes with `gradlew buildAll` using Java 21 for Gradle and Java 17 / 21 / 25 node toolchains; outputs default to `D:/NEWMODS`. Forge 1.20.1 uses `nbtMode` and `nbtTag` (for example `{Damage:5}`); NeoForge 1.21.1 uses `componentMode` and `components` (for example `[damage=5]`, empty `[]`), without accepting or converting legacy item NBT. NONE ignores data; WEAK checks required components, with `custom_data` matched as a field subset; STRONG checks the complete item component patch. Configuration UUIDs remain unchanged and map to stable attribute-modifier IDs in the newer game. The 26.1.2 node is enabled and uses its matching NeoForge KineticCore artifact.

Validation results are recorded in the local project's `docs/multiversion-migration-report.md`; this migration branch has not been published.
