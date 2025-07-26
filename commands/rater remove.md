## Usage
*Availability: Select Guilds*

`/rater remove <format> <user>`

* `format`: Tier which the user raters teams for (i.e. OU, UU, NatDex, etc)
* `user`: Username (or id) of the rater

**Example**:
```
/rater remove format:ou user:123456
```

## Permissions
* **Chatot**: None
* **Users**: Manage Roles

## Description

*Summary: Removes a rater from the specified format.*

Raters who are added to a format are pinged when new RMTs for that format are posted in the RMT channels in the main Smogon Discord. This command removes them from the list of users who rate the format. Raters can configure their ping preferences (including turning them off) with [/rmtpings](rmtpings).

To quickly remove a user from all formats they rate, see [/rater removeall](rater-removeall).