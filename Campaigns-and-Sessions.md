# Campaigns and sessions

**Campaigns** bind Discord users to worlds: each campaign belongs to one Discord server, is connected to exactly one Foundry world and has exactly one **DM**; any number of server members can be its players, and a member can be in any number of campaigns. The DM (or an administrator) plans the next session with a date and time, or by pasting a link to a Discord scheduled event, whose start time is taken over.

## What the bot posts

These are **session** messages (see [Messages and Channels](Messages-and-Channels)):

- When a **campaign**'s world is up for a session: 🎲 *The world is ready to join*, tagging the campaign's players, with the planned session time. It is sent only when the campaign has a planned session:
  - when the monitor sees the world start within 30 minutes of the session or while it is under way (up to four hours after its start), every campaign bound to that world (in every server) gets it;
  - when the world was opened earlier and is still running 30 minutes before the session, it goes out at that point.

  It is sent once per session. Opening a world at any other time (preparation, testing) pings nobody; the plain 🌍 *World started* message is unchanged. The message on a world start follows the `world` monitor (`/monitor disable what:world` turns it off).
- 15 minutes before a planned session when that world is *not* running: ⏰ *Session in 15 minutes, but the world is not up*, tagging the DM. After every poll the bot looks at the campaigns' planned sessions. 15 minutes before one, if Foundry is down, on the setup screen or running another world, it tags the campaign's DM once.
- After a played session, a short **session summary** to the campaign's channel: see [Session Summaries](Session-Summaries).

## Campaign commands

| Command | Who | What |
| --- | --- | --- |
| `/campaign create name world dm [channel] [voice-channel]` | admins | Create a campaign: one Foundry world, one DM. `world` and `campaign` options autocomplete. |
| `/campaign edit` · `/campaign delete` | admins | Change name, world, DM, channel or voice channel / remove a campaign. |
| `/campaign voice-channel campaign [channel] [clear]` | DM, game master role or admins (showing it: everyone) | Show, set or remove the default voice channel of the campaign's Discord events. |
| `/campaign add-player` · `/campaign remove-player` | DM or admins | Manage the players of a campaign. |
| `/campaign join` · `/campaign leave` · `/campaign list` · `/campaign show` | everyone | Join or leave a campaign; see campaigns, their DM, players and next session. |

## Planning a session

| Command | Who | What |
| --- | --- | --- |
| `/session set campaign when [timezone]` | DM or admins | Next session at a date and time, e.g. `when:2026-10-12 19:00` or `tomorrow 19:00`. |
| `/session event campaign link` | DM or admins | Take the next session's time from a Discord scheduled event. |
| `/session clear` · `/session show [campaign]` | DM or admins · everyone | Remove the planned session / show the next session(s). |
| `/planning-poll campaign` | DM, game master role or admins | Let the campaign vote on the date of its next session. |

`/session set` (and a decided planning poll) also creates a Discord scheduled event (*‹campaign› session*, three hours) in the campaign's default voice channel; without one, the person planning picks a voice channel or **Skip** for an external event at the Foundry world. It also writes the date to the `nextSession` field of the world's `world.json` (needs `FOUNDRY_DATA_PATH`), so it shows on Foundry's setup screen.

## Planning polls

`/planning-poll campaign` (the campaign's DM, members of the game master role set with `/gm-role`, or admins) picks up to 20 candidate dates and posts a poll tagging the DM and the players, who vote with one button per date (**Toggle all dates** votes for all). **Decide date** picks one of the dates with the most votes and a start time, then creates the Discord event and sets the campaign's next session as `/session set` does; **Delete poll** removes it. **Edit dates** (the campaign's DM, game master role members and admins) adds dates to or removes dates from the open poll: a private menu shows the poll's dates already selected next to the upcoming days, with 1 to 20 dates kept. Votes for removed dates are dropped, and the poll message is updated without tagging anyone again. Open polls survive a bot restart.

The [Admin Page](Admin-Page) also shows and sets each campaign's channel, voice channel, world, players and next session.
