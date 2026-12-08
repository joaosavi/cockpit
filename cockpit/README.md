# cockpit

Installs every Cockpit mod at once. Each mod is a dependency of this bundle, so one install brings them all.

## Install

```sh
claude plugin marketplace add joaosavi/cockpit
claude plugin install cockpit@cockpit
```

## The mods

- `usage-limit`: per window, one subagent at a time (5-hour 90%, 7-day 97%), a work-in-progress commit (97%, 98%), a pause (98%, 99%), each switchable, and an automatic resume when the window resets. `/limit`.
- `secret-guard`: hides every secret value in tool output as `<hidden:NAME>`, and writes the real value back into `.env` files.
- `panel`: a local web page with a card for every session on this machine, with what it needs from you and what it is doing. `/panel` gives the address.
- `recall`: the memory pages that match each request, searched in an ai-memory server.
- `todo`: shows the open tasks of the native task list at session start and on each prompt from you, reminds the agent that a new request becomes a task first, and archives completed tasks. Newer models need `CLAUDE_CODE_ENABLE_TODO_TOOLS=1`.
- `spinner-status`: replaces the tip under the spinner with one Haiku line: where the session stands, or a tip about these mods. Needs `"spinnerTipsEnabled": false` in settings.

Each mod has its own README with its options, what it records, what it costs, and what changes on macOS, Windows and Linux.

## Turn one mod off

To turn one mod off, set its **Enabled** option to off in `/config`, or `"enabled": false` under its `pluginConfigs` entry, and start a new session or run `/reload-plugins`. The guards also have one switch per step, such as each threshold of `usage-limit`; each mod's README lists them. To remove a mod's hooks entirely, disable the bundle first and then the mod, because Claude Code refuses to disable a plugin that an enabled plugin requires: `claude plugin disable cockpit@cockpit && claude plugin disable spinner-status@cockpit`.

## Where the mods write

Every mod writes its diary under `~/.local/state/mods/<mod>/`, where `~` is `HOME`, or `USERPROFILE` on Windows when `HOME` is unset. Each diary line has `at`, `session` and `event`, and each session ends with one `session-summary` line with the calls it saw, its actions and the time its hooks took.
