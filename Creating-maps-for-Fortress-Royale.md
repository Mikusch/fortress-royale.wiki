# Frequently Asked Questions
If you have more questions not outlined in this wiki page, feel free to contact [Mikusch](https://github.com/Mikusch) or [42](https://github.com/FortyTwoFortyTwo).

**Warning:** The gamemode is still in active development, it may receive breaking changes in the future that will require you to update your map.

## How do I create a Fortress Royale map?
### Map Design
Generally speaking, the best Battle Royale maps have "hot spots" where people can find a lot of loot, with scarce areas between.
Make use of verticality in your maps, but make sure there are enough ways to get up. Likewise, don't allow Snipers to eliminate players across the entire map, but don't put too many obstacles in the way.

Create a **large, empty space above the map** to allow the battle bus to spawn and safely travel from side to side. The bus will generally try to avoid picking paths with obstacles in the way, but it is better to leave the entire area above the map empty.

When creating a 3D skybox, make sure to put it **above** the map so the death zone model doesn't clip into it.

For the "Waiting for players" period at the start of the map, players are allowed to spawn as BLU and fight with others. You should **place 32 BLU spawn points** around your map, and maybe **build a lobby for players** to fight in.

### Map Size
The gamemode supports maps of any size, however a playable area with a diameter between 10,000 HU and 15,000 HU has proven to work the best. It is recommended to put around 5,000 HU of additional space on the outer sides of the playable area (e.g. a body of water) so that the zone can start there.

![Top-down view of br_battleroyal_72](https://user-images.githubusercontent.com/25514044/98998334-44f06900-2536-11eb-9d5c-738066460a23.png)

## How do I place crates in my map?
Crates containing weapons and items can be placed in two ways:
1. Using Hammer Editor
2. Using the in-game crate editor

### 1. Using Hammer Editor
Mappers are able to place crates using Hammer editor and compile them into their map. To place regular crates, simply put ``prop_dynamic`` or ``prop_dynamic_override`` entities with the targetname ``fr_crate`` (can be changed through config). The only properties you are required to set are the targetname and the world model.

It is also possible to place "special" crates containing different loot. There are a few premade crate types available for you to use, you can check them in the [global configuration](https://github.com/Mikusch/fortress-royale/blob/master/addons/sourcemod/configs/royale/global.cfg) under the ``LootPrefabs`` key.

For example, to place a crate only containing top-tier weapons, place a crate with the targetname ``fr_crate_weapons_tier3``. It is possible to add more crate types if you need something else.

![Settings of a crate in Hammer](https://user-images.githubusercontent.com/25514044/98998590-b203fe80-2536-11eb-809d-e6cdffde3b94.png)

Current maps have ~200 crates, but that number varies wildly based on the type of map you are creating.

**Pros**
- Allows for precise crate placements
- Doesn't require a server running the gamemode

**Cons**
- Editing crates requires a recompile of the map
- Placing crates is very time-consuming

### 2. Using the in-game crate editor
Fortress Royale offers an in-game editor that allows you to place, move and remove crates in the map.
To use the editor, use the ``sm_editor`` command while the plugin is loaded. You will need admin access to use the command.

**Pros**
- Easy-to-use crate editor
- Changing crate placements and contents only requires config changes

**Cons**
- No precise crate placement
- Requires the gamemode to be set up on a server

## How do I place vehicles in my map?
Vehicles are very experimental at the moment and will receive a major overhaul in the future. I highly advise against placing vehicles right now and thus will not write instructions how to do so at this time.

If you *really* want to have vehicles and are aware of the consequences, you are free to decompile existing maps or check [the configurations of maps with vehicles](https://github.com/Mikusch/fortress-royale/tree/master/addons/sourcemod/configs/royale/maps).
