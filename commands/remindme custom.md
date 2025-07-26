## Usage
*Availability: All Guilds | DMs with Chatot | DMs with Others*

`/remindme custom <month> <day> <year> <hour> <minute> <second> <offset> <message>`

* `month`: Month number
* `day`: Day of the month
* `year`: 4-digit year
* `hour`: Hour of your reminder timestamp, in 24-hr format
* `minute`: Minute of your reminder timestamp
* `second`: Second of your reminder timestamp
* `offset`: The UTC/GMT offset of the datetime entered (positive/negative number)
* `message`: Your reminder message

**Example**:
```
/remindme custom month:7 day:25 year:2025 hour:17 minute:15 second:30 offset:-4 message:gm
```

Results in reminder `message` being sent at `July 25, 2025 17:15:30 GMT-4`.

## Permissions
* **Chatot**: None
* **Users**: None

## Description

*Summary: Creates a reminder sent at the specified time.*

Allows you to have the bot remind you of your `message` at the specified date and time. The bot will send a test DM once the command is sent. This will ensure the bot has the necessary permissions to send your reminder later on. When entering a number for the hour, please use a 24 HR time format.

Note that the times sent are the minimum times after which you will be reminded. If the bot is busy doing something at the time of your reminder, there may be a slight delay (this should be fairly negligible im most cases). If for some reason the bot is offline at the time of your reminder, no reminder will be sent.

See [/remindme manage](remindme-manage) for cancelling the reminder.