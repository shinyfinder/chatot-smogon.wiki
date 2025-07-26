## Usage
*Availability: All Guilds | DMs with Chatot | DMs with Others*

`/learn <pokemon> <move> [gen]`

* `pokemon`: Name of the pokemon
* `move`: Name of the move
* `gen`: Generation number/2-letter abbreviation. Default: latest

**Example**:
```
/learn pokemon:Abra move:Absorb
```

## Permissions
* **Chatot**: None
* **Users**: None

## Description

*Summary: Checks whether and how a Pokemon learns a move.*

Checks whether a move is in a Pokemon's learnset and returns the methods by which it learns it in the provided gen. If no gen is provided, the latest generation is used. By default, NatDex is supported, meaning learnsets may be returned for Pokemon not currently available in the gen. 