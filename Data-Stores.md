![you all are dumb](http://i.imgur.com/2x6ifFe.png)

After having rewritten a lot of state for discord.js, it seems a lot of people are confused about what a _DataStore_ is. Think of it as an extension of a Collection; you can still continue to use methods you made us add to the Collection class because you're all lazy fucks (jk ly <3), but you also get some new features and improved reliability because we cleaned up internals at the same time.

Basically, we're moving methods relevant to specific datastores to the datastores themselves, e.g. `client.fetchUser` moves to `client.users.fetch` - here are all the changes:

- `client.user.createGuild` -> `client.guilds.create`
- `client.fetchUser` -> `client.users.fetch`
- `channel.fetchMessage` -> `channel.messages.fetch`
- `channel.fetchMessages` -> `channel.messages.fetch`
- `guild.createChannel` -> `guild.channels.create`
- `guild.fetchMember` -> `guild.members.fetch`
- `guild.fetchMembers` -> `guild.members.fetch`
- `guild.createRole` -> `guild.roles.create`
- `guild.pruneMembers` -> `guild.members.prune`
- `guild.ban` -> `guild.members.ban`
- `guild.unban` -> `guild.members.unban`
- `member.addRole` -> `member.roles.add`
- `member.setRoles` -> `member.roles.set`
- `member.removeRole` -> `member.roles.remove`
- `guild.createEmoji` -> `guild.emojis.create`
- `messageReaction.remove` -> `message.reaction.users.remove`
- `message.clearReactions` -> `message.reactions.removeAll`
- `emoji.addRestrictedRole` -> `guild.emojis.add`
- `emoji.addRestrictedRoles` -> `guild.emojis.add`
- `emoji.removeRestrictedRole` -> `emoji.roles.remove`
- `emoji.removeRestrictedRoles` -> `emojis.roles.remove`

I'm not going to write about the behind-the-scenes improvements because I don't think any of you care, just trust me when I say it's better ok