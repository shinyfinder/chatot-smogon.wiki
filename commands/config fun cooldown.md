## Usage
*Availability: All Guilds*

`/config fun cooldown <seconds>`

* `seconds` The cooldown in seconds (integer value) between triggers of the fun message reply features. Range: 0-600 (10 minutes).

**Example**:
```
/config fun cooldown seconds:60
```

## Permissions
* **Chatot**: None
* **Users**: Ban Members

## Description

*Summary: Sets a cooldown for Chatot's fun message reply functionality.*

This command sets the limit on how often the fun message reply features ("hi chatot" etc functions) can be triggered. The cooldown is applied on a per-channel basis.

By default, no cooldown is used.