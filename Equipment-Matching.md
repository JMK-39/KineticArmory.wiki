**English** | [简体中文](装备匹配)

# Equipment matching

Equipment previews keep the same grid layout across supported versions. Each item uses the shared checkerboard slot background and is scaled uniformly to fit inside its border. Matching-mode and alternative-item markers stay inside the slot.

| Rule | Purpose |
| --- | --- |
| Equipment slots | Match standard slots, including armor and held items. |
| Equipment variants | Accept alternative items for the same slot. |
| Curios requirements | Include equipped accessories in set matching. |
| Rejected Curios | Prevent activation when specified accessories are worn. |
| Item data | Distinguish items sharing an ID using NBT on Forge 1.20.1 or native components on NeoForge 1.21.1 and 26.1.2. |
| `ANY` / `EMPTY` | Require a nonempty or empty slot; empty-slot requirements do not count as worn pieces. |
| Flexible pieces | Activate after a minimum number of pieces match. |
| Piece bonus groups | Associate effects and values with different piece-count tiers. |

Use the editor to construct variant and version-appropriate item-data rules before maintaining their JSON. The set ID determines its filename; its display name is separate.
