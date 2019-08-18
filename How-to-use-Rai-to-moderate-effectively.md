The main focus of Rai has always been to help me with my moderation.  This page will outline the moderation features of Rai and how to use them in the way I see most effective.

 - **Logging:** First, set up whichever [logging modules](https://github.com/ryry013/Rai#logging) you wish to use.

 - **Use of the report room:** This room allows users to get important information to the moderators.  This was created to remove the need for users to ever privately message a moderator for almost any business regarding the server. 

   There's two things users can do. 
    - First, make an anonymous report.  It gets delivered to the mod channel without a name. 
    - Second, Rai creates a special report room that users will be invited into one at a time. In this room, they can't see the message history of the channel, so they can't see previous conversations/reports. They make their report, talk with a mod about whatever they need to talk about, then type a command to leave the room, and a log of their conversation is sent to them since they lose access to the channel. 

   [Setup information is here.](https://github.com/ryry013/Rai#report-room)

 - **Mod Issues Tracker:** The questions module is supposed to help with making sure people's questions in a busy channel don't get forgotten.  However, I've found success re-purposing it to a mod issues tracker.  Basically, whenever you have an issue you want mods to weigh in on, you tack it into the mod issues tracker.  For example, 
   - `Should we merge #channel_a and #channel_b`
   - `What if we gave the role_a access to #channel_c?`
   - `I think we should delete the role_b.`
   - `Should we promote user_a to a moderator?`

   With this kind of log, even your busiest moderators can see the issues they need to offer their opinion for, without having to read a backlog of a moderator channel with possibly 500+ messages.  [Information for the setup of the channel can be found here.](https://github.com/ryry013/Rai#questions)

 - **An effective use of Rai's modlog/warnlog**: Users usually aren't very happy when they're muted or banned.  They'll run through a laundry list of common excuses, including but limited to, "You never warned me", "I didn't realize I was breaking the rules", "This punishment came out of nowhere", etc.  To combat this, you should do two things:
   - Agree on a solid policy for a sequence of punishments in your mod team, for example, "except for the worst cases, make sure we try all of muting, warning, and possibly temporarily banning a user before permanently banning them".  
   - Using `;warnlog`: Rai will keep track of all uses of `;warn`, `;mute`, and `;ban` commands, and collect them in a warnlog for each user. 
 If a user ever uses one of the above excuses, pull the warnlog on them and say, "No look.  We warned you on 7/14, then warned you again on 7/16, then muted you on 7/17, then warned you *again* as a final warning on 7/18.  You had plenty of notifications you were breaking the rules, so we decided in the end to..."  They shouldn't be able to respond to this with such solid evidence presented to them.  Make sure to include reasons on all your warns/mutes.

   `;warn` and `;mute` also come with a `-s` tag you can add into the reasons.  This is especially helpful for the `;warn` command.  You can use this A LOT.  Anytime the user does any little thing, maybe you think it's not a big enough incident to deserve a scary message from the bot, but you should log it as a silent warning.  If a real warning is like `;warn 202995638860906496 Please stop using other languages in the main channels` or `;warn 202995638860906496 Please stop verbally harassing other users in voice`, a silent warning could be used for things like `;warn 202995638860906496 -s This user was spamming a bit in #text_channel` or `;warn 202995638860906496 Was using other languages, verbally warned in the channel -s`. [More info on using the modlog/mute/warn/ban here](https://github.com/ryry013/Rai#banmutewarning--modlog)