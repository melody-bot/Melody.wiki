## Self-hosting Melody
#### We use micro-services for deploying our production bot. Here are the details if you want to deploy your own fork or test in your development environment:

## Details
* The bot currently runs on [Nodejs](https://nodejs.org/en/) version 14.16.1.
* It uses an external set of [Lavalink](https://github.com/freyacodes/Lavalink/) servers for playing music.
* Prefixes, collections and songs history are stored in a [MongoDB](https://www.mongodb.com/) cluster. 

## Setup
* You can use your own (self-hosted) [MongoDB](https://www.mongodb.com/) or use [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/) and a [Lavalink server](https://github.com/freyacodes/Lavalink/) to deploy your fork.
* If you wish to develop (and contribute) on our infrastructure, feel free to [contact us](mailto:support@melody-bot.tech).
* We use [docker swarm](https://docs.docker.com/engine/swarm/) to deploy lavalink nodes in containers and use [pm2-runtime](https://pm2.keymetrics.io/) for running the bot with metrics.
* Edit the config.js file to configure settings for your fork of the bot. An example config is provided [here](../blob/main/example.config.js).

## Note
We'll be creating a detailed documentation if the project grows more.
