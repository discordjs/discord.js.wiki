## Getting Started

This Wiki page is for those who want to start developing with the API, but have little to no experience with node. But no worry! This page will guide you through the installation of node to running the example bots!

### Installing node.js
To install node.js, visit [node.js's website](https://nodejs.org/) and download and run the installer (assuming you're on windows). If you're asked if you want to add anything to PATH, make sure you agree. For Linux users, take a look at [this guide.](https://github.com/joyent/node/wiki/installing-node.js-via-package-manager).

### Now what?
To start using discord.js, you should download the repository as a ZIP [from here](https://github.com/discord-js/discord.js/archive/master.zip) or if you'd prefer to clone it using git, [you can also do that.](https://github.com/discord-js/discord.js.git)

If you downloaded the ZIP, extract it to anywhere you want, just make sure you remember where you extracted it to! The extracted location may contain a folder called `discord.js-master`, if it does, open that folder. If it doesn't, you're likely in the correct folder anyway. Make sure you stay in this folder for the rest of the installation.

### Preparations for installing modules
discord.js also requires that you download some dependencies. If you're on Linux, you can skip to the next section. Otherwise, keep reading.

Just a quick note for Windows users; it seems we have to download Visual Studio just to build one of the modules (don't worry, all the other equivalent modules to discord.js require this too). If this applies to you, you can grab Visual Studio from [here](https://go.microsoft.com/fwlink/?LinkId=615464&clcid=0x409) (if that link does not work, go [here] and navigate to Visual Studio 2015 > Express 2015 for Desktop and install from there) This is a pretty hefty installation and requires 6GB space, but Visual Studio is a pretty useful tool for developing in the future. Why we have to download a 6GB file I do not know. When installing, to guarantee it works leave all the options as they are.

When you have installed Visual Studio successfully, you can move onto the next section.

### Installing modules

Before we go any further, please make sure you're in the extracted folder as described in the _Now what?_ section.   When you're in that folder, open up a Terminal or Command Prompt for this directory. Then type in the following:

#### Linux Users:
`npm install`

#### Windows Users:
`npm install --msvs_version=2015`.

Things should all go well, and if they don't, feel free to ask me about it.

### Adding your credentials to the examples

The examples included in discord.js all have _dummy_ credentials, meaning they won't actually work unless you use your own Discord credentials. To edit this, you'll need a text editor. I recommend either [atom.io](https://atom.io/) or [Visual Studio Code](https://code.visualstudio.com/) (this is different to the Visual Studio described earlier). Alternatively, notepad or nano will work fine.

Using your editor, open `<extracted folder>/examples/pingpong.js` and Line 14 should be `myBot.login( "hello@example.com", "password1" );`. You should change the email and password provided to your Discord credentials.

### Running the example

To run the example, open the command prompt or terminal again (assuming you closed it) and then go to the extracted directory. Simply run:

`node examples/pingpong.js`

And the example bot should begin to function. You can test it by sending the message `ping` in any of the channels the user credentials you provided has access to.

### Next Steps

Currently, I'm in the middle of a rewrite of discord.js, so I can't provide much _valid_ or _up to date_ documentation for you. However, I can provide Hydrabot, a decent bot written with discord.js. The good news is that if you followed the instructions, you already have it! Simply go to `<extracted folder>/hydrabot` and you have access to the source code. Have a look around it to see how it functions, and find set up details for that [here](https://github.com/discord-js/discord.js/blob/master/hydrabot/README.md). 

### I encountered an error when trying something above

If you found a problem, feel free to find me on Discord [here](https://discord.gg/0SBTUU1wZTYd2XyW), just join that server and find the user **hydrabolt**. Start a DM/PM with me and highlight your issue.