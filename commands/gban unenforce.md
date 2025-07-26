## Usage
*Availability: Select Guilds*

`/gban unenforce <server>`

* `server`: Name (case insensitive) or id of the server to restore gban enforcement (mark it as official)

**Example**:
```
/gban unenforce server:123456
```

## Permissions
* **Chatot**: None
* **Users**: Admin

## Description

*Summary: Unmarks the `server` as official.*

Passing a server name or id will unmark it as being official; in this case, the server is automatically opted in so that there is no interruption in gban service. However, the server is now able to [opt out](opt-out) if they desire.

The `gban` group of commands is only usable in the main Discord server by Senior Staff (SS) and Upper Staff.