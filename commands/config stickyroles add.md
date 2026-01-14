## Usage
*Availability: All Guilds*

`/config stickyroles add <role>`

* `role`: The role to readd if a holder leaves and rejoins

**Example**:
```
/config stickyroles add role:comp-banned
```

## Permissions
* **Chatot**: Manage Roles
* **Users**: Ban Members

## Description

*Summary: Configures a role to automatically readd to a user if they leave and rejoin.*

This command is used to setup a role that will persist on users if they leave the server while having the role and later rejoin. One use case could be to ensure users with a punishment role cannot leave the server and rejoin to evade punishment (keep in mind they could still join on an alt). Roles that are above Chatot's within the roles hierarchy, managed by Discord, and any veriification roles for your server are incompatible with this system -- Chatot will check for compatibility when you run this command.

This process respects verification; it will not readd the roles until the user has passed your server's verification requirements.

If a user is banned from your server, they will not have roles automatically reapplied if they ever rejoin (this does not apply to verification, which is a separate system). This is to ensure banned users are not immediately given rank in your server on unban.