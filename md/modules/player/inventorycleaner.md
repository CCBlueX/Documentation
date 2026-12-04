## InventoryCleaner

InventoryCleaner sorts your inventory for you. It puts the items you choose into each hotbar slot and your offhand, merges half-full stacks, and throws away items you don't need.

Pick what goes in each hotbar slot and your offhand with the Layout setting. The Maximum settings decide how much of something to keep, and anything over that gets dropped. Set one to 0 to throw all of that item away. Items in ItemsBlacklist are always thrown out. Your armor is left alone (use [AutoArmor](/docs/modules/combat/autoarmor) for that), and so is your offhand while [Offhand](/docs/modules/player/offhand) is running.

**Category:** Player
**Enabled by default:** No

### Settings

| Setting | Type | Default | Range | Description |
|---|---|---|---|---|
| Constraints | Setting Group | | | See [Inventory Constraints](/docs/modules/shared-settings/inventory-constraints). |
| Layout | Setting Group | | | What goes in each hotbar slot and your offhand, and how many of an item to keep. See below. |
| MaximumBlocks | Integer | 512 | 0..2500 | Most blocks to keep. |
| MaximumArrows | Integer | 128 | 0..2500 | Most arrows to keep, all kinds together. |
| MaximumThrowables | Integer | 64 | 0..600 | Most throwable items (snowballs, eggs, wind charges) to keep. |
| MaximumFoodPoints | Integer | 200 | 0..2000 | Most food to keep, counted in hunger points it fills. |
| MaximumWaterBuckets | Integer | 2 | 0..16 | Most water buckets to keep. |
| MaximumLavaBuckets | Integer | 2 | 0..16 | Most lava buckets to keep. |
| MaximumMilkBuckets | Integer | 2 | 0..16 | Most milk buckets to keep. |
| MaximumTotems | Integer | 37 | 0..37 | Most totems of undying to keep. |
| ItemsBlacklist | Registry List | None | | Items that are always thrown out. |

### Layout

The Layout setting shows your hotbar, with the offhand first. Click a slot to choose what goes there. Tick item groups (like Sword or Blocks) or single items, then drag them into the order you like best. The first one you have goes in the slot. You can also lock a slot so InventoryCleaner leaves it alone.

Under Limits you add a limit, pick the items or groups it counts and set how many to keep. The Maximum settings only count items that have no limit in the layout.

The default layout is made for SkyWars and Survival Games. It puts a shield in your offhand and a sword, fishing rod, bow, golden apple, potion, ender pearl, blocks, blocks and food in the hotbar, each with a backup item. It keeps up to 128 blocks, 32 arrows, 16 throwables, 64 food points, one water bucket and one lava bucket.

An axe with Sharpness V or higher counts as a weapon. Other axes count as tools.


---
*Last updated: 2026-12-04, based on [source code](https://github.com/CCBlueX/LiquidBounce/blob/d0486b17c/src/main/kotlin/net/ccbluex/liquidbounce/features/module/modules/player/invcleaner/ModuleInventoryCleaner.kt)*
