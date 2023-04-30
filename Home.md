# Roach
A Discord bot that handles role reactions.

## User
Users are directly related to members in Discord. A user is an implied owner of the Discord.

## Guild
A discord is known as a guild. A guild must be recorded on our end before any role reactions can be saved.
Note: A guild must contain a single text channel that Roach can write/delete from.

## Message
A message is a predetermined "subject". This helps keep track of the different roles you may want to categorize. For example, you may want a role reaction for age, and another role reaction subject for games you play. Have multiple messages allows for this.

## Reaction
This is the bread and butter of the bot. This assigns an emote to a role within the Discord. If the role doesn't exist, we have the ability to create a role. However, it is recommended you do that yourself.