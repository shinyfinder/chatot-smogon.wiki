## Usage
*Availability: Select Guilds*

`/multiban server add <id>`

* `id`: The id of the server that Chatot should ban from with [/multiban user](multiban-user)

**Example**:
```
/multiban server add id:123456
```

## Permissions
* **Chatot**: Ban Members
* **Users**: Ban Members

## Description

*Summary: Adds a server to the list of those covered by `multiban`.*

This command manages the database of servers subject to multiban. Running the [/multiban user](multiban-user) command will ban the user from the server this command is run in + any servers set with this subcommand. Certain servers are unable to be added.

It is not necessary to add the server the command is run in to the list, as it is included by default.

Upon adding a server with this command, the list of bans (excluding gbans, which are applied when opting into gbans or running [/syncgban](syncgban)) in the current server is applied to the target `id`. This snycing process can be manually initiated with [/multiban sync](multiban-sync).

Users are required to have the Ban Members permission in any Discord to which `multiban` applies to run these commands.

