## Managing commands
This bot uses slash commands (a subset of application commands). By default, the commands are registered to the guild (server) ID in your `.env` only. To register your commands, run the following line in the terminal:

```
pnpm run build
node dist/deploy-commands.js -guild
```

Note the usage of the custom `build` script. Custom scripts can be defined within the `package.json`.

If starting from scratch, you will need to run this command before first launch and whenever you add/edit command definitions (the fields of the SlashCommandBuilder; editing the execute section of the command does not require you to redeploy). If you wish to register your commands globally (for use in any server your bot is in, not just the one in your `.env`), use the global flag.

`node dist/deploy-commands.js -global`

If you want to delete a command from the guild specified in your `.env` file, run the following:

`node dist/delete-commands.js -guild`

The deploy and delete commands use command line arguments to specify their scope. Their usage assumes the syntax.

`node path/to/script.js -[guild|global] ?[cmdName1 cmdName2 ...]`

Providing an optional command name after the -guild scope pushes/deletes the specified command(s) to the guild specified in your `.env`, or in the case of global commands, in every guild. For example,

`node dist/deploy-commands.js -guild ping`

Will push the command named `ping` to the guild specified in your `.env`.

Whether the command is set to be used globally or within a specific guild is specified in the command definition by setting the `global` attribute to true or false. 

Running the deploy and delete scripts have 3 primary configurations:

1. -guild
2. -guild commandName1 commandName2 ...
3. -global

By setting the `-guild` flag without specifying any commands, every *current* guild command defined with `global: false` will be pushed to the server ID in `.env`. Similarly, the `-global` flag will register every command defined with `global: true` as a global command. By optionally specifcying a command name after the `-guild` flag, only the specified command(s) and the ones currently registered to the server will be redeployed. The current guild commands must be redeployed each time as a result of needing to use `rest.put`; otherwise, only the command you specify will be deployed and the other guild commands will be unregistered from the server.

When deploying commands, specifying a command after `-global` will have no effect (all global commands will be deployed). The delete script gives you more control by allowing you to also specify a global command name, adding a fourth configuration to the above.

## Command Permissions

Access to commands can be setup like most other permissions within the Discord settings: Server Settings > Integrations > scroll a bit to find Bots and Apps. Click on "manage" on the bot. Once there, you can click on a command and setup what users/roles you'd like to be able to use it for your server. Permissions for integratios act on an override system. The base permissions are set for Chatot on the Integrations > Chatot screen. By default, @everyone can use the bot everywhere. These base permissions are applied to each command. You can override these base permissions for each command by clicking on the command name and granting additional access in the menu that appears. Care has been taken to ensure that there are minimum logical permissions for each, even if the Discord client does not show you them immediately. These minimum permissions can be viewed by clicking on the individual command. In the menu that pops up, there will be a section that indidicates that you need to have minimum permissions to use the command. When in doubt, theck the [commands](./Commands) page of this wiki. If you want to check if you have it setup right, use the "view server as role" feature available from the Roles menu to check. If that role doesn't have access to the command, it won't show up in the chat menu when you type '/'. For a more in-depth discussion, see [Managing Command Permissions](./Working%20with%20Chatot#managing-command-permissions).

You need to have manage server permissions to acces this menu.

## Starting the bot
Once your commands have been registered, start the bot from the terminal with the following:

`pnpm start`

You should see that the bot is now online in Discord. To confirm it is responding to commands, post the following within Discord:

`/ping`

The bot should respond with "Pong!". Remember that you must first deploy the commands before they can be used.


## Code organization
Comments are provided within the `*.ts` files to offer a more precise understanding of what the code is doing line-by-line. For the sake of providiing a general overview, the core components of the bot are separated into different directories within `/src`. Any additions you make to the code will likely go within this folder. Commands (user interfaces with the bot) and events (triggers the bot listens for) are separated into their respective directories. Further, each command and event is given its own file. While it may be possible to oranize the files into further subdirectories, each feature being given its own file allows for easier debugging and isolation of code. Any functions used by the commands or multiple files are stored in the `/helpers` directoy. Type defintions needed by multiple files are stored within the `/types` directory. 