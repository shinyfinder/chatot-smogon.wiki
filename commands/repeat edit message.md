## Usage
*Availability: All Guilds*

`/repeat edit message <id> <message>`

* `id`: Unique identifier for this repeated message
* `message`: The text to repeat

**Example**:
```
/repeat edit message id:ps message:it's still down...
```

## Permissions
* **Chatot**: View Channel, Send Messages (In Threads)
* **Users**: Ban Members

## Description

*Summary: Modifies the text of a repeated message.*

This command modifies the text of a repeated message. The `id` can be obtained from [/repeat-list](repeat-list) if you forgot it. This command does not modify the interval of a repeated message. For example, suppose a currently-repeating message is sent every 5 minutes--00:00, 00:05, 00:10, etc. You run this command at 00:07 to change the repeated text. The next message will still be sent at 00:10, and every 5 minutes thereafter. 