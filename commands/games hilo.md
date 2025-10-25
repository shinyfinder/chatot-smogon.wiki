## Usage
*Availability: All Guilds*

`/games hilo [stat] [rounds] [firstto]`

* `stat` (Optional): The stat to query. Default: random
* `rounds` (Optional): The number of rounds to play. Default 1.
* `firstto` (Optional): The first player to get this score wins. Default: any

**Example**:
```
/games hilo
```

## Permissions
* **Chatot**: View Channel, Send Messages | Send Messages in Threads
* **Users**: Admin

## Description

*Summary: Starts a game of higher-lower.*

Also known as "over-under," the goal of the game is to guess whether the Pokemon's stat is higher or lower than the provided value. Users guess by pressing the buttons. Correct answers are worth 1 point, the first person to get it right gets 2. Providing a `stat` forces the question to use that one. Options are HP, Atk, Def, SpA, SpD, Spe, Height, Weight, or BST. When setting a `firstto` score, the number of rounds is capped to `firstto + 5` to prevent infinite games. All gens and CAP are supported.

Rounds are 20 seconds long but can be ended early by the initiator or those with Manage Server perms by pressing the appropriate button.