## Usage
*Availability: All Guilds*

`/reactrole add <role> <emoji> <description> [message]`

* `role`: Role the user receives upon reaction
* `emoji`: Emoji users must react with to receive their role (does not support Nitro emojis)
* `description`: Brief description of the role the users receive
* `message` (Optional): ID of the message users react on

**Example**:
```
/reactrole add role:@Role Name emoji::thumbsup: description:description
```

![reactrole example](../images/reactrole.png)

## Permissions
* **Chatot**: Manage Messages, Manage Roles, Add Reactions, View Channel, Send Messages | Send Messages in Threads
* **Users**: Manage Roles

## Description

*Summary: Adds an emoji option to the reactrole message to receive a role.*

Adds an emoji+role pair to the monitored message. Adding an emoji will cause the bot to add the specified reaction to the monitored message. Additionally, if the bot is the owner of the message, it will update the emoji list contained in the message's embed automatically. When specifying the emoji, please use the actual emoji object -- in other words, use the `:name:` syntax to post the emoji into the respective field, as if you were trying to use the emoji in a message. Emojis must be available in the server in which the command is used. The same emoji cannot be used for multiple roles.

Although a required field, the `description` is only relevant for a react role message owned by the bot. This is the text that shows up in the embed posted by Chatot so users know what the role does. If you (or anyone other than Chatot) own the post, then this field is ignored. 

`message` is required when you have more than 1 react role message in a server.
