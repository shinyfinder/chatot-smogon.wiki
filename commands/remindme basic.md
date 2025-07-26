## Usage
*Availability: All Guilds | DMs with Chatot | DMs with Others*

`/remindme basic <time> <message>`

* `time`: Delay after which to remind you
* `message`: Your reminder message

**Example**:
```
/remindme basic time:30 Min message:say hi to chatot
```
Results in reminder `message` being sent `in 30 minutes`.
## Permissions
* **Chatot**: None
* **Users**: None

## Description

*Summary: Creates a reminder sent after the specified delay.*

The bot will send a test DM once the command is sent. This will ensure the bot has the necessary permissions to send your reminder later on. The `basic` subcommand can be used to quickly pick a relative delay from a list of options after which you will be sent your reminder. If you wish to set a custom time, you can do so with the [/remindme custom](remindme-custom) subcommand.

Note that the times sent are the minimum times after which you will be reminded. If the bot is busy doing something at the time of your reminder, there may be a slight delay (this should be fairly negligible im most cases). If for some reason the bot is offline at the time of your reminder, no reminder will be sent.

See [/remindme manage](remindme-manage) for cancelling the reminder.