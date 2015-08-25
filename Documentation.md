## Things to note:

Because of the ECMAScript 6 rewrite, discord.js also has support for the new [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) feature, designed for asynchronous calls. That means that instead of providing callbacks, you can use `.then()` and `.catch()` - although there is still support for callbacks. For example:

####Using Promise
```js
client.login(email, password)
    .then(loggedIn)
    .catch(loginError);
```

####Using Callbacks
```js
client.login(email, password, function(err, token){
    if(err)
        loginError(err);
    else
        loggedIn(token);
});
```

Promise is available to any command that makes HTTP requests (basically all methods that take a callback with the exception of `on`).

Also, if you decide to use the traditional callback method, be aware that the first parameter will *always* be an error. You should first check if the error exists using `if(err)`, and if it does, there is an error. If it doesn't, it means the request went through successfully.

As a very important note, unlike some other libraries, discord.js will sanitise and put data into respective classes to make life a lot easier for developers. This means you should never have to handle raw JSON data (although you can if you want). You should never create one of these data classes, but instead handle the ones given to you. Data classes include `Server`, `Channel`, `Message`, `User`, `PMChannel`, `Invite`.

Finally, the ECMAScript 6 rewrite may have broken some of your code from version 2.7.2 and below. Please see the new documentation and try to adapt your code.

---
# **Documentation**
---
## `new Discord.Client()`
> The Discord Client is a class that should be instantiated when starting with discord.js. It is where all the "action" occurs and contains all the methods required to actually make your application function.

### `Attributes`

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

#### login(email, password, [callback])
>`String email` - The email used to login the client
>
>`String password` - The password used to login the client
>
>`function callback(err, token)` - A callback that would give the token received or an error if one occurred.

Used to login the client and initiate the websocket connection. To ensure that your events are registered, make sure you register them *before* calling login.

#### logout([callback])
>`function callback(err)`

Used to logout the client if it is logged in. If it is successful, the client's state will be 4.

#### createServer(name, region, [callback])
> `String name` - The name of the server
>
> `String region` - The region of the server - e.g. `london`
>
> `function callback(error, Server)` - Callback containing a Server object representing the created server, or an error if it couldn't be created.

Creates a server and passes it back to the client. Because of the way the current Discord API works, the callback is delayed until the WebSocket receives the event as the HTTP requests gives a partial Server, and some attributes are lacking.