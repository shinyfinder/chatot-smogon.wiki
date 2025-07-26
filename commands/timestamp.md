## Usage
*Availability: All Guilds | DMs with Chatot | DMs with Others*

`/timestamp <month> <day> <year> <hour> <minute> <second> <offset> <format>`

* `month`: Month number
* `day`: Day of the month
* `year`: 4-digit year
* `hour`: Hour of your timestamp, in 24-hr format
* `minute`: Minute of your timestamp
* `second`: Second of your timestamp
* `offset`: The UTC/GMT offset of the datetime entered (positive/negative number)
* `format`: The timestamp display type

**Example**:
```
/timestamp month:7 day:25 year:2025 hour:17 minute:15 second:30 offset:-4 format:Jan 1 2023, 1:23 AM
```

Results in timestamp `July 25 2025, 5:15 PM` that displays in the local time of whoever sees it.

## Permissions
* **Chatot**: None
* **Users**: None

## Description

*Summary: Embeds an entered date/time into Discord that appear in the viewer's local time.*

Most options are self evident. When entering the hour, please use a 24 hr format. Although the options are presented using a 12-hour clock, they can show up to others in a 24 hour format depending on their language settings. For example, the default option will show up to others as `November 28, 2018 9:01 AM` if they have a 12 hour clock based on their Discord language settings, or `28 November 2018 09:01` if they natively use a 24 hour clock.

Chatot will also post a copy/pastable output if you need to use the timestamp in another message.