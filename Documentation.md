# Find up-to-date documentation [here](https://discordjs.readthedocs.org/en/latest/).

## The documentation on this wiki will no longer be update but will be here until migrated fully to RTD.

## Things to be aware of (read this first):

**This documentation is not finished - it will be finished on 26/08/2016**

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

### [Discord.Client()](https://github.com/discord-js/discord.js/wiki/Documentation---Discord.Client())
---
# Data Types
---
> Data Types are used as a sort of wrapper around Data. It makes using features of discord.js much easier and makes it much easier and consistent for you to. If you are receiving data from functions, don't assume you're going to get the JSON data of a data type, assume you're going to get an instance of a data type. I.e, if you're creating a server, don't expect to be given JSON of the created server, expect to get a Server object.

## Server

### `Attributes`

#### client
`Discord.Client` representing the Client that created the Server object.

#### region
`String` the region of the Server.

#### name
`String` the name of the Server

#### id
`String/Number` the ID of the string

#### members
`Array<User>` an array containing the members of the server

#### channels
`Array<Channel>` an array containing the channels of the server

#### owner
`User` the owner of the Server

#### iconURL
`String` an URL to the user's icon

#### afkTimeout
`Number` The timeout period in seconds at which a user would be put into an AFK channel if there is one.

#### afkChannel
`Channel` The AFK channel of a server

#### defaultChannel
`Channel` The #general channel of a server.

### `Methods`

#### getChannel(key, value) : Channel

Similar to [getChannel(key, value)](https://github.com/discord-js/discord.js/wiki/Documentation#getchannelkey-value--channelpmchannel) but relative to this Server.

#### getMember(key, value) : User

Similar to [getUser(key, value)](https://github.com/discord-js/discord.js/wiki/Documentation#getuserkey-value--user) but relative to this Server.

---
---

## `Channel`
Todo Documentation.

## `PMChannel`
Todo Documentation.

## `User`
Todo Documentation.

## `Message`
Todo Documentation.

## `Invite`
Todo Documentation.
