## Usage
*Availability: All Guilds*

`/timeout <user> <timeframe> [reason] [dm]`

* `user`: Username (id) of the person to be kicked.
* `timeframe`: How long to time them out for
* `reason` (Optional): Reason for the audit log (not sent to the user)
* `dm` (Optional): Message to be sent to the user

**Example**:
```
/timeout user:123456 timeframe:5 Min reason:talking too much
```

## Permissions
* **Chatot**: TImeout Members
* **Users**: Timeout Members

## Description

*Summary: Times out a user.*

Durations span 1 min - 1 week. The same default times as Discord are used and add 6-, 12-, and 18-hour options. This command also grants the ability to DM the user when timing them out. If you choose to `dm`, your message is prepended with

> You have been timed out from [guild name] for the following reason: 