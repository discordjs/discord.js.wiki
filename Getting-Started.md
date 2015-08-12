#### Installation
To get discord.js, go to your project's directory and run `npm install --save discord.js`.

---

#### A simple ping-pong bot
This bot replies to every "ping" message with "pong". You will have to replace the email and password with your own in order for the bot to work.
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