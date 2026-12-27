# P6 releases

P6 Pilot is built and tested on **Oracle Primavera P6 Professional 24.12**. On another release it looks for what has another name or
another place, and says so when it does not find it.

| P6 | Status | Known from |
|---|---|---|
| 26 | Simulated | Oracle's help |
| 25 | Simulated | Oracle's help |
| 24.12 | **Tested** | the real P6 |
| 23 | Simulated | Oracle's help and pictures |
| 22 | Simulated | Oracle's help and pictures |
| 21 | Simulated | Oracle's help |
| 20 | Simulated | Oracle's help and pictures |
| 19 | Simulated | Oracle's help |
| 18 | Simulated | Oracle's help and pictures |
| 17 | Simulated | Oracle's help and pictures |
| 16.2 | Simulated | Oracle's help |
| 16.1 | Simulated | Oracle's help and pictures |
| 15.2 | Simulated | Oracle's help |
| 15.1 | Simulated | Oracle's help and pictures |

- **Tested**: P6 Pilot was used on the real P6 of this release.
- **Simulated**: the P6 Pilot commands ran on a stand-in for P6 with the menus and windows of this release, written from Oracle's
  published help and feature list and from published pictures. This shows how P6 Pilot behaves when a menu or a window differs.
  It is **not** a test on the real release.
- Releases that are not in the table were not tried.

## What differs from 24.12 where P6 Pilot works

| P6 | Difference | What P6 Pilot does |
|---|---|---|
| from 26.4 | A 'Help Us Improve' survey can show after the log-in | It does not answer it: it asks the user to close it, and works after that. |
| from 25.10 | Maintain Baselines > Add can convert several projects at once, so the option has another text | It finds the option by its first word, Convert: the exact text was not seen. |
| until 22.5 | Assign Baselines has five drop-down lists instead of fields with a '...' button | It chooses the baseline in the list by its name. |
| until 20.5 | The Schedule window has one data date box, without 'All Projects use their own data date' and 'Apply selected data date to all open projects' | It writes the new data date in that box. |

The other known differences are in menu items that P6 Pilot does not use.

## Check your own release

On a release other than 24.12, this check is the last step of the setup: Claude asks you once, when P6 is open with a project in
it. To run it again, open a small project in P6 and ask Claude: **"Check whether P6 Pilot works with my P6."**

The check opens the menus and windows that P6 Pilot uses, looks for what it needs in them, and closes them with Cancel. It changes
nothing in your projects, and compares the database before and after. It takes about 2 minutes, more with a big project; do not use
P6 meanwhile. The answer lists:

- the tools that find everything they need,
- the tools that cannot work on your release, and what they did not find,
- what could not be looked at, for example because no project is open.

Some windows show only in the middle of a command, so the check cannot see them: the last pages of the Import wizard, the copy
options after Paste, the list of projects to convert to a baseline, the header and footer text editor, and the Print window.

On a release that is not tested, run a command on a **copy of a project** first, and look at the result in P6.

## What P6 Pilot does on another release

- It decides by what it sees in P6, not by the release number.
- A menu item, a button or a window that is not where 24.12 has it is looked for by its name, and in the toolbar or the menu. It is
  used only when exactly one thing fits.
- When nothing fits, or more than one thing does, the command stops, says what it expected and what it found, and saves nothing more.
- P6 shows only the menu commands that you used lately. P6 Pilot opens the whole menu to find the others, on every release.
- Every change is checked in the database afterwards, as on 24.12. When a check fails, the backup is kept.

## What P6 Pilot needs

| Needed | For |
|---|---|
| Windows 10 or 11 | everything |
| P6 Professional, Standalone, with an SQLite database, open and logged in by you | everything |
| P6 in English | everything that works in the P6 window |
| In the Projects view, Project ID in the first column and Project Name in the second | opening, moving, copying and renaming projects |
| An unlocked screen (Windows gives no clipboard while it is locked) | moving and copying projects and EPSs, Trash |
| The printer Microsoft Print to PDF | printing to PDF |

P6 EPPM (web) and databases on Oracle or SQL Server are not supported.
