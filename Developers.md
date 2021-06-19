## Self-hosting Melody
#### We use micro-services for deploying our production bot. Here are the details if you want to deploy your own fork or test in your development environment:

## Details
* The bot currently runs on nodejs version 14.16.1.
* It uses an external set of Lavalink servers for playing music.
* Prefixes are stored in a MongoDB. 

## Setup
* You can use your own MongoDB and [Lavalink](https://github.com/freyacodes/Lavalink/) server to deploy your fork.
* If you want to develop (and contribute) on our infrastructure, feel free to contact us.
* We recommend using docker swarm to deploy the bot in containers and use pm2-runtime for running the bot with metrics.
* Edit the config.js file to configure settings for your fork of the bot. An example config is provided [here](../blob/main/example.config.js).

## Note
We'll be creating a detailed documentation if the project grows more.
