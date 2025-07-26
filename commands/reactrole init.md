## Usage
*Availability: All Guilds*

`/reactrole init [message]`

* `message` (Optional): ID of the message users react on

**Example**:
```
/reactrole init
```

## Permissions
* **Chatot**: Manage Messages, Manage Roles, Add Reactions, View Channel, Send Messages | Send Messages in Threads
* **Users**: Manage Roles

## Description

*Summary: Allows users to react to a message to receive a role.*

Initializes a post--whether to have Chatot post a new one or to use one of your own--that allows users to react to gain a role. The `init` subcommand should be used in the same channel as the message users need to react on (the remaining subcommands can be used anywhere in the server) and be located in a public channel. If no message ID is provided, the bot will post a new message to the interaction channel that will be used to receive reactions. Emojis must be available in the server in which the command is used. The same emoji cannot be used for multiple roles.

This command must be used first before the [other subcommands](reactrole) become active.