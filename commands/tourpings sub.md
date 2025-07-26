## Usage
*Availability: All Guilds*

`/tourpings sub <tour> <role> <channel>`

* `tour`: The tour/tournament you want to subscribe to
* `role`: The role in your server that should be pinged
* `channel`: The channel where you want the ping to go


**Example**:
```
/tourpings sub tour:Tour Name role:123456 channel:987654
```

## Permissions
* **Chatot**: (Optional) Ping All Roles, View Channel, Send Messages | Send Messages in Threads for target `channel`
* **Users**: Ban Members

## Description

*Summary: Role pings for `tour` in another server will also ping `role` in this server.*

When a role setup for the ping relay network gets pinged, staff can use this command to have Chatot also ping a role in their server. For example, if role `@OU Matches` gets pinged in the OU server when an important game starts, Chatot will ping `role` in `channel` within your server as well. `tour` is name of the matches that are pinged for.

You may want to consider setting up this subscribed role as a [react role](reactrole).

Only tours setup with the [/tourpings host add](tourpings-host-add) command can be subscribed to.