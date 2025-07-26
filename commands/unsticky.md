## Usage
*Availability: All Guilds*

`Right click/long press on message > Apps > (un)sticky`

**Example**:
```
Right click/long press on message > Apps > (un)sticky
```

## Permissions
* **Chatot**: Manage Messages
* **Users**: Manage Messages

## Description

*Summary: Sets a pin to be kept at the top of the pin list.*

This is a message context menu command. To access, right click (long press on mobile) on a message, then go to Apps > (un)sticky. Stickying a message will keep it at the top of the pins list even if other messages are subsequently pinned in the channel. Running the command again on the message will restore the default Discord functionality (newest pins on top). This command operates under the following interactions:

| Message is...  | Action |
| ------------- | ------------- |
| Not pinned + not stickied | Pins the message and keeps it at the top |
| Pinned + not stickied | Moves the pin to the top (if necessary) and keeps it there |
| Pinned + stickied | No longer keeps the message at the top (restores default functionality) |
| Manually unpinned + stickied | Message is unpinned and no longer kept at the top if re-pinned (restores default functionality) |

Only 1 message is allowed to be stickied per channel; if a new message is stickied, the functionality will transfer to the new message (the old message will not be unpinned and must be done so manually). The bot will automatically delete the system pinned message alert.