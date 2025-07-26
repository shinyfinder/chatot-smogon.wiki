## Usage
*Availability: Select Guilds*

`/rmt channel add <channel> <meta>`

* `channel`: The channel (id) to track RMTs
* `meta`: The tier to track new RMTs for within the provided channel

**Example**:
```
/rmt channel add channel:123456 meta:gen9ou
```

## Permissions
* **Chatot**: None
* **Users**: Ban Members

## Description

*Summary: Adds a channel for RMT tracking.*

Adds a channel to the database to be tracked for RMTs within the main Smogon Discord. Channels must be setup for tracking before raters can be alerted within in or [linecounts](rmt-linecount) can be retrieved from it. The syntax for `meta` matches that used by PS.
