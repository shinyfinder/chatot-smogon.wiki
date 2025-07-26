## Usage
*Availability: Select Guilds*

`/multiban server remove <id>`

* `id`: The id of the server that Chatot should no longer ban from with [/multiban user](multiban-user)

**Example**:
```
/multiban server remove id:123456
```

## Permissions
* **Chatot**: Ban Members
* **Users**: Ban Members

## Description

*Summary: Removes a server from the list of those covered by `multiban`.*

The reciprocal of [/multiban server add](multiban-server-add), removing a server from the list of those subject to [/multiban user](multiban-user). Useful if a Discord is archived and no longer serviceable.

Users are required to have the Ban Members permission in any Discord to which `multiban` applies to run these commands.
