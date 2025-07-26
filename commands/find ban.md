## Usage
*Availability: All Guilds*

`/find ban <search>`

* `search`: The username, display name, id, or reason of the ban.

**Example**:
```
/find ban search:shinyfinder
```

## Permissions
* **Chatot**: None
* **Users**: Ban Members

## Description

*Summary: Finds a server ban with the provided criterion.*

The `/find ban` subcommand extends the ban search functionality within Discord. The command allows you to find the bans associated with the provided string. Bans whose username, display name, id, or reason includes the value given in `search` will have the user ids returned so that the associated ban can be found within the Bans submenu of Server Settings.
