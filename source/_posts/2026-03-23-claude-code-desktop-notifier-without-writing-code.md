---
title: "Building a Claude Code Desktop Notifier with Claude Code"
date: 2026-03-23 09:36:00
updated: 2026-12-29 12:00:00
tags: [claude-code, cli, macos, ai, herdr]
---

> **Update, December 2026:** I've since moved from tmux to [herdr](https://herdr.dev). [Iteration 6](#Iteration-6-“I-moved-to-herdr”) covers what changed. The final script below now handles both herdr and tmux.

## My setup: tmux + multiple Claude agents

I live in the terminal. My daily setup is tmux + vim — multiple panes, multiple sessions. Claude Code fits naturally into this workflow because I can spin up several Claude agents in separate tmux panes, each working on a different task or a different branch. One agent is refactoring a module, another is writing tests, a third is investigating a bug. They all work concurrently and I switch between panes to check on progress.

This is where things get interesting — and where the problem starts.

## The problem: silent agents waiting for attention

Claude Code agents don't always run to completion on their own. Sometimes an agent hits a permission prompt — it wants to run a command, edit a file, or access a tool that requires approval. Other times it asks a clarification question and waits for your response. In both cases, the agent just sits there, doing nothing, until you interact with it.

With a single agent, this is fine. You're watching the output. But with multiple agents running in separate tmux panes, you don't know an agent is blocked until you manually switch to that pane and look. By that point, it might have been sitting idle for minutes. Multiply that across several agents and you're wasting a lot of time.

I needed a way to get notified when any agent needs my attention.

## Iteration 1: "Can I get notified?"

I described the problem to Claude and asked for a solution. Claude introduced me to **hooks** — a feature in Claude Code's `settings.json` that lets you run shell commands in response to specific events. There are matchers for events like `permission_prompt` (agent needs approval) and a `Stop` hook (agent finished its task).

Claude wired up an `osascript` one-liner to send a native macOS notification:

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "permission_prompt",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Needs your permission\" with title \"Claude Code\" sound name \"Ping\"'",
            "timeout": 5
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Task finished\" with title \"Claude Code\" sound name \"Glass\"'",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

It worked. I got a macOS notification banner with a sound every time an agent needed permission or finished a task.

{% asset_img Iter1.png Basic notification with no context %}

But with multiple agents running, the notification just said "Needs your permission" — I had no idea _which_ project or task needed me.

## Iteration 2: "Which task needs me?"

I told Claude the problem: with multiple agents, a generic notification isn't enough. I need to know which project and branch needs attention so I can switch to the right tmux pane.

Claude updated the approach — instead of an inline `osascript` one-liner, it moved the logic to a shell script that reads the hook's stdin JSON. Claude Code passes context to hooks via stdin, including the working directory. The script extracts the project name and git branch:

```bash
PROJECT_DIR=$(/usr/bin/python3 -c \
  "import sys,json; print(json.load(sys.stdin).get('cwd',''))" 2>/dev/null)
PROJECT=$(basename "$PROJECT_DIR")
BRANCH=$(git -C "$PROJECT_DIR" rev-parse --abbrev-ref HEAD 2>/dev/null || echo "")

SUBTITLE="${PROJECT}"
[ -n "$BRANCH" ] && SUBTITLE="${PROJECT} · ${BRANCH}"
```

Now the notification showed something like **zenn-dev · chenshu/cc-notifier** in the subtitle. Much better — I could immediately tell which agent needed me and switch to the correct pane.

{% asset_img Iter2.png Notification with project and branch context %}

## Iteration 3: "Take me back to the terminal"

The next annoyance: clicking the macOS notification toast opened Script Editor instead of my terminal — because `osascript` owns the notification.

{% asset_img scriptEditor.png Clicking the notification opens Script Editor instead of the terminal %}

I wanted clicking the notification to bring my terminal app to the foreground, so I could see the agent that needed attention right away.

I asked Claude to fix this. Claude researched the problem and suggested [`terminal-notifier`](https://github.com/julienXX/terminal-notifier), a CLI tool that supports click-to-activate behavior via macOS bundle IDs. Unlike `osascript` notifications, `terminal-notifier` can bring a specific app to the foreground when you click the notification:

```bash
terminal-notifier \
  -title "Claude Code" \
  -subtitle "$SUBTITLE" \
  -message "$MESSAGE" \
  -sound "$SOUND" \
  -activate "$BUNDLE_ID"
```

Install it with `brew install terminal-notifier`, map your terminal app to its bundle ID (e.g., `com.mitchellh.ghostty` for Ghostty, `com.googlecode.iterm2` for iTerm2), and clicking the notification takes you straight back to your terminal.

{% asset_img iter3.png terminal-notifier notification with click-to-activate %}

## Iteration 4: "It broke — I'm in tmux"

After switching to `terminal-notifier`, something didn't work right. The click-to-activate wasn't activating the correct app.

Claude figured out the issue: inside tmux, the `$TERM_PROGRAM` environment variable reports `tmux` instead of the actual terminal app (e.g., Ghostty, iTerm2). So the bundle ID lookup was failing.

Claude added tmux detection logic — first checking `$TERM_PROGRAM_OUTER` (which some terminals set), and if that's not available, walking the process tree from the tmux client PID up to find the real terminal:

```bash
TERM="${TERM_PROGRAM}"
if [ "$TERM" = "tmux" ] || [ -n "$TMUX" ]; then
  if [ -n "$TERM_PROGRAM_OUTER" ]; then
    TERM="$TERM_PROGRAM_OUTER"
  else
    TMUX_CLIENT_PID=$(tmux display-message -p '#{client_pid}' 2>/dev/null)
    if [ -n "$TMUX_CLIENT_PID" ]; then
      PARENT_PID="$TMUX_CLIENT_PID"
      while [ "$PARENT_PID" -gt 1 ] 2>/dev/null; do
        PARENT_NAME=$(ps -p "$PARENT_PID" -o comm= 2>/dev/null | xargs basename 2>/dev/null)
        case "$PARENT_NAME" in
          ghostty|iTerm2|Terminal|WezTerm|alacritty|kitty)
            TERM="$PARENT_NAME"
            break
            ;;
        esac
        PARENT_PID=$(ps -p "$PARENT_PID" -o ppid= 2>/dev/null | tr -d ' ')
      done
    fi
  fi
fi
```

This walks up the process tree until it finds a known terminal app. Problem solved.

## Iteration 5: "Take me to the exact pane"

The `-activate` flag brought the terminal to the foreground, but with multiple tmux panes open I still had to visually scan for the right one. Not ideal when you have six panes across three windows.

I asked Claude to make the notification click take me directly to the pane where the agent was waiting. Claude replaced `-activate` with `-execute`, which runs an arbitrary command when you click the notification. The command activates the terminal app via AppleScript and then uses `tmux select-window` + `tmux select-pane` to jump to the exact pane:

```bash
if [ -n "$TMUX" ] && [ -n "$TMUX_PANE" ]; then
  TMUX_SOCKET=$(echo "$TMUX" | cut -d, -f1)
  TMUX_BIN=$(which tmux)
  TMUX_SESSION=$(tmux display-message -t "$TMUX_PANE" -p '#{session_name}' 2>/dev/null)
  TMUX_WINDOW=$(tmux display-message -t "$TMUX_PANE" -p '#{window_index}' 2>/dev/null)
  # Map bundle ID to app name for AppleScript activation
  case "$BUNDLE_ID" in
    com.mitchellh.ghostty)    APP_NAME="Ghostty" ;;
    com.googlecode.iterm2)    APP_NAME="iTerm" ;;
    # ... other terminals
  esac
  ACTIVATE_CMD=""
  [ -n "$APP_NAME" ] && ACTIVATE_CMD="osascript -e 'tell application \"${APP_NAME}\" to activate' && "
  terminal-notifier \
    -title "Claude Code" \
    -subtitle "$SUBTITLE" \
    -message "$MESSAGE" \
    -sound "$SOUND" \
    -execute "${ACTIVATE_CMD}${TMUX_BIN} -S '${TMUX_SOCKET}' select-window -t '${TMUX_SESSION}:${TMUX_WINDOW}' && ${TMUX_BIN} -S '${TMUX_SOCKET}' select-pane -t '${TMUX_PANE}'"
fi
```

The key insight: the script captures `$TMUX` and `$TMUX_PANE` at the time the hook fires — these environment variables identify exactly which tmux session, window, and pane the agent lives in. By embedding them into the `-execute` command, the click always targets the correct pane, even if you've switched to a different window or session in the meantime.

For non-tmux setups, the script falls back to the simpler `-activate` behavior from Iteration 4.

## Iteration 6: "I moved to herdr"

_Added December 2026._

Nine months later I replaced tmux with [herdr](https://herdr.dev), a terminal workspace manager built for running coding agents. It still runs inside Ghostty and still gives me workspaces, tabs and panes. It also knows which panes are agents, and whether each one is working, idle or blocked.

The pane jump stopped working right away. Inside herdr there is no `$TMUX` or `$TMUX_PANE`, so the script fell through to the plain `-activate` branch. Click the notification, Ghostty comes forward, and I'm back to scanning panes.

My first question to Claude was whether I still needed the script at all. herdr has its own desktop notifications (`[ui.toast] delivery = "system"`), and if those could take me to the pane, I'd rather use them. Claude looked into it and found two things:

- **The notifications I was getting came from herdr, and they were the Script Editor kind.** herdr tries `terminal-notifier` first and falls back to `osascript` if it fails. It was failing because macOS had notifications turned off for terminal-notifier. Running it by hand printed `Notifications are turned off for this application.`
- **Even with that fixed, herdr can't jump to the pane on macOS.** Its docs say a click on macOS can only bring the terminal app forward. Jumping to the originating pane is a Windows-only feature for now.

So the script stays, with the tmux part swapped for herdr's equivalent. herdr sets `$HERDR_PANE_ID` in every pane, and its CLI can focus an agent by pane id:

```bash
if [ -n "${HERDR_PANE_ID:-}" ]; then
  HERDR="${HERDR_BIN_PATH:-$(command -v herdr)}"
  FOCUS="HERDR_SOCKET_PATH='${HERDR_SOCKET_PATH:-}' '$HERDR' agent focus '$HERDR_PANE_ID' >/dev/null 2>&1"
fi
```

It's the same trick as the tmux version. The pane id is captured when the hook fires and baked into the `-execute` command, so the click lands on the right pane wherever I've gone since. terminal-notifier runs that command with a bare environment, so the script uses absolute paths and passes the herdr socket explicitly.

Claude also simplified the terminal detection. macOS passes the launching app's bundle id to every child process as `__CFBundleIdentifier`, and it survives through herdr and tmux. Inside herdr it reads `com.mitchellh.ghostty`, so the process-tree walk from Iteration 4 is gone.

Last, I switched herdr's own popups to in-app toasts and turned off its sounds, so each event gives me exactly one notification and one sound. In `~/.config/herdr/config.toml`:

```toml
[ui.toast]
delivery = "herdr"

[ui.sound]
enabled = false
```

## The final result

Here's the complete setup: the hooks configuration in `settings.json` and the full `notify.sh` script. The script handles herdr, tmux, and a plain terminal tab.

**`~/.claude/settings.json`** (hooks section):

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "permission_prompt",
        "hooks": [
          {
            "type": "command",
            "command": "bash ~/.claude/notify.sh 'Needs your permission' 'Ping'",
            "timeout": 5
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash ~/.claude/notify.sh 'Task finished' 'Glass'",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

<details>
<summary><code>~/.claude/notify.sh</code></summary>

```bash
#!/bin/bash
# Claude Code desktop notifier. Called from hooks in ~/.claude/settings.json:
#   bash ~/.claude/notify.sh '<message>' '<sound>'
# Clicking the notification brings the terminal forward and focuses the exact
# pane the agent runs in (herdr pane, or tmux pane), captured when the hook fires.

MESSAGE="${1:-Claude Code}"
SOUND="${2:-default}"

# Hook payload on stdin: take cwd for the "project · branch" subtitle.
INPUT="$(cat)"
CWD="$(printf '%s' "$INPUT" | /usr/bin/python3 -c 'import json,sys
try: print(json.load(sys.stdin).get("cwd",""))
except Exception: pass' 2>/dev/null)"
[ -n "$CWD" ] || CWD="$PWD"
PROJECT="$(basename "$CWD")"
BRANCH="$(git -C "$CWD" rev-parse --abbrev-ref HEAD 2>/dev/null)"
SUBTITLE="$PROJECT${BRANCH:+ · $BRANCH}"

# Outer terminal app. Inside herdr/tmux TERM_PROGRAM names the multiplexer,
# but macOS passes the real app's bundle id down as __CFBundleIdentifier.
BUNDLE_ID="${__CFBundleIdentifier:-}"
case "$BUNDLE_ID" in
  com.mitchellh.ghostty)    APP="Ghostty" ;;
  com.googlecode.iterm2)    APP="iTerm" ;;
  com.apple.Terminal)       APP="Terminal" ;;
  com.github.wez.wezterm)   APP="WezTerm" ;;
  org.alacritty)            APP="Alacritty" ;;
  net.kovidgoyal.kitty)     APP="kitty" ;;
  *)                        APP=""; BUNDLE_ID="" ;;
esac

# What a click runs. terminal-notifier executes it with a bare environment,
# so use absolute paths and pass the herdr socket explicitly.
ACTIVATE=""
[ -n "$APP" ] && ACTIVATE="/usr/bin/osascript -e 'tell application \"$APP\" to activate'"
FOCUS=""
if [ -n "${HERDR_PANE_ID:-}" ]; then
  HERDR="${HERDR_BIN_PATH:-$(command -v herdr)}"
  FOCUS="HERDR_SOCKET_PATH='${HERDR_SOCKET_PATH:-}' '$HERDR' agent focus '$HERDR_PANE_ID' >/dev/null 2>&1"
elif [ -n "${TMUX:-}" ] && [ -n "${TMUX_PANE:-}" ]; then
  TMUX_BIN="$(command -v tmux)"
  SOCK="${TMUX%%,*}"
  WIN="$("$TMUX_BIN" display-message -p -t "$TMUX_PANE" '#{session_name}:#{window_index}' 2>/dev/null)"
  FOCUS="'$TMUX_BIN' -S '$SOCK' select-window -t '$WIN' \\; select-pane -t '$TMUX_PANE'"
fi
ON_CLICK="$(printf '%s' "$ACTIVATE${ACTIVATE:+${FOCUS:+; }}$FOCUS")"

TN="$(command -v terminal-notifier || echo /opt/homebrew/bin/terminal-notifier)"
if [ -x "$TN" ]; then
  # One notification per pane: a newer one replaces the older one.
  ARGS=(-title "Claude Code" -subtitle "$SUBTITLE" -message "$MESSAGE"
        -sound "$SOUND" -group "claude-${HERDR_PANE_ID:-${TMUX_PANE:-$PPID}}")
  if [ -n "$ON_CLICK" ]; then
    ARGS+=(-execute "$ON_CLICK")
  elif [ -n "$BUNDLE_ID" ]; then
    ARGS+=(-activate "$BUNDLE_ID")
  fi
  "$TN" "${ARGS[@]}" >/dev/null 2>&1 && exit 0
fi

# Fallback (no click-to-focus): AppleScript notification.
/usr/bin/osascript - "$MESSAGE" "$SUBTITLE" "$SOUND" >/dev/null 2>&1 <<'OSA'
on run argv
  display notification (item 1 of argv) with title "Claude Code" subtitle (item 2 of argv) sound name (item 3 of argv)
end run
OSA
exit 0
```

</details>

How it fits together: Claude Code fires a hook event → the hook runs `notify.sh` with a message and sound → the script reads the project directory from stdin JSON, resolves the git branch, reads the real terminal app from `__CFBundleIdentifier`, and sends a notification via `terminal-notifier`. Click the notification and it brings your terminal to the foreground and focuses the exact herdr or tmux pane where the agent is waiting. Newer notifications from the same pane replace older ones (`-group`), so they don't pile up.

## How to set it up yourself

1. **Install terminal-notifier:**

   ```bash
   brew install terminal-notifier
   ```

   Then send a test notification and make sure macOS allows it:

   ```bash
   terminal-notifier -title test -message hello
   ```

   If it prints `Notifications are turned off for this application`, turn it on in **System Settings → Notifications → terminal-notifier**. If terminal-notifier isn't listed there, run `tccutil reset UserNotification fr.julienxx.oss.terminal-notifier` and try again so macOS asks. Without this, the script quietly falls back to `osascript` and the click does nothing useful.

2. **Create the notification script:**

   ```bash
   # Paste the notify.sh script above into this file
   vim ~/.claude/notify.sh
   chmod +x ~/.claude/notify.sh
   ```

3. **Add hooks to your settings:**
   Add the hooks section from above to `~/.claude/settings.json`. If you already have other settings in the file, merge the `hooks` key into your existing config.

4. **Customize sounds (optional):**
   The script uses `Ping` for permission prompts and `Glass` for task completion. You can pick any sound from `/System/Library/Sounds/`:
   ```bash
   ls /System/Library/Sounds/
   # Basso, Blow, Bottle, Frog, Funk, Glass, Hero, Morse, Ping, Pop, Purr, Sosumi, Submarine, Tink
   ```
   Preview a sound before choosing: `afplay /System/Library/Sounds/Glass.aiff`

5. **If you use herdr:** set `[ui.toast] delivery = "herdr"` and `[ui.sound] enabled = false` in `~/.config/herdr/config.toml` (see Iteration 6) so you don't get two popups and two sounds per event. Then run `herdr server reload-config`.

That's it. Next time a Claude Code agent needs your attention, you'll hear it and see which project it's about.

## Reflection

Throughout this entire process — six iterations from a basic notification to a pane-switching system that works in tmux and herdr — I didn't write a single line of code or do any manual research. Each iteration followed the same pattern:

1. Describe the problem or annoyance
2. Claude proposes a solution
3. Test it
4. Give feedback on what didn't work
5. Claude refines

I didn't look up how hooks work. I didn't read the `terminal-notifier` README. I didn't figure out how to detect the terminal app inside tmux, or dig through herdr's docs to learn it can't jump to a pane on macOS. I just described what I wanted and what went wrong, and Claude handled the implementation and the research.

This is what working with an AI coding agent feels like when it works well — you stay focused on the _what_ and the _why_, and the agent handles the _how_.
