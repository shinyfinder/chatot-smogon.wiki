## Usage
*Availability: All Guilds*

`/tourpings host editrole <tour> <role>`

* `tour`: The name of the tour
* `role`: The new role whose pings are relayed to other servers

**Example**:
```
/tourpings host editrole tour:Tour Name role:123456
```

## Permissions
* **Chatot**: View Channel where `role` is pinged
* **Users**: Ban Members

## Description

*Summary: Edits the role whose pings get relayed to other servers.*

This subcommand allows staff to edit the role that gets pinged for a tour. This command does not alert the subscriber list, so any servers that are subscribed to the tour will still receive alerts with the new role. Note that the restrictions apply as set forth in the [/tourpings host add](tourpings-host-add) subcommand.