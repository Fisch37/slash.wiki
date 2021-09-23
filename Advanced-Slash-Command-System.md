Working with the @SlashClient.slash_command decorator's option parameter is difficult.
That is why there is the Advanced Slash Command System.
The basic point is that you can give your decorated function arguments which are then detected and interpreted for the Discord API.
For the different option types you must supply a type hint. The table for that is as follows:
```
INTEGER     | int
STRING      | str
BOOLEAN     | bool
USER        | discord.User / discord.Member
CHANNEL     | slash.types.PartialTextChannel / slash.types.PartialVoiceChannel / slash.types.PartialCategoryChannel / slash.types.PartialThread
ROLE        | discord.Role
MENTIONABLE | Mentionable*
```
*Mentionable object includes the USER type as well as the ROLE type.

You may also use a `slash.Choices` object as a type hint to use the choices system described in [Introduction to Application Commands](./#introduction-to-commands). To do this, create a new Choices object. This will ask for a dictionary of keys and values describing the title of the choice and what the command will actually send. There also is a optional parameter to override if your option should be required. The type of the options will be automatically detected (make sure to have all your options have the same type otherwise your command will raise a `TypeError`.

**NOTE:** Do **not** use the standard type hint form (`Union[]`). This will not work due to limits in how types are defined.
