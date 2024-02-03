## General Information
Material overrides can be used to redefine amount of applicable enchantments, curses and enchantment multiplier per curse for each material or item individually

Those can be applied in two ways: through configs and datapack. Keep in mind tho that configs will override any datapack material or item override if conflict will arise

For configuration examples check files inside config/eso/material-overrides folder

## Datapack file structure

All material overrides should go into data/your-datapack-id/mat-overrides/

"material_id" - id of material or item id. THIS IS CASE SENSITIVE. Use /eso get-mat-id-in-hand go get material id or /eso get-item-id-in-hand to get item id

"type" - type of material. Available variant are armor, tool or item. You should select armor if you are overriding armor material or tool if you are overriding tool material. If you're overriding material settings for item by its item id you should select item no matter what.

"maxEnchantments" - amount of enchantments that can be applied to this material or item

"maxCurses" - amount of curses that can be applied to this material or item

"curseMultiplier" - how much additional enchantments curses will give you. The formula is applied curses * curseMultiplier


Example:

{\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "material_id": "netherite",\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "type": "armor",\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "maxEnchantments": 5,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "maxCurses": 1,\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "curseMultiplier": 1\
}

