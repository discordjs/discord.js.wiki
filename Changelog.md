## 6.0.0
> Major stability fixes, bug fixes, and new features

* sendFile attempts to detect names - [commit](https://github.com/hydrabolt/discord.js/commit/3b3f5d831a2b162fe42f3a29737b5028f1f91f6f)
* sendFile can reupload from URLs - [commit](https://github.com/hydrabolt/discord.js/commit/dad570a4ec20e9cb03725e34d09ccfa42d0700fe) (patched in later commits)
* Ability to validate existing invite - [commit](https://github.com/hydrabolt/discord.js/commit/2a000646468978a5c10be081ecfa7654f7a0534c)
* Finished converting to game names - [commit](https://github.com/hydrabolt/discord.js/commit/404829a19d0b23aa22fdaf83fe199f21ba9897e9)
* No longer auto-acks messages - [commit](https://github.com/hydrabolt/discord.js/commit/3e2124e0bd0859bda515ac84bc397345b60fbfb2)
* Can now edit server - [commit](https://github.com/hydrabolt/discord.js/commit/3e1568f53651cdcf0127c9ed6ba151020bfa2a81)
* userUpdated merged into presence and now gives old user and new user - [commit](https://github.com/hydrabolt/discord.js/commit/0164d3e7b56b21ca522bc542c5ffbaf1489d8648)
* Ability to get existing invites - [commit](https://github.com/hydrabolt/discord.js/commit/0164d3e7b56b21ca522bc542c5ffbaf1489d8648)
* Fixed xUpdated events - [commit](https://github.com/hydrabolt/discord.js/commit/2c17eaed02b30f6c4367a8d20977d4cec2f60f63)
* Ability to login via token - [commit](https://github.com/hydrabolt/discord.js/commit/3caf1f74cca371e268bf293ef8f44d2312002b4f)
* Ability to move users to voice channels - [commit](https://github.com/hydrabolt/discord.js/commit/042d7d1dbe7e50bf873dd221500b1f2eaafebf72)
* memberHasRole and membersWithRole helper functions - [commit](https://github.com/hydrabolt/discord.js/commit/ee2172c1d589846aac793cd5ef459b6eebdaf25d)
* Merge addRoleToMember(s), merge removeRoleFromMember(s) - [commit](https://github.com/hydrabolt/discord.js/commit/2c8747995a6c0d659ba5a325140df94e87eb8007)
* Addition of voiceStateUpdate event - [commit](https://github.com/hydrabolt/discord.js/commit/6af71bf639105625f34f1c9109a50c3fe19ecfad)

## 5.3.2
> Major stability bug fixes

* Opus sanity checks for voice - [commit](https://github.com/hydrabolt/discord.js/commit/0921484ef6775691f0b5fcd17623f6b08837c0a9)
* Fix callbacks and promises in general - [commit](https://github.com/hydrabolt/discord.js/commit/21be3d3c77fc33e2d29b977ae82f07b03f7b2f9e)
* Fixed references to items in caches when they are updated - [commit](https://github.com/hydrabolt/discord.js/commit/2000b62b36d92f10f23faada661732ffa1b50c38)

## 5.3.1

* Made the API not crash when encountering users in text channels (abuse of API) - [commit](https://github.com/hydrabolt/discord.js/commit/8d0fc8e0a66064845a20d5f584191fe66d713cb0)

## 5.3.0

* Added support for new game API changes - [commit](https://github.com/hydrabolt/discord.js/commit/8c39ddc48d20fec98085a90efae261e555586235)
* Fixed `Client.login(...)` not providing a callback if token caching is enabled - [commit](https://github.com/hydrabolt/discord.js/commit/79990df5b2065e63665c0513493b933e58c075b4)
* Added `voice_channel.members` to see who is connected - [commit](https://github.com/hydrabolt/discord.js/commit/3b7c5aa96ac6b1062d0167aedcf2367b8376574d)
* Fixed `voice_connection.stopPlaying()` - [commit](https://github.com/hydrabolt/discord.js/commit/0113202c2f3b94df3cc04ec067f1b5f2c54b88e7)
* Fixed `server.detailsOf(...)` - [commit](https://github.com/hydrabolt/discord.js/commit/8e16abee96814da1d2bee1f3280cb5298502bdbc)