Chatot also has additional features that extend beyond responding to commands. They are discussed on this page.

## RMT Monitoring

Chatot monitors the RMT channels in the main Smogon server and alert raters whenever there is a new team posted, configured with the [/rmt](rmt) and [/rater](rater) suites of commands. By default, raters are notified every 6 hours, unless they unsubscribed using the [/rmtpings](rmtpings) command.


## Contributions & Corrections Monitoring

Chatot also tracks the C&C progress of threads posted in the relevant subforums. It does this by monitoring the thread titles and prefixes for changes. The bot will look for text such as `QC/GP #/#` or the thread prefix to determine what stage the thread is in. The exact format is flexible, although the QC/GP indicator should come before the numbers. In the case of OMs or past-gen analyses, the title/prefix is also used to determine the applicable generation or meta, as appropriate. Any of the standard abbrevations for the gen can be used (i.e. ORAS, BW, Gen 5, ss, etc). Note that the bot periodically checks for updates, so alerts may not be immediate. This functionality is setup with [/config cc](config-cc).

Setting up a subforum to be tracked by Chatot is done within the Formats tab of the dex, available to be edited by anyone with a forum badge.

## Custom Avatar Monitoring

Chatot tracks the progress of Custom Avatar (CA) submissions. When a submission moves to the QC stage, the spriters are tagged in the Smeargle Studio discord with a link to the thread and the attached sprite image. This functionality does not have an associated command.

## Draft League Ad Monitoring

Chatot relays approved Draft leagues from the forums into the Smogon Draft Discord server, along with relevant info like the title, format, and signup close date. The checks for new posts are roughly every 30 seconds, subject to change. This functionality does not have an associated command.

## RMT Thread Monitoring

Chatot tracks the RMT subforums on the Smogon forums for new threads, pinging the relevant teams in the RMT Discord when the post is created. This is configured with [/rmtfeed](rmtfeed).

## CAP Voting Monitoring

Chatot tracks the CAP voting subforum on the Smogon forums for new threads, alerting in the CAP Discord when the thread is created.

## Just For Fun

Chatot may also respond to some text in the chat even without a slash command. Staff can configure this functionality with the [/config fun](config-fun) group of commands. These features may change at any time (or removed if abused) and are meant to be Easter eggs, so they will remain undocumented. If you're nice to the bot you might just find some! This functionality only refers to Chatot's non-vital message reply functionality. It does not impact any of the other features listed here or anything required to carry out a command. So if you do not wish to use them, you can turn them off without fear of breaking anything else.

## Discord Directory

Chatot manages the server icons on the [discord directory](https://smogon.com/tools/discord-directory) page, ensuring they are kept up to date with the live icons. Chatot actively monitors for changes to the icons, so updating the page will be almost immediate. There is not an associated command.

## Pokemon Showdown

Chatot maintains a custom client connection to PS so that it can talk directly to the PS servers. This functionality is needed for certain features, like [automatic posting of replays](config-replays) for linked smogtours games.

## Spam Detection

Chatot can be [setup](config-spam) to monitor your server for spam content, automatically deleting and punishing the user according to your preferences. 

## Notifications

Chatot runs its own notification server so that the rest of the Smogon codebase can send messages to Discord (think webhook). This functionality does not have an associated command nor is it accessible to the general public.