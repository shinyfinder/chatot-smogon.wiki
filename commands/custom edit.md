
## Usage
*Availability: All Guilds*

`/custom edit <name>`

* `name`: Unique identifier for the command (exclude the prefix)

**Example**:
```
/custom edit name:rule1
```

## Permissions
* **Chatot**: None
* **Users**: Manage Guild (Server) & Manage Roles

## Description

*Summary: Edits a custom prefix command registered to the server.*

Custom commands are prefix commands, which users can use by entering the command on its own line in the chat, i.e. `!rule1`. Users are able to define custom snippets of text they can readily post with the bot. Custom commands can be used anywhere *and by anyone* in the guild in which they are registered, so try not to create commands that will be abused.

For customs to work, Chatot must have read and post message permissions in the channel in which the custom command is used.

This subcommand allows you to edit any registered commands. The same unique restrictions apply to the command name and its aliases. Everything is overwritten when using this command (i.e. removing an alias will be reflected without having to run the remove subcommand). The `name` field supports autocomplete (type to search).