## Usage
*Availability: Select Guilds*

`/tourdata export signups [exclude] [broadcast]`

* `exclude` (Optional): User to exclude from signups
* `broadcast` (Optional): Whether to make the output private or public. Default: false (private)

**Example**:
```
/tourdata export signups
```

## Permissions
* **Chatot**: View Channel, Send Messages (in Threads), Attach Files
* **Users**: Ban Members

## Description

*Summary: Exports tour signups from the channel.*

Parses the channel the command is ran in to retrieve a unique listing of any users who sent a message. Results are exported to a .csv file containing the ID, tag, and ID formatted for bracketmaker input of each unique author. A user can be specified to be excluded, typically used for hosts.