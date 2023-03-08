## File Reference

[ChannelUnLock.java](https://github.com/dumbdemon/Stuff-n-Things/blob/master/src/main/java/com/terransky/stuffnthings/interactions/commands/slashCommands/admin/ChannelUnLock.java)

## Command in Discord

`/channel-lock`

## Module

***Admin*** | Dev | Fun | General | M:tG

## Description

Lock or unlock a channel for everyone or from a specific role to see.

## Important Notes

*None.*

## Parameters

`<>` — Required<br>
`[]` — Optional

### Subcommands

#### `lock`

Lock a channel.

* `[channel]` — The channel other than the channel the command was called on.
* `[role]` — The role to lock; otherwise it locks `@everyone`.

### `unlock`

Unlock a channel.

* `[channel]` — The channel other than the channel the command was called on.
* `[role]` — The role to unlock; otherwise it unlocks `@everyone`.

### `reset`

Reset a role's permission to the inherent `/` state.

* `[channel]` — The channel other than the channel the command was called on.
* `<role>` — The role to reset.
