###`new Discord.Client()`
> ### Methods

####`login(email, password)`
Logs the client into Discord. At this moment in time, anonymous logins are not supported. If the logins fails, the `disconnected` event is called. If the login is validated, the Discord Client is then connected to the Discord WebSocket Hub and begins to collect information about servers and channels. When this is done, the `ready` event is called.

####`logout()`
Logs the client out of Discord if it is already signed in.

####`sendMessage(channel, message, [callback])`
Sends a message to the specified channel. Once the message has been sent back to the client confirming it, `callback(message)` is called. This is useful to check if the message has actually been sent, and also allows you to delete the message after it has been sent.

####`deleteMessage(message)`
Deletes the specified message. The channel is not necessary as it can be obtained from the message itself.

####`getChannelLogs(channel, amount, callback)`
Queries Discord to get the logs for a channel with a limit of `amount` messages. You can get a channel's entire chat history by setting the amount to a high number. The returned logs do not show deleted messages. When the logs are received, `callback(List<messages>)` is called. In this case, a List is used instead of an Array for ease of filtering. If you would like to get the raw array, you can just do `list.contents`.

####`sendPacket(JSONObject)`
Sends the JSON-stringified `JSONObject` to the Discord WebSocket Hub. Although this is mainly used internally, it can be useful to some developers. Please note that if bad packets are sent and are not recognised by Discord, the connection will be terminated.