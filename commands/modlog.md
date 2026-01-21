## Usage
*Availability: All Guilds*

`/modlog <user> [broadcast]`

* `user`: Username (id) of the person to look up
* `broadcast`: Whether to make the output public (default: False)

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