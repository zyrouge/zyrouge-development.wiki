# Zyrouge Development {docsify-ignore}

Welcome to the Tutorial on getting started with Discord.js.

**First things first, you need [Node.js](https://nodejs.org) installed.**

**Know Basics of JavaScript or any other Programming Languages.**

**Know Basics of [Discord.js](https://discord.js.org/)**

## Steps {docsify-ignore}

### Create an Bot App

* Head over to [Developer Page](https://discordapp.com/developers/applications/).
* Create a New Application.
* Create a **Bot User** in the Bot Option in App Settings Tab.
* Invite the Bot. Create one at [here](https://discordapi.com/permissions.html) or the App Settings itself.

### Now initiate a NPM Project by using the Below code.

* Open CMD/Bash and enter the below Text.

```bash
npm -y init
```

You can see a new file called `package.json` in your Directory.

### Lets install the Discord.js Package.

* Open CMD/Bash and enter the below Text.

```bash
npm i discord.js
```

If there is no Errors, then you have Successfully installed Discord.js Package into that Directory.

### Lets now Code the Bot.

* Create a file named `index.js` in the main Directory.

* Edit the File. Recommended Editors/IDE: [Visual Studio Code - Free](https://code.visualstudio.com)/[Atom - Free](https://atom.io)

* Defining Discord.js

```js
const Discord = require("discord.js");
```

* Creating a Client

```js
const client = Discord.Client();
```

* Client Login

Get the Token at the Application -> Settings Tab -> Bot.

**Never Reveal your Bot Token to Anyone**

```js
client.login("putyourtokenhere");
```

* Save the file.

## Running the File

* Open CMD/Bash and enter the below Text.

```bash
node index.js
```

## Now you have Successfully created a Bot and the Bot is Online. {docsify-ignore}

## Final Code

```js
const Discord = require("discord.js");
const client = new Discord.Client();

client.login("putyourtokenhere");
```
## Useful Links

An Full Source Code can be Found [here](https://github.com/zyrouge/jellybeanbot)

[Click to join Zyrouge Development Server](https://discord.gg/8KV5zCg)

Invite our Best Bot [Xtal to your Server](https://xtal.zyrouge.tech)

[Offical Website of Me](https://zyrouge.tech)
