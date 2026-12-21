# fable-ladder: guide for Codex, Gemini and other agents

This repo is public. In the maintainer's setup, Claude Code orchestrates the work. Other engines are guests: they answer when they are asked, and they change no file unless the ask says so.

## Read first
1. `README.md`: what the ladder plugin and the conductor gate do.
2. If you work in the maintainer's work folder, read `../CLAUDE.md` and `~/.claude/docs/guests/routing.md` too.

## Walls
- Do not change the gate files (`gate/`, `hooks/`) or run `gate/lock/*`. The locked gate is the maintainer's step, with sudo, in a plain Terminal.
- Never put a private name, a home path or a client detail in a tracked file. The repo is public.

## How you work here
- Answer only. Make no change, commit or push unless the ask says so.
