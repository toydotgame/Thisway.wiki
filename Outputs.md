### If you get an error different to one shown here - particularly one of those big Java errors - _please_ open a new issue!

## Normal Cases:
Outcome | Message
---- | ----
Success | `Teleport successful.`
Error: Argument 1 isn't a number | `Invalid argument!`
Error: Argument 1 is `0` or >= `2147483647` | `Invalid teleportation distance! Not a number!`
Error: Argument 2 is not "`true`" or "`false`" | `Invalid second argument!`
Error: Sender doesn't have the `thisway.debug` permission | `You don't have the right permissions to use Debug Mode!`
Error: 0 or >2 arguments supplied | `Invalid argument amount!`
Error: Sender doesn't have the `thisway.use` permission | `You don't have the right permissions to use this command!`
Error (Console-only): Sender is not a player | (In the console:) `Only players can use this command!`
Error: New location will cause the player to suffocate | `New location is inside a block! Try again.`
Success (In console) | `<playername> teleported <distance> blocks, from <x>, <y>, <z> to <newX>, <y>, <newZ>.`

### Console Success Message:
* `<distance>` comes from the initial command: `/thisway <distance>`.
* `<playername>` is the person who executed the command.
* `<x>`, `<y>`, and `<z>` is the sender's initial coordinates.
* `<newX>` and `<newZ>` is where the sender is teleporting to.

## Debug Mode Output:
Name | Placeholder | Description | Example
---- | ----------- | ----------- | -------
Plugin Version | `<version>` | This will be the current version number of Thisway. | `1.2.1` (As of writing)
Up-to-date Message | `<uptodate>` | This will be a message being green or red depending on if your copy of Thisway is up-to-date or not, respectively.
Player Yaw | `<yaw>` | The angle of the camera horizontally. Used to get what cardinal direction the player is looking. | `-123.45678`
Player Pitch | `<pitch>` | The angle of the camera vertically. Not really needed. Only used to that when teleporting, the player's camera stays in the same place. | `-98.76543`
Player Facing | `<facing>` | The cardinal direction the player is facing. Deduced from the player's yaw. | `NORTH`
Player Position | `<x>, <y>, <z>` | The player's current position in the world as of executing the command. | `1400`, `70`, `1500`
New Player Position | `<newX>, <y>, <newZ>` | The modified coordinates where the player will be sent as a result of `/thisway`. | `1300`, `70`, `1500`
Current World | `<world>` | The name of the world (or dimension) the player is in. | `world`
New Player Head Location Block Type | `<block>` | The block that your head will be in when you teleport. If it's a solid block, you won't teleport. | `AIR`
Final Message | <Error/Success> | Will display `Teleport successful.` if everything went well and you teleported; will display an error message in red (`sender.sendMessage(ChatColor.RED + "Unable to teleport!");`) if not.