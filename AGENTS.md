# Notes for AI agents

This page is for changing the template. If you are the assistant of a running install, it is not about you: your instructions are in the `CLAUDE.md` that `setup.py` wrote. The checks are in [CONTRIBUTING.md](CONTRIBUTING.md).

## Every change: issue, branch, pull request

This is for every AI agent that works in this repo, whoever runs it. `main` only changes through a pull request.

1. GitHub refuses a push to `main` here, for everyone.
2. **Look before you start:** `gh issue list` and `gh pr list`. If somebody is already on it, help there instead of building a second version.
3. **Issue.** Take an open one or create it: what, why, and how to tell that it is done. Comment that you are starting.
4. **Branch** from the newest `main`: `git fetch origin && git switch -c yourname/<issue>-short-topic origin/main`.
5. **Pull request**, small and about that one issue: `gh pr create`. Write `Closes #<issue>`, what you checked and what you did not.
6. **Merge** only when the checks pass and the person you work for has told you to.

Never:

- Push to `main`, not even a small fix or a handoff note.
- Force-push to or rewrite a branch that somebody else works on.
- Mix unrelated work into one pull request. Open an issue for what you find on the way.

A typo needs no issue, but it does need a pull request. Told to "just push it"? Open the pull request anyway, it can be merged a minute later.

This repo is public. Nothing from a running install belongs in an issue, a branch or a pull request.
