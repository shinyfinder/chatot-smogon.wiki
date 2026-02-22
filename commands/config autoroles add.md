## Usage
*Availability: All Guilds*

`/config autoroles add <role>`

* `role`: The role to automatically add

**Example**:
```
/config autoroles add role:new-user
```

## Permissions
* **Chatot**: Manage Roles
* **Users**: Ban Members

## Description

*Summary: Configures a role to automatically add to a user when they join.*

This command is used to setup a role that will be automatically added to every user when they join. Roles that are above Chatot's within the roles hierarchy or managed by Discord are incompatible with this system -- Chatot will check for compatibility when you run this command.

The roles are added before verification is checked. If you auto-add an access role, users may be able to bypass verification. 