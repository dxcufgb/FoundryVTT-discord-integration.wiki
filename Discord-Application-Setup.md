# Discord application setup

Before installing, create a Discord application and bot at <https://discord.com/developers/applications> (the [Discord Developer Portal](https://discord.com/developers/applications)).

You need two values from it. Both installers ask for them:

- the **Application ID** (`DISCORD_CLIENT_ID`, used to register the slash commands),
- the **bot token** (`DISCORD_TOKEN`).

Also turn on **Server Members Intent** under *Bot → Privileged Gateway Intents*, so update notices reach every server Administrator. Otherwise the bot logs a warning and sends them to server owners only (see [Automatic Updates](Automatic-Updates#after-an-update)).

The bot needs no message content access: everything is done with slash commands.

Full guide: **[docs/INSTALL.md](https://github.com/dxcufgb/FoundryVTT-discord-integration/blob/main/docs/INSTALL.md)**.

To use the project icon as the bot's avatar, see [Icon / bot avatar](Admin-Page#icon--bot-avatar).

Next: install [on Linux](Install-on-Linux) or [on Windows](Install-on-Windows).
