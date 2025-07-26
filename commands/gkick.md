## Usage
*Availability: Select Guilds*

`/gkick <user> [reason]`

* `user`: Discord account (id) of the person to ban
* `reason` (Optional): Reason for the audit log. Default: 'Compromised'.

**Example**:
```
/gkick user:123456
```

## Permissions
* **Chatot**: Kick Members
* **Users**: Admin

## Description

*Summary: Kicks the specified `user` from every official and opted-in server.*

Similar to [/gban user](gban-user) except the user is globally kicked from all official and opted-in servers instead of banned. Responds with any official servers the user was not able to be kicked from.