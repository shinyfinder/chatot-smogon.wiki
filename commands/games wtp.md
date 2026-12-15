## Usage
*Availability: All Guilds*

`/games wtp [firstto] [rounds]`

* `firstto` (Optional): The first player to get this score wins. Default: 1.
* `rounds` (Optional): The max number of rounds to play. Default: Infinite.

**Example**:
```
/games kunc
```

## Permissions
* **Chatot**: View Channel, Send Messages | Send Messages in Threads
* **Users**: Admin

## Description

*Summary: Starts a game of "Who's That Pokemon?!".*

Players are given the silhouette of a random Gen 5-style sprite and then have 5 minutes to try to be the first one to guess the name of the Pokemon in the chat. The images are sourced from Smogon's sprite repo and are updated automatically whenever new sprites are added. The pool of Pokemon spans all generations, including CAP.

This command autoplays depending on the values sent to the `firstto` and `rounds` fields. If neither `firstto` nor `rounds` are provided, the game will autoplay until someone wins; this is the default behavior. If both are provided, the game will end once either criterion is met. If only 1 of `firstto` or `rounds` is provided, the game will autoplay until the specified criterion is met. In all cases, the game automatically ends after 5 skipped/timed out rounds in a row.

The game initiator (host) may skip the round by saying "we give up." The host and those with Manage Server permissions may cancel the game with "cancel game".