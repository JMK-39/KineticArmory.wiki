**English** | [简体中文](物品数据语法)

# Version-specific item data

Forge 1.20.1 uses `nbtMode` and `nbtTag`, for example `{"id":"minecraft:diamond_sword","nbtMode":"WEAK","nbtTag":"{Damage:5}"}`. NeoForge 1.21.1 uses `componentMode` and `components`, for example `{"id":"minecraft:diamond_sword","componentMode":"WEAK","components":"[damage=5]"}`; empty component data is `[]`. NeoForge does not accept or convert the old item-NBT fields or syntax. Maintain separate set configuration for the two versions.

NONE matches the item ID without data constraints. WEAK checks the specified component values and uses NBT subset matching inside `custom_data`; other components, including enchantments, compare their whole values. STRONG compares the complete component patch. Explicit defaults and removed components remain constraints. Use the NeoForge component editor to validate syntax before saving.
