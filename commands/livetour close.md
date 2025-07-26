## Usage
*Availability: Select Guilds*

`/livetour close <post>`

* `post`: Message link to the signup post

**Example**:
```
/livetour close post:discord/message/url
```

## Permissions
* **Chatot**: View Channel, Send Messages
* **Users**: Admin

## Description

*Summary: Closes signups for a live tour.*

Should signups want to be closed early, the `close` subcommand can be used. This command edits the close time in the embed so users are aware and collects the reactions on the post. As with [/livetour create](livetour-create), the bot will post a message tagging the person who ran the command with a list of names in the channel where the command was run.