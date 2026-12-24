<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.svg">
  <img src=".github/assets/logo-light.svg" alt="Westly" width="400">
</picture>

### Your own assistant on your own server, built on Claude Code, with an app for your phone.

[![Runs on Linux](https://img.shields.io/badge/runs_on-Linux-17181B)](#install)
[![Python 3.11 or newer](https://img.shields.io/badge/python-3.11%2B-D9561A)](#install)
[![Built on Claude Code](https://img.shields.io/badge/built_on-Claude_Code-5A5D66)](#how-it-works)
[![MIT license](https://img.shields.io/badge/license-MIT-3A3D45)](LICENSE)

[Install](#install) · [Use](#use) · [How it works](#how-it-works) · [Safety](#safety) · [Questions](#questions) · [Contribute](CONTRIBUTING.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/app-dark.png">
  <img src=".github/assets/app-light.png" alt="Three screens of the Westly phone app: the Today view with calendar, tasks and weather, the Needs You list with answer buttons, and the chat." width="860">
</picture>

<sub>The real phone app with an invented person's data: Today, Needs You and Chat.</sub>

</div>

An assistant is only useful if it remembers things and does not buzz you all day. Westly keeps what it knows in plain Markdown files on your server, and every output goes to one of four places, only one of which is a message.

- **Memory you can read.** Profile, tasks, bills and a journal are Markdown files in one folder.
- **One chat everywhere.** The phone app, and Telegram or Discord if you want them, share one conversation.
- **Runs on a schedule.** A morning brief, an evening review, a weekly plan, a monthly finance check-in and, optionally, mail triage.
- **Decisions wait for you.** Open questions sit in Needs You, and you answer most of them with one tap.
- **Private address.** The app is served only on your [Tailscale](https://tailscale.com) network, to one login.

## Install

You need:

- Linux with systemd user services
- Python 3.11 or newer with `venv` (Debian and Ubuntu: `sudo apt install python3-venv`), and git with your name and email set
- [Tailscale](https://tailscale.com) on the server and on your phone, with HTTPS turned on for your tailnet
- The [Claude Code](https://docs.anthropic.com/en/docs/claude-code) command `claude`, with a Claude subscription or an API key

```sh
git clone https://github.com/Memeslamic-Enterprises/westly-template ~/westly
cd ~/westly
git remote remove origin    # this folder will hold your private memory
python3 setup.py
```

The wizard asks for your name, the assistant's name, your time zone, your Tailscale login, the app's address, the chat channels and, if you like, a place for the weather. Then it writes `westly.env`, creates `CLAUDE.md` and `prompts/` from `templates/`, sets up `.venv`, and offers to install and start the systemd units.

Then, once:

```sh
claude                              # type /login: chat and scheduled runs use this login
loginctl enable-linger $USER        # keep the services running while you are logged out
sudo tailscale serve --bg --https=8443 unix:$HOME/westly/.pda.sock
```

On your phone, signed in to Tailscale with the login you gave the wizard, open `https://<this machine>.<tailnet>.ts.net:8443` and choose **Add to Home Screen**. Check the whole install with `bin/westly-health --report`.

## Use

Talk to it in plain words. "Add the dentist, Tuesday at 3" goes to the calendar, if you connected one. "Remember that I am vegetarian" goes into your profile.

| In the app | What you find there |
|---|---|
| **Today** | Calendar, weather, open tasks and problems. A bedtime check asks "am I set for tomorrow?" |
| **Needs You** | Decisions only you can make, with answer buttons |
| **Feed** | Briefs, reports and alerts, with thumbs up and down |
| **Calendar** | Your Google Calendar, if connected |
| **Chat** | The conversation |

Two words are special in any chat: `new topic` starts a fresh conversation, and `opus:` before a message uses the larger model for that one turn.

| When | What runs |
|---|---|
| 07:45. With a brief calendar set, 2 hours before the first event of the day | Morning brief |
| 21:30 every day | Evening review |
| Sunday 17:00 | Weekly plan |
| 1st of the month, 09:00 | Finance check-in |
| 09:20, 12:20, 17:20, 21:20 | Mail triage, only if mail is set up |
| Every hour | Health check |

The optional parts (Google Calendar, Telegram, Discord, SMS, mail, weather, Home Assistant, other machines, MCP servers) and all settings are in [docs/configuration.md](docs/configuration.md).

## How it works

```mermaid
flowchart LR
  P["Phone app"] -- "HTTPS, your tailnet only" --> B["westly_bot.py"]
  T["Telegram / Discord"] <--> B
  B --> C["claude -p in this folder"]
  S["systemd timers"] --> C
  C <--> M["memory/*.md"]
  P -. reads .-> M
```

Chat turns share one Claude session. Each scheduled run starts fresh, reads the files, does its job and writes the files again. So the files are the assistant, and the sessions can be thrown away. [docs/how-it-works.md](docs/how-it-works.md) has the full picture and the rules for when it may ping you.

## Safety

> [!WARNING]
> The assistant runs Claude Code with `--permission-mode bypassPermissions`, so it has a full shell as your user. It is told to ask before anything destructive or outward. That is an instruction, not a sandbox.

- Run it under its own user account if that matters to you, and keep secrets it should not touch out of that account.
- Never open the app with `tailscale funnel`, a reverse proxy or a public port. It trusts a login header that only `tailscale serve` should set.
- Your memory folder is private. Do not push it anywhere.

[SECURITY.md](SECURITY.md) says what leaves your server and how to report a problem.

## Questions

<details>
<summary><b>What does it cost?</b></summary>
<br>

The code is free. It uses your Claude subscription through Claude Code. You can add an API key as a fallback for when the login expired or hit its limit, and that use is billed to the key.
</details>

<details>
<summary><b>Do I need Telegram or Discord?</b></summary>
<br>

No. The app always works. A ping, the urgent kind of message, needs Telegram or SMS. Without either it only shows in the Feed.
</details>

<details>
<summary><b>Does it run on Windows or macOS?</b></summary>
<br>

No. It relies on systemd and on Linux file locks.
</details>

<details>
<summary><b>I changed CLAUDE.md. Will setup overwrite it?</b></summary>
<br>

No. Running `python3 setup.py` again keeps your `CLAUDE.md` and `prompts/`. Only `--rerender` overwrites them.
</details>

<details>
<summary><b>Can it read my mail and answer it?</b></summary>
<br>

The mail scan opens your inbox read-only and sorts what needs you. It never sends, deletes or moves a message. The assistant itself can use the mail password and has a shell, so not answering mail is an instruction to it, not a limit.
</details>

## Contribute

Bug reports and ideas are welcome as [issues](https://github.com/Memeslamic-Enterprises/westly-template/issues/new/choose). Read [CONTRIBUTING.md](CONTRIBUTING.md) before you change code. Never paste your own memory files or `westly.env`: this repo is public.

## License

[MIT](LICENSE).
