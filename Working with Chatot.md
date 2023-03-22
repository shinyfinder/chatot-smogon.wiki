While the other pages in this wiki provide technical insight into the bot, this page is a guide for getting Chatot up and running in a Discord server. 

## What is Chatot

Chatot is a Discord bot created for and managed by the Smogon community. The bot utilizes a hybrid approach to commands, offering users the ease of slash commands and, at times, the speed of prefix commands. If you've been around Discord for a while, you've probably come arcoss prefix commands, which are invoked by starting your message with some special character. Slash commands are all the rage nowadays, for various reasons, but they are invoked by starting your message with `/`. Discord already has a few built in if you'd like to try them out. Simply type `/` and you can scroll through the list of available commands. Once Chatot is added to your server, its commands will show up here as well.

## Inviting the bot to your server

To invite Chatot to a server, you must have the "Manage Server" permission flag in it. Here is an [invite link](https://discord.com/api/oauth2/authorize?client_id=1022962688508313690&permissions=1375463402694&scope=bot%20applications.commands). Opening that link in a browser will present you with a prompt to add the bot to a server. The invite link comes pre-set with some core permissions, but these can be modified at any time within Discord after the bot has joined. Authorize the bot to join and it'll show up in your userlist. Alternatively, you can open the bot's user profile (left click on username, or right click > Profile) within Discord and click Add to Server. 

## Managing permissions

Permissions for Chatot are two-fold: permissions for the bot itself, and permissions to use its commands.

### Managing Chatot's permissions

As stated above, the invite link automatically grants the bot the permissions it needs to execute its commands. If you'd like to see why some of these permissions are needed, you can browse through the [commands page](./Commands). If at any time these need to be tweaked (i.e. you don't want it to do something, or the bot gets new features after having joined your server), you can do so from the Discord client. Upon joining, a new role is created for the bot (conveniently called Chatot). As with any other role, you can modify its permission set via Server Settings > Roles. You can also restrict access on a channel basis by modifying the channel permissions to include/exclude Chatot. 

### Managing command permissions

Command permissions are best managed by the server staff, rather than coded into the bot, because every server has a different setup. However, logical minimum permissions have been set for each command (for example, by default the `/ban` command is restricted to users who can ban members). To tweak these permissions, head to Server Settings > Integrations (under the apps section; requires Manage Server perms) > scroll slightly and click manage next to Chatot. This will bring you to a menu where you can tweak the permissions for each command by clicking on each one.

Command permissions work on an override system. The base permissions are set in the Integrations > Chatot screen. By default, @everyone can use the commands everywhere. Overrides for these permissions can be set by clicking on the individual command from the Integrations > Chatot menu. The permissions set in the window that appears are applied *on top of* those set on the Integrations > Chatot page. Commands are coded with logical restrictions where possible and are outline on the [Commands](./Commands) page. Let's look at a few cases.

Taking the default settings as an example, on a bot-level (applies to every command), @everyone can use every command in every channel. The `/ban` command has a minimum permission set of Ban Members codded in. This means that anyone with the @everyone role (all members) *and* and ability to ban members can use the `/ban` command in every channel the bot is in. Let's say you don't want everyone to be able to use the bot by default, only members with the @botuser role. You can change this by disabling @everyone from the Integrations > Chatot menu and adding an override for the @botuser role. In this configuration, only users with the @botuser role *and* the Ban Members permission can use `/ban`. If the @botuser role has Ban Member permissions, then everyone with the role can use the command; however, if the role does not have Ban Member permissions, then no one with the @botuser role can use `/ban` (unless a user gains the required permission flag through another role) because the command by default only allows members with the Ban Members permission flag to use it.

Let's go back to the default example: @everyone, everywhere. Now, let's add the @botuser role to the `/ban` command itself rather than the bot integration. In this setup, @everyone can use the bot, but the `/ban` command now has a role override to allow @botusers to use it. In this configuration, anyone with the @everyone role *and* the Ban Members permission **OR** the @botuser role can use `/ban`. It does not matter whether a user with the @botuser role has Ban Member permissions; anyone with that role can use the `/ban` command.

The same logic applies to channel overrides. To summarize, useage of the bot can be restricted to certain roles and channels within the Integrations > Chatot menu. These settings are applied to each command. Each command can be setup with certain overrides that work on top of these global settings and in many cases are coded with overrides, such as the `/ban` command requiring the Ban Members permission to use it. The overrides set for each command are independent of each other, meaning even though the command may require certain permissions to use by default, you can manually override them by granting access to additional roles or channels on the command itself. 

It is highly recommended that you use the "view server as role" feature under the Roles menu to ensure access is setup properly. Roles which do not have access to the command will not have it appear when you type `/` into the chat. Note that if you disallow @everyone from using the bot on the Integrations > Chatot menu, no one will be able to use any command; you will need to setup explicit exceptions for each one. If you wish to remove a custom override that you applied, hover over the entry and click the trashcan that appears next to the check/x toggle.

At this time, custom commands are usable by everyone and this cannot be configured. This is not to be confused with the `/custom` command, which is restrictable. `/directory`, `/ping`, `/timestamp`, and `/wiki` do not come with pre-coded restrictions, meaning everyone can use them by default.

This is confusing, I know. I'm sorry.

## Utilizing Chatot

Once you have the permissions setup, the hard part is done. Chatot comes with a varity of commands, the extent of when you can find on the [commands](./Commands) page. Note that only commands marked with scope: global will be available to you when the bot first joins. If you want additional commands from the list, contact chaos and/or shiny finder.

To begin, type `/` in the chat. This will bring up a list of commands that you can use (only commands you have the permission to use will be shown to you). You can start typing and hit tab to complete the autocomplete. You'll likely find yourself using tab quite a bit to navigate through the fields. Want to see if it's working? Try `/ping`! 

## TLDR

1. Click the [invite link](https://discord.com/api/oauth2/authorize?client_id=1022962688508313690&permissions=1375463402694&scope=bot%20applications.commands).
1. Configure the permissions how you want them via Server Settings > Integrations > Manage (to the right of the bot app)
1. Use via `/`