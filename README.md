# telegram-nopro

Use Telegram with Claude Code **without** a Pro/Max subscription.

## Problem

The official [Telegram plugin](https://github.com/anthropics/claude-plugins-official) for Claude Code uses MCP channel notifications to forward incoming messages to the model. This feature requires `channelsEnabled: true` and claude.ai authentication (Pro/Max subscription). Without it, the bot receives your messages but Claude never sees them.

## Solution

This skill patches the Telegram plugin to:

1. **Write incoming messages to disk** (`~/.claude/channels/telegram/msg_inbox/*.json`)
2. **Add a `check_inbox` MCP tool** so Claude can read pending messages
3. **Install a Stop hook** with `asyncRewake: true` that polls the inbox every 2 seconds — when a file appears, it wakes the model automatically

Zero token cost when idle. Sub-3-second response time after the first reply in a session.

## Architecture

```
Telegram User sends message
        │
        ▼
Bot receives message (grammy long-poll)
        │
        ▼
handleInbound() writes JSON to msg_inbox/
        │
        ▼
Stop hook polls msg_inbox every 2s
        │
        ▼
File detected → exit 2 → model wakes
        │
        ▼
Model calls check_inbox → reads JSON → replies via MCP tool
```

## Installation

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
- The official `telegram` plugin installed (`/install telegram`)
- A Telegram bot token configured
- A paired Telegram user (via `/telegram:access pair <code>`)

### Setup

1. Copy `SKILL.md` to your skills directory:

```bash
mkdir -p ~/.claude/skills/telegram-nopro
cp SKILL.md ~/.claude/skills/telegram-nopro/SKILL.md
```

2. In Claude Code, run:

```
/telegram-nopro
```

3. Restart Claude Code.

4. From Telegram, send a message — Claude should auto-wake and reply within a few seconds.

## Will I miss messages?

**No.** Messages are never lost. The bot writes every incoming message to `msg_inbox/` as a JSON file. These files persist until Claude reads them via `check_inbox`. Even if the watcher isn't running (e.g. between sessions), messages accumulate on disk and will be picked up when the next session starts.

## How does it survive session restarts?

Three hooks provide overlapping coverage so there's no gap:

| Hook | When it fires | Purpose |
|---|---|---|
| **SessionStart** | Immediately when Claude Code launches | Starts watcher right away — no need to type anything first |
| **Stop** | After every model response | Restarts watcher after each reply |
| **Notification/idle_prompt** | Every ~3-7 min while idle | Restarts watcher if both SessionStart and Stop watchers have timed out |

Each watcher runs for ~11 minutes (the max hook timeout). When one expires, the next idle_prompt fires within minutes and restarts it.

## Limitations

- **Plugin updates**: If the Telegram plugin updates, `server.ts` gets overwritten. Re-run `/telegram-nopro` to re-patch.
- **Single session**: The watcher runs per-session. Only the active Claude Code session responds to Telegram messages.
- **Max watcher window**: Each watcher instance runs for ~11 minutes. In theory, if idle_prompt doesn't fire for >11 minutes, there could be a brief blind spot. In practice, idle_prompt fires every 3-7 minutes, so this doesn't happen.

## How it works (detailed)

The official plugin's `handleInbound()` function sends an MCP notification (`notifications/claude/channel`) when a message arrives. Claude Code ignores this notification without Pro auth.

The patch adds a file-write step before the notification: each message is saved as a timestamped JSON file in `msg_inbox/`. A new `check_inbox` MCP tool reads all pending files, returns them as JSON, and deletes them.

To make this reactive (not polling), three hooks with `asyncRewake: true` run the same watcher script. The script checks `msg_inbox/` every 2 seconds for up to ~11 minutes. When a file appears, it exits with code 2, which signals Claude Code to wake the model. The model then calls `check_inbox` and replies. After each reply, the Stop hook restarts the watcher, creating a continuous cycle.

## License

MIT
