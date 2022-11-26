# Command
`/channel-lock`

# File Reference
[channelUnLock.java](https://github.com/dumbdemon/Stuff-n-Things/blob/master/src/main/java/com/terransky/stuffnthings/commandSystem/commands/admin/channelUnLock.java)

# Module
***Admin*** | Dev | Fun | General | M:tG

# Description
Lock or unlock a channel for everyone or from a specific role to see.

# Important Notes
*None.*

# Parameters
`<>` — Required<br>
`[]` — Optional
## Subcommands
### `lock`
* `[channel]` — The channel other than the channel the command was called on.
* `[role]` — The role to lock; otherwise it locks `@everyone`.
### `unlock`
* `[channel]` — The channel other than the channel the command was called on.
* `[role]` — The role to unlock; otherwise it unlocks `@everyone`.
### `reset`
* `[channel]` — The channel other than the channel the command was called on.
* `<role>` — The role to reset.
