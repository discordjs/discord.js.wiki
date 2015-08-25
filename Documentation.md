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