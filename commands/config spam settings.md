## Usage
*Availability: All Guilds*

`/config spam settings`


**Example**:
```
/config spam settings
```

## Permissions
* **Chatot**: Manage Messages, Timeout- | Ban- | Kick Members (depending on selected punishment)
* **Users**: Ban Members

## Description

*Summary: Configures Chatot's response to spam messages.*

"Spam" is considered to be messages with the same content being posted to more than 2 channels in rapid succession (< 10 seconds). Forwarding a message will not trip this criteria; however, forwarding to multiple channels at once will. This command allows you to configure Chatot's actions when it detects spam.

Running this command presents the user with a modal. Users are presented with multiple optional fields:

* `Punishment` - The punishment to give to the offending member when they spam. Options are ban, kick, timeout (1 hour), or none.
* `Delete Messages?` - Whether Chatot should delete the offending messages automatically. 
* `Immune Roles` - Members who have the selected roles will be ignored by the spam system (i.e. staff roles).
* `Alert Channel` - When spam is detected, Chatot will send an alert with the message content to the selected channel. This alert is designed to contain minimal info for space concerns, so additional info, like attachments, are handled by the normal logging functionality in your normal logging channel.
* `Alert Roles` - When spam is detected, ping these roles within the `Alert Channel`.

Remember that any automated system is best effort. It's always a good idea to double check that your desired outcome has occurred.