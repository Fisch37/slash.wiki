# Overview
The SlashClient provides support for Application Commands of all types.

# Documentation
A [SlashClient](#Constructor) instance has the following properties:
  * autocommit
  * message_commands (set[MessageCommand])
  * slash_commands   (set[SlashCommand  ])
  * user_commands    (set[UserCommand   ])
---
  * [async delete](#async-delete)
  * [async get_application_commands](#async-get_application_commands)
  * [async get_raw_app_commands](#async-get_raw_app_commands)
  * [@message_command](#message_command)
  * [async update](#async-update)
  * [@user_command](#user_command)
  * [async register](#async-register)
  * [@slash_command](#slash_command)

## Constructor
(autocommit : bool = True,**options)
* autocommit: transfer to autocommit property
* **options: transfer to discord.Client

## async delete
(command : Command)

Simpler version of [`BaseCommand.delete`](../Commands#async-delete). Requires the Command to be identified (more on Commands page)
* command: The command to delete

## async get_application_commands
(guild : discord.Guild|int) -> tuple[set[SlashCommand], set[UserCommand], set[MessageCommand]]

Retrieve Application Commands from the API and return them in 3 sets (1. slash commands, 2. user commands, 3. message commands
* guild: either a discord.Guild object or a guild_id. Will modify the command to only show the commands specific to that guild.

## async get_raw_app_commands
(guild_id : int) -> list[dict]

**Should not be used. Use `SlashClient.get_application_commands` instead.**
Does an API call to retrieve all Application Commands (of a guild if given) and returns the raw json data.
* guild_id: id of the guild to retrieve commands for. Global commands are retrieved if not set.

## @message_command
(name : str, guild : Optional[discord.Guild], availableByDefault : bool = True)

Decorator to mark the function below to be a message command. This will register it as a valid command and on login (if `autocommit` is set), the command will be registered to the Discord API. 
* name: The name of the command
* guild: Either a discord.Guild object or an integer. May stay unset to register as a global command
* availableByDefault: Whether the command should be usable without any permission overrides

## async update
Pushes all the changes to the commands to the Discord API and registers new ones if neccessary.
This will be called with the `on_ready` event if `autocommit` is set to True

## @user_command
(name : str, guild : Optional[discord.Guild], availableByDefault : bool = True)

A decorator which registers the function provided below as a user command. 
The function will get passed a discord.User or discord.Member object representing the "target" of the command.
* name: The name of the command
* guild: A discord.Guild object or an integer specifying the guild this command should only apply to. May be unset to register a global command.
* availableByDefault: Specifies whether or not the command is available without any permission overrides

## async register
(command : Command) -> Command

Simplified version of [`BaseCommand.register`](../Commands#async-register). Registers the given command to the Discord API so that it can be used by the end user.
* command: The command to be registered.

## @slash_command
(name : str, description : str, descriptions : Optional[Iterable[str]], options : Optional[CommandOptions], guild : Optional[discord.Guild])

Decorator which sets up the function below to be a slash command.
The function will get passed the neccessary arguments either specified via `options` or the [advanced slash command system](./Advanced-Slash-Command-System)
* name: The name of the command
* description: The description of the command
* descriptions: Descriptions of the command arguments. Only neccessary with [advanced slash command system](./Advanced-Slash-Command-System)
* options: The options for the command. If set, this will deactivate the [advanced slash command system](./Advanced-Slash-Command-System)
* guild: Either a discord.Guild object or an integer representing the guild the command is for. This may also be left unused which means the command will be global.