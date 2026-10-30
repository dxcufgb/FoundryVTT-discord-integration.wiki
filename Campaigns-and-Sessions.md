# Campaigns and sessions

**Campaigns** bind Discord users to worlds: each campaign belongs to one Discord server, is connected to exactly one Foundry world and has exactly one **DM**; any number of server members can be its players, and a member can be in any number of campaigns. The DM (or an administrator) plans the next session with a date and time, or by pasting a link to a Discord scheduled event, whose start time is taken over.

## What the bot posts

These are **session** messages (see [Messages and Channels](Messages-and-Channels)):

- When a **campaign**'s world comes up: 🎲 *The world is ready to join*, tagging the campaign's players. When the monitor sees a world start, every campaign bound to that world (in every server) gets a message tagging its players.
- 15 minutes before a planned session when that world is *not* running: ⏰, tagging the DM. After every poll the bot looks at the campaigns' planned sessions. 15 minutes before one, if Foundry is down, on the setup screen or running another world, it tags the campaign's DM once.
- After a played session, a short **session summary** to the campaign's channel: see [Session Summaries](Session-Summaries).

## Campaign commands

| Command | Who | What |
| --- | --- | --- |
| `/campaign create name world dm [channel]` | admins | Create a campaign: one Foundry world, one DM. `world` and `campaign` options autocomplete. |
| `/campaign edit` · `/campaign delete` | admins | Change name, world, DM or channel / remove a campaign. |
| `/campaign add-player` · `/campaign remove-player` | DM or admins | Manage the players of a campaign. |
| `/campaign join` · `/campaign leave` · `/campaign list` · `/campaign show` | everyone | Join or leave a campaign; see campaigns, their DM, players and next session. |

## Planning a session

| Command | Who | What |
| --- | --- | --- |
| `/session set campaign when [timezone]` | DM or admins | Next session at a date and time, e.g. `when:2026-10-12 19:00` or `tomorrow 19:00`. |
| `/session event campaign link` | DM or admins | Take the next session's time from a Discord scheduled event. |
| `/session clear` · `/session show [campaign]` | DM or admins · everyone | Remove the planned session / show the next session(s). |

The [Admin Page](Admin-Page) also shows and sets each campaign's channel, voice channel, world, players and next session.
