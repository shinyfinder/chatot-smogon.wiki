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

This command is used to setup a role that will be automatically added to every user when they join. Roles that are above Chatot's within the roles hierarchy, managed by Discord, and any veriification roles for your server are incompatible with this system -- Chatot will check for compatibility when you run this command.

This process respects verification; it will not add the roles until the user has passed your server's verification requirements. If no requirements are present, Chatot will apply the autorole(s).