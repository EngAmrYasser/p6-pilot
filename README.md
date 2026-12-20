# P6 Pilot MCP Local Server by Eng. Amr Yasser

**P6 Pilot** connects Claude Code to **Oracle Primavera P6 Professional** on your own computer. It reads
your P6 database and drives the P6 window you have open, in the background, without taking over your screen.

## What it does

- Open projects and layouts; tree views, sorting and column setups
- Import XER (new project or update existing) and export XER
- Schedule (F9), baselines (assign, unassign, move), EPS and project organisation
- Print layouts to PDF
- DCMA 14-point schedule quality check
- Read-only database queries

## Safety

- Never logs in to P6. You open P6 and log in yourself.
- Never writes P6 tables with SQL. Every change goes through P6's own screens.
- Backs up the database before every change and keeps the backup if anything fails.
- Projects are never deleted. They are moved to a **Trash** EPS instead.

## Requirements

- Windows 10/11
- Oracle Primavera P6 Professional (Standalone, SQLite database), open and logged in
- Claude Code (the Code tab of the Claude desktop app, or the `claude` CLI)

## Install with Claude Code

Paste this repository's link into Claude Code and ask it to install P6 Pilot, or run:

```
claude plugin marketplace add Amr0550/p6-pilot
claude plugin install p6-pilot@p6-pilot
```

Inside a Claude Code session the same commands are `/plugin marketplace add Amr0550/p6-pilot`
and `/plugin install p6-pilot@p6-pilot`.

Then:

1. Start a new session.
2. Open P6 Professional and log in yourself.
3. Ask Claude, for example: *"Show me the projects in P6."* The first time, Claude asks for your
   email (to receive updates and fixes) and, optionally, your company.

The P6 database is found automatically from P6's own settings.

Updates are published here. Turn on **auto-update** for this marketplace to receive them
automatically.
