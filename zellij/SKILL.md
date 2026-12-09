---
name: zellij
description: "Use BEFORE running any `zellij` command from the shell: listing or inspecting sessions, tabs and panes, creating sessions or tabs, running commands in a session, typing into a pane, or reading pane output."
tags: [zellij, terminal, agents]
---

# Driving zellij from the shell

Check `$ZELLIJ` first. If it's non-empty (inside zellij it's usually `0`), you're inside session `$ZELLIJ_SESSION_NAME`, in pane `terminal_$ZELLIJ_PANE_ID`; never type into that pane. If it's empty, you're outside, and commands without `-s` fail with "Please specify the session name". Either way, always pass `-s <session>` as a top-level flag (`zellij -s NAME action ...`, `zellij -s NAME run ...`) so the target is explicit.

## Sessions

- List live sessions: `zellij ls -n | grep -v EXITED | awk '{print $1}'`.
  - `zellij ls` without `-n` contains colour codes. `zellij ls -s` (short output, unrelated to the `-s <session>` flag) still includes dead sessions.
  - `EXITED` sessions are not running. Actions against them fail with "Session not found".
- Create a detached session: `zellij attach -b NAME`. Use a name not already in `zellij ls -n` (an `EXITED` name would be resurrected instead).
- Remove a session you created: `zellij kill-session NAME; zellij delete-session NAME 2>/dev/null` (kill alone sometimes leaves it resurrectable). Never kill sessions you didn't create.
- Check whether anyone is attached: `zellij -s NAME action list-clients` (no rows = no client).

## Inspecting

- Always use `zellij -s NAME action list-panes -a` (or `-a -j` for JSON, where the pane ID is `terminal_<id>` when `is_plugin` is false). It shows tab, pane ID, command, cwd and focus. Plain `list-panes` omits the tab, and titles like "Pane #1" are not unique.
- Ignore plugin panes (`plugin_*`: tab-bar, status-bar, bars, "About Zellij") unless asked.
- Terminal pane IDs in a tab: `list-panes -a | awk '$3=="TABNAME" && $4 ~ /^terminal_/ {print $4}'` (columns are whitespace-split, so use `-j` if tab names contain spaces).
- Your own tab (inside zellij): `list-panes -a -j | jq '.[] | select(.id==(env.ZELLIJ_PANE_ID|tonumber) and (.is_plugin|not)) | .tab_id'`. Every JSON pane entry carries `tab_id` and `tab_name`.
- Tabs: `list-tabs` gives `TAB_ID` and `POSITION`. Target tabs by `--tab-id`, not by switching to them: `go-to-tab` and `current-tab-info` act on a client's view and do nothing useful when no client is attached.

## Reading a pane

`zellij -s NAME action dump-screen -p terminal_N` prints the viewport to stdout (`--full` for scrollback, `--path FILE` to save). Never use a positional file argument, and never omit `-p`: the focused pane may be a plugin pop-up. Strip blank lines and look at the tail; shell banners can fill most of the screen.

## Running commands and typing

Never type into "whatever is focused". Background sessions often open a floating "About Zellij" plugin that holds focus and swallows keystrokes.

- Type into a specific pane: `write-chars -p terminal_N 'cmd'` then `send-keys -p terminal_N Enter`.
- Multi-line input (code into a REPL, long prompts into an agent TUI): `paste -p terminal_N "$TEXT"` then `send-keys -p terminal_N Enter`. Bracketed paste keeps the text exact; typing it line by line gets mangled by auto-indent and early submits. For a Python REPL, end the pasted block with a blank line.
- Run a command in a new pane of a given tab: `zellij -s NAME run --tab-id ID -n LABEL --cwd DIR -- cmd args`. Prints the new pane ID. Works without an attached client. Always pass `--cwd`; otherwise the pane starts in the session's original directory, not yours.
- Wait for a command without polling: run it with `zellij -s NAME run --block-until-exit ...` as a **background** shell command, so you wake once, when it exits. It exits with the command's exit code (`--block-until-exit-success` / `-failure` wait for one outcome only). It doesn't print the pane ID, so give it a unique `-n LABEL` and find the pane afterwards by `.title == "LABEL"` in `list-panes -a -j`.
- Check a finished pane after the fact: in `list-panes -a -j`, the entry with `.id == N` (a number; `run` IDs are `terminal_N`) and `.is_plugin == false` has `"exited": true` and `"exit_status": N`. Plugin IDs can collide, hence the `is_plugin` filter.

## Creating tabs

`zellij -s NAME action new-tab ...` **silently does nothing when no client is attached** (all `attach -b` sessions). It still prints an ID and exits 0. After any `new-tab`, confirm with `list-tabs`.

If there's no client, attach a temporary one, create the tab, then detach it:
```sh
script -q /dev/null sh -c 'stty cols 200 rows 50; exec zellij attach NAME' >/dev/null 2>&1 & P=$!; sleep 2
zellij -s NAME action new-tab -n logs -- sh -c 'cmd'
sleep 1; kill $P
zellij -s NAME action list-tabs   # confirm; if missing, retry with a longer sleep
```
The `stty` sets the tab's size; without it the tab is 80x24.
For a brand-new session you can instead define the tabs up front in a layout:
```kdl
layout {
  tab name="shell" { pane; }
  tab name="server" { pane command="sh" { args "-c" "npm run dev"; }; }
}
```
`zellij attach -b NAME options --default-layout /path/layout.kdl`

## Verify

zellij actions exit 0 even when they did nothing. After each change, re-run `list-tabs` / `list-panes -a` or `dump-screen -p` to confirm.
