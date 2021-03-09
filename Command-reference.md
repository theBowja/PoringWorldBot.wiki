The page describes how you can summon the bot and what commands are available for you to use.
Each command may or may not have additional required parameters. If it not specified, then the command doesn't have parameters. Every message you want the bot to hear must be prefixed by a summon string. The summon strings are: ["@PoringWorldBot ", "!pwb "]. The word after that will be the command. This will be one of the words listed in the table of contents. After that will be parameters to that command if it needs any. As such the format is "[summon string] [command] [parameters]".

I will use the word "admin" throughout this page. This bot has an internal permission level system for users. Regular users have a permission level of 0. Admins have a permission level of 1 or higher. Blocked users have a permission level of -1 or lower. A user's permission level is only pertinent to the guild the user is in.

[SYNTAX KEY](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/command-line-syntax-key)

- [watch, listen](#watch-listen)
- [alive, awake, up](#alive-awake-up)
- [invite, invitelink](#invite-invitelink)
- [help](#help)
- [pingmewhen, tagmewhen, tellmewhen](#pingmewhen-tagmewhen-tellmewhen)
- [show, showme](#show-showme)
- [delete, remove](#delete-remove)
- [thanks, thank you](#thanks-thank-you)
- [showhere](#showhere)
- [unwatch](#unwatch)
- [force, search, query](#force-search-query)
- [permit](#permit)
- [cleanupmembers](#cleanupmembers)

# watch, listen
Admin format: `!pwb watch [<limitedto>]`\
This command can only be used by admins.
It will starting listening to this channel for any of the listed commands. If you do not do this, then the bot will not respond to you.
Optional parameter: an integer. restricts others from using the bot in this channel if their permission level is lower. for example: "!pwb watch 1" makes it so only

# alive, awake, up
Format: `!pwb alive`\
Test if bot is still running. If it is running, then the bot will react to your message with a smiley face.

# invite, invitelink
Format: `!pwb invite`\
Responds with the invite link for the bot.

# help
Format: `!pwb help [{misc|request|example}]`\
Gives the link to this page. Very helpful I know.

# request
Format: `!pwb request [-<parameter> <value>]...`\
Base permission level: user  

ping me when a snap owo
Limited 6 to 
Parameters: https://github.com/theBowja/PoringWorldBot/wiki/Parameters-for-adding-a-request

# show, showme
Admin format: `!pwb show {<@user>|<@role>|everyone|here}`\
User format: `!pwb show`
Lists all the requests a user has inputted into a channel
Admin parameter: tagged user or role. lists all the requests that the tagged user or role has on this channel. example: "!pwb show @Lovyrn"

# delete, remove
Format: `!pwb delete <reqid>`\
Deletes a request that the user has inputted into that channel
Required parameter: request id. please use the "show" command first to find the id of the request you want to delete. admins can delete requests from those with lower permission level than they have.

# thanks, thank you
Format: `!pwb thanks`\
no problem

# showhere
unimplemented

# unwatch
Admin format: `!pwb unwatch`\
Permission level: admin  
Removes this channel from the bot's watch list. This will also delete all the requests that have been made in this channel.

# force, search, query
Admin format: `!pwb search <searchstring>`\
Permission level: admin  
Optional parameter: query string. 
Example: "!pwb search morale 4"  
Searches poring.world using the query string just like you would type in poring.world's search bar. Many snaps will go unnoticed by the bot if they have 0 buyers since poring.world only returns the top 40 popular snaps. Use this command to search for uncommon snaps and have the bot notify the relevant users. Please don't spam this every second.  

# permit
Admin format: `!pwb permit {<@user>|<@role>} <permissionlevel>`\
Permission level: admin  
Required parameter: tagged user  
Required parameter: permission level  
Changes the permission level of the tagged user. Cannot assign a permission level higher than your own.  
Example: "!pwb permit @Lovyrn 1"  
Response: react with

# cleanupmembers
Admin format: `!pwb cleanupmembers`
Permission level: admin
Removes the requests of any members that have left the guild.
Do not spam this. It might take a while to finish.
Example: "!pwb cleanupmembers"