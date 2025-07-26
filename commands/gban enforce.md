## Usage
*Availability: Select Guilds*

`/gban enforce <server>`

* `server`: Name (case insensitive) or id of the server to restore gban enforcement (mark it as official)

**Example**:
```
/gban enforce server:123456
```

## Permissions
* **Chatot**: None
* **Users**: Admin

## Description

*Summary: Marks the `server` as official, enforcing gbans.*

Passing a server name/id to the enforce subcommand will mark it as official. Gban errors are reported only for official servers and these servers cannot opt out of gbans. Upon running this command, current gbans are synced in the target `server`.

The `gban` group of commands is only usable in the main Discord server by Senior Staff (SS) and Upper Staff.