## Usage
*Availability: Select Guilds*

`/livetour create <title> <channel> <duration> <units>`

* `title`: Name for the live tour. Used as the embed title
* `channel`: The channel to which the signup post is sent
* `duration`: How long signups are open
* `units`: The time units of the duration

**Example**:
```
/livetour create title:SV OU Live Tour channel:123456 duration:15 units:Minutes
```

## Permissions
* **Chatot**: Add Reaction, View Channel, Send Messages
* **Users**: Admin

## Description

*Summary: Creates a post users can react on to signup for a live tour.*

This command is used to manage signups for a live tour within the main Smogon Discord. Running the `create` subcommand will post an embed to the live tour announcement channel containing the provided title, relative timestamp signups will close, and the name of the host (assumed to be the person who ran the command). Users signup for the tour by reacting with a thumbs-up emoji, which the bot seeds on the embed when posted. At the end of the signup period, the bot collects the usernames of the people who reacted and pings the host with the list in the channel where the command was run. Subsequent reactions to this post after the signup period, reactions other than thumbs-up, and any reactions from the bot are ignored.

Signups are currently soft limited to 2 weeks. Here is an example of the output:

![Livetour create example](../images/livetour_create.PNG)