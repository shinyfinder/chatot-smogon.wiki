## Usage
*Availability: All Guilds*

`/modlog <user>`

* `user`: Username (id) of the person to look up

**Example**:
```
/modlog user:123456
```

## Permissions
* **Chatot**: None
* **Users**: Ban Members

## Description

*Summary: Posts a list of moderation actions against a specified `user`.*

Moderation actions taken against the `user` are looked up in the database and sent in an embed with their relative timestamps and any audit log information provided at the time. Logged actions are:

- Ban / Unban
- Kick
- Timeout / Untimeout