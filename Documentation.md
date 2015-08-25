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

Finally, the ECMAScript 6 rewrite may have broken some of your code from version 2.7.2 and below. Please see the new documentation and try to adapt your code.

---
# **Documentation**
---
## `new Discord.Client()`
> The Discord Client is a class that should be instantiated when starting with discord.js. It is where all the "action" occurs and contains all the methods required to actually make your application function.

### `Attributes`

#### options
`Object` containing a configuration for the client. As of now, there are currently no configurable options.

#### token
`String` The token received after making the login request. Used to authorise the Client in WebSocket connections and making HTTP requests. Ideally this should not be altered.

#### state
`Number` represents the state of connection the Client is in. `0 = idle`, meaning that the client has been instantiated but no login request has yet been made. `1 = logging in`, when a login request is in progress - not yet ready. `2 = logged in`, meaning that the Client is logged in but not yet ready. `3 = ready`, meaning that the Client is fully ready and methods can safely be used. `4 = disconnected`, meaning that the Client was disconnected in some way or other, or if a login request failed.