# Commands

Everything is configured from Discord with slash commands. Configuration commands are only available to members with the **Administrator** permission; `/status`, `/updates list|available|compatibility`, `/modules`, `/campaign list|show|join|leave` and `/session show` can be used by everyone. Campaign commands marked *DM* are also open to the campaign's DM, and `/planning-poll` and `/campaign voice-channel` to members of the game master role (`/gm-role`).

| Command | Who | What |
| --- | --- | --- |
| `/status` | everyone | Is Foundry up, which version and world, users online, next restart window. |
| `/channel set type channel` | admins | Post one kind of message (`default`, `status`, `world`, `updates`, `restart`, `session`) in a channel. |
| `/channel clear type` · `/channel list` | admins | Stop posting a kind of message / show the current routing. |
| `/channel mention role` | admins | Role to ping when Foundry goes down unexpectedly. |
| `/monitor enable|disable what` | admins | Turn `status`, `world`, `updates` or `all` monitoring on or off. |
| `/monitor show` · `/monitor check` | admins | Show monitor settings / check Foundry right now. |
| `/restart-window set start duration [days] [timezone] [grace] [announce]` | admins | Expected restart, e.g. `start:04:00 duration:15 days:daily`. |
| `/restart-window show` · `/restart-window clear` | admins | Show the window and its next opening / remove it. |
| `/updates list [type]` | everyone | Installed systems and modules with versions. |
| `/updates available [type] [changes]` | everyone | Newer Foundry builds (same major version and the next major version) and the newest system/module versions compatible with the installed Foundry. Only packages with an update are shown. `changes:true` sends one message per update with the changelog of every version in between. |
| `/updates compatibility [generation]` | everyone | Would the installed systems and modules work on the next major Foundry version (or the one given)? |
| `/updates check` · `/updates settings` · `/updates reset` | admins | Scan now / choose what counts as an update / take the current versions as a fresh starting point. |
| `/modules unused` | everyone | Installed modules that are not enabled in any world. |
| `/modules usage [module]` | everyone | Active modules per world, or the worlds that use one module. |
| `/campaign create name world dm [channel] [voice-channel]` | admins | Create a campaign: one Foundry world, one DM. `world` and `campaign` options autocomplete. |
| `/campaign edit` · `/campaign delete` | admins | Change name, world, DM, channel or voice channel / remove a campaign. |
| `/campaign voice-channel campaign [channel] [clear]` | DM, game master role or admins (showing it: everyone) | Show, set or remove the default voice channel of the campaign's Discord events. |
| `/campaign add-player` · `/campaign remove-player` | DM or admins | Manage the players of a campaign. |
| `/campaign join` · `/campaign leave` · `/campaign list` · `/campaign show` | everyone | Join or leave a campaign; see campaigns, their DM, players and next session. |
| `/session set campaign when [timezone]` | DM or admins | Next session at a date and time, e.g. `when:2026-10-12 19:00` or `tomorrow 19:00`. |
| `/session event campaign link` | DM or admins | Take the next session's time from a Discord scheduled event. |
| `/session clear` · `/session show [campaign]` | DM or admins · everyone | Remove the planned session / show the next session(s). |
| `/planning-poll campaign` | DM, game master role or admins | Let the campaign vote on the date of its next session. |
| `/gm-role set role` · `/gm-role clear` · `/gm-role show` | admins | The game master role, whose members may run planning polls and set campaigns' voice channels. |
| `/test-message type` | admins | Post a test message to see where a type ends up. |

Details for every command and option: **[docs/COMMANDS.md](https://github.com/dxcufgb/FoundryVTT-discord-integration/blob/main/docs/COMMANDS.md)**.

More about them: [Messages and Channels](Messages-and-Channels), [Campaigns and Sessions](Campaigns-and-Sessions), [Package Updates and Modules](Package-Updates-and-Modules).
