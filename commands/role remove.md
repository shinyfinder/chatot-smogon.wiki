## Usage
*Availability: All Guilds*

`/role remove <role> [user1-6]`

* `role`: Role to remove from users
* `user` (Optional): Affected users (accepts ids). At least 1 is required.

**Example**:
```
/role remove role:123456 user1:987654
```

## Permissions
* **Chatot**: Manage Roles
* **Users**: Manage Roles

## Description

*Summary: Mananges the roles assigned to a member.*

The `/role` commands provide a way to manage the roles asigned to a group of users. At this time, this command removes the `role` from 1-6 users. If a larger set of users need to be targeted, see the [/role mass remove](role-mass-remove) command. 