## Usage
*Availability: Select Guilds*

`/tourdata export replaydata [broadcast]`

* `broadcast` (Optional): Whether to make the output private or public. Default: false (private)

**Example**:
```
/tourdata export replaydata
```

## Permissions
* **Chatot**: View Channel, Send Messages (in Threads), Attach Files
* **Users**: Ban Members

## Description

*Summary: Exports the replays posted in the channel.*

Parses the channel for any messages containing replays. Replays are collated in a .txt file, grouped by PS format.