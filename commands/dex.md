## Usage
*Availability: All Guilds | DMs with Chatot | DMs with Others*

`/dex <pokemon> [gen] [format]`

* `pokemon`: The SmogDex analysis to link
* `gen` (Optional): Gen number/2-letter abbreviation
* `format` (Optional): The tier of the analysis

**Example**:
```
/dex pokemon:alomomola gen:sv format:ou
```

## Permissions
* **Chatot**: None
* **Users**: None

## Description

*Summary: Prints a link to the SmogDex entry for the specified Pokemon.*

If the analysis does not exist, the Dex will redirect you to one that does. Defaults for `gen` and `format` can be set with [/config dex](config-dex) for the server so that they are automatically populated in the resulting link. If no `gen` is provided, the latest available (non-NatDex) analysis for the `pokemon` is linked.