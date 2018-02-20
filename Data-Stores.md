![I swear guys..](http://i.imgur.com/2x6ifFe.png)

After having rewritten a lot of state for discord.js, it seems a lot of people are confused about what a _DataStore_ is. Think of it as an extension of a Collection; you can still continue to use methods you made us add to the Collection class, but you also get some new features and improved reliability because we cleaned up internals at the same time.

Basically, we're moving methods relevant to specific datastores to the datastores themselves, e.g. `client.fetchUser` moves to `client.users.fetch` - here are all the changes:

| Original Method | What to Use Instead |
| :------------: |:-------------:|
| `client.user.createGuild`       | [`client.guilds.create`](https://discord.js.org/#/docs/main/master/class/GuildStore?scrollTo=create) |
| col 2 is       | centered      |
| zebra stripes  | are neat      |
| col 2 is       | centered      |
| zebra stripes  | are neat      |
| col 2 is       | centered      |
| zebra stripes  | are neat      |
| col 2 is       | centered      |
| zebra stripes  | are neat      |
| col 2 is       | centered      |
| zebra stripes  | are neat      |
| col 2 is       | centered      |
| zebra stripes  | are neat      |

-  -> 
- `client.fetchUser` -> [`client.users.fetch`](https://discord.js.org/#/docs/main/master/class/UserStore?scrollTo=fetch)
- `channel.fetchMessage`/`channel.fetchMessages` -> [`channel.messages.fetch`](https://discord.js.org/#/docs/main/master/class/MessageStore?scrollTo=fetch)
- `guild.createChannel` -> [`guild.channels.create`](https://discord.js.org/#/docs/main/master/class/GuildChannelStore?scrollTo=create)
- `guild.fetchMember`/`guild.fetchMembers` -> [`guild.members.fetch`](https://discord.js.org/#/docs/main/master/class/GuildMemberStore?scrollTo=fetch)
- `guild.createRole` -> [`guild.roles.create`](https://discord.js.org/#/docs/main/master/class/RoleStore?scrollTo=create)
- `guild.pruneMembers` -> [`guild.members.prune`](https://discord.js.org/#/docs/main/master/class/GuildMemberStore?scrollTo=prune)
- `guild.ban` -> [`guild.members.ban`](https://discord.js.org/#/docs/main/master/class/GuildMemberStore?scrollTo=ban)
- `guild.unban` -> [`guild.members.unban`](https://discord.js.org/#/docs/main/master/class/GuildMemberStore?scrollTo=unban)
- `member.addRole`/`member.addRoles` -> [`member.roles.add`](https://discord.js.org/#/docs/main/master/class/GuildMemberRoleStore?scrollTo=add)
- `member.removeRole`/`member.removeRoles` -> [`member.roles.remove`](https://discord.js.org/#/docs/main/master/class/GuildMemberRoleStore?scrollTo=remove)
- `member.setRoles` -> [`member.roles.set`](https://discord.js.org/#/docs/main/master/class/GuildMemberRoleStore?scrollTo=set)
- `guild.createEmoji` -> [`guild.emojis.create`](https://discord.js.org/#/docs/main/master/class/GuildEmojiStore?scrollTo=create)
- `messageReaction.remove` -> [`message.reaction.users.remove`](https://discord.js.org/#/docs/main/master/class/ReactionUserStore?scrollTo=remove)
- `message.clearReactions` -> [`message.reactions.removeAll`](https://discord.js.org/#/docs/main/master/class/ReactionStore?scrollTo=removeAll)
- `emoji.addRestrictedRole`/`emoji.addRestrictedRoles` -> [`emoji.roles.add`](https://discord.js.org/#/docs/main/master/class/GuildEmojiRoleStore?scrollTo=add)
- `emoji.removeRestrictedRole`/`emoji.removeRestrictedRoles` -> [`emoji.roles.remove`](https://discord.js.org/#/docs/main/master/class/GuildEmojiRoleStore?scrollTo=remove)
- [`emoji.roles.set`](https://discord.js.org/#/docs/main/master/class/GuildEmojiRoleStore?scrollTo=set) added