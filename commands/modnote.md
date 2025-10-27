## Usage
*Availability: All Guilds*

`/modnote <user> <type> <note>`

* `user`: Discord user profile (or id)
* `type`: The type of modnote (Note, Warning, Custom Punishment)
* `note`: The text for the modnote

**Example**:
```
/modnote user:123456 type:Note note:Told to stop
```

## Permissions
* **Chatot**: None
* **Users**: Ban Members

## Description

*Summary: Adds a note to a user that will show up in their modlogs.*

This command adds a note to a user's account that will show up in their [server modlogs](modlog) and [global modlogs](gmodlog). Text entered here is for mod internal use only, meaning nothing will be shown or sent to the user being noted. Essentially, it provides a way to keep a record of conversations you have with the user or to track mod actions that may not be covered by some other logged event.

Logging of notes to a channel is supported with [/config logging channel](config-logging-channel).

This action is also available by right clicking on a user and selecting [Add modnote](add-modnote).