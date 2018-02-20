![I swear guys..](http://i.imgur.com/2x6ifFe.png)

After having rewritten a lot of state for discord.js, it seems a lot of people are confused about what a _DataStore_ is. Think of it as an extension of a Collection; you can still continue to use methods you made us add to the Collection class, but you also get some new features and improved reliability because we cleaned up internals at the same time.

Basically, we're moving methods relevant to specific datastores to the datastores themselves, e.g. `client.fetchUser` moves to `client.users.fetch` - here are all the changes:

- `client.user.createGuild` -> `client.guilds.create`
- `client.fetchUser` -> `client.users.fetch`
- `channel.fetchMessage`/`channel.fetchMessages` -> `channel.messages.fetch`
- `guild.createChannel` -> `guild.channels.create`
- `guild.fetchMember`/`guild.fetchMembers` -> `guild.members.fetch`
- `guild.createRole` -> `guild.roles.create`
- `guild.pruneMembers` -> `guild.members.prune`
- `guild.ban` -> `guild.members.ban`
- `guild.unban` -> `guild.members.unban`
- `member.addRole`/`member.addRoles` -> `member.roles.add`
- `member.setRoles` -> `member.roles.set`
- `member.removeRole`/`member.removeRoles` -> `member.roles.remove`
- `guild.createEmoji` -> `guild.emojis.create`
- `messageReaction.remove` -> `message.reaction.users.remove`
- `message.clearReactions` -> `message.reactions.removeAll`
- `emoji.addRestrictedRole`/`emoji.addRestrictedRoles` -> `emoji.roles.add`
- `emoji.removeRestrictedRole`/`emoji.removeRestrictedRoles` -> `emoji.roles.remove`
- `emoji.roles.set` added

Additionally, all of the plural counterparts of the original methods are accepted in their new methods - so they take both singular items and an array of inputs.