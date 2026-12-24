# Configuration

[Back to the README](../README.md)

Every setting lives in `westly.env`, which `setup.py` writes. [`westly.env.example`](../westly.env.example) documents every key. After editing it, run:

```sh
systemctl --user restart westly-bot
```

## Settings

| Key | Default | What it does |
|---|---|---|
| `OWNER_NAME` / `ASSISTANT_NAME` | `Owner` / `Westly` | Names used by the assistant and the app. Letters, digits, spaces and hyphens, up to 32 |
| `TIMEZONE` | the server's zone | IANA zone for the brief and the app |
| `WESTLY_MODEL` | `sonnet` | Model for chat and scheduled runs |
| `CLAUDE_BIN` | `claude` in `~/.local/bin` or the system folders | Full path to the command line program, if yours is elsewhere (`command -v claude` shows it) |
| `WESTLY_API_KEY` | empty | API key used only when the subscription login expired or hit its limit |
| `PDA_LOGIN` | **required** | The only Tailscale login the app answers |
| `PUBLIC_URL` | empty | The app's address, used for the cross-site check and for `westly-doc` links |
| `TELEGRAM_TOKEN` / `TELEGRAM_CHAT_ID` | empty | Telegram chat and pings |
| `DISCORD_TOKEN` / `OWNER_ID` | empty | Discord direct messages |
| `SMS_TO` | empty | SMS fallback for pings through US carrier email gateways, sent with the `MAIL_*` account |
| `MAIL_USER` / `MAIL_PASSWORD` / `MAIL_IMAP_HOST` | empty | Read-only inbox triage. Use an app password |
| `MAIL_SMTP_HOST` / `MAIL_SMTP_PORT` | empty / `465` | Sending SMS pings |
| `MAIL_SKIP_FROM` | empty | Senders left out of the mail digest |
| `GCAL_KEY` | `gcal-sa.json` | Google service account key file |
| `GCAL_MAIN` / `GCAL_SHARED` | empty | Calendar IDs |
| `GCAL_MAIN_LABEL` / `GCAL_SHARED_LABEL` | `Me` / `Shared` | How the app names them |
| `BRIEF_TIME` / `BRIEF_LEAD_H` / `BRIEF_CALENDAR` | `07:45` / `2` / empty | When the morning brief fires |
| `WEATHER_LAT` / `WEATHER_LON` / `WEATHER_PLACE` / `WEATHER_UNITS` | empty, `imperial` | Forecast from Open-Meteo, no key needed |
| `WEATHER_NWS_ALERTS` | `0` | `1` adds US National Weather Service alerts |
| `HA_URL` / `HA_TOKEN` | empty | Home Assistant |
| `HEALTH_SSH_HOSTS` | empty | `user@host` list the health check reaches over ssh |

## Setup options

```sh
python3 setup.py               # ask everything; your current answers are the defaults
python3 setup.py --no-venv     # do not create .venv
python3 setup.py --no-systemd  # do not install the systemd units
python3 setup.py --rerender    # overwrite CLAUDE.md and prompts/ from templates/ (your edits are lost)
```

## Telegram

Create a bot with @BotFather and give its token to the wizard. Then send your bot one message, so the wizard can find your chat ID. Only that chat is answered. Use a private chat: in a group, every member could drive the assistant.

## Discord

Create a bot and give its token to the wizard. In the Discord developer portal, turn on both **Message Content Intent** and **Server Members Intent**. Invite the bot to a server you are in, so it can receive your direct messages. A wrong token or a missing intent can stop the whole service, app included. Only direct messages from `OWNER_ID` are answered. If it is empty, the bot takes the only human who shares a server with it. Your thumbs on its messages are written to the journal.

## Google Calendar

Ask the assistant to walk you through it, or follow `prompts/gcal-setup.md` yourself. It takes a Google Cloud service account and a calendar shared with it. Save the key as `gcal-sa.json` with mode 600.

## Mail

Set the `MAIL_*` keys, then run `python3 setup.py` again: the mail timer is installed only when user, password and IMAP server are set.

## Schedules

| Unit | When | What |
|---|---|---|
| `westly-briefcheck.timer` | every 15 minutes | Fires the morning brief once a day |
| `westly-evening.timer` | 21:30 daily | Evening review |
| `westly-weekly.timer` | Sunday 17:00 | Weekly plan |
| `westly-finance.timer` | 1st of the month, 09:00 | Finance check-in |
| `westly-mail.timer` | 09:20, 12:20, 17:20, 21:20 | Mail triage |
| `westly-health.timer` | hourly, at :40 | Health check |

The morning brief fires at `BRIEF_TIME`. On a day with a timed event on `BRIEF_CALENDAR` it fires `BRIEF_LEAD_H` hours before the first one. The other timers use the server's own clock, not `TIMEZONE`.

Each scheduled task is `westly-run@<task>.service` running `prompts/<task>.md`. Add a task by writing `prompts/<name>.md` and a timer with `Unit=westly-run@<name>.service`, then run `systemctl --user daemon-reload` and `systemctl --user enable --now <name>.timer`.

To change a time, run `systemctl --user edit westly-evening.timer` and add this. The empty line clears the old time, which would otherwise stay as a second one:

```ini
[Timer]
OnCalendar=
OnCalendar=*-*-* 20:00:00
```

## Updates

The install removes the `origin` remote, so name the address when you want a newer version:

```sh
git pull --no-rebase https://github.com/Memeslamic-Enterprises/westly-template main
python3 setup.py
```

If both you and the template changed the same lines, git asks you to settle them.

## Docs shelf

`bin/westly-doc add <file>` or `bin/westly-doc add --url <url> --title <title>` puts a file or link on the app's Docs page and prints its link. Files can be up to 50 MB.

## Adding an integration

1. Put the credentials in `westly.env`, never in a prompt or a memory file.
2. Teach the assistant: add a short section under **Optional integrations** in your `CLAUDE.md`. The Home Assistant section is the pattern: how to read, and act only when you ask.
3. If a scheduled run should use it, mention it in that `prompts/*.md`.
4. To have it health checked, add a probe to `probe_hands` in `bin/westly-health`.
5. MCP servers go in `.mcp.json` in this folder. Chat turns load it, scheduled runs do not pass it. That file is not ignored by git, so keep keys out of it.
