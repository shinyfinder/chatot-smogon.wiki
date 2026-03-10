## Usage
*Availability: All Guilds*

`/repeat add bymeessages <id> <frequency> <message>`

* `id`: A unique identifier for this repeated message (unique per server)
* `frequency`: How many messages have to be sent before sending the repeated message
* `message`: The text to repeat (does not ping)

**Example**:
```
/repeat add bymessage id:outage frequency:100 message:PS is currently down
```

## Permissions
* **Chatot**: View Channel, Send Messages (In Threads)
* **Users**: Ban Members

## Description

*Summary: Repeats a message on an interval.*

This command has Chatot repeat the provided `message` in the channel this command is run in on the specified interval. You can specify a `frequency` of 50-1000 messages. The `id` you provide must be unique within the server; this id is what you will use to manage this repeated message. There is no restriction on the number of repeated messages you can have running at each time. Each channel must be set up separately if you wish to repeat the same message in multiple channels (this is to provide you with flexibilty to specify the interval appropriate for the target channel).

Upon running this command, Chatot will immediately send your `message` to the interaction channel, then once every `frequency` messages. Although mentions within your `message` may render in your client to link to a person's profile/role, the text does not ping them. Chatot's messages are not counted.