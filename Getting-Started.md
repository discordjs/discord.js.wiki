#### Installation
To get discord.js, go to your project's directory and run `npm install --save discord.js`.

---

#### Making a simple ping-pong bot
Currently, you can't login with anonymous accounts, so you'll need to register an account with discord and then use that.
```js
var Discord = require("discord.js");
var myBot = new Discord.Client();

myBot.login("hello@example.com", "password1");

myBot.on("message", function(message) {
    if(message.content.trim() === "ping") {
        this.sendMessage(message.channel, "pong");
    }
});
```