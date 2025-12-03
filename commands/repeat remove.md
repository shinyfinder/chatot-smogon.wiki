## Usage
*Availability: All Guilds*

`/repeat remove <id>`

* `id`: A unique identifier for this repeated message (unique per server)

**Example**:
```
/repeat remove id:ps
```

## Permissions
* **Chatot**: View Channel, Send Messages (In Threads)
* **Users**: Ban Members

## Description

*Summary: Turns off a repeated message.*

This command has Chatot stop repeating the specified message and removes it from the database. If you wish to turn it back on, you'll need to set it up again with [/repeat add](repeat-add). Note that `id` is the id you provided when setting up the repeated message, not the Message ID you copy from Discord. See [/repeat list](repeat-list) to see the list of ids and repeated messages setup for your server.