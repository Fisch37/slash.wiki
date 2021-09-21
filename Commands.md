Command type objects are objects that inherit the BaseCommand class. This extension implements 3 kinds of Command objects, namely:
+ SlashCommand
+ UserCommand
+ MessageCommand
These correspond to the identically named Discord Commands (more in [What are Application Commands?](./#Introduction_to_Commands)).

# BaseCommand
Base class for all types of Application Commands.
+ id : int
+ name : str
+ description : str
+ options : CommandOptions
+ guild_id : int
+ default_permission : int
---
+ [async register](#async-register)
+ [async update](#async-update)
+ [async delete](#async-delete)
+ [is_identified](#is_identified)
+ [postify](#postify)

## async register
(application_id : int, token : str) -> self (The Command object)
Registers the command to the API.
+ application_id: The ID of the Application which registers the command
+ token: The bot token

## async update
(application_id : int, token : str) -> self (The Command object)
PATCHes changes done to the object to the API
+ application_id: The ID of the Application which registers the command
+ token: The bot token

## async delete
(application_id : int, token : str)
Deletes the command from the API
+ application_id: The ID of the Application which registers the command
+ token: The bot token

## is_identified
() -> bool
Checks whether the command has interacted with the API from where it would get its id property.
In reality, this just looks for the id and sends back a boolean indicating whether it has been received.

## postify
() -> dict
Turns the command into a JSON-serializable format.


# SlashCommand
(BaseCommand)
This class inherits all of the properties of the BaseCommand, but is for specific use with Slash Commands.

# UserCommand
(BaseCommand)
This class inherits all of the properties of the BaseCommand, but is for specific use with User Commands.

# MessageCommand
(BaseCommand)
This class inherits all of the properties of the BaseCommand, but is for specific use with Message Commands.

_Yes, I did just copy-paste that_