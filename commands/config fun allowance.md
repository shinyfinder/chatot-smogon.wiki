## Usage
*Availability: All Guilds*

`/config fun allowance <flag>`

* `flag` Whether to allow the usage of the fun message reply features ("hi chatot" etc functions)

**Example**:
```
/config fun allowance flag:False
```

## Permissions
* **Chatot**: None
* **Users**: Ban Members

## Description

*Summary: Turns off Chatot's fun message reply functionality.*

This command toggles Chatot's replies to the fun message reply features. Setting the flag to `False` will disable the features on a server-wide level. This setting ignores all other settings and exemptions, so turning it off will turn it off completely in the server. Think of it like a master switch.

By default, the features are on.