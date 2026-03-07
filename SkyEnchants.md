SkyEnchants are a custom enchantment system on Skyblock XYZ that provides abilities beyond vanilla Minecraft. They enhance combat, mobility, mining, farming, and general progression by adding unique effects to gear.

Unlike vanilla enchants, SkyEnchants are applied through a custom GUI system and include special effects, scaling bonuses, and balance restrictions.

## Contents

- [Custom Enchants Overview](#custom-enchants-overview)
- [Commands and GUI](#commands-and-gui)
- [Enchant Limits and Conflicts](#enchant-limits-and-conflicts)

## Custom Enchants Overview

SkyEnchants can only be applied to specific item types. Each enchant has a maximum level and some enchants cannot be combined due to balance restrictions.

### Combat Enchants

Combat enchants improve offensive and defensive capabilities.

- **Shield Bash** – Damages and knocks back attackers when a shield blocks their hit.
- **Wither** – Sword attacks apply the Wither effect to targets.
- **Poison** – Sword attacks apply the Poison effect to targets.
- **Explosive** – Sword hits create an explosion at the target’s location.

### Mobility and Armor Enchants

Mobility enchants improve movement and survivability.

- **Double Jump** – Allows a second jump while mid-air when applied to boots.
- **Speed** – Provides a permanent movement speed boost when applied to leggings.
- **Health Boost** – Increases maximum health when applied to chestplates.
- **Reach** – Increases interaction distance when applied to helmets.

### Mining and Tool Enchants

Tool enchants improve resource gathering efficiency.

- **Haste** – Grants a chance to receive temporary haste and durability protection while mining.
- **Multibreak** – Breaks multiple blocks in an area when mining with a pickaxe.
- **Tree Feller** – Automatically chops entire trees when using an axe.
- **Double Drop** – Grants a chance to receive double drops from mined blocks.
- **Smelt** – Grants a chance for mined blocks to be automatically smelted.

### Farming Enchants

Farming enchants improve crop harvesting efficiency.

- **Replant** – Automatically replants harvested crops when using a hoe.

### Utility Enchants

Utility enchants provide general quality-of-life improvements.

- **Magnet** – Pulls nearby drops directly into the player’s inventory.
- **Durability** – Prevents items from breaking.

## Commands and GUI

SkyEnchants are managed through two graphical interfaces used to preview enchants and apply them to gear.

`/enchants gui preview` opens the Preview GUI, which displays all available custom enchants in a categorized menu. Each enchant is represented by a book displaying its description, maximum level, and applicable gear types. Players use this interface to understand what each enchant does, check compatibility with their equipment, and compare upgrade options before spending resources. The Preview GUI is informational and does not modify items.

`/enchants gui enchanter` opens the Enchanter GUI, which is used to apply custom enchants to gear using enchant books.

To enchant an item:
1. Place a compatible item into the enchantment slot.
2. Place the desired custom enchant book into the book slot.
3. Confirm the enchantment if requirements are met.

Enchanting consumes experience levels and coins.

Enchant attempts only succeed if:
- The item type is valid for the enchant
- The enchant has not reached its maximum level on the item
- The enchant does not conflict with existing enchants on the item

### Obtaining Enchant Books

Custom enchant books can be obtained through several progression systems:

- **Prestige Crates** — High-tier rewards from the prestige system
- **Standard Crates** — Random rewards from crate keys
- **Coin Shop** — Direct purchase using in-game currency

## Enchant Limits and Conflicts

SkyEnchants include combination restrictions to prevent overpowered item builds and to preserve meaningful equipment choices. Certain enchants modify similar mechanics or provide overlapping advantages, so they cannot be applied together.

Conflicts are enforced automatically by the enchantment system. If an item already has an incompatible enchant, additional conflicting enchants cannot be applied.

### Weapon Conflicts

Sword effect enchants are mutually exclusive because they apply competing status effects or combat modifiers. Weapons may only have one of the following effects: Wither, Poison, or Explosive.

This ensures players must choose between damage-over-time effects and burst damage instead of stacking them.

### Tool Conflicts

High-efficiency tool enchants cannot be combined because they significantly increase resource gathering speed and automation potential. Restrictions mainly apply to enchants that break multiple blocks at once, multiply drops, or automate harvesting behavior.

Preventing these combinations maintains economic balance and reduces unnecessary server load.

### Armor Conflicts

Some armor enchants modify similar player attributes and therefore cannot be stacked. These typically involve movement-related bonuses, health scaling effects, and reactive defensive mechanics.

This prevents extreme stat stacking and preserves build variety.

If incompatible enchants are attempted, the enchant fails and the item remains unchanged.