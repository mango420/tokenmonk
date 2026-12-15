# Release checklist

Manual test of an installed build. The maintainer runs it once per release,
on Windows, on the installer from the `dev` test-build artifact, before the
promotion PR ([RELEASE-FLOW.md](RELEASE-FLOW.md), "Test build"). That run is
the release gate: every Windows item must pass; a failure blocks the
promotion and becomes a `bug` issue. The draft release gets no install
test ([RELEASE-FLOW.md](RELEASE-FLOW.md), "Draft check").

macOS is not part of the gate and ships untested by the maintainer. The
community can use this list on macOS after publishing: the items without a
platform plus those marked "macOS (community)". Those marked items are not
part of the maintainer gate. macOS reports become `bug` issues and are fixed
forward.

Copy the list into a comment on the promotion PR, tick the Windows items,
and note the `dev` head commit under test; the promotion must merge that
commit. Expected behaviour comes from [DESIGN.md](DESIGN.md) and
[ARCHITECTURE.md](ARCHITECTURE.md); when this list and those documents
disagree, the documents win and this list is fixed.

## Before you start

- [ ] The Windows installer comes from the artifacts of the test-build run
      for the `dev` head commit under test (not built locally), so the OS
      treats it like a user download.
- [ ] Test machine has Claude Code logs with some history, and no earlier
      Tokenmonk data (fresh user account, or the previous install and its
      app data removed), so first start and retroactive XP are covered.

## Install and unsigned-binary warnings

As documented in the README, "Install":

- [ ] **Windows:** Microsoft Defender SmartScreen shows the blue dialog
      "Windows protected your PC". **More info** (if shown), then **Run
      anyway** starts the installer. Install with the `-setup.exe`; the
      `.msi` installs as well (one of them per test run is enough, alternate
      between releases).
- [ ] **Windows:** if Smart App Control is on and blocks the app without
      that option, note it; the README already says so.
- [ ] **macOS (community):** open the `.dmg`, move the app to
      Applications. The first open is refused because the app is not signed
      or notarized.
- [ ] **macOS (community):** after closing the warning, **System Settings >
      Privacy & Security > Security** lists Tokenmonk with **Open Anyway**;
      confirming with the login password opens the app.
- [ ] **macOS (community, Apple silicon):** the app is not reported as
      "damaged". If it is, open a `bug` issue (the README asks users to do
      so).

## First start

- [ ] The tray icon appears and the popup opens by itself, once, on the
      dashboard. There is no onboarding and no mode choice; the accent is
      saffron.
- [ ] Quitting and starting again does not open the popup by itself.
- [ ] While the logs are read the note line shows "Reading logs, <n> of
      <m> files.", then real numbers.

## Retroactive XP

- [ ] The stored history is replayed once: the level-up screen shows
      once with "Straight from your history." and the count of
      achievements and XP; no toast storm, no OS notification.
- [ ] A restart does not replay again: level, XP and unlocks are
      unchanged.

## Tray

- [ ] Tray icon (Windows): the monk with five beads around it. With limit
      data, full beads in saffron follow the 5-hour percent left (one bead
      per 20 %), empty beads grey.
- [ ] Without limit data: all beads empty and the monk faded.
- [ ] Tray icon, macOS (community): black template image tinted by the
      menu bar, the same beads.
- [ ] Right click opens the tray menu: "Open Tokenmonk" opens the popup,
      "Settings" opens Settings, "Check for updates" opens Settings and
      runs the check, "Quit" ends the app.
- [ ] Icon is legible in light and dark system themes.

## Popup

- [ ] Left click on the tray icon toggles the popup; it can be dragged.
- [ ] Header: title and "Level <n>, <x> of <y> XP"; a click opens
      Achievements.
- [ ] With limits: "5 hours" and "7 days" at equal size, each with
      percent left, reset time and five beads; numbers are monospace and
      do not jitter. The closing line under them fits the 5-hour value
      ("Good pace.", "Barely touched. Use it." and so on).
- [ ] Without limits: the large monk, tokens today and one line ("Connect
      limits in Settings.", "Limits after your next reply." or "Reconnect
      limits in Settings."). The two link lines open Settings at Limits.
- [ ] Tokens today update live while Claude Code is in use.
- [ ] Light and dark theme follow the OS.

## Limits

Back up `settings.json` in the Claude folder before this section.

- [ ] Not connected: Settings > Limits reads "Not connected." with
      "Connect limits"; the caption names the path of `settings.json`.
- [ ] "Connect limits" turns the row into "Connected. Limits after your
      next reply.". `settings.json` has a `statusLine` entry with the
      Tokenmonk path and `--statusline` (Git Bash installed: plain path;
      without Git Bash: `& "<path>" --statusline`); every other key is
      unchanged and in its order; `settings.json.tokenmonk.bak` exists.
- [ ] After one Claude Code reply: both windows show in the popup, the
      tray beads fill, the row reads "Connected, last reading <time>".
- [ ] With a status line of your own before connecting: the caption says
      it keeps working; after connecting Claude Code shows your status
      line unchanged and the limits still arrive. "Disconnect" puts your
      entry back as it was.
- [ ] Without one: "Disconnect" removes the `statusLine` key; the popup
      shows the no-limits view with "Connect limits in Settings.".
- [ ] Outdated: change the command by hand to the other call form (add or
      remove the leading `& "..."`). Settings shows "Connected, but set up
      for another shell. Reconnect to fix it." with "Reconnect" and
      "Disconnect"; "Reconnect" writes the right form again.
- [ ] Broken file: put invalid JSON in `settings.json`; "Connect limits"
      shows "Can’t connect: settings.json isn’t valid JSON. Fix it, then
      try again." and the file is not touched. Restore the backup afterwards.
- [ ] Removing the connection: once the windows reset, the app falls back
      to the no-limits view without an error.

## Claude folder

- [ ] Settings > Claude folder shows the path and "Default" (or "From
      CLAUDE_CONFIG_DIR" when it is set).
- [ ] "Change" opens the folder picker; a folder without `projects/`
      shows "No logs here yet." and no error. "Reset" goes back to the
      default. History, level and XP stay; no restart needed.

## Settings

- [ ] Opens from the dashboard and from the tray menu; "Back" and Esc
      return.
- [ ] Switches apply at once, no save button: "Start at login", "Check
      for updates", "Keep popup open", "Warn at 10 % left", "Level-up
      notifications", "Sound".
- [ ] "Keep popup open" on: the popup stays when another window gets
      focus; off: it hides.
- [ ] "Sound" on: a tone plays on the next unlock or level-up; off:
      silent.
- [ ] "Check now" shows "Checking for updates." and then "Up to date,
      checked at <time>." (or a newer version with "Update").
- [ ] Version in the footer matches `package.json` of the commit under
      test (test builds keep the version of the last release); "About"
      opens About.
- [ ] Settings survive a restart.

## Achievements

- [ ] The achievements view opens from the header and lists First Blood,
      Night Owl, Rate-Limit Rambo and So Close; the retired "Token Monk"
      and "Halloween 2026" show only if they were already unlocked.
- [ ] A live unlock (for example Night Owl after midnight) shows one
      toast and adds its XP.
- [ ] A level-up shows the level-up screen; toasts wait for it.

## Autostart

- [ ] "Start at login" on: after logging out and in (or a reboot) Tokenmonk
      is running in the tray.
- [ ] "Start at login" off: after logging out and in it does not start.

## Notifications

- [ ] Level-up with the popup hidden and "Level-up notifications" on: an
      OS notification "Level <n>" with the title. With the popup open or
      the switch off: none.
- [ ] Limits at 10 % left, if it happens during the test: one
      notification per window and reset cycle ("Limits: 5-hour", "10%
      left. Resets 16:40."), none again in the same cycle, none with
      "Warn at 10 % left" off.
- [ ] An unlock while the popup is hidden shows its toast on the next
      open.

## Done

- [ ] All Windows items pass on the test build of the `dev` head under
      test. This is the gate; then promote ([RELEASE-FLOW.md](RELEASE-FLOW.md),
      "Promotion PR").

Not part of the gate: macOS is checked by the community after publishing;
reports become `bug` issues and are fixed forward. Draft check and
publishing follow [RELEASE-FLOW.md](RELEASE-FLOW.md), "Draft check" and
"Publish".
