## General Information

All enchanting recipes should go into data/datapack-id/ench-recipes/ folder

Recipe file names is not required to match enchantment ids because enchantment id for which recipe is intended are specified inside file. If there are two files with different names, but intended for same enchantment both recipes will be added as different enchantment buttons

Examples can be found [here](https://github.com/CmdrJane/enchanting-system-overhaul/tree/master/src/main/resources/data/enchanting-system-overhaul/ench-recipes)

## File structure

enchantment_id - id of enchantment for which recipe is intended for

maxLevel - control the maximum enchantment level. This setting is per recipe. If left to 0 it will use default enchantment max level. Word of warning: some vanilla enchantments(most of them) are hardcoded and therefore increasing max level past of what vanilla allows may result in no benefits at best or just break enchantment at worst.

levels - map of integers to item data. Specifies ingredients required for each enchantment level

id - id of item. Instead of id you can specify tags using "tags#". [Example](https://github.com/CmdrJane/enchanting-system-overhaul/blob/master/src/main/resources/data/enchanting-system-overhaul/ench-recipes/feather-falling.json)

amount - number of items required

tag - NBT tag of item

remainderId - id of item that should be left in place of crafting ingredient after enchanting

remainderAmount - amount of remainder items

remainderTag - tag of remainder item

itemArray - allows of specifying multiple item choices for slot. If one of this items will be placed in slot then check will succeed. [Example](https://github.com/CmdrJane/enchanting-system-overhaul/blob/master/src/main/resources/data/enchanting-system-overhaul/ench-recipes/aqua-affinity.json)
