---
### [< Documentation](https://github.com/discord-js/discord.js/wiki/Documentation)

---

# `Discord.Client`
The Discord Client is a class that should be instantiated when starting with discord.js. It is where all the "action" occurs and contains all the methods required to actually make your application function.

---

### Attributes
* [options](#options)
* [state](#state)
* [user](#user)
* [uptime](#user)
* [ready](#ready)
* [token](#token)
* [servers](#servers)
* [channels](#channels)
* [users](#users)
* [PMChannels](#PMChannels)
* [messages](#messages)

---

### Functions

#### Authentication
* [login](#method-login)
* [logout](#method-logout)

#### Servers
* [createServer](#method-createserver)
* [joinServer](#method-joinserver)
* [leaveServer](#method-leaveserver)
* [createInvite](#method-createinvite)
* [getServer](#method-getserver)

#### Channels
* [createChannel](#method-createchannel)
* [deleteChannel](#method-deletechannel)
* [getChannel](#method-getchannel)
* [getChannelLogs](#method-getchannellogs)
* [getPMChannel](#method-getpmchannel)

#### Messages
* [sendMessage](#method-sendmessage)
* [sendFile](#method-sendfile)
* [deleteMessage](#method-deletemessage)
* [updateMessage](#method-updatemessage)
* [reply](#method-reply)

#### User Management
* [setUsername](#method-setusername)
* [getUser](#method-getuser)

---

### Events

* [debug](#event-debug)
* [ready](#event-ready)
* [disconnected](#event-disconnected)
* [error](#event-error)
* [message](#event-message)
* [messageDelete](#event-messagedelete)
* [messageUpdate](#event-messageupdate)
* [serverDelete](#event-serverdelete)
* [channelDelete](#event-channeldelete)
* [serverCreate](#event-servercreate)
* [channelCreate](#event-channelcreate)
* [serverNewMember](#event-servernewmember)
* [serverRemoveMember](#event-serverremovemember)
* [userUpdate](#event-userupdate)
* [presence](#event-presence)
* [unknown](#event-unknown)

#### options
`Object` containing a configuration for the client. As of now, there are currently no configurable options. This should be given as a parameter when instantiating the Client (`new Discord.Client(options)`).

#### token
`String` The token received after making the login request. Used to authorise the Client in WebSocket connections and making HTTP requests.

#### state
`Number` represents the state of connection the Client is in. `0 = idle`, meaning that the client has been instantiated but no login request has yet been made. `1 = logging in`, when a login request is in progress - not yet ready. `2 = logged in`, meaning that the Client is logged in but not yet ready. `3 = ready`, meaning that the Client is fully ready and methods can safely be used. `4 = disconnected`, meaning that the Client was disconnected in some way or other, or if a login request failed.

#### user
`User` represents the Discord User of the Client. This can be used to get the avatar and similar things of the client.

#### uptime
`Number` signifies the amount of milliseconds that have passed since the Client has been ready. Read-only.

#### ready
`Boolean` signifies whether client is ready (if its state is 3). Useful for testing whether the Client is ready without registering a ready listener.

#### servers
`Array<Server>` An Array containing Servers that the client has access to.

#### channels
`Array<Channel>` An Array containing the Channels that the client has access to.

#### users
`Array<User>` An Array containing the Users that the client has access to.

#### PMChannels
`Array<PMChannel>` An Array containing the PMChannels (Private Message Channels) that the client has access to.

#### messages
`Array<Message>` An Array containing the Messages that the client has access to.

### `Methods`
> Please be aware that all the following methods that take a callback can also take `.then()` and `.catch()` as described in the "things to note" section. All the methods return a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) which allows you to do this.


---
<a name="method-login"></a>
#### login(email, password, [callback])
>`String email` - The email used to login the client
>
>`String password` - The password used to login the client
>
>`function callback(err, token)` - A callback that would give the token received or an error if one occurred.

Used to login the client and initiate the websocket connection. To ensure that your events are registered, make sure you register them *before* calling login.


---
<a name="method-logout"></a>
#### logout([callback])
>`function callback(err)`

Used to logout the client if it is logged in. If it is successful, the client's state will be 4.


---
<a name="method-createserver"></a>
#### createServer(name, region, [callback])
> `String name` - The name of the server
>
> `String region` - The region of the server - e.g. `london`
>
> `function callback(error, Server)` - Callback containing a Server object representing the created server, or an error if it couldn't be created.

Creates a server and passes it back to the client. Because of the way the current Discord API works, the callback is delayed until the WebSocket receives the event as the HTTP requests gives a partial Server, and some attributes are lacking.


---
<a name="method-joinserver"></a>
#### joinServer(invite, [callback])
> `Invite/String invite` - Either an Invite object or a String containing the invite code - at the moment URLs not supported.
>
> `function callback(err, server)` - A callback containing a Server object representing the joined server or an error if one occurred.

Attempts to make the Client join a Server.


---
<a name="method-createchannel"></a>
#### createChannel(server, channelName, channelType, [callback])
> `Server/ID server` - The server which the channel should be created in.
>
> `String channelName` - The name of the channel to be created.
>
> `String channelType` - The type of the channel - either `voice` or `text`.
>
> `function callback(err, channel)` - A callback containing a Channel object representing the channel created or an error if it couldn't be created.

Creates a channel in the specified server and passes it back to the client.


---
<a name="method-leaveserver"></a>
#### leaveServer(server, [callback])
> `Server/ID server` - The server that should be left/destroyed.
>
> `function callback(err)` - A callback containing an error (if any).

Makes the Client leave a specified Server.


---
<a name="method-deletechannel"></a>
#### deleteChannel(channel, [callback])
> `Channel/ID channel` - The channel to delete
>
> `function callback(err)` - A callback containing an error if any

Deletes a channel if the Client has permission.


---
<a name="method-createinvite"></a>
#### createInvite(chanOrServer, options, [callback])
> `Server/Channel/ID chanOrServer` - A channel or server which the invite should be generated for. If a server, this will be the #general channel.
>
> `Object options` - an Object containing the following values:
> ```js
options {
    max_age : 0, //A number signifying the expiry time for the invite. 0 means infinite.
    max_uses : 0, //A number signifying the amount of uses of the invite. 0 means infinite.
    temporary : false, //boolean - whether users who use it are kicked unless promoted within 24h.
    xkcd : false //boolean - whether the invite's URL should be human-readable
}
```
>
> `function callback(err, invite)` - A callback containing an Invite object representing the created invite or an error if it couldn't be created.

Creates an invite for the specified channel or server.


---
<a name="method-sendmessage"></a>
#### sendMessage(destination, message, [callback], [premessage])
> `Server/Channel/Message/User/ID destination` - where the message should be sent. If a Server, the #general channel. If a message, the channel where the message was sent. If a User, the bot will send the message to the user.
>
> `Array/String message` - The message that should be sent. If an Array, it will be joined into a String with a new line between each element.
>
> `function callback(err, message)` - A callback containing a Message object representing the sent message, or an error if it failed.
>
> `String premessage` - A string to prepend to the message.

Sends a message to the specified destination.


---
<a name="method-sendfile"></a>
#### sendFile(destination, file, fileName, [callback])
> `Server/Channel/Message/User/ID destination` - where the file should be sent. If a Server, the #general channel. If a message, the channel where the message was sent. If a User, the bot will send the file to the user.
>
> `Blob / File / Stream / String file` - The file to be sent. If a String, a read stream will be opened for the file at that location.
>
> `String fileName` - The name of the file, used to determine what type of file it is.
>
> `function callback(err, message)` - A callback containing a Message object representing the sent file, or an error if it failed.

Sends a file to the specified location


---
<a name="method-updatemessage"></a>
#### updateMessage(message, content, [callback])
> `Message message` - a message object of the message that should be updated.
>
> `Array/String message` - The content that the message should be updated with. If an Array, it will be joined into a String with a new line between each element.
>
> `function callback(err, message)` - A callback containing a Message object representing the updated message, or an error if it failed.


---
<a name="method-deletemessage"></a>
#### deleteMessage(message, [timeout], [callback])
> `Message message` - the message that should be deleted.
>
> `Number timeout` - The amount of time in milliseconds that should be waited before deleting the message. By default this is instant
>
> `function callback(err)` - A callback containing an error if any.

Deletes a message if the bot has permissions.


---
<a name="method-reply"></a>
#### reply(destination, message, [callback])
> `Message destination` - The message that the client should reply to.
>
> `Array/String message` - The actual message to send. If an Array, it will be joined into a String with a new line between each element.
>
> `function callback(err, message)` - A callback containing a Message object representing the sent object or an error if one occurred.

Replies to a message. Basically identical to `sendMessage`, but it prepends `@user_who_sent_original_message, ` to the message. Useful for bots.


---
<a name="method-setusername"></a>
#### setUsername(newName, [callback])
> `String newName` - The name you want the Client to be called.
>
> `function callback(err)` - A callback containing an error if any.

Changes the username of the client.


---
<a name="method-getchannellogs"></a>
#### getChannelLogs(channel, [amount=500], [callback])
> `Channel/ID channel` - The channel that logs should be retrieved from`
>
> `Number amount` - Defaults to 500. The amount of messages to be retrieved.
>
> `function callback(err, logs)` - A callback containing an Array<Message> representing the logs or an error if one occurred.


---
<a name="method-getuser"></a>
#### getUser(key, value) : User
> `String key` - A property of the user that will be used to get the specified user - e.g. `id` or `username`.
>
> `String value` - The value used to determine the correct user - e.g. `John` or `502034095032409`

Gets a user based on a set of properties. E.g. `getUser("username", "John")` will return a User with the username John. If this fails, null will be returned.


---
<a name="method-getchannel"></a>
#### getChannel(key, value) : Channel/PMChannel
> `String key` - A property of the channel that will be used to get the specified channel - e.g. `id` or `name`.
>
> `String value` - The value used to determine the correct channel - e.g. `art` or `502034095032409`

Gets a channel based on a set of properties. E.g. `getChannel("id", 234523453643563)` will return a Channel with the ID 234523453643563. If a regular Channel is not found, it will try and look for a PMChannel with the specified values. If this fails, null will be returned.


---
<a name="method-getpmchannel"></a>
#### getPMChannel(key, value) : PMChannel
> `String key` - A property of the channel that will be used to get the specified channel - e.g. `id` or `name`.
>
> `String value` - The value used to determine the correct channel - e.g. `art` or `502034095032409`

Gets a PM channel based on a set of properties. E.g. `getChannel("id", 234523453643563)` will return a Channel with the ID 234523453643563. If this fails, null will be returned.


---
<a name="method-getserver"></a>
#### getServer(key, value) : Server
> `String key` - A property of the server that will be used to get the specified server - e.g. `id` or `name`.
>
> `String value` - The value used to determine the correct server - e.g. `discordserver` or `502034095032409`

Gets a Server based on a set of properties. E.g. `getServer("id", 234523453643563)` will return a Server with the ID 234523453643563. If this fails, null will be returned."
hi.replace(/\<\a/g, "\n---\n\n<a");
"---
### [< Documentation](https://github.com/discord-js/discord.js/wiki/Documentation)

---

# `Discord.Client`
The Discord Client is a class that should be instantiated when starting with discord.js. It is where all the "action" occurs and contains all the methods required to actually make your application function.

---

### Attributes
* [options](#options)
* [state](#state)
* [user](#user)
* [uptime](#user)
* [ready](#ready)
* [token](#token)
* [servers](#servers)
* [channels](#channels)
* [users](#users)
* [PMChannels](#PMChannels)
* [messages](#messages)

---

### Functions

#### Authentication
* [login](#method-login)
* [logout](#method-logout)

#### Servers
* [createServer](#method-createserver)
* [joinServer](#method-joinserver)
* [leaveServer](#method-leaveserver)
* [createInvite](#method-createinvite)
* [getServer](#method-getserver)

#### Channels
* [createChannel](#method-createchannel)
* [deleteChannel](#method-deletechannel)
* [getChannel](#method-getchannel)
* [getChannelLogs](#method-getchannellogs)
* [getPMChannel](#method-getpmchannel)

#### Messages
* [sendMessage](#method-sendmessage)
* [sendFile](#method-sendfile)
* [deleteMessage](#method-deletemessage)
* [updateMessage](#method-updatemessage)
* [reply](#method-reply)

#### User Management
* [setUsername](#method-setusername)
* [getUser](#method-getuser)

---

### Events

* [debug](#event-debug)
* [ready](#event-ready)
* [disconnected](#event-disconnected)
* [error](#event-error)
* [message](#event-message)
* [messageDelete](#event-messagedelete)
* [messageUpdate](#event-messageupdate)
* [serverDelete](#event-serverdelete)
* [channelDelete](#event-channeldelete)
* [serverCreate](#event-servercreate)
* [channelCreate](#event-channelcreate)
* [serverNewMember](#event-servernewmember)
* [serverRemoveMember](#event-serverremovemember)
* [userUpdate](#event-userupdate)
* [presence](#event-presence)
* [unknown](#event-unknown)

#### options
`Object` containing a configuration for the client. As of now, there are currently no configurable options. This should be given as a parameter when instantiating the Client (`new Discord.Client(options)`).

#### token
`String` The token received after making the login request. Used to authorise the Client in WebSocket connections and making HTTP requests.

#### state
`Number` represents the state of connection the Client is in. `0 = idle`, meaning that the client has been instantiated but no login request has yet been made. `1 = logging in`, when a login request is in progress - not yet ready. `2 = logged in`, meaning that the Client is logged in but not yet ready. `3 = ready`, meaning that the Client is fully ready and methods can safely be used. `4 = disconnected`, meaning that the Client was disconnected in some way or other, or if a login request failed.

#### user
`User` represents the Discord User of the Client. This can be used to get the avatar and similar things of the client.

#### uptime
`Number` signifies the amount of milliseconds that have passed since the Client has been ready. Read-only.

#### ready
`Boolean` signifies whether client is ready (if its state is 3). Useful for testing whether the Client is ready without registering a ready listener.

#### servers
`Array<Server>` An Array containing Servers that the client has access to.

#### channels
`Array<Channel>` An Array containing the Channels that the client has access to.

#### users
`Array<User>` An Array containing the Users that the client has access to.

#### PMChannels
`Array<PMChannel>` An Array containing the PMChannels (Private Message Channels) that the client has access to.

#### messages
`Array<Message>` An Array containing the Messages that the client has access to.

### `Methods`
> Please be aware that all the following methods that take a callback can also take `.then()` and `.catch()` as described in the "things to note" section. All the methods return a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) which allows you to do this.


---

<a name="method-login"></a>
#### login(email, password, [callback])
>`String email` - The email used to login the client
>
>`String password` - The password used to login the client
>
>`function callback(err, token)` - A callback that would give the token received or an error if one occurred.

Used to login the client and initiate the websocket connection. To ensure that your events are registered, make sure you register them *before* calling login.


---

<a name="method-logout"></a>
#### logout([callback])
>`function callback(err)`

Used to logout the client if it is logged in. If it is successful, the client's state will be 4.


---

<a name="method-createserver"></a>
#### createServer(name, region, [callback])
> `String name` - The name of the server
>
> `String region` - The region of the server - e.g. `london`
>
> `function callback(error, Server)` - Callback containing a Server object representing the created server, or an error if it couldn't be created.

Creates a server and passes it back to the client. Because of the way the current Discord API works, the callback is delayed until the WebSocket receives the event as the HTTP requests gives a partial Server, and some attributes are lacking.


---

<a name="method-joinserver"></a>
#### joinServer(invite, [callback])
> `Invite/String invite` - Either an Invite object or a String containing the invite code - at the moment URLs not supported.
>
> `function callback(err, server)` - A callback containing a Server object representing the joined server or an error if one occurred.

Attempts to make the Client join a Server.


---

<a name="method-createchannel"></a>
#### createChannel(server, channelName, channelType, [callback])
> `Server/ID server` - The server which the channel should be created in.
>
> `String channelName` - The name of the channel to be created.
>
> `String channelType` - The type of the channel - either `voice` or `text`.
>
> `function callback(err, channel)` - A callback containing a Channel object representing the channel created or an error if it couldn't be created.

Creates a channel in the specified server and passes it back to the client.


---

<a name="method-leaveserver"></a>
#### leaveServer(server, [callback])
> `Server/ID server` - The server that should be left/destroyed.
>
> `function callback(err)` - A callback containing an error (if any).

Makes the Client leave a specified Server.


---

<a name="method-deletechannel"></a>
#### deleteChannel(channel, [callback])
> `Channel/ID channel` - The channel to delete
>
> `function callback(err)` - A callback containing an error if any

Deletes a channel if the Client has permission.


---

<a name="method-createinvite"></a>
#### createInvite(chanOrServer, options, [callback])
> `Server/Channel/ID chanOrServer` - A channel or server which the invite should be generated for. If a server, this will be the #general channel.
>
> `Object options` - an Object containing the following values:
> ```js
options {
    max_age : 0, //A number signifying the expiry time for the invite. 0 means infinite.
    max_uses : 0, //A number signifying the amount of uses of the invite. 0 means infinite.
    temporary : false, //boolean - whether users who use it are kicked unless promoted within 24h.
    xkcd : false //boolean - whether the invite's URL should be human-readable
}
```
>
> `function callback(err, invite)` - A callback containing an Invite object representing the created invite or an error if it couldn't be created.

Creates an invite for the specified channel or server.


---

<a name="method-sendmessage"></a>
#### sendMessage(destination, message, [callback], [premessage])
> `Server/Channel/Message/User/ID destination` - where the message should be sent. If a Server, the #general channel. If a message, the channel where the message was sent. If a User, the bot will send the message to the user.
>
> `Array/String message` - The message that should be sent. If an Array, it will be joined into a String with a new line between each element.
>
> `function callback(err, message)` - A callback containing a Message object representing the sent message, or an error if it failed.
>
> `String premessage` - A string to prepend to the message.

Sends a message to the specified destination.


---

<a name="method-sendfile"></a>
#### sendFile(destination, file, fileName, [callback])
> `Server/Channel/Message/User/ID destination` - where the file should be sent. If a Server, the #general channel. If a message, the channel where the message was sent. If a User, the bot will send the file to the user.
>
> `Blob / File / Stream / String file` - The file to be sent. If a String, a read stream will be opened for the file at that location.
>
> `String fileName` - The name of the file, used to determine what type of file it is.
>
> `function callback(err, message)` - A callback containing a Message object representing the sent file, or an error if it failed.

Sends a file to the specified location


---

<a name="method-updatemessage"></a>
#### updateMessage(message, content, [callback])
> `Message message` - a message object of the message that should be updated.
>
> `Array/String message` - The content that the message should be updated with. If an Array, it will be joined into a String with a new line between each element.
>
> `function callback(err, message)` - A callback containing a Message object representing the updated message, or an error if it failed.


---

<a name="method-deletemessage"></a>
#### deleteMessage(message, [timeout], [callback])
> `Message message` - the message that should be deleted.
>
> `Number timeout` - The amount of time in milliseconds that should be waited before deleting the message. By default this is instant
>
> `function callback(err)` - A callback containing an error if any.

Deletes a message if the bot has permissions.


---

<a name="method-reply"></a>
#### reply(destination, message, [callback])
> `Message destination` - The message that the client should reply to.
>
> `Array/String message` - The actual message to send. If an Array, it will be joined into a String with a new line between each element.
>
> `function callback(err, message)` - A callback containing a Message object representing the sent object or an error if one occurred.

Replies to a message. Basically identical to `sendMessage`, but it prepends `@user_who_sent_original_message, ` to the message. Useful for bots.


---

<a name="method-setusername"></a>
#### setUsername(newName, [callback])
> `String newName` - The name you want the Client to be called.
>
> `function callback(err)` - A callback containing an error if any.

Changes the username of the client.


---

<a name="method-getchannellogs"></a>
#### getChannelLogs(channel, [amount=500], [callback])
> `Channel/ID channel` - The channel that logs should be retrieved from`
>
> `Number amount` - Defaults to 500. The amount of messages to be retrieved.
>
> `function callback(err, logs)` - A callback containing an Array<Message> representing the logs or an error if one occurred.


---

<a name="method-getuser"></a>
#### getUser(key, value) : User
> `String key` - A property of the user that will be used to get the specified user - e.g. `id` or `username`.
>
> `String value` - The value used to determine the correct user - e.g. `John` or `502034095032409`

Gets a user based on a set of properties. E.g. `getUser("username", "John")` will return a User with the username John. If this fails, null will be returned.


---

<a name="method-getchannel"></a>
#### getChannel(key, value) : Channel/PMChannel
> `String key` - A property of the channel that will be used to get the specified channel - e.g. `id` or `name`.
>
> `String value` - The value used to determine the correct channel - e.g. `art` or `502034095032409`

Gets a channel based on a set of properties. E.g. `getChannel("id", 234523453643563)` will return a Channel with the ID 234523453643563. If a regular Channel is not found, it will try and look for a PMChannel with the specified values. If this fails, null will be returned.


---

<a name="method-getpmchannel"></a>
#### getPMChannel(key, value) : PMChannel
> `String key` - A property of the channel that will be used to get the specified channel - e.g. `id` or `name`.
>
> `String value` - The value used to determine the correct channel - e.g. `art` or `502034095032409`

Gets a PM channel based on a set of properties. E.g. `getChannel("id", 234523453643563)` will return a Channel with the ID 234523453643563. If this fails, null will be returned.


---

<a name="method-getserver"></a>
#### getServer(key, value) : Server
> `String key` - A property of the server that will be used to get the specified server - e.g. `id` or `name`.
>
> `String value` - The value used to determine the correct server - e.g. `discordserver` or `502034095032409`

Gets a Server based on a set of properties. E.g. `getServer("id", 234523453643563)` will return a Server with the ID 234523453643563. If this fails, null will be returned.