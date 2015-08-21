###`new Discord.Client()`
> ### Methods

####login(email, password)
Logs the client into Discord. At this moment in time, anonymous logins are not supported. If the logins fails, the `disconnected` event is called. If the login is validated, the Discord Client is then connected to the Discord WebSocket Hub and begins to collect information about servers and channels. When this is done, the `ready` event is called.

####logout( )
Logs the client out of Discord if it is already signed in.

####setUsername(new_name, [callback])
Allows you to change your username.

####sendMessage([channel](#channel), message, [callback], [mentions], [options])
Sends a message to the specified channel (The message variable in this instance is a String or Array). Once the message has been sent back to the client confirming it, `callback(error, message)` is called. This is useful to check if the message has actually been sent, and also allows you to delete the message after it has been sent.

The mentions variable is not necessary, but if user-defined it should be either `false`, to tell Discord that no-one should be alerted they were mentioned, regardless of whether they are mentioned in the message, `true` (default) if you want discord.js to work like Discord - if you mention them in a message, they'll know about it, or a custom Array of Users. If a custom array of Users is used, regardless of whether a user is actually mentioned in a message, those in the array will be notified they were mentioned. This is useful if you want to push specific messages to a user without embedding a mention into your message. If this all confuses you, leave mentions blank or true.

The options variable is an Object:
```js
{
    selfDestruct : false (default)
}
```

If self destruct is set to a number, the message sent will automatically delete after `selfDestruct` ms.

####deleteMessage([message](#message), [callback])
Deletes the specified message. The channel is not necessary as it can be obtained from the message itself. Callback takes `error, message`.

####reply(messageToReplyTo, messageToSend)
Takes `messageToReplyTo` as a previously received message, and `messageToSend` is either an Array or a String. Works similar to `sendMessage()`, but appends a mention of the author of `messageToReplyTo` before `messageToSend`.

####getChannelLogs([channel](#channel), amount, callback)
Queries Discord to get the logs for a channel with a limit of `amount` messages. You can get a channel's entire chat history by setting the amount to a high number. The returned logs do not show deleted messages. When the logs are received, `callback(error, List<[messages](#message)>)` is called. In this case, a **[List](#list)** is used instead of an Array for ease of filtering. If you would like to get the raw array, you can just do `list.contents`. **[See List](#list)**

####sendPacket(JSONObject)
Sends the JSON-stringified `JSONObject` to the Discord WebSocket Hub. Although this is mainly used internally, it can be useful to some developers. Please note that if bad packets are sent and are not recognised by Discord, the connection will be terminated.

####on(event, function)
Binds a function to an event. In effect, if the "ready" event is called, the bound function would be called.

####off(event)
Detaches any attached functions from an event.

> ### Variables

The variables can be accessed using `discordClient.variable`.

####user
The user of the bot. This can be used when comparing itself to other users, or to see if it was mentioned in a message.

####serverList
A **[List](#list)** containing all the [Servers](#server) the bot has access to.

> ### Events

#####disconnected(reason)
Called when there is a failure to log in or if the WebSocket connection was terminated. The reason packet is structured like so:
```js
{
    reason : "reason message here",
    error : <error from either WebSocket or Login request>
}
```

####ready()
Called when the connection went fine and all the [servers](#server) the bot has access to were indexed and cached.

####message([message](#message))
Called when a [message](#message) is received from a [channel](#channel).

####presence([user](#user-1), status, [server](#server))
Called when a user either goes offline, online or idle on a [server](#server).

####raw(websocketMessage)
Called whenever a message is received from the WebSocket. It contains a raw websocket message, so the actual data is located in `websocketMessage.data`.

####serverDelete(server)
Called whenever a server is deleted.

####channelDelete(channel)
Called whenever a channel is deleted.

####serverJoin(server)
Called whenever the client joins a server

####channelCreate(channel)
Called when a new channel is created. To find out what server it was created in, just do `channel.server`.
---

###`List`
> The List class was made to simplify the storage and manipulation of servers, channels and messages. It makes sorting and filtering much easier, and much like a Java Set, it contains no duplicates. It filters out duplicates based on a _discriminant_, which is a property of each item put into the list - this should be unique. It expects all items to be of the same type. To get the array form of any List, just do `list.contents`. There is currently no need for developers to create a List class, but it's necessary to know how to manipulate one!

####List.add(element)
Attempts to add the element to the list. Element may be an array or a single object. If there are any duplicates found when adding, the item will not be added.

####List.length()
Returns the length of the list.

####List.removeIndex(index)
Removes an item at a given index in the list.

####List.removeElement(element)
Removes an element from the list

####List.concatSublists(whereList, discriminator)
Used to join Lists inside a List together. For example, let's say we had a List containing objects that followed a similar structure to:

```js
{
    className : "Blue Class",
    pupils : List{ //pupils is just a List containing the following elements:
        Pupil,
        Pupil
    }
}
```

Our List would contain many of these objects, and each object would have an List of pupils. If we want to get all the pupils of all the objects, we can do this by merging the pupils List together like so:

`myList.concatSublists("pupils", "id")`. This would return a List of all our pupils, and we would test to see if there were any duplicate pupils using the `id` discriminator (i.e. if `pupil.id` was the same as another `pupil.id` it wouldn't be added).

####List.filter(key, value, onlyOne)
Used to find elements in a List that have values that match the given ones. For example, if you had a List containing objects that had a `colour` value, e.g.

```js
{
    type : "car",
    colour : "red"
}
```

If the List contained many objects similar to those above, you could filter based on colour - e.g. `myList.filter("colour", "red")` to return an Array containing objects that had their `colour` as `red`.

To get only a single element, set `onlyOne` to true and a single element will be returned, regardless if there are more elements that match the criteria. If no elements are found, `false` will be returned.

If no elements are found and `onlyOne` is false, an empty array will be returned.

###List.deepFilter(keys, value, onlyOne)
Similar to filter, but designed to filter data with nested keys. For example, let's say we had a List containing objects similar to:
```js
{
    type : "object",
    properties : {
        colour : "red",
        size : "large"
    }
}
```

If we wanted to get objects which had a `colour` of `red`, we couldn't use filter because these properties are trapped in `properties`. Instead we can use deepFilter to do this: `myList.deepFilter(["properties", "colour"], "red")` to return all Objects that were red.

---

###`Server`
> The Server class contains information about a Server and stores Channels that are part of it. There is currently no need for developers to create a Server class, but it's necessary to know how to manipulate one!

####Server.region
The region which the server is based in

####Server.ownerID
The User ID of the user who owns the server, in upcoming changes this will just become a User.

####Server.name
The name of the Server

####Server.id
The ID of the Server

####Server.members
A [list](#list) containing [members](#user-1) of the Server; List<User>.

####Server.channels
A [list](#list) containing [channels](#channel) of the Server; List<Channel>.

####Server.getDefaultChannel()
Returns the `#general` Channel of the Server.

---

###`Channel`
> The Channel class contains metadata of a Channel. There is currently no need for developers to create a Server class, but it's necessary to know how to manipulate one!

####Channel.name
Name of the Channel.

####Channel.server
The [server](#server) that the Channel belongs to.

####Channel.type
The type of the Channel; either `text` or `voice`.

####Channel.id
The ID of the Channel.

####Channel.isPrivate
Whether the Channel is private or not; useful when trying to find out if a channel is a PM or not.

####Channel.equals(otherChannel)
Used to test whether a channel is equal to another channel class.

---

###`User`
> The User class contains the metadata of a Discord channel. There is currently no need for developers to create a User class, but it's necessary to know how to manipulate one!

####User.username
The User's username.

####User.id
The ID used by Discord to uniquely identify the User.

####User.discriminator
Internal attribute used by Discord.

####User.avatar
The ID of the avatar used by the User. The URL can be constructed from the user ID and the avatar ID as follows: https://discordapp.com/api/users/<user.id>/avatars/<user.avatar>.jpg

####User.mention()
Returns a string that, when inserted into a message, will mention this specific user.

####User.equals(otherUser)
Used to test whether a user is equal to another user.

---

###`Message`
> The Message class contains the metadata of received messages. There is currently no need for developers to create a Message class, but it's necessary to know how to manipulate one!

####Message.time
The UNIX timestamp of when the message was sent.

####Message.author
The [User](#user-1) who sent the message.

####Message.content
The message itself.

####Message.channel
The [channel](#channel) in which the message was sent.

####Message.id
The ID of the message.

####Message.mentions
A [list](#list) containing the mentioned [users](#user-1) of a message.

####Message.isMentioned([user](#user-1))
A function which tells you whether a user is mentioned in a message.