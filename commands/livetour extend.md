## Usage
*Availability: Select Guilds*

`/livetour extend <post> <duration> <units>`

* `post`: Message link to the signup post
* `duration`: How long to extend signups
* `units`: The time units of the duration

**Example**:
```
/livetour extend post:discord/message/url duration:15 units:Minutes
```

## Permissions
* **Chatot**: None
* **Users**: Admin

## Description

*Summary: Extends the signup period for a live tour.*

In the event signups need to be extended, users may run the `extend` subcommand. This command extends (or reopens) the signup window for the provided duration, relative to the original close date. Users must provide a link to the signup post (right click > Copy Message Link).