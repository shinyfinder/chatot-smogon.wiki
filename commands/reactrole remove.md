## Usage
*Availability: All Guilds*

`/reactrole remove <emoji>`

* `emoji`: Emoji users must react with to receive their role (does not support Nitro emojis)


**Example**:
```
/reactrole remove emoji::thumbsup:
```

## Permissions
* **Chatot**: Manage Messages, Manage Roles, Add Reactions, View Channel, Send Messages | Send Messages in Threads
* **Users**: Manage Roles

## Description

*Summary: Removes an emoji option from the reactrole message to receive a role.*

Removes the specified emoji from the list of reactions the bot listens for on the post. Removing an emoji will cause the bot to remove the specified reaction from the monitored message. Additionally, if the bot is the owner of the message, it will update the emoji list contained in the message's embed automatically. This action do not remove the role(s) from the users. When specifying the emoji, please use the actual emoji object -- in other words, use the `:name:` syntax to post the emoji into the respective field, as if you were trying to use the emoji in a message. 
