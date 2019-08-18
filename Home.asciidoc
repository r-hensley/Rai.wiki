Hello, thank you for inviting Rai to your server!  (If you haven't  yet, click here: https://discordapp.com/oauth2/authorize?client_id=270366726737231884&scope=bot&permissions=27776).

Following will be the steps on how to setup Rai for first time use.  The default prefix for Rai is `;`.  This can be changed by typing `;set_prefix <desired prefix>`.  

## First: Mod channels and roles

The first thing you'll want to do is setup a mod channel for Rai to send important messages to.  This can be done by typing `;set_mod_channel` inside whatever channel you wish Rai to send important messages if it ever has any.  

Next, admin commands can be used by anyone who has the `Administrator` permission.  If you wish to assign a second role, type `;set_mod_role <name of role>`.  Members with this role will be able to use the administration commands.  

There's also an optional submod role/channel setting.  Submods can, using special commands:

 - Mute users
 - Pin messages
 - Delete messages (leaves a log of the deletion in the submod channel)
 - Ban any user that has joined within the last hour.  

This can be setup with `;set_submod_role <role name>` and `;set_submod_channel`.  

## Two other important modules

### Logging

Rai can log a variety of things that might be of an interest to moderators to watch.  Each module can be enabled/disabled separately, and each can have it's own logging channel set independently.  The things you can log are:

- Deleted / edited messages (`;deletes`, `;edits`)
- Joins / leaves (`;welcomes`/`;joins`, `;leaves`)
  - Detection of which invite link a user used to join the server (`;invites`)
  - Readdition of roles to users who have left the server before and rejoin (`;readd_roles`)
- Nickname / username changes (`;nicknames`)
- Deleted reactions (so users can't react an insult and then clear it) (`;reactions`)
- Kicks / bans (`;kicks`, `;bans)

To see more information, [go here](https://github.com/ryry013/Rai#logging)

### Stats keeping

Rai can keep track of user stats for public viewing for the last 30 days.  Rai tracks: 
 - For a user (view with `;u`):
   - Number of messages sent
   - Your most used channels
   - Which languages you're using the most (this part is very imperfect code for short messages)
   - Most used emojis
   - Number of hours in the voice channels.  
 - For the server:
   - The most active members of the server (view with `;lb`)
   - The most active members of a certain channel (view with `;chlb`)
   - The most active members in voice (view with `;vlb`)

To start the tracking of stats, type `;stats` in any channel.  

To see more information, [go here](https://github.com/ryry013/Rai#stats)

## Other modules

That's the end of the main setup.  A few other modules that you might be interested in:

- [Questions Room](https://github.com/ryry013/Rai#questions) - A questions room for managing a questions log, people can submit questions to the log when they have a question, and then anyone can call a list of all currently open questions.
- [Captcha Entry](https://github.com/ryry013/Rai#captcha-to-enter-a-server) - This requires users to react to a certain post in a channel before gaining entry to the server, to make them read a rules post or something.
- [Self-Assignable Roles](https://github.com/ryry013/Rai#self-assignable-roles) - A module modeled after Nadeko's.  Let's users self-assign roles using `;iam <role name>`.
- [Report Room](https://github.com/ryry013/Rai#report-room) - A module to allow users to either enter a secret report room to make reports to the mods, or make anonymous reports to the mod channel.  