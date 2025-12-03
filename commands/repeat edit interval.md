## Usage
*Availability: All Guilds*

`/repeat edit interval <id> <minutes>`

* `id`: Unique identifier for this repeated message
* `minutes`: How often to repeat the message (in minutes)

**Example**:
```
/repeat edit interval id:ps minutes:10
```

## Permissions
* **Chatot**: View Channel, Send Messages (In Threads)
* **Users**: Ban Members

## Description

*Summary: Modifies the interval of a repeated message.*

This command modifies the interval a repeated message is sent at. The `id` can be obtained from [/repeat-list](repeat-list) if you forgot it. The interval is measured from when this command is run, and it does not immediately resend the message. For example, suppose a currently-repeating message is sent every 5 minutes--00:00, 00:05, 00:10, etc. You run this command at 00:07 to change the interval to every 10 minutes instead. The next message will be sent at 00:17, and every 10 minutes thereafter. 