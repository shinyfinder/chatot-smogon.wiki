## Usage
*Availability: Select Guilds*

`/rmtfeed source add <url>`

* `url`: The link to the Smogon subforum where new RMT threads are posted

**Example**:
```
/rmtfeed source add url:https://www.smogon.com/forums/forums/sv-ou-teams.748/
```

## Permissions
* **Chatot**: None
* **Users**: Ban Members

## Description

*Summary: Tracks a subforum for new threads.*

Chatot will track subforums added via their `url` for new threads. Depending on your alert preferences (see: [/rmtfeed destination](rmtfeed-destination)), Chatot will ping a role in your specified channel if a thread thread is posted matching your desired subforum and thread prefix.

Subforums must be first added with this subcommand before any channel alerts can be configured.
