## Usage
*Availability: Select Guilds*

`/gban group`

**Example**:
```
/gban group
```

## Permissions
* **Chatot**: Ban Member, Attach Files, View Channel, Send Messages | Send Messages in Threads
* **Users**: Admin

## Description

*Summary: Bans the specified users from every official and opted-in server.*

A popup is opened where you can enter the IDs of the users and an optional reason for the audit log. The default message ("Banned from forums") is used if none is provided. When entereing IDs, please enter 1 per line. Upon completion, IDs any other Discord accounts that share a common Smogon forum account with the banned user(s) are returned as well. You may consider running this command again for these accounts; however, Discord bans are inheriently IP based.

The output and behavior of this command is otherwise the same as [/gban user](gban-user).

The `gban` group of commands is only usable in the main Discord server by Senior Staff (SS) and Upper Staff.
