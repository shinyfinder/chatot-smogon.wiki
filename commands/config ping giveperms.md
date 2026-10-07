## Usage
*Availability: All Guilds*

`/config ping giveperms`


**Example**:
```
/config ping giveperms
```

## Permissions
* **Chatot**: Mention All Roles
* **Users**: Ban Members

## Description

*Summary: Allows a role to ping other roles with /ping.*

Running this command presents the user with a modal where they can select up to 25 roles that can ping up to 25 other roles. Selecting multiple roles results in the cartesian product of your selections, meaning every combination is inserted into the database. For example, suppose you select `roleA`,`roleB` as the roles that can ping `roleA`,`roleC`,`roleD`. This will result in the following combinations:

| This Role  | Can Ping | 
| ------------- | ------------- | 
| roleA | roleA |
| roleA | roleC |
| roleA  | roleD |
| roleB | roleA | 
| roleB | roleC | 
| roleB | roleD | 

This command **does not** overwrite any existing permissions for a role; so if you run this command multiple times, any existing permissions for a role will remain intact.

Running this command will check that Chatot has the `Mention All Roles` permission within your server. Pinging of the roles is done via the [/ping](ping) command.