## Usage
*Availability: Select Guilds*

`/rmt channel remove <channel> [meta]`

* `channel`: The channel (id) tracking RMTs
* `meta` (Optional): The format to no longer ping for within the `channel`

**Example**:
```
/rmt channel remove channel:123456 meta:gen9ou
```

## Permissions
* **Chatot**: None
* **Users**: Ban Members

## Description

*Summary: Turns off pinging for a format within a RMT channel.*

If a `meta` is provided, new RMTs for that meta will no longer be tracked/notified for within the provided channel. If no `meta` is provided, all tracking is turned off in that channel. Note that removing all metas from being tracked in a channel will remove it from the list of channels used to gather [linecounts](rmt-linecount).