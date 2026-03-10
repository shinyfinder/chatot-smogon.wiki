## Usage
*Availability: All Guilds*

`/repeat edit msginterval <id> <frequency>`

* `id`: Unique identifier for this repeated message
* `frequency`: Number of messages before repeating

**Example**:
```
/repeat edit msginterval id:ps frequency:500
```

## Permissions
* **Chatot**: View Channel, Send Messages (In Threads)
* **Users**: Ban Members

## Description

*Summary: Modifies the interval of a repeated message.*

This command modifies the interval a repeated message is sent at. The `id` can be obtained from [/repeat-list](repeat-list) if you forgot it. The interval is measured from when this command is run, and it does not immediately resend the message. So, updating the message frequency to `500` will resend the repeated messages `500` messages after this command was run. As with the `add` subcommand, there is a frequency limit of 50-1000 messages.