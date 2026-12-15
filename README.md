# Tokenmonk

Mindful about your tokens. Or not.

A small tray app for macOS and Windows that shows your live Claude Code
token usage and how much of your subscription limit is left, with a bit of
gamification on top.

Status: early 0.x releases. Installers are on the
[Releases page](https://github.com/mango420/tokenmonk/releases).

## What it does

It answers one question: how much do I have left?

- Lives in the tray (Windows) or the menu bar (macOS). Five beads around
  a small monk follow the 5-hour limit: each bead is 20 % of the window,
  and they empty as you use it.
- Click it for a small popup with both limit windows, 5 hours and 7 days,
  side by side: percent left and when each one resets. Until limit data
  comes in, it shows your tokens today instead.
- Limits are connected with one click in Settings (see
  [Set up limit data](#set-up-limit-data)).
- XP, levels, titles and achievements for using what you pay for. Your
  existing history counts: on first start Tokenmonk levels you up from the
  logs already on disk.
- One OS notification per window when only 10 % is left and one per
  level-up while the popup is hidden, both switchable in Settings.
  Achievements unlocked meanwhile show on the next open. Optional sound
  and optional start at login.
- Works with a custom Claude Code folder: it follows `CLAUDE_CONFIG_DIR`,
  or you pick the folder in Settings.

No estimates, no budget, no forecast: just what is left.

## Screenshots

No screenshots yet.

## Privacy

Everything stays on your machine. No account, no login, no telemetry.

- **Usage data** comes from Claude Code's local logs in the `projects/`
  folder of your Claude folder (`~/.claude/` unless `CLAUDE_CONFIG_DIR` or
  Settings says otherwise). Tokenmonk only reads these files and never
  changes them. Message text is never stored.
- **Local database**: a SQLite file in the app's data directory holds
  per-message usage (token counts, model, timestamps, message, request,
  session and subagent IDs, a sidechain flag, the project folder path),
  the paths of the log files read so far with their read offsets, your
  settings, XP and achievements, internal app state and limit readings.
- **Limit data** comes from Claude Code's status line, once you connect
  limits (below). Claude Code passes a JSON object to the status-line
  command; the bridge keeps only the rate-limit part (percent used and
  reset time for the 5-hour and weekly window) and writes it to a small
  file in the app's data directory. Nothing else from that input is kept,
  stored or logged. If you already had a status line, its entry is kept in
  a second small file there, so "Disconnect" can put it back.
- **Claude Code settings**: Tokenmonk changes Claude Code's `settings.json`
  only when you click "Connect limits", "Reconnect" or "Disconnect", and
  only its `statusLine` entry. Before each write it saves a copy as
  `settings.json.tokenmonk.bak` in the same folder.
- **Update check**: the only network request Tokenmonk makes. With "Check
  for updates" on (the default) it checks once at start;
  "Check now" in Settings checks by hand, whatever the switch says. It
  requests the address set in the app's config,
  `https://github.com/mango420/tokenmonk/releases/latest/download/latest.json`,
  which GitHub redirects to that file of the newest release. It is a plain
  GET without a body; besides the standard connection data GitHub sees
  (such as your IP address), it carries only the headers
  `Accept: application/json` and `User-Agent: tauri-plugin-updater/<version>`.
  No usage data, settings or IDs are sent. The installer is downloaded
  from GitHub only after you click "Update". Builds without an update
  signing key skip the check and make no request.
- Tokenmonk makes no network requests for usage or limit data.

## Install

Download the installer for your system from the
[latest release](https://github.com/mango420/tokenmonk/releases/latest)
(all versions: [Releases page](https://github.com/mango420/tokenmonk/releases)):

- macOS (universal: Apple silicon and Intel): `Tokenmonk_<version>_universal.dmg`
- Windows: `Tokenmonk_<version>_x64-setup.exe`, or the `.msi` if you prefer
  it

To update, Tokenmonk checks for a newer release at start (switch "Check
for updates" in Settings) and when you click "Check now" in Settings or
"Check for updates" in the tray menu. When one is out, the popup says so;
nothing installs until you click "Update". On Windows the installer's
progress window appears and Tokenmonk starts again; on macOS the app
restarts by itself. You can always download and install a newer release
by hand instead.

The binaries are **not code-signed** with an Apple or Windows developer
certificate, so both systems warn you the first time you open the app.

### Windows

Microsoft Defender SmartScreen shows a blue dialog titled
"Windows protected your PC". Click **More info** if it is shown, then **Run anyway**.

If Smart App Control is turned on, Windows may block unsigned apps without
offering that option.

### macOS

macOS refuses to open the app the first time because it is not signed or
notarized by Apple. If the warning offers no way to open it, try this:

1. Try to open Tokenmonk once and close the warning.
2. Open **System Settings > Privacy & Security** and scroll down to
   **Security**.
3. If Tokenmonk is listed there, click **Open Anyway**. The button is
   available for about an hour after you tried to open the app.
4. Confirm with your login password.

On Apple silicon Macs, an unsigned app downloaded from the internet may
instead be reported as "damaged" with no **Open Anyway** button. The
current builds are not signed at all, so this message can appear. If you
see it, please open an issue.

## Set up limit data

Token usage works right away. The limit numbers (5-hour and weekly) need
Claude Code's status line, because Claude Code hands them only to its
status-line command.

### Connect limits

1. Open Tokenmonk, then **Settings**. The first row is **Limits**.
2. Click **Connect limits**. Tokenmonk adds a `statusLine` entry to
   `settings.json` in your Claude folder (the path is shown under the
   row). It saves a copy of the file as `settings.json.tokenmonk.bak`
   first and leaves every other setting as it was, in its order.
3. Send Claude Code one message. The numbers show up after the first
   reply, and the row reads "Connected, last reading" with the time.

**Disconnect** takes Tokenmonk's entry out again, with the same backup.

Already have a status line? Keep it. Connect wraps it: Tokenmonk reads
the limits, then runs your command with the same input, and your status
line looks exactly as before. Disconnect puts your entry back.

On Windows, Claude Code runs the status line through Git Bash if it is
installed, otherwise through PowerShell, and Connect writes the form for
the shell it finds. If that changes later (you install or remove Git
Bash), the row says "Connected, but set up for another shell." Click
**Reconnect**.

If the row says it can't connect: the Claude folder is missing (pick it
in the **Claude folder** row below), or `settings.json` can't be read or
is not valid JSON (fix the file, then **Try again**).

### By hand

You can also add the entry yourself. Tokenmonk recognises it, so
Disconnect works for it too.

1. Open Claude Code's user settings file. Create it if it does not exist.

   | System | File |
   |---|---|
   | macOS, Linux | `~/.claude/settings.json` |
   | Windows | `%USERPROFILE%\.claude\settings.json`, for example `C:\Users\<you>\.claude\settings.json` |

   With `CLAUDE_CONFIG_DIR` set, the file is in that folder instead.
2. Add `statusLine` as a top-level key, next to the keys already in the
   file, not inside another block:

   ```json
   {
     "model": "opus",
     "statusLine": {
       "type": "command",
       "command": "<path to the Tokenmonk executable> --statusline"
     }
   }
   ```

   Every key except the last one ends with a comma. If the file already
   has a `statusLine` entry, replacing it by hand drops your old status
   line; use Connect to keep it.
3. Send Claude Code one message.

Default values for `command`:

| System | `command` |
|---|---|
| Windows (installer default), with Git Bash | `C:/Users/<you>/AppData/Local/Tokenmonk/tokenmonk.exe --statusline` |
| Windows (installer default), without Git Bash | `& "C:/Users/<you>/AppData/Local/Tokenmonk/tokenmonk.exe" --statusline` |
| macOS | `/Applications/Tokenmonk.app/Contents/MacOS/tokenmonk --statusline` |
| Linux, `.deb` built from source | `/usr/bin/tokenmonk --statusline` |
| Linux, AppImage built from source | `/path/to/Tokenmonk.AppImage --statusline` |

On Windows, write the path with forward slashes, and put it in double
quotes if it contains a space. Inside the JSON file each of those quotes
is written `\"`, for example
`"command": "& \"C:/Users/<you>/AppData/Local/Tokenmonk/tokenmonk.exe\" --statusline"`.
There are no Linux release builds yet.

### Notes

- Limit data needs a Claude Pro or Max plan.
- Without a status line of your own, Claude Code's status line then shows
  a short summary such as `5h 24% | 7d 41%`.
- Limit percentages include claude.ai chats; token statistics are Claude
  Code only.
- The desktop app may not run the status line. If the numbers never show
  up, send a message from Claude Code in a terminal.

## Development

Enable the repository git hooks once per clone:

```sh
git config core.hooksPath .githooks
```

The `commit-msg` hook checks the staged files and the commit message, and
the `pre-push` hook checks the pushed commits. Both run
`node scripts/guard.mjs`, the same guard CI runs.

## Contact

Questions, ideas and bug reports: please open a GitHub issue in this
repository. That is the only contact channel.

## License

MIT, see [LICENSE](LICENSE).
