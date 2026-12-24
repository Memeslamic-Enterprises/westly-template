# Contributing to Westly

Thanks for helping. By taking part you agree to the [code of conduct](CODE_OF_CONDUCT.md).

> [!IMPORTANT]
> This repo is public. Never put your own memory files, `westly.env`, `gcal-sa.json`, chat logs, `CLAUDE.md` or `prompts/` from a running install into an issue or a pull request. Work in a separate clean clone, not in the folder your assistant runs in.

## Report a bug or an idea

[Open an issue](https://github.com/Memeslamic-Enterprises/westly-template/issues/new/choose). Read log lines before you paste them: they can hold your messages, addresses and host names.

## Change code

1. **Open an issue first,** so nobody builds something for nothing.
2. **Fork and branch:** `git switch -c short-topic`.
3. **Make one focused change.** Most modules carry their own offline self-check; add an `assert` to it that fails without your change.
4. **Keep it a template.** No names, places or habits of one person. Use `{{OWNER_NAME}}` and `{{ASSISTANT_NAME}}` in `templates/`, and add new settings to `westly.env.example`.
5. **Run the checks** below and open a pull request into `main`.

## Checks

They run offline. Use Linux.

```sh
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
python3 config.py --selftest
python3 setup.py --selftest
python3 brief_scheduler.py --selftest
python3 tg.py && python3 sms.py
python3 bin/westly-ping --selftest
python3 bin/westly-health --selftest
bin/westly-run --selftest
TIMEZONE=America/Los_Angeles .venv/bin/python gcal.py --selftest
.venv/bin/python mail_scan.py --selftest
.venv/bin/python pda.py --selftest
.venv/bin/python westly_bot.py --selftest
```

The `gcal.py` check expects that time zone. The app is one static page, `pda/index.html`, with no build step. `pda.py` fills in the assistant's name and settings as it serves it.

## Map of the code

| Path | What lives there |
|---|---|
| `westly_bot.py` | Chat on every channel and the outbox filer |
| `pda.py`, `pda/` | The phone app |
| `setup.py`, `config.py` | The wizard and the settings |
| `bin/` | Scheduled runs, pings, health check, docs shelf |
| `gcal.py`, `mail_scan.py`, `tg.py`, `sms.py` | Integrations |
| `templates/` | What becomes your `CLAUDE.md` and `prompts/` |
| `systemd/` | The units the wizard installs |
| `memory/` | Empty starting files. Keep example data invented |
