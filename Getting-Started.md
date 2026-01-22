# Contents
1. [Installation](https://github.com/Progressive-Victory/the-discord-bot/wiki/Getting-Started/#installation)
2. [Running the Bot](https://github.com/Progressive-Victory/the-discord-bot/wiki/Getting-Started/#running-the-bot)
3. [Building the Documentation](https://github.com/Progressive-Victory/the-discord-bot/wiki/Getting-Started/#building-the-documentation)

# Installation

To get started we recommend you install the following software:

- [git](https://git-scm.com/downloads)
- [Visual Studio Code](https://code.visualstudio.com/Download)
- [Node.js](https://nodejs.org/en/download) v20.12.2 or later

Follow the installation instructions for Node.js. Then, run the following:

```sh
npm install -g pnpm@latest-10
```

Finally, copy `./.env.sample` to a file `./.env` then edit the following values to be accurate:

```txt
# Required for minimum function
# Discord Bot Token from Dev portal
DISCORD_TOKEN = "<bot_token>"

# Express server port
PORT = "<port>"

# host address (including port) for the api
API_HOST_ADDR = "<api_address>"

# guild id of the target server
PV_GUILD_ID = "<guild_id>"
```

You can ask the current tech director to provide these values.

# Running the Bot

The following actions must be completed to run the bot:

First, install all dependencies:

```sh
pnpm install
```

Build and run the bot:

```sh
pnpm dev
```

Sync commands with discord (only do if necessary so we don't get rate limited):
```sh
pnpm dev-deploy
```

If the bot fails to run, check that all values are correct in the `./.env` file. Otherwise, if everything succeeds, you should be able to send commands to the bot via the Dev Discord server.

# Building the Documentation

To build the documentation, first run

```sh
pnpm doc
```

Then, open `./docs/index.html` in a browser.