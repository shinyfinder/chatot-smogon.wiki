## Usage
*Availability: All Guilds*

`/reactrole clear [message]`

* `message` (Optional): ID of the message users react on


**Example**:
```
/reactrole clear message:123456
```

## Permissions
* **Chatot**: Manage Messages, Manage Roles, Add Reactions, View Channel, Send Messages | Send Messages in Threads
* **Users**: Manage Roles

## Description

*Summary: Resets a reactrole message.*

The `clear` subcommand, if no `message` id is provided, empties the reaction/role pair database for this server, clears the message of its reactions, and, if applicable, resets the embed to its initial values. In short, it provides a clean slate, which means a new react role message will need to be initialized. If a `message` id is provided, only that message will be targeted/reinitialized. Note that this subcommand does not remove the roles from the users.