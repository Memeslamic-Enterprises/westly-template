# Security

Westly gives an AI model a shell on your server and reads mail and calendars. So please tell us privately when you find a problem, before you tell others.

## Report a problem

Use **Report a vulnerability** on the repo's Security tab. If that button is not there, open an issue that only asks for a private way to reach us, with no details. Never send a real key, token or memory file.

## Supported versions

Only the newest state of `main` gets fixes.

## What keeps it closed

- The app listens on a Unix socket with mode 0600, not on a network port. `tailscale serve` publishes it to your tailnet only.
- Every request must carry your login in the `Tailscale-User-Login` header. A change request must also come from the app's own address.
- Telegram answers one chat ID and Discord one user ID. If the chat is a group, every member of it can drive the assistant.
- `westly.env` is written with mode 0600 and, like `gcal-sa.json`, is ignored by git.

## What does not

- The assistant runs with `--permission-mode bypassPermissions`: a full shell as its user. Its rules about asking first are instructions, not a sandbox.
- Mail, web pages and calendar invites are treated as data by the prompts, but prompt injection is still possible. Keep payments and mail sending out, or behind a yes in chat.
- Anyone who can reach the socket with a forged header can drive the assistant. Never use `tailscale funnel`, a reverse proxy or a public port.

## What leaves your server

- **Anthropic** receives what Claude reads while it works: your messages, memory files and whatever it opens. Your account's terms apply.
- **Telegram, Discord, Google Calendar, your mail provider and carrier gateways** receive what you use them for, only if you set them up.
- **Web search and web pages:** the assistant searches and opens pages on its own. The weekly run, for example, may look for places near the location in your profile. With a full shell it can reach any address.
- **Open-Meteo**, and the US National Weather Service if you turn alerts on, receive your weather coordinates.
