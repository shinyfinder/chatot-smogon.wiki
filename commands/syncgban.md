## Usage
*Availability: All Guilds*

`/syncgban`

**Example**:
```
/syncgban
```

## Permissions
* **Chatot**: Ban Members, Attach Files
* **Users**: Ban Members

## Description

*Summary: Ensures all gbans are enforced in the server.*

This command ensures that any active gbans are enforced in the server, without overwriting any bans you have in place. If any missing bans are found, they are banned. If any bans fail, they will be reported. Please ensure that Chatot can reasonably ban any users in question (i.e. its role is high enough in the roles list) before running this command. Users who are banned with this command are subject to being unbanned if/when the [/gunban](gunban) command is run by Senior Staff.

If you have [logging](config-logging-channel) enabled, Chatot will report if it has trouble banning a user during the global ban process in the logging channel. If you did not receive an error message and were not contacted by Senior Staff, then you can reasonably assume that the list of gbans is up to date. However, if you just want to make sure, feel free to run this command.

Gbans are automatically synced during the [opt-in](opt-in) process.