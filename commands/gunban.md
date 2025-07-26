## Usage
*Availability: Select Guilds*

`/gunban <user> [reason]`

* `user`: Discord account (id) of the person to ban
* `reason` (Optional): Reason for the audit log/modlog embed. Default: 'Unbanned from forums'

**Example**:
```
/gunban user:123456
```

## Permissions
* **Chatot**: Ban Members
* **Users**: Admin

## Description

*Summary: Unbans the specified `user` from every official and opted-in server.*

This command essentially undoes a global ban done with the [/gban](gban) subcommands. Bans in servers that were not done with `/gban` are left in place; in other words, if a user was banned in a server before they were gbanned, the ban is not lifted in that server. Note that unlike `/gban user`, a confirmation message is not required. The timestamps and reasonings from the modlog are used in determining which bans were global. This feature only applies to servers that are currently opted into gbans or are official.