## 5.3.1

* Made the API not crash when encountering users in text channels (abuse of API) - [commit](https://github.com/hydrabolt/discord.js/commit/8d0fc8e0a66064845a20d5f584191fe66d713cb0)

## 5.3.0

* Added support for new game API changes - [commit](https://github.com/hydrabolt/discord.js/commit/8c39ddc48d20fec98085a90efae261e555586235)
* Fixed `Client.login(...)` not providing a callback if token caching is enabled - [commit](https://github.com/hydrabolt/discord.js/commit/79990df5b2065e63665c0513493b933e58c075b4)
* Added `voice_channel.members` to see who is connected - [commit](https://github.com/hydrabolt/discord.js/commit/3b7c5aa96ac6b1062d0167aedcf2367b8376574d)
* Fixed `voice_connection.stopPlaying()` - [commit](https://github.com/hydrabolt/discord.js/commit/0113202c2f3b94df3cc04ec067f1b5f2c54b88e7)
* Fixed `server.detailsOf(...)` - [commit](https://github.com/hydrabolt/discord.js/commit/8e16abee96814da1d2bee1f3280cb5298502bdbc)