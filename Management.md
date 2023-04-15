## Managing commands
This bot uses slash commands (a subset of application commands). Deployment of these commands is handled during startup of the bot witihn the `/src/helpers/updateState.ts` file. This script detects any changes in your command definitions and (re)deploys them as appropriate. The deployment scope is defined within the command definitions themselves with the following flags:

```
global: <boolean>
guilds: <string[]>
```
Setting the global flag to `true` will cause the command to be deployed globally (i.e. to every server the bot is in). Setting the global flag to `false` and providing a list of server IDs as strings within the guilds array will instead deploy the command as a guild command (i.e. only to that guild) to the listed servers. Note that if the bot is in dev mode (its client id is equal to a value specifed in `/src/helpers/hashCommands.ts`), the specified guild array will be overwritten with the dev guild id specifed in the `.env`. 

## Command Permissions

Access to commands can be setup like most other permissions within the Discord settings: Server Settings > Integrations > scroll a bit to find Bots and Apps. Click on "manage" on the bot. Once there, you can click on a command and setup what users/roles you'd like to be able to use it for your server. Permissions for integratios act on an override system. The base permissions are set for Chatot on the Integrations > Chatot screen. By default, @everyone can use the bot everywhere. These base permissions are applied to each command. You can override these base permissions for each command by clicking on the command name and granting additional access in the menu that appears. Care has been taken to ensure that there are minimum logical permissions for each, even if the Discord client does not show you them immediately. These minimum permissions can be viewed by clicking on the individual command. In the menu that pops up, there will be a section that indidicates that you need to have minimum permissions to use the command. When in doubt, theck the [commands](./Commands) page of this wiki. If you want to check if you have it setup right, use the "view server as role" feature available from the Roles menu to check. If that role doesn't have access to the command, it won't show up in the chat menu when you type '/'. For a more in-depth discussion, see [Managing Command Permissions](./Working%20with%20Chatot#managing-command-permissions).

You need to have manage server permissions to acces this menu.

## Starting the bot
Start the bot from the terminal with the following:

```
pnpm build
pnpm start
```

You should see that the bot is now online in Discord. To confirm it is responding to commands, post the following within Discord:

`/ping`

The bot should respond with "Pong!".


## Code organization
Comments are provided within the `*.ts` files to offer a more precise understanding of what the code is doing line-by-line. For the sake of providiing a general overview, the core components of the bot are separated into different directories within `/src`. Any additions you make to the code will likely go within this folder. Commands (user interfaces with the bot) and events (triggers the bot listens for) are separated into their respective directories. Further, each command and event is given its own file. While it may be possible to oranize the files into further subdirectories, each feature being given its own file allows for easier debugging and isolation of code. Any functions used by the commands or multiple files are stored in the `/helpers` directoy. Type defintions needed by multiple files are stored within the `/types` directory. 