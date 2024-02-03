## General Information

All enchanting recipes should go into data/datapack-id/ench-recipes/ folder

Recipe file names is not required to match enchantment ids because enchantment id for which recipe is intended are specified inside file. If there are two files with different names, but intended for same enchantment both recipes will be added as different enchantment buttons

Examples can be found [here](https://github.com/CmdrJane/enchanting-system-overhaul/tree/master/src/main/resources/data/enchanting-system-overhaul/ench-recipes)

## File structure

__enchantment_id__ - id of enchantment for which recipe is intended for

__maxLevel__ - control the maximum enchantment level. This setting is per recipe. If left to 0 it will use default enchantment max level. Word of warning: some vanilla enchantments(most of them) are hardcoded and therefore increasing max level past of what vanilla allows may result in no benefits at best or just break enchantment at worst.

__levels__ - map of integers to item data. Specifies ingredients required for each enchantment level

__id__ - id of item. Instead of id you can specify tags using "tags#".&nbsp; [Example](https://github.com/CmdrJane/enchanting-system-overhaul/blob/master/src/main/resources/data/enchanting-system-overhaul/ench-recipes/feather-falling.json)&nbsp; [List of Tags](https://minecraft.wiki/w/Tag#Java_Edition_2)

__amount__ - number of items required

__tag__ - NBT tag of item

__remainderId__ - id of item that should be left in place of crafting ingredient after enchanting

__remainderAmount__ - amount of remainder items

__remainderTag__ - tag of remainder item

__itemArray__ - allows of specifying multiple item choices for slot. If one of this items will be placed in slot then check will succeed.&nbsp; [Example](https://github.com/CmdrJane/enchanting-system-overhaul/blob/master/src/main/resources/data/enchanting-system-overhaul/ench-recipes/aqua-affinity.json)
