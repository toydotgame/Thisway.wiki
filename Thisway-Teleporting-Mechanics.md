## Thisway Teleportation Code Overview
Thisway uses little "steps" in it's code, making it easier to understand the basic operations of the code as it performs said "steps".
### Timeline From When `/thisway` is Run
* First, Thisway checks arguments passed to the command:
    * If there's one argument, check that it's a number.
        * Set `DataStorage.debug` to `false`. (Turn _Debug Mode_ off)
        * Run the rest of the code.
    * If there's two, check that the first is a number and that the second is "`true`" or "`false`".
        * If argument 2 is "`false`", set `DataStorage.debug` to `false`. (Turn _Debug Mode_ off)
        * If argument 2 is "`true`", set `DataStorage.debug` to `true`. (Turn _Debug Mode_ on)
        * Run the rest of the code.
    * The other code:
        * If `DataStorage.debug` is `true`, print out the header (`=== THISWAY DEBUG START ===`) in yellow.
        * Get the player's yaw. (What amount of degrees on a compass the player is looking) (Horizontal camera angle)
            * If Debug Mode is on, print the yaw to chat.
        * Turn the yaw into a cardinal direction (North, East, South, West).
            * Store the direction as `DataStorage.facing`. (Thisway Light users have this stored under `DataStorage.f`, and instead of cardinal directions, there are number IDs from 0 to 3 - replacing the full words) The values for `DataStorage.facing` can be `"NORTH"`, `"EAST"`, `"SOUTH"`, and `"WEST"`.
                * If Debug Mode is on, send the cardinal direction to chat.
        * Get player current coordinates.
            * If Debug Mode is on, send them to chat.
        * Depending on the cardinal direction that the player's facing, make a new set of coordinates which will be the player's new coordinates.
            * If `DataStorage.facing` is `"NORTH"`, modify the Z coordinate by the distance specified earlier _negatively_.
            * If `DataStorage.facing` is `"SOUTH"`, modify the Z coordinate by the distance specified earlier.
            * If `DataStorage.facing` is `"EAST"`, modify the X coordinate by the distance specified earlier.
            * If `DataStorage.facing` is `"WEST"`, modify the X coordinate by the distance specified earlier _negatively_.
        * Finalise the new coordinates for the player.
            * If Debug Mode is on, print the modified coordinates.
        * If the player's new location is over air, place a glass block to catch them.
        * Get the world name.
            * If there's Debug Mode, print the world name to chat.
        * Get the player's pitch. (Vertical camera angle)
        * Calculate the player's new head Y height at the new TP location.
            * If there's a "safe" block there (See table below), continue.
            * If there _isn't_, print an error to chat and abort.
        * Finally, teleport the player. That's the simplest part:
```java
player.teleport(location);
```
        * `return true;` so that the console knows everything worked right.

## Tracking of Player's Head Into a Block
As of update 1.1 (Specifically, Commit [`73bed9a`](https://github.com/Toydotgame/Thisway/commit/73bed9a1ad8a538eb9ed1275b26b1c686b8077fc)), Thisway has a detector to see if the new location \[that it will teleport you to\] is safe for you to be teleported to (The block where your head will be!). Thisway has a select list of blocks which it will allow the player's head to be in.

There is currently just a massive `if()` statement to test for any of these blocks. This is slow as all hell and will not go nicely to my users of Thisway Light. I need to make some kind of array in `DataStorage.java` with all of these Spigot IDs in it, and have that run when the plugin is initialised. If _you_ have a more efficient version, feel free to open a pull request!

### Table of Thisway "Safe" Blocks
Name | ID | Spigot Namespaced ID
---- | -- | --------------------
Air | 0 | `AIR`
Mushroom | 39, 40 | `BROWN_MUSHROOM`, `RED_MUSHROOM`
Carpet | 171 | `CARPET`
Cocoa Pod | 127 | `COCOA`
Wheat Crops, Carrots, Potatoes | 59, 141, 142 | `CROPS`
Dead Bush (Possibly also the _Bush_ (It's rare so Spigot might not. Open an issue if you can't teleport into a Bush)) | 32, (31) | `DEAD_BUSH`
Detector Rail | 28 | `DETECTOR_RAIL`
Repeater (In block state) | 93, 94 | `DIODE_BLOCK_OFF`, `DIODE_BLOCK_ON`
Flower Pot | 140 | `FLOWER_POT`
Ladder | 65 | `LADDER`
Lava (Flowing and still) | 10, 11 | `LAVA`, `STATIONARY_LAVA`
\[Oak, Spruce, Jungle, and Birch\] Leaves | 18 | `LEAVES`
Lever | 69 | `LEVER`
Melon Stem | 105 | `MELON_STEM`
Painting | 321 | `PAINTING`
\[Nether & End\] | 90, 119 | `PORTAL`
Powered Rail | 27 | `POWERED RAIL`
Pumpkin Stem | 104 | `PUMPKIN STEM`
Rail | 66 | `RAILS`
Rose | 38 | `RED_ROSE`
Comparator (In block state) | 149, 150 | `REDSTONE_COMPARATOR_OFF`, `REDSTONE_COMPARATOR_ON`
Redstone Torch | 75, 76 | `REDSTONE_TORCH_OFF`, `REDSTONE_TORCH_ON`
Restone Dust (In block state) | 55 | `REDSTONE_WIRE`
\[Oak, Spruse, Jungle, and Birch\] Sapling | 6 | `SAPLING`
Sign | 63, 68 | `SIGN_POST`, `WALL_SIGN`
Mob Head | 144 | `SKULL`
Snow Layer | 78 | `SNOW`
Water (Flowing and still) | 8, 9 | `WATER`, `STATIONARY_WATER`
Pressure Plate | 70, 72 | `STONE_PLATE`, `WOOD_PLATE`
Lilypad | 111 | `WATER_LILY`
Cobweb | 30 | `WEB`
Door(s) (Block state) | 64, 71 | `WOODEN_DOOR`, `IRON_DOOR`
Dandelion | 37 | `YELLOW_FLOWER`
Trapdoor | 96 | `TRAP_DOOR`

_Please open a new issue if you try to teleport into one of these blocks, and it fails._ <br>
If you'd like a new block added to this list, also, open a new issue. I will only accept blocks that match these criteria:
* They're existent in Release 1.6.4.
* They do no make the player suffocate when their head is inside.
* They have no collision box. (Some exclusions may exist such as the Lilypad)