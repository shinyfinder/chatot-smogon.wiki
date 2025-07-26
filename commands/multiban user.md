## Usage
*Availability: Select Guilds*

`/multiban user <profile> [reason]`

* `profile`: The user's Discord profile or user id
* `reason`: The ban reason for the audit log

**Example**:
```
/multiban user profile:123456 reason:annoying
```

## Permissions
* **Chatot**: Ban Members, View Channel, Send Message | Send Messages in Threads
* **Users**: Ban Members

## Description

*Summary: Bans a user from multiple servers.*

Bans the selected user from the server this command is run in + any servers set up with [multiban server add](multiban-server-add). Any servers which Chatot is unable to ban the user from are reported at the end, as well as any known alts of the banned user. Because this command results in a ban from multiple servers, you have to confirm your intent in a followup message.

Users are required to have the Ban Members permission in any Discord to which `multiban` applies to run these commands.