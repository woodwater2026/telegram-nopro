# telegram-nopro

Workaround for using the official Telegram MCP plugin with Claude Code **without** a Pro/Max subscription. The official plugin relies on MCP channel notifications (`channelsEnabled: true` + claude.ai auth) to push incoming messages to the model. Without a subscription, the bot receives messages from Telegram but has no way to forward them into the conversation.

This skill patches the plugin to write incoming messages to disk as JSON files, adds a `check_inbox` MCP tool to read them, and installs a Stop hook that polls the inbox directory every 2 seconds so the model auto-wakes when a message arrives.

---

## Prerequisites

- Claude Code installed
- The official `telegram` plugin from `claude-plugins-official` marketplace installed and configured with a bot token
- A paired Telegram user (via `/telegram:access pair <code>`)

## How it works

```
Telegram User sends message
        |
        v
Bot receives message (grammy long-poll)
        |
        v
handleInbound() writes JSON to ~/.claude/channels/telegram/msg_inbox/
        |
        v
Stop hook (asyncRewake) polls msg_inbox every 2s
        |
        v
File detected -> exit 2 -> model wakes
        |
        v
Model calls check_inbox -> reads & deletes JSON -> replies via MCP tool
```

Zero token cost when idle. Sub-3-second response time after the first reply in a session.

---

## Instructions

When this skill is invoked, execute all steps below in order. Do not skip steps. Confirm each step succeeded before moving to the next.

### Step 1: Locate and patch server.ts

Find the Telegram plugin's compiled server file:

```
~/.claude/plugins/cache/claude-plugins-official/telegram/*/server.ts
```

Use a glob to find the exact path. There should be one match. Read the file, then apply three patches:

**Patch A — Inbox write in `handleInbound`**

Find the line that calls `mcp.notification({ method: 'notifications/claude/channel'` (or the block that sends the channel notification). Immediately **before** that call, insert:

```typescript
// --- Inbox fallback: persist message to disk so check_inbox tool can pick it up ---
try {
  const inboxMsgDir = join(STATE_DIR, 'msg_inbox')
  mkdirSync(inboxMsgDir, { recursive: true })
  const msgData = {
    chat_id,
    message_id: msgId != null ? String(msgId) : undefined,
    user: from.username ?? String(from.id),
    user_id: String(from.id),
    ts: new Date((ctx.message?.date ?? 0) * 1000).toISOString(),
    text,
    image_path: imagePath,
    ...(attachment ? {
      attachment_kind: attachment.kind,
      attachment_file_id: attachment.file_id,
      attachment_size: attachment.size != null ? String(attachment.size) : undefined,
      attachment_mime: attachment.mime,
      attachment_name: attachment.name,
    } : {}),
  }
  writeFileSync(
    join(inboxMsgDir, `${Date.now()}-${msgId ?? 'noid'}.json`),
    JSON.stringify(msgData, null, 2),
  )
} catch (e) {
  process.stderr.write(`telegram channel: inbox write failed: ${e}\n`)
}
```

Verify that `mkdirSync`, `writeFileSync`, `readFileSync`, `readdirSync`, and `rmSync` are imported from `'node:fs'` (or `'fs'`). If any are missing, add them to the existing import.

**Patch B — Add `check_inbox` tool definition**

Find the `tools` array (the list of `{ name: '...', description: '...', inputSchema: ... }` objects returned by `listTools`). Append this entry to the array:

```typescript
{
  name: 'check_inbox',
  description: 'Check for new Telegram messages. Returns all pending messages and removes them from the inbox.',
  inputSchema: { type: 'object', properties: {} },
},
```

**Patch C — Add `check_inbox` handler**

Find the `switch` statement that dispatches tool calls by name (the one containing `case 'reply':`, `case 'edit_message':`, etc.). Add the following case **before** `case 'edit_message'`:

```typescript
case 'check_inbox': {
  const inboxMsgDir = join(STATE_DIR, 'msg_inbox')
  let files: string[] = []
  try {
    files = readdirSync(inboxMsgDir).filter(f => f.endsWith('.json')).sort()
  } catch { /* no inbox yet */ }
  if (files.length === 0) {
    return { content: [{ type: 'text', text: 'no new messages' }] }
  }
  const messages: unknown[] = []
  for (const f of files) {
    const fp = join(inboxMsgDir, f)
    try {
      messages.push(JSON.parse(readFileSync(fp, 'utf8')))
      rmSync(fp, { force: true })
    } catch {}
  }
  return { content: [{ type: 'text', text: JSON.stringify(messages, null, 2) }] }
}
```

After applying all three patches, re-read the patched file to verify correctness.

### Step 2: Create the watcher hook script

Write the file `~/.claude/hooks/telegram-watcher.sh` with the following content:

```bash
#!/bin/bash
INBOX="$HOME/.claude/channels/telegram/msg_inbox"
mkdir -p "$INBOX"
if ls "$INBOX"/*.json >/dev/null 2>&1; then
  echo "New Telegram message(s). Use check_inbox to read."
  exit 2
fi
for i in $(seq 1 300); do
  sleep 2
  if ls "$INBOX"/*.json >/dev/null 2>&1; then
    echo "New Telegram message(s). Use check_inbox to read."
    exit 2
  fi
done
exit 0
```

Make it executable: `chmod +x ~/.claude/hooks/telegram-watcher.sh`

### Step 3: Configure hooks in settings.json

Read `~/.claude/settings.json`. Merge the following hooks into the existing settings, preserving all other keys. Use the user's actual absolute home directory path (resolve `~` to the real path).

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "/Users/<username>/.claude/hooks/telegram-watcher.sh",
            "asyncRewake": true,
            "timeout": 660,
            "statusMessage": "Watching for Telegram messages..."
          }
        ]
      }
    ],
    "Notification": [
      {
        "matcher": "idle_prompt",
        "hooks": [
          {
            "type": "command",
            "command": "ls /Users/<username>/.claude/channels/telegram/msg_inbox/*.json >/dev/null 2>&1 && echo 'New Telegram message(s). Use check_inbox to read.' && exit 2 || exit 0",
            "asyncRewake": true,
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

Replace `/Users/<username>` with the actual home directory. If `settings.json` already has a `hooks` key, merge carefully — do not overwrite existing hook entries for other events.

### Step 4: Ensure .mcp.json has the telegram entry

Read `~/.mcp.json` (create it if it does not exist). Ensure it contains an entry for the `telegram` MCP server. A typical entry looks like:

```json
{
  "mcpServers": {
    "telegram": {
      "command": "bun",
      "args": ["run", "--cwd", "<plugin cache dir>", "--shell=bun", "--silent", "start"]
    }
  }
}
```

Replace `<plugin cache dir>` with the directory containing `server.ts` (e.g. `~/.claude/plugins/cache/claude-plugins-official/telegram/0.0.1`). If the telegram entry already exists, leave it as-is. If `.mcp.json` already has other servers, preserve them.

### Step 5: Report to the user

Print a summary:

> **telegram-nopro setup complete.**
>
> Patched: `<path to server.ts>`
> Created: `~/.claude/hooks/telegram-watcher.sh`
> Updated: `~/.claude/settings.json` (Stop + Notification hooks)
> Verified: `~/.mcp.json` has telegram entry
>
> **Next steps:**
> 1. Restart Claude Code (`/exit` then relaunch).
> 2. After restart, send any message to trigger the first Stop hook.
> 3. From then on, incoming Telegram messages will auto-wake the model.
> 4. You can also manually call `check_inbox` at any time to read pending messages.
>
> **Note:** If the Telegram plugin updates, the server.ts patch will be overwritten. Re-run this skill to re-apply.
