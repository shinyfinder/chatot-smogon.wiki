## Managing commands
This bot uses slash commands (a subset of application commands). Deployment of these commands is handled during startup of the bot witihn the `/src/helpers/updateState.ts` file. This script detects any changes in your command definitions and (re)deploys them as appropriate. The deployment scope is defined within the command definitions themselves with the following flags:

```
global: <boolean>
guilds: <string[]>
```
Setting the global flag to `true` will cause the command to be deployed globally (i.e. to every server the bot is in). Setting the global flag to `false` and providing a list of server IDs as strings within the guilds array will instead deploy the command as a guild command (i.e. only to that guild) to the listed servers. Note that if the bot is in dev mode (its client id is equal to a value specifed in `/src/helpers/hashCommands.ts`), the specified guild array will be overwritten with the dev guild id specifed in the `.env`. 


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