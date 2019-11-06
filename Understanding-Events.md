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

* Message (Event Name: **message**):

```js
client.on("message", (message) => {
   //Code goes here
});
```

* When a Member Joins a Server (Event Name: **guildMemberAdd**):

```js
client.on("guildMemberAdd", (member) => {
   //Code goes here
});
```

## Example

```js
client.on("messageDelete", (message) => {
   console.log(`Content: ${message.content}\nGuild: ${message.guild.name}\nAuthor: ${message.author.tag}\nChannel: ${message.channel.name}`);
});
```

It maybe Difficult to Understand but it will be Easy once understood!

## Useful Links

An Full Source Code can be Found [here](https://github.com/zyrouge/jellybeanbot)

[Click to join Zyrouge Development Server](https://discord.gg/8KV5zCg)

Invite our Best Bot [Xtal to your Server](https://xtal.zyrouge.tech)

[Offical Website of Me](https://zyrouge.tech)
