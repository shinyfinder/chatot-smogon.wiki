## Usage
*Availability: All Guilds*

`/find user <name>`

* `name`: The username, display name, or nickname of the user

**Example**:
```
/find user name:shinyfinder
```

## Permissions
* **Chatot**: None
* **Users**: Ban Members

## Description

*Summary: Finds a user's profile with the provided criterion.*

The `/find user` subcommand attempts to find every unique user matching the provided name, searching across all of the servers the bot is in. The bot supports searching against their display name (the default name shown across Discord for their account), their nickname (the server-specific name a user can set), or username (the unique name associated with their account). At most 1 result is shown per user; the current guild is searched first. Output is formatted as `display|nickname (username): <@id>`. 