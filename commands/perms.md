## Usage
*Availability: All Guilds*

`/perms <perm> <for> [in]`

* `perm`: The name of the permission to check (uses PascalCase)
* `for`: The member/role whose permissions to check
* `in` (Optional): The channel or channel category


**Example**:
```
/perms perm:ViewChannel in:123456 for:987654
```

## Permissions
* **Chatot**: None
* **Users**: Manage Roles

## Description

*Summary: Checks whether a user/role has a permission, at the guild level or in the specified channel.*

This command is used to determine whether the role/user provided in `for` has the specified `perm` and to explain why, taking into account all server and channel overrides. The optional parameter `in` determines whether to check a user's/role's permission at the guild level (no channel provided) or specifically within the provided channel. The resoning for the final answer is provided, starting with the most generic settings at the server level and specifying any overwrites at the channel level, if one is selected. The permission hierarchy is described [here](https://discord.com/developers/docs/topics/permissions#permission-overwrites), but member overrides are the most impactful and @everyone (default) settings at the server level are the least.

If you wish to see every permission a user/role has, you can specify 'All' as the `perm`. 

Note that because the autocomplete list of permissions is that available to bots, you may not recognize some (I didn't). A full list is available [here](https://discord-api-types.dev/api/discord-api-types-payloads/common#PermissionFlagsBits), but if you don't recognize it, just ignore it.
