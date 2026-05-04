## Usage
*Availability: All Guilds | DMs with Chatot | DMs with Others*

`/weakness pokemon <name> [gen]`

* `name`: The name of the Pokemon to search
* `gen` (Optional): Gen number/two letter abbreviation. Default: latest available.

**Example**:
```
/weakness pokemon name:Abra
```

## Permissions
* **Chatot**: None
* **Users**: None

## Description

*Summary: Looks up a Pokemon's tyoe weaknesses.*

Sends an embed to the interaction channel consisting of the specified Pokemon's notable type strengths and weaknesses. Any neutral (x1) modifiers are omitted. Note that weaknesses only take into account the Pokemon's base typing and not any abilities, items, etc. If no `gen` is provided, the latest gen the Pokemon can be found in is used (including NatDex).
