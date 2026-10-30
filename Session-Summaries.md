# Session summaries

After a played session, the bot can post a short **session summary** to the campaign's channel.

When a world goes back to the setup screen, the bot posts that world's **session summary** to the channel of every campaign bound to the world (in every server). The summaries are written by the Foundry module **dxcufgbs-session-summary** ([FoundryVTT-session-summary](https://github.com/dxcufgb/FoundryVTT-session-summary)) when the GM ends a session: kills, dice, scenes, achievements, as ready-to-post Discord text. The module's wiki shows [the files it writes](https://github.com/dxcufgb/FoundryVTT-session-summary/wiki/The-Files) and [an example post](https://github.com/dxcufgb/FoundryVTT-session-summary/wiki/The-Discord-Text).

- **Needs the module.** The bot reads what the module exported into Foundry's Data folder (`Data/session-summaries/`, or `SESSION_SUMMARY_DIR`); it never writes there. Without the module, without `FOUNDRY_DATA_PATH`, or with broken files, nothing is posted and **the bot works exactly as before**.
- **What is posted:** every summary of the stopped world that ended within the last 24 hours, is not a mid-session "Export now", and was not posted to that channel before; oldest first. Each summary is posted once per channel; a failed post is tried again the next time the world stops.
- **Where:** only to a campaign's own channel (`/campaign create … channel:` or `/campaign edit`). A world without a campaign, or a campaign without a channel, gets nothing: there is no fallback to the server's default or session channel.
- It also works with world announcements turned off in `/monitor`, and when the GM goes back to setup and straight into another world between two checks.

On the [administration page](Admin-Page) it can be turned off, the 24 hours changed, recent summaries checked and a world's summaries posted by hand.

`SESSION_SUMMARY_DIR` is where the dxcufgbs-session-summary module writes its summaries, if not `session-summaries` in Foundry's Data folder. Absolute, or relative to the Data folder. `npm run check-config` tells whether the session summary folder exists. See the [Configuration Reference](Configuration-Reference).
