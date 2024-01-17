
Chatot operates under accordance with the [Discord Developer Terms of Service](https://discord.com/developers/docs/policies-and-agreements/developer-terms-of-service), [Discord Developer Policy](https://discord.com/developers/docs/policies-and-agreements/developer-policy), the global Discord terms linked therein, and all applicable privacy laws and regulations. By using Chatot, you are signifying agreement with these global terms and those set forth below.

## Collected data

* Discord User ID (publicly accessible numeric account identifier)
* Smogon.com forum User ID (publicly accessible numeric account identifier)

This data, in whole or in part, is collected in the following cases:

* When server staff takes action against your account (banned, kicked, timed out)
* You moderate (kick, ban, timeout) another account
* You use a command to save your ping preferences for being alerted with new Rate-My-Team requests
* You are registered by server staff as a team rater for a specific metagame
* You ask Chatot for a reminder
* You store your Friend Codes into the database
* You verify your Discord account by linking your Smogon profile in select Smogon Discord servers

All data is accessed and used via permitted usage of the official Discord API. All possible user data given to Chatot during operation, even if not stored, is available in the [Discord API documentation](https://discord.com/developers/docs/resources/user#user-object-user-structure). Any personal information sent to Chatot and not outlined above is lost upon command completion. Chatot does not have access to your email information; Chatot does not store any personally identifiable information. 

## How your personal information is used

Data is securely stored in a database when required for Chatot to operate. Data storage is minimized and does not unnecessarily store your information. Your information is never shared with or accessible to third parties, and only provided to Discord when required in accordance with their API.

Chatot is entirely [open source](https://github.com/shinyfinder/chatot-smogon). Storage of your data is outlined in the [SQL schema file](https://github.com/shinyfinder/chatot-smogon/blob/main/src/sql/schema.sql) and any access to and usage of that data is publicly available within its source code. In short, your user id and/or username may be processed in order to tag you when responding to a command, moderate your account (kick/ban/timeout/modify roles/etc), or retrieve data from the databases when required (i.e. retrieving your stored Friend Codes). Processing of your data is limited to the minimum amount required to carry out Chatot's commands.

## Keeping your data secure

In order to prevent unauthorized access or disclosure, suitable measures and procedures to safeguard and secure the information that is collected have been put in place. This includes, but is not limited to, limited access to the server, data encryption of stored information when required, and password protection of all source code and stored information.

## Requesting deletion of your data

In most cases of stored information, the commands already provide a way for you to remove your information without requesting a deletion. Please refer to the [command documentation](./Commands.md) before taking any action.

You may delete your stored data at any time by running the [appropriate command](./Commands#deletemydata). If you do not have access to the command within a server, you may request access to the command from relevant server staff. If you are not in a server with Chatot and cannot gain access to one, you may request data deletion by contacting [chaos](https://www.smogon.com/forums/members/chaos.1/).

Note that if you delete your data, all of your preferences and account information that you provided will be lost. You may re-provide the information at any time by running the commands again. If you were globally banned from Smogon servers and delete your data, you will be unable to be globally unbanned with Chatot.

## Changes to this policy

Changes to this policy may be made at any time. You may be asked to review and re-accept the information in this policy if it changes in the future.