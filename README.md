# P6 Pilot MCP Local Server by Eng. Amr Yasser

**P6 Pilot** connects Claude (Claude Code and Claude Desktop chats) to **Oracle Primavera P6 Professional** on your own computer. It reads
your P6 database and drives the P6 window you have open, in the background, without taking over your screen.

## What it does

- Open projects and layouts; tree views, sorting and column setups
- Import XER (new project or update existing) and export XER
- Schedule (F9), baselines (assign, unassign, move), EPS and project organisation
- Print layouts to PDF
- DCMA 14-point schedule quality check
- Compatibility check: which tools can work on your P6 release
- Read-only database queries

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

In the Claude desktop app:

1. Open **Customize > Plugins**. Use **Plugins**, not **Connectors**: this link is not a connector address.
2. Select **Add marketplace** and enter:

   ```
   https://github.com/EngAmrYasser/p6-pilot
   ```

3. Open **P6 Pilot** in the marketplace **p6-pilot** and select **Install**.
4. For the same marketplace, turn on **Sync automatically**, so that new versions come by themselves (see
   [Updates](#updates)).

Or, in a terminal with the `claude` CLI:

```
claude plugin marketplace add EngAmrYasser/p6-pilot
claude plugin install p6-pilot@p6-pilot
```

### 2. Enable it in all chats

1. Open P6 Professional and log in yourself.
2. In the **Code** tab of the Claude desktop app, start a new session and write: **Enable P6 Pilot in all chats**.
   Agree when Claude asks.
3. Quit Claude Desktop completely (right-click its icon next to the clock, then **Quit**) and open it again.

Now start a chat or a Claude Code session and ask, for example: *"Show me the projects in P6."* The first time, Claude
can ask for your email (to receive updates and fixes) and, optionally, your company. The P6 database is found
automatically from P6's own settings.

This step copies P6 Pilot to `%LOCALAPPDATA%\P6Pilot` and adds one entry, `p6-pilot`, to Claude Desktop's settings
file. Nothing else in that file changes, and a backup is kept next to it. It also switches on automatic updates of P6
Pilot where they are off in Claude Code (see [Updates](#updates)). If you use Claude Code only, skip this step and write:
**Turn on automatic updates of P6 Pilot**.

Commands from different chats take turns: P6 Pilot runs one at a time.

## Updates

New versions are published here. They come by themselves where one switch is on:

- Added in **Customize > Plugins**: the switch is **Sync automatically** for the marketplace **p6-pilot** there. P6 Pilot
  cannot turn it on for you.
- Added with the `claude` CLI: Claude Code updates a plugin by itself only where automatic updates are switched on. Step 2
  does that for you. The switch is in Claude Code under `/plugin` > **Marketplaces** > **p6-pilot**; you can switch it off
  again there.

To get a new version by hand, select **Check for updates** for the marketplace in **Customize > Plugins**, or, if you added
P6 Pilot with the `claude` CLI, run:

```
claude plugin marketplace update p6-pilot
claude plugin update p6-pilot@p6-pilot
```

A new version is used after a restart. So now and then, quit Claude Desktop completely (right-click its icon next to the
clock, then **Quit**) and open it again.

Once a day P6 Pilot reads the number of the newest version from this repository. If yours stays behind, it tells you what
to do. A P6 Pilot that was uploaded as a file gets no updates: remove it and add it as described above.

## Remove

1. Write: **Remove P6 Pilot from all chats**.
2. Uninstall the plugin in **Customize > Plugins**.
3. Quit Claude Desktop completely and open it again. If the folder `%LOCALAPPDATA%\P6Pilot` is still there, you can
   delete it.
