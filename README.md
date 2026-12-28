# P6 Pilot MCP Local Server by Eng. Amr Yasser

**P6 Pilot** connects Claude (Claude Code and Claude Desktop chats) to **Oracle Primavera P6 Professional** on your own computer. It reads
your P6 database and drives the P6 window you have open, in the background, without taking over your screen.

## What it does

- Open projects and layouts; tree views, sorting and column setups
- Import XER (new project or update existing) and export XER
- Schedule (F9), with a new data date if you give one; baselines (assign, unassign, move); EPS and project organisation
- Print layouts to PDF, and tell you when P6 cut off lines of the header or footer
- DCMA 14-point schedule quality check
- Compatibility check: which tools can work on your P6 release (part of the setup on releases other than 24.12)
- Read-only database queries

Prints and exports go to **Documents > P6 Pilot**, unless you name another folder.

## Safety

- Never logs in to P6. You open P6 and log in yourself.
- Never writes P6 tables with SQL. Every change goes through P6's own screens.
- Backs up the database before every change and keeps the backup if anything fails. (A rename takes no backup: renaming back
  undoes it.)
- Shows what will change and waits for your yes before updating a project from a file, moving a project to Trash,
  deleting an empty EPS or restoring a backup.
- Projects are never deleted. They are moved to a **Trash** EPS instead.

## Requirements

- Windows 10/11
- Oracle Primavera P6 Professional (Standalone, SQLite database), in English, open and logged in
- P6 release: tested on 24.12. Releases 15.1 to 26 were tried in a simulation only: see [P6 releases](P6_VERSIONS.md)
- The Claude desktop app, or the `claude` CLI (Claude Code only)

## Install

You install P6 Pilot once. It then works in Claude Code and in the chats of the Claude desktop app.

### 1. Add the plugin

Do it yourself, or let Claude Code do it: the result is the same.

**In the Claude desktop app**

1. Open **Customize > Plugins**. Use **Plugins**, not **Connectors**: this link is not a connector address.
2. Select **Add marketplace** and enter:

   ```
   https://github.com/EngAmrYasser/p6-pilot
   ```

3. Open **P6 Pilot** in the marketplace **p6-pilot** and select **Install**.

**With Claude Code**

In the **Code** tab of the Claude desktop app, or in a terminal with the `claude` CLI, write to Claude:

> Install the P6 Pilot plugin from github.com/EngAmrYasser/p6-pilot. Follow the steps for Claude Code in its README.

Claude may answer that it cannot install a program from an author it cannot check: P6 Pilot has no digital signature. Then add it
yourself in **Customize > Plugins**, as above.

#### Steps for Claude Code

1. Add the marketplace and install the plugin:

   ```
   claude plugin marketplace add EngAmrYasser/p6-pilot
   claude plugin install p6-pilot@p6-pilot
   ```

2. Finish the installation (PowerShell). This puts P6 Pilot into the chats of the Claude desktop app too, and prints what to tell
   the user:

   ```powershell
   & (Get-ChildItem "$HOME\.claude\plugins\cache\p6-pilot\p6-pilot\*\server\p6-pilot\p6-pilot.exe" | Sort-Object LastWriteTime | Select-Object -Last 1).FullName --setup
   ```

Claude Code installs only its own part; that is why there is a step 2. It copies P6 Pilot to `%LOCALAPPDATA%\P6Pilot` and adds one
entry, `p6-pilot`, to Claude Desktop's settings file. Nothing else in that file changes, and a backup is kept next to it. If step 2
is left out, P6 Pilot does the same when the next Claude Code session starts, and says so.

This way needs Git for Windows; without it, use **Customize > Plugins**. The download is about 25 MB. If it is stopped after 2
minutes on a slow connection, set the environment variable `CLAUDE_CODE_PLUGIN_GIT_TIMEOUT_MS` to `600000` and try again.

### 2. Start

1. Open P6 Professional, log in yourself, and open a project (best a small one).
2. Quit Claude Desktop completely (right-click its icon next to the clock, then **Quit**) and open it again.
3. Start a new chat, or a Claude Code session, and ask, for example: *"Show me the projects in P6."*

The first time, Claude asks for your email (to receive updates and fixes) and, optionally, your company. P6 Pilot needs the email
before its first command, and asks for it only once. Claude may offer an address that it knows; P6 Pilot gets it only after your
yes. In the same message Claude tells you that new versions come by themselves, unless you do not want that (see
[Updates](#updates)). The P6 database is found automatically from P6's own settings; to use another one, tell Claude the path of
its `.db` file.

Only if your P6 is not release 24.12: Claude also asks whether P6 Pilot may check which of its commands work on it. For about 2
minutes (more with a big project), P6's menus and windows open and close by themselves; do not use P6 meanwhile. Nothing is
changed, and you can say no.

### If a chat does not have P6 Pilot

1. Quit Claude Desktop completely (right-click its icon next to the clock, then **Quit**), open it again and start a new chat.
2. If it is still missing: in the **Code** tab, start a new session and write: **Enable P6 Pilot in all chats**. Agree when Claude
   asks, then do step 1 again.

A company can block local servers in Claude Desktop; the IT department can tell.

Commands from different chats take turns: P6 Pilot runs one at a time.

## Updates

New versions are published here, and P6 Pilot downloads them itself, once you have agreed to that. Claude asks you together with
your email.

While Claude is open, P6 Pilot looks at this repository every few hours. It downloads a new version in the background (about
25 MB) into `%LOCALAPPDATA%\P6Pilot`, and starts it there once to see that it runs on your computer. The new version is used
from the next start of Claude on. If it does not run on your computer, the version you have goes on.

So now and then, quit Claude Desktop completely (right-click its icon next to the clock, then **Quit**) and open it again.

- To change this later, write to Claude: **Turn off automatic updates of P6 Pilot**, or **Turn on automatic updates of P6
  Pilot**.
- Claude's list of plugins goes on showing the version that you installed. To see the one that runs, ask Claude for the status
  of P6 Pilot.
- Claude has switches of its own for the plugin. You do not need them: **Sync automatically** for the marketplace **p6-pilot** in
  **Customize > Plugins**, and in Claude Code the one under `/plugin` > **Marketplaces** > **p6-pilot**. P6 Pilot sets the one in
  Claude Code together with its own. If you switch that one off, P6 Pilot does not download new versions either.

### Update by hand

Versions 1.0.5 and older cannot do the above: update them once by hand. Do the same if your company blocks the download. P6 Pilot
tells you when your version stays behind.

- Added in **Customize > Plugins**: select **Check for updates** for the marketplace **p6-pilot** there.
- Added with the `claude` CLI: run

  ```
  claude plugin marketplace update p6-pilot
  claude plugin update p6-pilot@p6-pilot
  ```

- Uploaded as a file: remove it, and add it as described above.

Then quit Claude Desktop completely and open it again.

## Remove

- Added in **Customize > Plugins**: uninstall it there.
- Installed with Claude Code: write **Remove P6 Pilot from all chats**, then uninstall it with
  `claude plugin uninstall p6-pilot@p6-pilot`. (If you only uninstall it, P6 Pilot takes itself out of the chats soon after.)

Then quit Claude Desktop completely and open it again. If the folder `%LOCALAPPDATA%\P6Pilot` is still there, you can delete it.

## Licences

P6 Pilot contains free software by others, for example Python. The licences are in
[THIRD_PARTY_LICENSES.txt](plugins/p6-pilot/server/p6-pilot/THIRD_PARTY_LICENSES.txt).
