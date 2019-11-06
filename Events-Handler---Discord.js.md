# Zyrouge Development {docsify-ignore}

Welcome to the Tutorial on Understanding Discord.js Events.

**First things first, you need [Node.js](https://nodejs.org) installed.**

**Know Basics of JavaScript or any other Programming Languages.**

**Know Basics of [Discord.js](https://discord.js.org/)**

## What are Events?

Events are kind of Function which **Triggers** on certain Subsequences.

Example: When a Message a sent, the `message` Event triggers.

## Events

All Events - https://discord.js.org/#/docs/main/stable/class/Client

## Creating Events

Events Page - https://github.com/zyrouge/zyrouge-development/wiki/Understanding-Events

## Creating Handler

* Create a new Folder (`events`) inside the Main Directory.

* Defining `fs`, an Inbuild Package.

```js
const fs = require("fs");
```

* Reading the `events` folder using `fs`.

```js
fs.readdir("./events/", (error, files) => {
});
```

* Catching Err

```js
const fs = require("fs");
fs.readdir("./events/", (error, files) => {
	if(error) console.error(error);
});
```

* Reading the Files in `events` folder

```js
const fs = require("fs");
fs.readdir("./events/", (error, files) => {
	if(error) console.error(error);
	files.forEach(f => {
	});
});
```

* Binding Variables with Events

```js
const fs = require("fs");
fs.readdir("./events/", (error, files) => {
	if(error) console.error(error);
	files.forEach(f => {
		if(!f.endsWith(".js")) return; //Checks if the file ends with .js extension
		const event = require(`./events/${f}`); //event file. Example: message.js
		let file = f.split(".")[0]; //getting the file name a.k.a. event name
		client.on(file, event.bind(null, client)); //binding vars
		delete require.cache[require.resolve(`./events/${file}`)]; //deleting cache after triggering the event
	});
});
```

## Full Code

```js
const fs = require("fs");
fs.readdir("./events/", (error, files) => {
	if(error) console.error(error);
	files.forEach(f => {
		if(!f.endsWith(".js")) return;
		const event = require(`./events/${f}`);
		let file = f.split(".")[0];
		client.on(file, event.bind(null, client));
		delete require.cache[require.resolve(`./events/${file}`)];
	});
});
```

## Event File

```js
module.exports = async (client, event_variables) => {
   //code goes here
};
```

## Event File Example

* Ready (`ready.js`) Event

```js
module.exports = (client) => {
	console.log(`Logged in as ${client.user.tag}`);
};
```

## Useful Links

An Full Source Code can be Found [here](https://github.com/zyrouge/jellybeanbot)

[Click to join Zyrouge Development Server](https://discord.gg/8KV5zCg)

Invite our Best Bot [Xtal to your Server](https://xtal.zyrouge.tech)

[Offical Website of Me](https://zyrouge.tech)
