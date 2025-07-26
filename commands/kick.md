## Usage
*Availability: All Guilds*

`/kick <user> [reason] [dm]`

* `user`: Username (id) of the person to be kicked
* `reason` (Optional): Reason for the audit log (not sent to the user)
* `dm` (Optional): Message to be sent to the user

**Example**:
```
/kick user:123456 reason:being a nuissance dm:lurk more
```

## Permissions
* **Chatot**: Kick Members
* **Users**: Kick Members

## Description

*Summary: Kicks a `user` from the guild in which the command is used.*

If you choose to send a `dm`, your message with prepended with

> You have been kicked from [guild name] for the following reason: 

Chatot is subject to the same DM restrictions as any other user. The DM will not be received if Chatot does not share a server with the `user` or if the `user` has their DMs turned off. Chatot will let you know if it was received in the response message.