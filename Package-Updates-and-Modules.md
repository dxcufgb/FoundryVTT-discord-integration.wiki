# Package updates and modules

## Update announcements

The **updates** message is posted when Foundry itself, an installed **system** or an installed **module** changes version (also newly installed and removed packages, if wanted). **Every update is announced exactly once**, even across bot restarts. The first scan only records what is installed; nothing is announced until something changes. Update tracking needs `FOUNDRY_DATA_PATH` (see the [Configuration Reference](Configuration-Reference)).

| Command | Who | What |
| --- | --- | --- |
| `/updates list [type]` | everyone | Installed systems and modules with versions. |
| `/updates check` · `/updates settings` · `/updates reset` | admins | Scan now / choose what counts as an update / take the current versions as a fresh starting point. |

## Looking outward and inward

On request (slash commands, nothing is posted automatically) the bot also looks **outward and inward**:

- `/updates available` asks foundryvtt.com which newer versions exist and shows only those that fit the **installed Foundry major version** (v13 today): current version → latest compatible version, per system and module. Packages that have nothing new for your Foundry are left out. For Foundry itself it shows both a newer build of the installed major version *and* a newer major version when one is out.
- `/updates compatibility` answers "could I upgrade to the next major Foundry?" by checking every installed system and module against that version: ready, needs an update first, untested, not ready, unknown.
- `/modules unused` lists the installed modules that **no world on the server has enabled**, read straight from each world's settings database; `/modules usage` shows the active-module count per world or where one module is used.

| Command | Who | What |
| --- | --- | --- |
| `/updates available [type] [changes]` | everyone | Newer Foundry builds (same major version and the next major version) and the newest system/module versions compatible with the installed Foundry. Only packages with an update are shown. `changes:true` sends one message per update with the changelog of every version in between. |
| `/updates compatibility [generation]` | everyone | Would the installed systems and modules work on the next major Foundry version (or the one given)? |
| `/modules unused` | everyone | Installed modules that are not enabled in any world. |
| `/modules usage [module]` | everyone | Active modules per world, or the worlds that use one module. |

Answers from foundryvtt.com are cached for 30 minutes. The compatibility verdicts are only as good as what package authors declare in their manifests. `FOUNDRY_WEBSITE_URL` (default `https://foundryvtt.com`) is where `/updates available` and `/updates compatibility` look up packages and releases. See [How It Works](How-It-Works) for where each answer comes from.
