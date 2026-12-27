---
name: p6-pilot
description: Use when the user mentions P6 Pilot, or asks to do something in Oracle Primavera P6 Professional on their computer (projects, XER files, schedule, baselines, EPS, layouts, PDF prints, DCMA check, P6 database). It says how to use the P6 Pilot tools, and what to do when this chat does not have them yet.
---

# P6 Pilot

P6 Pilot, by Eng. Amr Yasser, works on the Primavera P6 Professional that the user has open on their own Windows
computer. Reply in the user's language.

## If this chat has the P6 Pilot tools

Look for tools of a server named `p6-pilot` (for example `engine_status`), and search for them if tools load on
demand. If they are there, use them. Start with `engine_status` to see whether P6 is open. The user opens P6 and logs
in; never ask for the P6 password.

P6 Pilot is tested on P6 24.12. When a result has `p6VersionNote` or `notAsExpected`, or the user asks whether P6 Pilot works
with their P6 release, offer `check_compatibility`: it looks at P6's menus and windows and changes nothing. Before the first
command that changes a project on another release, advise the user to try it on a copy of a project.

When the user asks whether new versions of P6 Pilot come by themselves, call `chat_access` with action `status`. To switch
automatic updates on, call it with action `auto_update`.

## If this chat does not have them

Do not imitate them by clicking in P6 or by opening the P6 database yourself. Tell the user that P6 Pilot is
installed but not enabled in chats yet, and that this is done once:

1. In the Claude desktop app, open the **Code** tab and start a new session.
2. Write: **Enable P6 Pilot in all chats**, and agree when Claude asks.
3. Quit Claude Desktop completely (right-click its icon next to the clock, then **Quit**) and open it again.
4. Start a new chat.

If they did this already, check with them that it is a new chat in the Claude desktop app on the Windows computer that
has P6. It does not work in a browser or on a phone without that computer. A company can also block local servers in
Claude Desktop; their IT department can tell.
