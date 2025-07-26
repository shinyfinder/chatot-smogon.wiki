## Usage
*Availability: All Guilds*

`/whois discord <user>`

* `user`: Discord profile/id

**Example**:
```
/whois discord user:123456
```

## Permissions
* **Chatot**: None
* **Users**: Ban Members

## Description

*Summary: Returns Discord-forum connections for the provided `user`.*

The `discord` subcommand is used to get a user's forum information given their discord profile or user id. Selecting a user's profile from the suggested options is only available if the user is in the server. Looking up the profile of users who are not currently in the server should be done via their Discord user id (ids can also be used if they are in the server). 

Discord users do not need to be in the server for these commands to work. To return data, users who are looked up with this command must first have linked their accounts with the [/verify](verify) functionality.

This command is [also available](who-is-this) by right clicking (long pressing) on a user. Right click > Apps > Who is this?
