## File Reference

[CheckPerms.java](https://github.com/dumbdemon/Stuff-n-Things/blob/master/src/main/java/com/terransky/stuffnthings/interactions/commands/slashCommands/admin/CheckPerms.java)

## Command in Discord

`/check-perms`

## Module

**_Admin_** | Dev | Fun | General | M:tG

## Description

Checks if the bot has all necessary permissions for this server or channel.<br>
Currently the bot requires:

* Send Messages
* Add Reactions
* Embed Links
* Use External Emojis
* Use External Stickers
* View Channel(s)
* Manage Channels
* Administrator

## Important Notes

_None._

## Parameters

`<>` — Required<br>
`[]` — Optional

### Subcommands

#### `server`

Checks for its role permissions to see if it has **all** permissions listed above.

#### `channel`

* `[channel]` — A channel other than where the command was called on.