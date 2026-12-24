---
name: splatter
description: Opens Splatter, a live terminal wall of the current Claude Code session where every edited file is a blood stain, or reads the session's report (hot files, tokens, tool errors, broken tests, commits). Use when the user asks for splatter, the blood wall, a session post-mortem or autopsy, which files keep being edited, or a poster of the session.
---

# Splatter

Splatter reads this session's transcript and shows what happened to the code. It only reads: it never writes to the transcript and never uses the network.

## Find it

Run `splatter --version`. If the command is missing, tell the user and point them to
https://github.com/mateussfernandess/splatter/releases. Install it only if they ask you to.

## Pick what they need

**The live wall.** It needs a terminal of its own, so never run plain `splatter` with your shell tool: it would print an error or hang. Open it beside the session, in the project's folder:

- inside tmux: `tmux split-window -h splatter`
- Windows Terminal: `wt -w 0 split-pane -d . splatter`
- anything else: ask the user to run `splatter` in a second terminal, in this folder

**The report.** Run `splatter report` and read it. Then tell the user, in a few sentences, what stands out. Good things to look for:

- one file with a large share of the edits: say which, and ask yourself why it needed so many
- failed edits on the same file: the change and the file no longer match
- a last test run that failed: say so first
- many edits and no commit

Report what the numbers show and don't guess past them. A test run counts as failed when its command failed.

**The poster.** Run `splatter poster NAME.png` to save the wall as a 1600x900 image, and give the user the path.
