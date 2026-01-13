## Usage
*Availability: All Guilds*

`/config stickyroles remove <role>`

* `role`: The role to stop readding.

**Example**:
```
/config stickyroles remove role:comp-banned
```

## Permissions
* **Chatot**: Manage Roles
* **Users**: Ban Members

## Description

*Summary: Removes the persistence of a role.*

This command will remove a role from being automatically readded if users holding the role leave and rejoin the server. Keep in mind that running this command will also remove the records of user's needing this role to be readded if they join your server again. So, if you mistakenly turn off this feature for a role then turn it back on, Chatot won't remember who had it before you turned it off.