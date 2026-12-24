# How Westly works

[Back to the README](../README.md)

## The pieces

```
 phone (home-screen app)          Telegram / Discord (optional)
          │  https, tailnet only            │  bot APIs (outbound only)
          ▼                                 ▼
 tailscale serve :8443 ──unix socket──► westly_bot.py ─────────────┐
   (stamps Tailscale-User-Login)        ├─ pda.py  (the app's API)  │ one shared session,
                                        ├─ tg.py / discord.py       │ one lock
                                        └─ outbox filer (every 20s) │
                                                                     ▼
                                              claude -p  (headless Claude Code, cwd = this repo)
                                                 │ reads CLAUDE.md + memory/*.md
                                                 │ writes memory/, memory/outbox/, calendar
                                                 ▼
  systemd timers ──► bin/westly-run <task> ──► claude -p prompts/<task>.md   (fresh session each run)
  westly-health.timer ──► bin/westly-health ──► feed note on change, ping if urgent
  bin/westly-ping ──► Telegram, SMS fallback       gcal.py ──► Google Calendar (optional)
```

`CLAUDE.md` and `prompts/` do not exist in a fresh clone. `setup.py` creates them from `templates/`.

## Memory

Memory is `memory/*.md`: profile, tasks, projects, appointments, finance, bills, needs-you and a monthly journal. The assistant is told to commit the folder to its local git history after each scheduled run.

The app reads the same files the assistant writes. The Feed is `memory/outbox/sent/`, Needs You is `memory/needs-you.md` and Tasks is `memory/tasks.md`, plus the calendar and the weather.

## The four tiers

Every output is meant to pick exactly one, so your phone only buzzes when it should. The tiers are rules in `CLAUDE.md` that the assistant follows. The code enforces the throttle on pings and keeps the feed free of repeated alerts.

| Tier | What qualifies | How |
|---|---|---|
| **Ping** | Needs you within about 48 hours, or something breaks without you | `bin/westly-ping "one line"`: Telegram, with SMS as fallback. The same text is muted for 4 hours, at most 6 an hour |
| **Calendar** | Anything with a date or time | `gcal.py add`: your calendar app does the reminding |
| **Needs You** | A decision that can wait longer than 48 hours | An entry in `memory/needs-you.md`, answered in the app |
| **Feed** | Everything else: briefs, digests, reports | A file in `memory/outbox/`, filed within about 20 seconds. It never pings |

## The health check

`bin/westly-health` runs every hour. It looks at the bot, the timers, failed units, repeated alerts, a journal that went quiet, an expired Claude login and the machines you listed. It writes a feed note only when something changes, and pings only for the bot being down, scheduled runs being dead, the login expired or a unit failing 3 times in 24 hours.
