While the other pages in this wiki provide technical insight into the bot, this page is a guide for getting Chatot up and running in a Discord server. 

## What is Chatot

Chatot is a Discord bot created for and managed by the Smogon community. The bot utilizes a hybrid approach to commands, offering users the ease of slash commands and, at times, the speed of prefix commands. If you've been around Discord for a while, you're probably come arcoss prefix commands, which are invoked by starting your message with some special character. Slash commands are all the rage nowadays, for various reasons, but they are invoked by starting your message with `/`. Discord already has a few built in if you'd like to try them out. Simply type `/` and you can scroll through the list of available commands. Once Chatot is added to your server, its commands will show up here as well.

## Inviting the bot to your server

To invite Chatot to a server, you must have the "Manage Server" permission flag in it. Here is an [invite link](https://discord.com/api/oauth2/authorize?client_id=1022962688508313690&permissions=274878033094&scope=bot%20applications.commands). Opening that link in a browser will present you with a prompt to add the bot to a server. The invite link comes pre-set with some core permissions, but these can be modified at any time within Discord after the bot has joined. Authorize the bot to join and it'll show up in your userlist. 

## Managing permissions

Permissions for Chatot are two-fold: permissions for bot itself, and permissions to use its commands.

### Managing Chatot's permissions

As stated above, the invite link automatically grants the bot the permissions it needs to execute its commands. If you'd like to see why some of these permissions are needed, you can browse through the [commands page](./Commands). If at any time these need to be tweaked (i.e. you don't want it to do something, or the bot gets new features after having joined your server), you can do so from the Discord client. Upon joining, a new role is created for the bot (conveniently called Chatot). As with any other role, you can modify its permission set via Server Settings > Roles. You can also restrict access on a channel basis by modifying the channel permissions to include/exclude Chatot. 

### Managing command permissions

Command permissions are best managed by the server staff, rather than coded into the bot, because every server has a different setup. However, logical minimum permissions have been set for each command (for example, by default the `/ban` command is restricted to users who can ban members). **You may open it up to other roles and users as you wish, but you cannot open a command which has minimum permissions set to everyone**. For example, `/ban` is coded to, by default, only allow users with the ban users permission to use the command. If there's a memmber or a role you'd also like to give access to the `/ban` command, you can do so, even if they don't have the ban users permission. However, you cannot use the settings to allow *everyone* to use `/ban` because there is a hardcoded restriction. To tweak these permissions, head to Server Settings > Integrations (under the apps section; requires Manage Server perms) > scroll slightly and click manage next to Chatot. This will bring you to a menu where you can tweak the permissions for each command but clicking on each one.

It will appear like everyone can use every command. They cannot. Commands are coded with logical restrictions where possible. For some reason Discord appears to ignore this fact and ignores the permissions you set on the commands, making everything appear default when they are not. Hopefully they will fix this. However, you can tweak who can use each command and where it can be used by clicking in the command name and modifying its permissions, in a similar way as you'd lock down a channel. It is highly recommended that you use the "view server as role" feature under the Roles menu to ensure access is setup properly. Roles which do not have access to the command will not have it appear when you type `/` into the chat.

At this time, custom commands are usable by everyone and this cannot be configured. This is not to be confused with the `/custom` command, which is restrictable. `/directory`, `/ping`, `/timestamp`, and `/wiki` do not come with pre-coded restrictions, meaning everyone can use them by default.

This is confusing, I know. I'm sorry.

## Utilizing Chatot

Once you have the permissions setup, the hard part is done. Chatot comes with a varity of commands, the extent of when you can find on the [commands](./Commands) page. Note that only commands marked with scope: global will be available to you when the bot first joins. If you want additional commands from the list, contact chaos and/or shiny finder.

To begin, type `/` in the chat. This will bring up a list of commands that you can use (only commands you have the permission to use will be shown to you). You can start typing and hit tab to complete the autocomplete. You'll likely find yourself using tab quite a bit to navigate through the fields. Want to see if it's working? Try `/ping`! 

## TLDR

1. Click [invite link](https://discord.com/api/oauth2/authorize?client_id=1022962688508313690&permissions=274878033094&scope=bot%20applications.commands).
1. Configure the permissions how you want them via Server Settings > Integrations > Manage (to the right of the bot app)
1. Use via `/`