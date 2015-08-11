#### Installation
To get discord.js, go to your project's directory and run `npm install --save discord.js`.

---

#### Making a simple ping-pong and presence bot
Currently, you can't login with anonymous accounts, so you'll need to register an account with discord and then use that.
```js
var Discord = require("discord.js");

var myBot = new Discord.Client();

myBot.login("email", "password", function(error){
    if(error)
        console.log("Failed to login to Discord.");
});

myBot.on("ready", function(){
    console.log("Ready!");
});

myBot.on("disconnected", function(){
    console.log("Disconnected :(");
});

myBot.on("presence", function(user, status, server) {
    //status is either "online, offline or idle"
    this.sendMessage(server.getDefaultChannel(), user.mention() + " is " + status+"!");
});

myBot.on("message", function(message){

    if(message.content.trim() === "ping")
        this.sendMessage(message.channel, "pong");

    if(message.content.trim() === "pong")
        this.sendMessage(message.channel, "ping");

});
```