## Usage
*Availability: All Guilds | DMs with Chatot | DMs with Others*

`/sprite <pokemon> [shiny] [home] [gen]`

* `pokemon`: The name of the Pokemon
* `home`: Boolean to use the HOME sprites. Default: false
* `gen`: The gen number/2-letter abbreviation to retrieve the sprite for
* `shiny`: Boolean for retrieving shiny sprites. Default: false

**Example**:
```
/sprite pokemon:Abra gen:9
```

## Permissions
* **Chatot**: None
* **Users**: None

## Description

*Summary: Retrieves the sprite for the specified Pokemon.*

If no gen is provided, the lastest available is used. Regular sprites are pulled from the SmogDex; shiny sprites are pulled from the PS sprite or [chatot-assets](https://github.com/shinyfinder/chatot-assets) repositories.