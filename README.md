# agent-notification-sound

Desktop notifications for coding agents that tell you *why* they pinged. A finished task, a subagent that is still running, a question and a cron tick each get their own message, color and sound, so you stop switching windows for nothing.

Works with Claude Code, Codex CLI, Factory Droid, Oh My Pi (OMP) and Grok, on [macOS](#macos), [Linux](#linux) and [Windows](#windows).

<p align="center">
  <img src="docs/hero.png" width="420" alt="Five banners: Claude task completed (green), Codex replied with 2 subagents still running (orange), Droid asks a question (blue), OMP task failed (red), Grok scheduled check (grey)">
</p>

## Notification classes

| Class | Example message | Color | Sound on macOS |
|---|---|---|---|
| Done | `Claude task completed` | green | `fx-ok01.wav` |
| Still running | `Claude replied · 2 subagents still running`<br>`Claude subagent finished · 1 shell still running` | orange | Tink |
| Question | `Claude asks a question`<br>`Claude needs permission` | blue | Submarine |
| Failed | `Claude task failed` | red | Basso |
| Quiet | `Claude scheduled check`, `Claude monitor event`, `Codex goal step`, `OMP loop run` | grey | none |

Linux and Windows use their own sounds; see [Linux](#linux) and [Windows](#windows).

The title is always `<Agent> [<folder>]`. For Claude Code and Droid the folder is the one the session was opened in, so a session opened in `my-app` says `Claude [my-app]` even while the agent works in a subfolder. The other agents use the hook's working directory. "Done" only fires when the main agent has finished and nothing it started is still running. When the last background task finishes and the agent wraps up, that turn counts as done.

Claude Code's permission prompts (a tool waiting for your approval, such as an `ask` rule) ring as a question, about six seconds after the prompt appears if you haven't typed. Idle reminders and turns you interrupt stay silent.

## Supported agents

| Agent | Hooked into | Done | Still running | Question | Failed | Quiet |
|---|---|---|---|---|---|---|
| Claude Code | `~/.claude/settings.json` | ✓ | subagents, shells, workflows | `AskUserQuestion`, permission prompts | ✓ | cron/loop, Monitor events |
| Codex CLI | `~/.codex/hooks.json` | ✓ | subagents | `request_user_input` | — | `/goal` steps |
| Factory Droid | `~/.factory/hooks.json` | ✓ | subagents, background commands | `AskUser` | — | Loop/cron prompts |
| Oh My Pi | extension in `~/.omp/agent/extensions/` | ✓ | async jobs (subagents, shells) | `ask` | ✓ | `/loop` runs |
| Grok | `~/.grok/hooks/` | ✓ | subagents, shells | `ask_user_question` | ✓ | `/loop`, monitor events, `/goal` steps |

A dash means the agent has no event for it: Codex and Droid don't report failed turns.

### How each agent's classes are detected

- **Claude Code**: `turnOrigin` in the transcript says whether you, a finished background task or a cron job started the turn. `background_tasks` in the `Stop` input lists what is still running. Monitors are long-lived watchers, so they don't count as running work.
- **Codex**: a turn with no user message while a `/goal` is active is a goal step. Codex doesn't list running subagents, so the hook keeps a count from `SubagentStart` and `SubagentStop`. Only the terminal app notifies. `codex exec` runs and the ChatGPT/Codex desktop app, which has its own notifications, stay quiet.
- **Droid**: the last user message in the transcript is checked. An `execute-completion:` id means a background command, "Background task completed." means a subagent, and text equal to one of the session's cron prompts means a Loop tick. `background-processes.json` and `task-invocations.json` show what still runs.
- **Grok**: `chat_history.jsonl`, next to the transcript, tags every turn Grok starts by itself with a `synthetic_reason`: `task_completed`, `subagent_completed`, `notification_drain`, `scheduler_fired`, `goal_summary` or `goal_classifier_nudge` (see `SyntheticReason` in [grok-build](https://github.com/xai-org/grok-build)). `backgroundTasks` in the `Stop` input shows what still runs.
- **OMP**: an `async-result` message means a background job finished, and the same prompt twice in a row means a `/loop` run. `ctx.getAsyncJobSnapshot()` shows what still runs.

## macOS

macOS Notification Center banners can't be colored, so this repo draws its own: a Liquid Glass panel in the top-right corner with the agent's icon and a tint that fades from the icon side. It runs from a small app, `~/Applications/Agent Notify.app`, which `install.sh` builds from `overlay/`.

<p align="center">
  <img src="docs/hover.png" width="400" alt="A banner with the close button shown on hover">
</p>

It behaves like a normal banner:

- stays while the pointer is on it and shows a close button
- closes on click or a two-finger swipe to the right
- stacks when several arrive at once; when one closes, the ones below move up
- never takes focus from the app you are using

The glass banners don't go to Notification Center, which only shows plain macOS notifications without the class colors. The log is `~/Library/Logs/agent-notify.log` (see [History](#history)).

On macOS before 26 the panel uses a regular blur. If `swiftc` is missing, everything falls back to the plain macOS banner.

## Linux

Linux has no glass banner. The hooks send a regular desktop notification with `notify-send`, so it looks like every other notification on your desktop. On GNOME it slides in at the top center and stays in the notification list afterwards. The title, message, agent icon and sound follow the same classes as on macOS.

<p align="center">
  <img src="docs/linux.png" width="420" alt="GNOME banners tinted green, orange, blue, red and grey by class">
</p>

The notification server draws the banner, so the class colors need a small GNOME Shell extension in `gnome-extension/`. Each notification carries its class in an `x-agent-notify-class` hint, and the extension tints that banner with the same colors as the macOS one, fading from the icon side. Notifications from other apps are left alone. `install.sh` links and enables it, and GNOME Shell loads it after you log out and back in. It is written for GNOME 50. On other desktops, and on GNOME without the extension, the banners keep the default color.

| Class | Sound on Linux |
|---|---|
| Done | `fx-ok01.wav`, or `complete.oga` when it is missing |
| Still running | `message.oga` |
| Question | `message-new-instant.oga` |
| Failed | `dialog-error.oga` |
| Quiet | none |

The `.oga` files come from the freedesktop sound theme in `/usr/share/sounds/freedesktop/stereo/`. They are played with `pw-play`, or with `paplay` when PipeWire isn't installed. Like `afplay` on macOS, the sound plays even when Do Not Disturb is on.

In `sticky` mode notifications are sent with critical urgency, since that is the only urgency GNOME keeps on screen until you close it. GNOME also shows critical notifications during Do Not Disturb. In `auto` mode GNOME decides how long a banner stays, while KDE, dunst and mako use a 5 second timeout, or 3.5 seconds for quiet ones.

The log is `~/.local/state/agent-notify.log` (under `$XDG_STATE_HOME` when set), and the Codex subagent count is kept in `~/.cache/agent-notify/codex`. Droid has no icon on Linux, so its notifications use the generic terminal icon.

## Windows

On Windows the hooks run in Git Bash, which Claude Code needs on Windows anyway. Windows notifications can't be colored either, so `notify-overlay.exe` draws a banner like the macOS one: the agent's icon, title and message on a card tinted by class, fading from the icon side. It sits in the bottom-right corner above the taskbar, where Windows shows its own notifications, and follows the system's light or dark mode.

<p align="center">
  <img src="docs/windows.png" width="400" alt="Windows banners tinted green, orange, blue, red and grey by class">
</p>

It behaves like the macOS banner. It never takes focus, stays while the pointer is on it and shows a close button, and closes on click or when you drag it to the right. Banners stack, and when one closes, the ones above it move down. `auto` and `sticky` modes work the same way. The banners don't go to the Windows notification center.

`install.sh` compiles the banner from `windows/Overlay.cs` with the C# compiler that ships with Windows (.NET Framework 4), into `%LOCALAPPDATA%\Programs\Agent Notify\notify-overlay.exe`. The banner also plays the sound, so each notification starts one process.

| Class | Sound on Windows |
|---|---|
| Done | `fx-ok01.wav`, or `Windows Notify System Generic.wav` when it is missing |
| Still running | `Windows Balloon.wav` |
| Question | `Windows Notify Messaging.wav` |
| Failed | `Windows Critical Stop.wav` |
| Quiet | none |

The `.wav` files are in `C:\Windows\Media`. As on macOS, the sound plays even when Do not disturb is on.

Git Bash can't see the native processes that started it, so instead of looking for Claude Code among the hook's parents, `notify.sh` checks for `CLAUDECODE=1`, which Claude Code sets in the environment its hooks inherit. The log is `%LOCALAPPDATA%\agent-notify\agent-notify.log`, and the Codex subagent count is kept in `%LOCALAPPDATA%\agent-notify\codex`. Droid shows the icon of `droid.exe` when it is on the `PATH`, and a spark otherwise.

Claude Code was tested end to end on Windows 11, and `test.sh` passes there and in CI. Codex, Droid and Grok use the same hooks, but they haven't been tried on Windows.

## Modes

| Mode | Behavior |
|---|---|
| `auto` (default) | fades out after 5 seconds (3.5 for grey) |
| `sticky` | stays until you close or swipe it away |

```bash
~/agent-notification-sound/notify.sh mode sticky   # or: mode auto
~/agent-notification-sound/notify.sh mode          # show the current mode
```

The mode is stored in `~/.config/agent-notification-sound/mode` and applies to every agent, OMP included. On Linux, `sticky` sends critical-urgency notifications (see [Linux](#linux)).

## History

Every notification is logged, one line each:

```
2026-11-01 00:49:09	progress	Claude [dev]	Claude replied · 1 shell still running
```

| OS | Log |
|---|---|
| macOS | `~/Library/Logs/agent-notify.log` |
| Linux | `~/.local/state/agent-notify.log` |
| Windows | `%LOCALAPPDATA%\agent-notify\agent-notify.log` |

## Install

```bash
git clone https://github.com/0xRafie/agent-notification-sound ~/agent-notification-sound
~/agent-notification-sound/install.sh
```

On macOS it needs `jq` (ships with macOS) and the Xcode Command Line Tools for `swiftc` (`xcode-select --install`).

On Linux it needs `/usr/bin/jq`, `notify-send` (libnotify) and either `pw-play` or `paplay`. Install whichever is missing with your package manager. Nothing is built: `install.sh` wires the hooks and, on GNOME, links and enables the extension.

On Windows, run the same two commands in Git Bash. It needs `jq` (`winget install jqlang.jq`); the banner is built with the C# compiler that ships with Windows, so nothing else is needed. The hooks call Git's `bash.exe` by its Windows path, and OMP's extension is linked with a directory junction.

`install.sh` builds the banner (`~/Applications/Agent Notify.app` on macOS, `notify-overlay.exe` on Windows) and adds hooks for every agent it finds. Running it again is safe: it replaces its own older hooks and leaves your other hooks alone. The hooks run scripts from this folder, so keep the clone where it is, or run `install.sh` again after moving it.

After installing:

- **Claude Code**: open `/hooks` once, or restart the session.
- **Codex**: open `/hooks` and trust the new hooks. Codex skips new hooks until you do.
- **OMP**: restart running sessions.
- **Droid and Grok**: nothing to do.
- **GNOME**: log out and back in once, so GNOME Shell loads the extension.

The "done" sound is `fx-ok01.wav`, which Factory Droid installs in `~/.factory/sounds/`. To keep it after uninstalling Droid, copy it to `~/.config/agent-notification-sound/sounds/`, which is checked first. Without either, each OS plays its own (Glass on macOS, `complete.oga` on Linux, `Windows Notify System Generic.wav` on Windows).

## Configuration

- **Messages and sounds** live at the top of `notify.sh`, and in the header of `omp/index.ts` for OMP. OMP can also be configured from `~/.omp/agent/config.yml`.
- **Banner mode**: `notify.sh mode auto|sticky` (see [Modes](#modes)).
- **Colors and timing** of the banner live in `overlay/Overlay.swift`, and in `windows/Overlay.cs` on Windows. Run `install.sh` again to rebuild after changing them.
- **Icons** are in `icons/`. Droid uses the icon of the installed Factory app.

## Tests

```bash
./test.sh
```

Runs every class for every agent against fixture transcripts in dry-run mode (`NOTIFY_DRY_RUN=1`), so nothing pops up. The OMP cases need [bun](https://bun.sh). On Linux the expected sounds are swapped for the freedesktop ones. On Windows, run it from Git Bash; the expected sounds are swapped for the ones in `C:\Windows\Media`.

GitHub Actions runs it on macOS, Linux and Windows for every push and pull request, and builds the macOS and Windows banners (`.github/workflows/test.yml`).

## Files

```
notify.sh             hook for Claude Code, Codex, Droid and Grok
omp/index.ts          OMP extension
overlay/              glass banner: Overlay.swift, Info.plist and icon for Agent Notify.app
gnome-extension/      GNOME Shell extension that colors the Linux banners by class
windows/              banner for Windows: Overlay.cs, built into notify-overlay.exe
icons/                Claude Code (Clawd), Codex, Grok and OMP icons
install.sh            builds the banner and wires the hooks
test.sh               dry-run tests
.github/workflows/    CI: test.sh on macOS, Linux and Windows, plus both banner builds
docs/                 screenshots for this README
```

## Credits

Linux and Windows support by [anindtz](https://github.com/anindtz).

The icons belong to their owners: Clawd and Claude Code to Anthropic, Codex to OpenAI (taken from the ChatGPT app), Grok to xAI (grok.com), OMP to the oh-my-pi project (omp.sh), and Droid's icon is read from the installed Factory app. They are here only to label each agent's notifications.

This repo replaces `droid-notification-sound` and `omp-notification-sound`.
