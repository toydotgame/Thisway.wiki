## Basic Usage
The `/thisway` command is made of two basic parts: `/thisway` and the distance you want to travel in the direction you're looking, in this format:
```
/thisway <distance>
```

As far as I know, and as far as Java goes - `<distance>` can be any number between _1_ and _2,147,483,647_!

You _cannot_ put in _0_ as your distance. Upon executing the command "`/thisway 0`", you'll get an error saying you can't put in 0. Anyway, why would you want to do that? You can just _not move_ and you get the same result!

You also can _only_ put in numbers for your distance. So instead of `/thisway 2,300`, it would be `/thisway 2300`. Abbreviations like `/thisway 2.3k` also won't work. You must always provide the full number, with no punctuation.

When `/thisway` has finished, and you have been teleported, you'll get a message in chat saying this:
```
Teleport successful.
```

## Advanced Usage
### Abbreviating `/thisway`
Does `/thisway` take too long to type? Try using `/tw` in place of `/thisway`!
`/tw` works **_exactly_** the same as `/thisway`, but it's shorter! Any of these examples can be used interchangeably between `/thisway` and `/tw`.

### Debug Mode
Debug Mode can be used as a separate option in the Thisway command syntax:
```
/thisway <distance> [true/false]
```
You _must_ put in a number for `<distance>` for Thisway to work; but, optionally, you can use the `[true/false]`.
Putting in `false` will just let Thisway work like normal; but when you do `true`, you get a lot of new things to look at!

When Debug Mode is on (`DataStorage.debug == true`), Thisway will print positioning, player, world, and block data into your chat:
```
=== THISWAY DEBUG START ===
Player Yaw: <yaw>
Player Pitch: <pitch>
Player Facing: <facing>
Player Position: <x>, <y>, <z>
New Player Position (To TP to): <newX>, <y>, <newZ>
Current World: <world>
New Player Head Location Block Type: <block>
<Error/Success>
=== THISWAY DEBUG END ===
```

#### Debug Entries:
Name | Placeholder | Description | Example
---- | ----------- | ----------- | -------
Player Yaw | `<yaw>` | The angle of the camera horizontally. Used to get what cardinal direction the player is looking. | `-123.45678`
Player Pitch | `<pitch>` | The angle of the camera vertically. Not really needed. Only used to that when teleporting, the player's camera stays in the same place. | `-98.76543`
Player Facing | `<facing>` | The cardinal direction the player is facing. Deduced from the player's yaw. | `NORTH`
Player Position | `<x>, <y>, <z>` | The player's current position in the world as of executing the command. | `1400`, `70`, `1500`
New Player Position | `<newX>, <y>, <newZ>` | The modified coordinates where the player will be sent as a result of `/thisway`. | `1300`, `70`, `1500`
Current World | `<world>` | The name of the world (or dimension) the player is in. | `world`
New Player Head Location Block Type | `<block>` | The block that your head will be in when you teleport. If it's a solid block, you won't teleport. | `AIR`
Final Message | <Error/Success> | Will display `Teleport successful.` if everything went well and you teleported; will display an error message in red (`sender.sendMessage(ChatColor.RED + "Unable to teleport!");`) if not.