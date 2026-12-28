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

P6 Pilot needs the user's email once, before its first command. When a result has `p6pilot_register`, ask for the email and,
optionally, the company, tell them in the same message what it says about new versions, call `register_user`, then go on with
what the user asked for. If you know their address, offer it: a yes is enough. Never use one without their word.

P6 Pilot is tested on P6 24.12. On another release (`p6VersionNote`):

- The setup ends with a check, `check_compatibility`: P6's menus and windows open and close by themselves for about 2 minutes,
  nothing is changed, and the user should not use P6 meanwhile. When a result has `p6pilot_check`, ask the user for it as it
  says, and run it after their yes. Offer it too when they ask whether P6 Pilot works with their P6, or when a result has
  `notAsExpected`.
- Before the first command that changes a project, advise the user to try it on a copy of a project.

P6 Pilot downloads its own new versions from its GitHub repository if the user has agreed to that; they are used after Claude was
quit completely and opened again. When the user asks about it, call `chat_access` with action `status`. To switch it on or off,
call it with action `auto_update` or `no_auto_update`.

## If this chat does not have them

Do not imitate them by clicking in P6 or by opening the P6 database yourself. Tell the user that P6 Pilot is
installed but this chat does not have it yet, and what to do, once:

1. Quit Claude Desktop completely (right-click its icon next to the clock, then **Quit**), open it again and start a new
   chat.
2. If it is still missing: open the **Code** tab, start a new session, write **Enable P6 Pilot in all chats**, and agree when
   Claude asks. Then quit Claude Desktop completely, open it again and start a new chat.

If they did this already, check with them that it is a new chat in the Claude desktop app on the Windows computer that
has P6. It does not work in a browser or on a phone without that computer. A company can also block local servers in
Claude Desktop; their IT department can tell.
