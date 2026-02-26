Development on the bot is slowed due to uncertainty around the discord age verification launch (ETA March 1): https://discord.com/press-releases/discord-launches-teen-by-default-settings-globally

# Basic Setup
Refer to the README: https://github.com/Progressive-Victory/the-discord-bot

# Manual Testing

## Local

## Dev
You can sync to the dev discord and send commands to the bot on your branch.

Developers can gain access to the dev discord by asking a tech department lead.

Otherwise, the dev discord is also accessible by logging into your discord account on the dev `the-website` at https://devapi.progressivevictory.win/

You will receive an invitation shortly after signing in.

## Connecting to `the-api`
If making changes to `the-api`, commonly done with projects relating to authentication, permissions, and user data CRUD, you will want to connect to an instance of `the-api` with your changes.

`the-discord-bot` will connect with `the-api` via the environment variable
```
#./.env

API_HOST_ADDR = "<api_address>"
```

Set this to your local or the canonical dev `the-api`.

If connecting to local, follow setup instructions for `the-api` at https://github.com/Progressive-Victory/the-api

And confirm that the value matches the address printed when `the-api` starts up.

# Languages
You should know the following to work on the bot:
* [NodeJS](https://www.geeksforgeeks.org/nextjs/nextjs-tutorial/)
* [DiscordJS](https://discordjs.guide/legacy)

# Commands Overview
(Common structures and how to work make things of those structures)

# Chat Commands
(How to make a basic chat command)

# Context Menu Commands
(How to make a basic context menu command)

# Permission specific commands
(How to make commands that is only usable by a certain group)

# API interaction
(How to make commands that need information from the database)
