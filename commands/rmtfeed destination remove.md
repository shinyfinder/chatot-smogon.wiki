## Usage
*Availability: Select Guilds*

`/rmtfeed destination remove <subforum> [prefix]`

* `subforum`: The tracked RMT subforum on the Smogon forums
* `prefix` (Optional): The forum thread prefix

**Example**:
```
/rmtfeed destination remove subforum:SV OU Teams prefix:SV OU
```

## Permissions
* **Chatot**: View Channel, Send Messages | Send Messages in Threads
* **Users**: Ban Members

## Description

*Summary: Stops alerting on Discord for new RMT forum threads.*

This subcommand allows you to remove a specifc `subforum` + `prefix` mapping for sending alerts to Discord for new RMT threads. The mappings configured for your server can be retrieved with `/rmtfeed destination list`[rmtfeed-destination-list].

Imagine a server configuration of the following:
* `channel:12345 role:99999 subforum:SV OU Teams`
* `channel:12345 role:11111 subforum:SV OU Teams prefix:SV OU`

This means that threads posted in `SV OU Teams` with the prefix `SV OU` will ping role `11111` on Discord. All other threads posted to `SV OU Teams` will ping role `99999`.

Running this subcommand with `subforum:SV OU Teams prefix:SV OU` will remove that specifc entry from the configuration. Chatot's behavior becomes all threads posted to `SV OU Teams` will ping role `99999`.

If you had run this subcommand with `subforum:SV OU Teams`, only the default settings would be removed. That means that new threads posted to `SV OU Teams` with prefix `SV OU` will ping role `11111`. All other threads will not alert.

This command would need to be run twice to remove all alerts for threads posted in the `SV OU Teams` subforum.

Subforums must be first added with the [/rmtfeed source add](rmtfeed-source-add) subcommand before any channel alerts can be configured.
