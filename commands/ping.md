## Usage
*Availability: All Guilds*

`/ping <role>`

**Example**:
```
/ping role:123456
```

## Permissions
* **Chatot**: Mention All Roles
* **Users**: None

## Description

*Summary: Pings the specified role.*

Running this command will simply ping the selected `role`. Only users with permitted roles are able to successfully run this command (see [/config ping](config-ping)). If a user does not have one of the allowed roles or tries to ping a role they don't have permission to, Chatot ephemerally rejects their request. This command exists to provide customization to Discord's role ping permissions, where under normal circumstances either everyone can ping a role or a role can ping @everyone, neither of which may be desirable. This command effectively allows a role to ping another role without granting those permissions.