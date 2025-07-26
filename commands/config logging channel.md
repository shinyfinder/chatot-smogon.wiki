## Usage
*Availability: All Guilds*

`/config logging channel <channel>`

* `channel`: Channel to receive the logs


**Example**:
```
/config logging channel channel:123456
```

## Permissions
* **Chatot**: View Channel, Send Messages | Send Messages in Threads in target `channel`
* **Users**: Ban Members

## Description

*Summary: Configures a channel to receive server logs.*

Chatot no longer uses the concept of logging channel types; now, all actions can be chosen individually for any channel. This command sets up the provided channel to receive server logs. Running the command presents the user with a dropdown menu where they can select which options they want logged. Once at least one change is made to the items selected in the dropdown, clicking outside of the dropdown will submit your choices. Upon submission, your choices will overwrite the saved configuration for the channel. A server is allowed any number of logging channels. Note that a user's forum profile is only printed for joins if the server uses verification.

Chatot will only log message deletions and edits from channels that it has read access to.