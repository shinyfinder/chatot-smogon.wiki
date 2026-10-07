## Usage
*Availability: All Guilds*

`/config ping listperms [role]`

* `role` (Optional): The specific role to query

**Example**:
```
/config ping listperms
```

## Permissions
* **Chatot**: None
* **Users**: Ban Members

## Description

*Summary: Lists a role's ability to ping other roles with /ping.*

This command prints all roles' abilities to ping other roles in the server with [/ping](ping). This command responds ephemerally with an embed that users can navigate the pages of with the provided buttons. These buttons expire after some amount of time (10 minutes), after which time the command will need to be run again. Also note that the results are cached when this command is run, so if you are actively changing permissions with the [giveperms](config-ping-giveperms) and [removeperms](config-ping-removeperms) subcommands, the changes will not be reflected unless you run this command again.

Providing the optional `role` parameter will return the permissions for only that role.