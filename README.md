# claude-resume

Get back into a ticket in one command. Find the Claude Code chat you were using
for a branch, drop into the right directory on the right branch, and reopen that
conversation with a recap of where you left off.

## Why

Running two or three tickets at once means constant context switching. Coming
back to an earlier one is a chore: find the old chat with `claude --resume`,
remember which branch it was, `cd` to the right repo or worktree, check the
branch out. `claude-resume <key>` does all of that from anywhere.

## How it works

Claude Code already stores every session as a `.jsonl` under
`~/.claude/projects/<encoded-cwd>/`, and each message line records `gitBranch`
and `cwd`. So sessions are already mapped to branches and directories, no new
database required. `claude-resume` reads that back.

A small bookmark file sits on top for nicer keys (`myapp/1234`) and fast lookup.
It is an optimization, not a requirement: with no bookmark, resolution falls
back to scanning history by branch name.

Resolution order for `claude-resume <key>`:

1. **Bookmark file** (`~/.config/claude-resume/bookmarks`, tab-separated
   `key  session  cwd  branch`). The key is matched exact-first, then as a
   substring; newest matching row wins. This is the ticket-aware path.
2. **History scan** (fallback). Grep session transcripts for a `gitBranch` that
   contains the key as a substring; newest session wins. This matches by branch
   name, so it only resolves a ticket number if the branch literally contains it.

Once resolved it decides where to land (stay put, `cd` to the stored dir, or
handle a branch that is already checked out in another worktree), gets on the
branch, and reopens the chat with `claude -r <session>`, optionally nudging
Claude to confirm the branch and recap ticket / done / next before touching any
code.

## Install

```sh
git clone git@github.com:UHHHHHHHHHHHHHH/claude-resume.git
ln -s "$PWD/claude-resume/bin/claude-resume" ~/.local/bin/claude-resume
```

Make sure `~/.local/bin` is on your `PATH`.

## Usage

```sh
claude-resume <key>            # resume the chat for a ticket/branch
claude-resume <key> --here     # resume in the current dir, no cd or checkout
claude-resume <key> -n         # skip the recap nudge, just reopen

claude-resume bookmark <key>   # record (key, session, cwd, branch) from the
                               # live chat so a later resume finds it
```

`bookmark` auto-detects the current session and defaults cwd/branch to where you
run it; pass an explicit `[cwd] [branch]` to record a second repo under the same
key (multi-repo tickets).

## Companion skills

The resume loop is nicer with two Claude Code skills that create the branch and
write the bookmark for you, and open merge requests linked back to the ticket.
Those live in a separate skills repo (a personal fork of Matt Pocock's skills):

- `/start-ticket` creates the branch and calls `claude-resume bookmark`.
- `/to-mr` opens the MR with a non-closing reference to the ticket.

See [UHHHHHHHHHHHHHH/skills](https://github.com/UHHHHHHHHHHHHHH/skills).
`claude-resume` works standalone without them (history-scan needs no bookmark).

## Design

See [PLAN.md](PLAN.md) for the full design: locked decisions (no hooks), the
bookmark store, config, and the deferred multi-repo work.

## Status

Working: history-scan and bookmark resolution, worktree-aware landing, resume
with recap, the `bookmark` subcommand. Pending: a `--repo` flag with a roots
config, and phase-2 multi-repo resume driven by the tracker's linked MRs.
