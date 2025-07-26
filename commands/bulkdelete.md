## Usage
*Availability: Dev only*

`/bulkdelete <channel> <number>`

* `channel`: The channel to delete messages from
* `number`: How many messages to delete

**Example**:
```
/bulkdelete channel:123456 number:10
```

## Permissions
* **Chatot**: Manage Messages
* **Users**: Manage Messages

## Description

*Summary: Deletes multiple messages from a channel.*

This command deletes the specified number of messages from the specified channel. Messages must be newer than 2 weeks. This is currently a dev-only command, useful in triggering the bulkMessageDelete event.