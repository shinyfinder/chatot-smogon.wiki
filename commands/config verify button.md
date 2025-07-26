## Usage
*Availability: All Guilds*

`/config verify button <channel>`


* `channel`: The text channel to send the verify button to.

**Example**:
```
/config verify button channel:123456
```

## Permissions

* **Chatot**: View Channel, Send Messages (required in target `channel`)
* **Users**: Ban Members

## Description

*Summary: Posts a button for users to initiate the verification flow.*

This command sends a button to the designated channel that users can press to initiate the verification flow. Pressing this button is equivalent to running the `/verify` command, presenting an alternative interface for users. The button has the benefits of not requiring a slash command (which may not show up depending on their client version) and not requiring users to have the `Send Messages` permission in the channel where the button is sent (Chatot will still need the permission so it can send the button there).