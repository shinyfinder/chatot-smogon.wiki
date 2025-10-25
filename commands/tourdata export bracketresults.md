## Usage
*Availability: Select Guilds*

`/tourdata export bracketresults [broadcast]`

* `broadcast` (Optional): Whether to make the output private or public. Default: false (private)

**Example**:
```
/tourdata export bracketresults
```

## Permissions
* **Chatot**: View Channel, Send Messages (in Threads), Attach Files
* **Users**: Ban Members

## Description

*Summary: Exports the results of any bracket posts in the channel.*

Parses the channel for any messages containing brackets with results indicated. These messages are formatted as `**(W) <@116010375790592003>** vs <@1182485696678727710> (L)` or a variation thereof. The winner and loser are extracted from the bracket messages and exported to a .csv containing the winner and loser formatted for bracketmaker, and the matchup result formatted for the circuit points spreadsheet.