# File Reference
[config.java](https://github.com/dumbdemon/Stuff-n-Things/blob/master/src/main/java/com/terransky/stuffnthings/commandSystem/commands/admin/config.java)

# Command in Discord
`/config`

# Module
**_Admin_** | Dev | Fun | General | M:tG

# Description
The server's config manager.

# Important Notes
As of currently, if the database is not enabled in the [`.env`](https://github.com/dumbdemon/Stuff-n-Things/blob/b12e68f095e0367cce5c50a9457ee0b439510412/.env.example#L4) file, this command will not populate.

# Parameters
`<>` — Required<br>
`[]` — Optional

If you specify no parameter, it tells you what is currently set.
## Subcommands
### `kill max-kills`
* `[set-max]` — Set the max kills for the server.
### `kill timeout`
* `[timeout]` — X amount of kills with Y amount of time... what's Y?