# FAQ

## What does QAHotbarButtons do?

It places a Gun Shop emerald in hotbar slot 1 and a Gun Crafting crafting table in hotbar slot 9. Right-clicking dispatches the corresponding QualityArmory command as the player.

## Does it include QualityArmory?

No. QualityArmory is a separate plugin. QAHotbarButtons declares it as a soft dependency and dispatches its commands.

## Which commands are used?

- Shop: `/qa shop`
- Craft: `/qa craft`
- Refresh buttons: `/qahotbar refresh`

The first two are expected from the installed QualityArmory version. The refresh command is implemented by QAHotbarButtons.

## What happens if a reserved hotbar slot already contains an item?

The plugin attempts to move that item to an empty inventory slot. If it cannot find one, it leaves the item in place and asks the player to make room.

## Are the buttons restored after death?

The plugin removes its marked buttons from death drops and places them again after respawn.

## Can players move or drop the buttons?

The source cancels item-drop events for marked buttons, inventory clicks involving them, and inventory drags while a marked button is on the cursor.

## Does it support Spigot?

Spigot compatibility has not been established. The current build targets the Paper 26.3 API line and is intended for Paper/Purpur 26.3.

## Does it have a config.yml?

No. The current source does not implement a configuration file.
