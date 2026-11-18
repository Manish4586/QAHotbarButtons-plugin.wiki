# Features and Behaviour

## Hotbar buttons

| Hotbar position | Item | Display name | Action on right-click |
|---|---|---|---|
| Slot 1 | Emerald | Gun Shop | Dispatches `/qa shop` as the player |
| Slot 9 | Crafting table | Gun Crafting | Dispatches `/qa craft` as the player |

The plugin marks its items with plugin-specific persistent item metadata so it can identify its own buttons.

## Inventory placement

When placing a button, the plugin checks its reserved hotbar slot. If that slot contains another item, it attempts to move that item into an empty inventory slot. It searches the main inventory first, then the other hotbar slots, while avoiding the two reserved button slots.

If no safe empty slot is available, the plugin leaves the occupied reserved slot unchanged and asks the player to make room. It does not delete the item that was in the way.

## Protection

The implementation cancels dropping a marked button, inventory click operations involving a marked button, and inventory drags while a marked button is on the cursor. It also removes marked buttons from a player's death drops.

## When buttons are placed

Buttons are placed:

- When a player joins (scheduled for the next server task tick).
- After a player respawns (scheduled for the next server task tick).
- For all online players when an authorised user runs `/qahotbar refresh`.

The current implementation does not run a periodic inventory repair task.

## Interaction and permissions

Only right-click actions are handled. The plugin checks `qualityarmory.shop` or `qualityarmory.craft` before dispatching the corresponding command. If the player lacks the permission, the plugin sends a denial message.
