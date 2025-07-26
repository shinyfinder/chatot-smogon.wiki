## Usage
*Availability: Select Guilds*

`/multiban sync`

**Example**:
```
/multiban sync
```

## Permissions
* **Chatot**: Ban Members
* **Users**: Ban Members

## Description

*Summary: Copies the bans from the interaction server to others.*

Syncs the list of bans from the main hub server (the command where this command is run) to all servers added with the [/multiban server add](multiban-server-add) command. This syncing process is automatically done whenever a server is added with the `multiban server add` command.

The process of syncing global bans is done separately with the [/syncgban](syncgban) command. This command only applies to bans put in place by the server's staff. This disctinction exists to ensure that the user can be globally unbanned and that the process of globally unbanning still respects and bans put in place by staff.

Users are required to have the Ban Members permission in any Discord to which `multiban` applies to run these commands.