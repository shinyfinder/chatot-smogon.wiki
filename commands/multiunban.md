## Usage
*Availability: Select Guilds*

`/multiunban <profile> [reason]`

* `profile`: The Discord profile or id of the user to unban
* `reason` (Optional): Reason for the audit log


**Example**:
```
/multiunban profile:123456
```

## Permissions
* **Chatot**: Ban Members
* **Users**: Ban Members

## Description

*Summary: Unbans a user from multiple servers.*

The counterpart to [/multiban](multiban-user), this command allows a server's staff to unban a user from multiple Discord servers at once. This functionality can be applied to servers with the [/multiban server add](multiban-server-add) command. 

Users are required to have the Ban Members permission in any Discord to which `multiunban` applies to run this command. 

Users who are currently globally banned cannot be unbanned with this command, even if the inital ban was put in place by server staff.
