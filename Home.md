# Overview
This library serves as an extension of [discord.py](https://github.com/Rapptz/discord.py) implementing Application Commands with a new SlashClient class.
It is notable that this library does not change the code of discord.py in any way and can therefore be used with any new fork of discord.py which doesn't change things too much.

# Content
* [SlashClient](SlashClient)
  * Decorators
    * @slash_command
    * @user_command
    * @message_command
  * async update
  * async register
  * async delete
  * async get_application_commands
  * async get_raw_app_commands

# Introduction to Commands
Application Commands are the new way Discord intents users to communicate with your bot.
These come with a whole new GUI which is why I wanted to show how these commands work.
Your bot will only be able to respond to a command **once**. After that discord.py provides an `Interaction.followup` Webhook.

**NOTE**: All Application Commands have to be answered withing **3 seconds**. If your application takes longer than that, you will have to defer the interaction to verify that it was received.
## Slash Commands
Slash Commands are a bit like `/shrug` which has existed for a while now. 
You can enter a Slash Command starting with `/` and follow up with the name.

> Names can't have upper-case letters, special characters (except these `_- `), and must be a maximum of 32 characters long.
> Your command also needs a description which can be a maximum of 100 characters long.

Here a little demonstration of the Slash Command UI:

![Oops, there should be an image of a normal Slash Command here...](https://i.imgur.com/FWQqNJF.png) ![Oops, there should be an image of a Slash Command call with arguments here](https://i.imgur.com/lbqImnI.png) ![And this isn't a call with all arguments set](https://i.imgur.com/mcHHeZP.png)

As can be seen in the 2nd picture, it is possible to provide a list from which the user can choose one option. Other calls are prohibited by the API.

## User Commands
These are very different from Slash Commands. They can only be used on Desktop at the moment and can be called via a UI:

![Well, right click on a user and go to the Apps Section](https://i.imgur.com/r4X36cz.png)

As can be seen, User Commands are called with a selected user. When using the [SlashClient.user_command](SlashClient#user_command) your function will get passed a `discord.User` object additionally to the `discord.Interaction` object.
Very importantly the following rules apply:
+ The name of your User Command may include special characters and upper-case letters.
+ Your command **cannot** have a description.
+ Your command **cannot** have any options.

## Message Commands
These are the same as [User Commands](#user-commands), but selected through a message instead.
Therefore, the [decorator](SlashClient#message_command) will pass a `discord.Message` object as well.

---
This library was developed by Fisch37 (a surprise, really). Forks are of course allowed, but in no way is permission granted to distribute this as your own work.