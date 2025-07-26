## Usage
*Availability: All Guilds*

`/opt in`

**Example**:
```
/opt in
```

## Permissions
* **Chatot**: Ban Members, Attach Files
* **Users**: Ban Members

## Description

*Summary: Opts the server into gbans/gkicks.*

Unofficial Smogon servers can run this command in order to opt into global ban (gban) and global kick (gkick) support, which bans/kicks a user from every server where this support is enabled. By default, servers are opted out, unless it is an official server. Gban support is mandatory for official Smogon servers and cannot be opted out of. This process respects any bans already in place and will not overwrite nor undo them. It is recommended to also set up logging with [/config logging channel](config-logging-channel) so that you may be alerted of any actions or errors during the process. 

Upon opting in, any missing gbans are automatically applied to the server. This syncing process can be done again at any time with [/syncgban](syncgban).