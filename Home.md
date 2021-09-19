# Overview
This library serves as an extension of [discord.py](https://github.com/Rapptz/discord.py) implementing Application Commands with a new SlashClient class.
It is notable that this library does not change the code of discord.py in any way and can therefore be used with any new fork of discord.py which doesn't change things too much.

# Content
* [SlashClient](../SlashClient)
  * Decorators
    * @slash_command
    * @user_command
    * @message_command
  * async update
  * async register
  * async delete
  * async get_application_commands
  * async get_raw_app_commands

---
This library was developed by Fisch37 (a surprise, really). Forks are of course allowed, but in no way is permission granted to distribute this as your own work.