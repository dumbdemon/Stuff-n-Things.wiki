## File Reference

[ConfigCmd.java](https://github.com/dumbdemon/Stuff-n-Things/blob/master/src/main/java/com/terransky/stuffnthings/interactions/commands/slashCommands/admin/ConfigCmd.java)

## Command in Discord

`/config`

## Module

**_Admin_** | Dev | Fun | General | M:tG

## Description

The server's config manager.

## Important Notes

As of currently, if the database is not enabled in the [`.env`](https://github.com/dumbdemon/Stuff-n-Things/blob/b12e68f095e0367cce5c50a9457ee0b439510412/.env.example#L4) file, this command will not populate.

## Parameters

`<>` — Required<br>
`[]` — Optional

If you specify no parameter, it tells you what is currently set.

### Subcommands

#### `general`

* `[verbose]` — Wether the bot should send each item in iterable actions.

#### `kill max-kills`

* `[set-max]` — Set the max kills for the server.

#### `kill timeout`

* `[timeout]` — X amount of kills with Y amount of time... what's Y?

#### `joke-flags view-flags`

See what is currently set.

#### `joke-flags set-flags`

Change what king of jokes are permitted for `/jokes`. Although all are optional, **at least one must be set**.

* `[religious]` — Allow/Deny religious jokes.
* `[political]` — Allow/Deny political jokes.
* `[racist]` — Allow/Deny racist jokes.
* `[sexist]` — Allow/Deny sexist jokes.
* `[safe-mode]` — Set the entire server to safe mode.
