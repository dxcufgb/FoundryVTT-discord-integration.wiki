# Install on Windows

You need the Application ID and bot token from [Discord Application Setup](Discord-Application-Setup) first. Full guide: **[docs/INSTALL.md](https://github.com/dxcufgb/FoundryVTT-discord-integration/blob/main/docs/INSTALL.md)**.

## Install

Download `foundryvtt-discord-integration-setup.exe` (the same file as `foundryvtt-discord-integration-<version>-setup.exe`) from the [latest release](https://github.com/dxcufgb/FoundryVTT-discord-integration/releases/latest) and run it. The wizard installs Node.js if needed, asks the same questions as the [Linux installer](Install-on-Linux) and registers a Scheduled Task that runs the bot at boot.

Silent installs take the answers as `/DiscordToken=… /ClientId=…` parameters.

The Windows installer keeps `.env` under `%ProgramData%\FoundryVTT Discord integration`. See the [Configuration Reference](Configuration-Reference).

To turn automatic updates on or off later, use `deploy\windows\auto-update.ps1 -Enable` / `-Disable`; see [Automatic Updates](Automatic-Updates).

## After installing

In Discord, run `/channel set type:default` in the channel where messages should go, and fine-tune with the [commands](Commands). See [Messages and Channels](Messages-and-Channels).

If the [Admin Page](Admin-Page) should be reachable from other machines, allow its port in the Windows firewall.
