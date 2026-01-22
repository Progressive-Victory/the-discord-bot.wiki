PVBot primarily is built to give users access to commands as well as context menus.

# Commands

Commands help users interact with the server and manage its members. The following are the existing commands

## state

State lead tools. This command has two subcommands:

- ping - Allows our state leads to ping members' state roles
- members - Gets a list of all members with a specified role

## feedback

Directs members to the [GitHub issues](https://github.com/Progressive-Victory/the-discord-bot/issues) page to submit feedback and report bugs.

## warn

Moderation tools. This command has four subcommands:

- create - Add a warning to a user
- update - Update an existing warning
- remove - Remove an existing warning
- view - Gets a filterable list of all warnings

## settings

Admin tools for managing the server structure. This command has four subcommands:

- warn channels - Configure which channels are used to manage warnings
- report channels - Configure which channels are used to manage reports
- welcome channel - Configure which channel to send join logs to
- logging channels - Configure which channels logs are sent to

## timeout

Moderation tool to timeout a user for a specified duration.

## state-admin

Admin tools for managing the server structure for states. This command has two subcommands:

- team set - Set a state's team channel and role
- set - Set a state's channel and role

## mute

Moderation tool to mute a user for a specified duration.

# Context Menus

Context menus provide actions that can be taken on users and messages.

- Report User: Report a user to the mods
- Report Message: Report a message to the mods
