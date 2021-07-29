# Understanding Melody's Code

Melody uses [Discord.js](https://discord.js.org/) API wrapper for interacting with the Discord API. The source code is located in the [./src/](https://github.com/melody-bot/Melody/tree/main/src) directory of the repository.

## Extending [Discord.js Client Class](https://discord.js.org/#/docs/main/stable/class/Client)

* The `Melody` class in [melodyClient.js](https://github.com/melody-bot/Melody/blob/main/src/melodyClient.js) file extends the default [Discord.js Client](https://discord.js.org/#/docs/main/stable/class/Client) class to add additional bot specific functionality like commands, database connections, config etc. 
* The commands are stored as key-value pairs in JavaScript `Collection()` object, and the values are accessed from the respective commands js files in the commands directories (.i.e., `src/dev-cmds/`, `src/fun-cmds/`, `src/misc-cmds/` and `src/music-cmds/`). 
* The client also imports additional methods (like progressbar) from the `src/utils/` directory.

## Commands
The values of commands (in the key-value pairs) are accessed from their respective command directories (as mentioned above). The JavaScript Collection is created in the `LoadCommands()` method of the Melody class. Each command is a JavaScript Object with the following parameters: 
1. **name**:
     Name of the command in lowercase letters
2. **description**:
     Short description of what the command does
3. **usage**: 
     Command usage syntax
4. **permissions**: 
     Permissions required for the bot and the user running the command
5. **aliases**: 
     Aliases to run the same command
6. **example**: 
     JavaScript Array of any 2 usage examples
7. **run**: 
     JavaScript Asynchronous function to run the command
8. **SlashCommand**:
     This parameter has nested parameters, `options` and `run` to run the slash command.

These parameters will be accessed on different events emitted by the Discord.js Client. The next section is about events.

## Events
Melody needs to respond to the following events from the API:
* GuildCreate
* message
* ready
* voiceStateUpdate

These events are emitted from the Discord.js EventEmitter. The functions for specific events are bound to their specific js files in the `src/events/` directory. This is done in the Melody class in the `LoadEvents()` method.

1. **ready**: The bot initialises the client.Manager (erela.js Manager for playing music) and sets async function to update the status message of the bot from the given array of statuses.

2. **message**: This is the most important event to run commands. The client runs an async function on the message event (specified in the `message.js` file in the events directory). The function checks if the message is from a valid user and contains the bot's prefix. It then gets the command from the `client.commands` map, and creates an array of arguments after the command. After a few more checks for permissions, it runs the command from the `run` parameter (which is an async function as specified in the [Commands](#commands) section) of the command object with the `client`, `message`, and `args` parameters.

3. **GuildCreate**: Registers slash commands for the guild and sends a friendly greetings message in a random text channel.

4. **voiceStateUpdate**: Checks if the bot is alone in the voice channel after the update. Pauses the music if it's the case. Resumes back when a user joins the channel.

##### If you need any help in contributing you can talk to us on [Discord](https://discord.gg/QfZdQynYbg) or email us at [support@melody-bot.tech](mailto:support@melody-bot.tech)