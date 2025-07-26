## Usage
*Availability: All Guilds*

`/config dex [gen] [format]`

* `gen` (Optional): Target gen number/2 letter abbreviation
* `format` (Optional): Smogdex tier

**Example**:
```
/config dex gen:sv format:ou
```

## Permissions
* **Chatot**: None
* **Users**: Ban Members

## Description

*Summary: Sets the default gen and/or format for the [dex](dex) command.*

Sets the default gen and/or format to use when printing an analysis with `/dex`. Passing nothing to either field resets the values to nothing within the database.

Formerly `/dexdefault`. 