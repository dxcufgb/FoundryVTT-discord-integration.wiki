# Foundry VTT Discord integration

A small Discord bot that watches a [Foundry VTT](https://foundryvtt.com) **v13** server running on the same machine and tells your Discord server what is going on: Foundry going down and coming back, restarts, worlds starting, updates, and the campaigns' sessions.

| | |
| --- | --- |
| **Foundry VTT** | v13, on the same machine |
| **Runs on** | Linux (systemd service) or Windows (Scheduled Task) |
| **Node.js** | 20 or newer |
| **Discord** | slash commands, no message content access needed |
| **Admin page** | optional, off by default, at `https://<this machine>:<ADMIN_PORT>/` |
| **Latest release** | [Releases](https://github.com/dxcufgb/FoundryVTT-discord-integration/releases/latest) |

## Start here

1. [Discord Application Setup](Discord-Application-Setup): create the Discord application and bot, and copy the Application ID and bot token.
2. Install: [on Linux](Install-on-Linux) or [on Windows](Install-on-Windows).
3. In Discord, run `/channel set type:default` in the channel where messages should go.
4. [Messages and Channels](Messages-and-Channels): what the bot posts and where.
5. [Commands](Commands): every slash command and who may use it.

## Using it

- [Campaigns and Sessions](Campaigns-and-Sessions): bind Discord users to worlds and plan sessions.
- [Session Summaries](Session-Summaries): post the summary of a played session, written by the [Session Summary module](https://github.com/dxcufgb/FoundryVTT-session-summary/wiki).
- [Package Updates and Modules](Package-Updates-and-Modules): newer versions, compatibility with the next Foundry, unused modules.

## Running it

- [Admin Page](Admin-Page): an optional web page with the bot's state and settings.
- [Automatic Updates](Automatic-Updates): opt-in daily updates, and the message after an update.
- [Configuration Reference](Configuration-Reference): every setting in `.env`.
- [How It Works](How-It-Works): what the bot checks, how often, and where it keeps its data.

## Help

[Open an issue](https://github.com/dxcufgb/FoundryVTT-discord-integration/issues).
