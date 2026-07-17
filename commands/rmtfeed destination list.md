## Usage
*Availability: Select Guilds*

`/rmtfeed destination list`

**Example**:
```
/rmtfeed destination list
```

## Permissions
* **Chatot**: None
* **Users**: Ban Members

## Description

*Summary: Shows the RMT alert destination preferences for the server.*

This subcommand allows you to see the specifc `subforum` + `prefix` mappings for sending alerts to Discord for new RMT threads. 

The output of this command is akin to the following:

`<prefix> in <subforum> -> #channel @role`

If no prefix was specified when setting up the mapping (see [/rmtfeed destination add](rmtfeed-destination-add)), then it will display `Default` instead of the `<prefix>` name.
