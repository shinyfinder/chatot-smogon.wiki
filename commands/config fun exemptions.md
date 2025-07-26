## Usage
*Availability: All Guilds*

`/config fun exemptions`

**Example**:
```
/config fun exemptions
```

## Permissions
* **Chatot**: None
* **Users**: Ban Members

## Description

*Summary: Configures roles that are exempt to Chatot's fun message reply restrictions*

Running this command will prompt you with a dropdown where you can select up to 10 roles. These roles are exempt to any restrictions placed using the other `/config fun` subcommands. Once at least 1 role is selected, clicking outside of the menu will submit your choices. Running this command multiple times will overwrite your previous selections.

By default, no roles are exempt. Exempt roles are able to use the fun features anywhere and anytime. However, they are still subject to the feature being turned on. If the features are turned off with [/config fun allowance](config-fun-allowance), then not even the roles set with this command are able to invoke the fun features.