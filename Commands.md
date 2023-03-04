# Code Structure and Command Usage

## Code organization
Comments are provided within the `*.ts` files to offer a more precise understanding of what the code is doing line-by-line. For the sake of providiing a general overview, the core components of the bot are separated into different directories within `/src`. Any additions you make to the code will likely go within this folder. Commands (user interfaces with the bot) and events (triggers the bot listens for) are separated into their respective directories. Further, each command and event is given its own file. While it may be possible to oranize the files into further subdirectories, each feature being given its own file allows for easier debugging and isolation of code. Any functions used by the commands or multiple files are stored in the `/helpers` directoy. Type defintions needed by multiple files are stored within the `/types` directory. 

## Command usage

In the following list of commands, <> denote required fields while [] denote optional fields. At the least, the bot should be able to see previous messages and send them. The command definitions mention any additional permissions that may not be obvious; however, do not assume it is an exhaustive list.

### ban
`/ban <user> [timeframe] [reason] [dm]`

**Additional required permissions**: Ban user

**Description**: Bans a user from the guild in which the command is used.

**Scope**: Global

`user`: Username (id) of the person to be banned. The user does not need to be in the server.

`timeframe`: Time over which the users messages are to be deleted (defaults to none deleted if not specified)

`reason`: Reason for the audit log (not sent to the user)

`dm`: Message to be sent to the user. The assumed syntax is

> You have been banned from [guild name] for the following reason: 




### kick
`/kick <user> [reason] [dm]`

**Additional required permissions**: Kick user

**Description**: Kicks a user from the guild in which the command is used.

**Scope**: Global

`user`: Username (id) of the person to be kicked.

`reason`: Reason for the audit log (not sent to the user)

`dm`: Message to be sent to the user. The assumed syntax is

> You have been kicked from [guild name] for the following reason: 



### modlog
```
/modlog on
/modlog off
```
**Additional required permissions**: Send embeds

**Description**: Toggles logging of moderator actions to the channel in which the command is used.

**Scope**: Global

Only 1 logging channel is allowed per server. Logged actions are:

- Ban / Unban
- Kick
- Timeout / Untimeout
- Boost / Unboost
- Message delete (by mods)

Using the `modlog on` subcommand again in a different channel will begin logging in the new channel instead of the old one.



### ping
`/ping`

**Description:** Responds with 'pong'. Useful for determining that the bot is live and receiving events.

**Scope**: Global




### rater
```
/rater add <generation> <meta> <user>
/rater remove <generation> <meta> <user>
/rater list all
/rater list meta <geeneration> <meta>
```
**Additional required permissions**: Send embeds, add reaction, manage messages, send messages in threads

**Description**: Manages the database of RMT raters

**Scope**: Guild

`generation`: Two-letter acronym used to designate the gen (follows the syntax used in the dex)

`meta`: Tier which the user raters teams for (i.e. OU, UU, NatDex, etc)

`user`: Username (id) of the rater

Add and remove are self evident. Listing raters allows you to either list every rater for every meta (utilizing paginated embeds) in the case of `rater list all`, or for just the specified meta in the case of `rater list meta`. Adding or removing a rater automatically updates a public list of every rater for quick reference. Allowed metas are defined in the `/src/helpers/constants.ts` file.




### rfaq
```
/rfaq add
/rfaq remove <name>
/rfaq edit
/rfaq list [name]
```

**Description**: Manages the database of rfaqs

**Scope**: Global

`name`: Unique identifier for the rfaq, specified by the user on creation

The rfaq system is similar to that on PS, albeit with a slightly different syntax. Users are able to define custom snippets of text they can readily post with the bot. A modal (popup) is used when adding or editing a registered rfaq, allowing users to format the text as they'd like (formatting options are the same as a normal discord text box, except that you are free to enter line breaks). Using `rfaq list` without specifying a name will print the list of registered identifiers. RFAQs can be used anywhere in the guild in which they are registered.



### rmt
`/rmt <start> <end>`

**Additional required permissions**: Attach files

**Description**: Dumps the linecounts of users with the Competitive Helper role over the specified time period

**Scope**: Guild

`start`: Beggining timestamp to search over

`end`: Ending timestamp to search over

Linecounts and average character counts are summed across all of the RMT channels over the time period specified. A varity of (US) date formats are accepted , but something like `Jan 1 2022` will always work. The provided days are inclusive: the range searched is 00:00:00 on `start` through 23:59:59 on `end` using the timezone of the server the bot is hosted on (EST/EDT).




### rmtpings
`/rmtpings <status>`

**Description**: When a new RMT is posted, the initiator of this command will be pinged according to their specified online status.

**Scope**: Guild

`status`: Online status of the user (presence)

By default, users will be pinged whenever a new RMT is posted to the RMT channels regardless of their online status. This command gives raters the ability to subscribe to the pings depending on their online status. For example, they can be pinged only when they are idle, offline, or even not at all.



## RMT Monitoring

Although not a command, another primary feature of the bot is to monitor the RMT channels in the main Smogon server and alert raters whenever there is a new team posted. The primary logic for this command is in `/src/helpers/rmt-monitor.ts`. By default, raters are notified every 6 hours, unless they unsubscribed using the `/rmtpings` command.