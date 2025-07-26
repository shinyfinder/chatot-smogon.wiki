## Usage
*Availability: Select Guilds*

`/rmt linecount <start> <end>`

* `start`: Beginning timestamp to search over
* `end`: Ending timestamp to search over

**Example**:
```
/rmt lintcount start:Jan 1 2022 end:Jan 5 2022
```

## Permissions
* **Chatot**: Attach Files
* **Users**: Ban Members

## Description

*Summary: Dumps the linecounts of users with the Competitive Helper role over the specified time period.*

Useful for determining that the bot is live and receiving events.

Linecounts and average character counts are summed across all of the RMT channels in the main Smogon Discord over the time period specified. A varity of (US) date formats are accepted, but something like `Jan 1 2022` will always work. The provided days are inclusive: the range searched is 00:00:00 on `start` through 23:59:59 on `end` using the timezone of the server the bot is hosted on (EST/EDT).