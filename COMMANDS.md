# Command list

| Command | Description |
|   ---   |     ---     |
| `/? [<command>\|privs]` | Alias for the built-in `/help` command |
| [`/ability <player> <priv> [true\|false]`](COMMANDS/ability) | Gets and sets player privs |
| [`/bc <command>`](COMMANDS/bc) | Runs any Better Command |
| [`/execute align\|anchored\|as\|at\|facing\|positioned\|rotated\|run ...`](COMMANDS/execute) | Runs a Better Command after changing the context) |
| [`/gamemode <gamemode> [player]`](COMMANDS/gamemode) | Sets a player's gamemode |
| [`/give <player> <item> [count] [wear]`](COMMANDS/give) | Gives items to players (or self if `<player>` left out) |
| [`/giveme ...`](COMMANDS/give) | Alias for [`/give @s ...`](COMMANDS/give) |
| [`/kill [entity]`](COMMANDS/kill) | Kills entities (or self if `<player>` left out) |
| [`/killme`](COMMANDS/kill) | Equivalent to [`/kill @s`](COMMANDS/kill) |
| [`/me <message>`](COMMANDS/me) | Sends a message about yourself; can include entity selectors if you have the `server` priv |
| [`/msg`](COMMANDS/tell) | Alias for `/tell` |
| [`/old <command>`](COMMANDS/old) | Runs any command overridden by a Better Command |
| [`/say <message>`](COMMANDS/say) | Sends a message to all connected players; can include entity selectors if you have the `server` priv |
| [`/summon <entity> [pos] [rot]`](COMMANDS/summon) | Summons an entity |
| [`/scoreboard objectives\|players ...`](COMMANDS/scoreboard) | Manipulates the scoreboard |
| [`/setblock <pos> <node> [keep\|replace]`](COMMANDS/setblock) | Places a node (supports metadata/param1/param2) |
| [`/setnode`](COMMANDS/setblock) | Alias for [`/setblock`](COMMANDS/setblock) |
| [`/team add\|empty\|join\|leave\|list\|modify\|remove ...`](COMMANDS/team) | Manipulates teams. |
| [`/teleport ...`](COMMANDS/teleport) | Sets entities' position and rotation (too many argument combinations). |
| [`/tell <player> <message>`](COMMANDS/tell) | Sends a private message; can include entity selectors if you have the `server` priv |
| [`/trigger <objective> [add\|set <value>]`](COMMANDS/trigger) | Allows players to set their own scores in controlled ways. |
| [`/tp`](COMMANDS/teleport) | Alias for [`/teleport`](COMMANDS/teleport) |
| [`/w`](COMMANDS/tell) | Alias for [`/tell`] |