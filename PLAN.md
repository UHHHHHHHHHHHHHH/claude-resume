# claude-resume

Get back into a ticket in one command. Find the Claude chat I was using for a
branch, drop me in the right directory on the right branch, and reopen that
conversation with a recap of where we left off.

## The problem

Running 2-3 tickets at once. When one goes to review I'm already on the next,
and coming back means: find the old chat with `claude --resume`, remember the
branch, cd to the right repo or worktree, check out the branch. Too many steps,
so context switches hurt.

## Key realization

No bookmark database needs building from scratch. Claude Code already stores
every session as a `.jsonl` under `~/.claude/projects/<encoded-cwd>/`, and every
message line records `gitBranch` and `cwd`. So sessions are already mapped to
branches and directories. We read that back.

A small bookmark file on top buys nicer keys (`myapp/1234`) and fast lookup,
but stays optional: if it's missing, we fall back to scanning history by branch.
The bookmark is an optimization, not a requirement.

## Locked decisions

- **No hooks anywhere.** Not the every-prompt kind, not the per-tool-call kind.
  Reason isn't raw latency, it's observability: an unmeasurable background cost
  gets blamed for every random slow moment whether or not it's the cause.
  Everything is skills + a CLI + a config file. Nothing runs behind my back.
- **Skills the model can invoke, directed not autonomous.** The model CAN invoke
  a skill (the Skill tool). Directed invocation (a CLAUDE.md pointer telling it
  to) is reliable; autonomous (description-matched) is flaky. We use directed.
- **Soft, not deterministic, is fine here.** A CLAUDE.md pointer can be forgotten
  in a long session. Accepted, because every gap degrades gracefully (see each
  piece). The only 100% path is a hook, and we ruled hooks out.

## The pieces

### 1. `/start-ticket <issue-url>`  (skill I type)

Run FROM the repo/checkout where I want the ticket to live. Rides on the URL I
paste anyway. Built around GitLab (via `glab`), but the tracker-specific bits
defer to the repo's issue-tracker doc where possible.

1. Parse the URL into `<project>/<number>`.
   Pattern: `<gitlab-host>/<ns>/<project>/-/(issues|work_items|merge_requests)/<n>`.
2. Pull the title via the tracker CLI, slugify, PROPOSE an editable branch name.
   Follow the repo's naming convention if it declares one, else a plain slug.
   Base = the repo's default branch, NOT current HEAD.
3. Create the branch (`--no-track` so a later push does not target the base).
4. Write the bookmark: `<project>/<number> -> session_id, cwd, branch`.

The bookmark write is the point; making the branch is what gives us a branch to
record. Reliable because I invoke it.

Skill prose handles the judgment steps (parse URL, fetch ticket, propose
branch). The bookmark write is deterministic mechanics (session-id discovery,
tab-separated append) and does NOT live as prose the model re-derives each time.
It collapses into one command the skill runs:

    claude-resume bookmark <project>/<number>

which figures out session id, cwd, and current branch itself. (Built.)

### 2. `/to-mr`  (skill I type, sibling to `to-issues` / `to-prd`)

Owns merge-request creation so the linking discipline lives in one generic,
distributable place instead of bolted onto the tracker doc. Carries only the
discipline; every concrete command comes from the repo's issue-tracker doc.

1. Create the MR from the current branch (via the tracker CLI).
2. ALWAYS reference the issue with a NON-CLOSING mention (`myapp#1234` or full
   URL, NOT `Closes`). That links it as a related MR, queryable later, WITHOUT
   auto-closing the ticket on merge. Use the cross-project reference form when
   the MR's repo differs from the issue's project.
3. Seed title/description from the ticket.
4. Draft mode (`/to-mr draft`) for opening the MR mid-work.

Gap if skipped: an MR made by hand or in the UI stays unlinked, so the tracker
won't surface that branch on the issue. Falls back to local bookmark / history
scan.

### 3. `claude-resume <key>`  (CLI on PATH)

1. Resolve `<key>` in the bookmark file. No match -> scan session history for a
   branch matching the key/substring, newest wins.
2. Decide where to land, via `git worktree list`:
   - Branch already checked out in a worktree -> PROMPT:
     `[c] cd there  [s] resume chat here, leave my tree alone  [q] quit`
     (default `c`). Git refuses to check out a branch live in another worktree,
     so this case is handled, not bypassed.
   - Branch free and I'm already in a checkout of the same repo -> stay, checkout
     here.
   - Somewhere unrelated -> cd to the bookmark's stored dir, or with `--repo`,
     the main checkout found via the roots config, and checkout there.
3. Reopen: `claude -r <session_id> "<recap nudge>"`. The nudge has Claude confirm
   the branch and recap ticket / done / next, without writing code until I
   confirm. `-n` skips it.

## Bookmark store

One line per `(key, session, cwd, branch)`. Append/update, newest wins. Allow
MORE THAN ONE row per key, that is the multi-repo forward-compat (N=1 today).

    myapp/1234   307cbd65-...   ~/code/myapp   feature/some-slug

## Config

Derive, don't declare. A ticket URL is "mine" when its host matches a remote I
push to and its project matches a repo I have locally. So the host, the project
names, and the upstream exclusion all come from git. Nothing is hardcoded.

The one real setting: root dirs, only needed so `--repo` can find a project's
main checkout when I'm somewhere unrelated.

    # ~/.config/claude-resume/config
    roots = ~/code ~/projects

## Deferred: multi-repo tickets (phase 2)

A ticket can mean a branch in the app repo plus one in an API repo plus one in a
dependency repo. Don't track that as local state, make the tracker the source of
truth:

- Ask the tracker for the MRs linked to the issue (`related_merge_requests` /
  `closed_by`, which can span projects). `/to-mr`'s non-closing mention is what
  puts them there.
- Each MR gives `(project, source_branch)`. That's the cross-repo branch set.
- For each branch, the history-scan finds the Claude session that worked it.
- Resume then offers/restores each repo's checkout + chat.

Distribution prerequisite: only the app repo has an issue-tracker doc today; the
dependency repos have none. The MR-linking itself rides in the generic `/to-mr`
skill (linked everywhere), so the rule travels regardless. Broader per-repo
tracker context still wants scaffolding via the existing `setup-matt-pocock-skills`
skill, run per repo. No new distribution tooling to build.

## Dependency-repo isolation: worktrees

The pattern here is specific to one local setup but the shape generalizes to any
app that mounts sibling repos into itself.

**Problem.** An app repo can mount local dependency repos into the running app
via volume mounts. Those mounts point at a SINGLE dependency checkout. When the
app runs from two places at once (a main checkout and a parallel worktree), and
both mount the same dependency checkout, whichever one last checked out a
dependency branch wins, and the other is now running the wrong dependency code.
Worse, `claude-resume` on the worktree's ticket would `git checkout` the
dependency branch and yank it out from under the main checkout that is live on
it.

**Rule.** A running app and its mounted dependencies are one isolation unit. The
main checkout keeps the canonical dependency checkouts. The parallel worktree
uses its OWN dependency checkouts, as git worktrees, so nothing it does touches
the main checkout's dependencies.

**Permanent, one-time setup.** The parallel worktree is permanent (no third one
planned), so the dependency side is permanent too: one linked worktree per
dependency repo under a fixed folder, mounted once and never rewired.

    ~/code/worktree-deps/<dep-repo>          # a linked worktree
    git -C ~/code/<dep-repo> worktree add ~/code/worktree-deps/<dep-repo>

The worktree's (local-only) compose file points its dependency mounts at
`~/code/worktree-deps/<dep>` ONCE, at setup. After that the mount never changes;
only the branch checked out inside the worktree changes per ticket. One ticket
is active in the worktree at a time, so a single dependency worktree flipping
branches is fine, same as the app worktree itself.

**The skill adapts, it does not own the structure.** `/start-ticket` and
`claude-resume` do not encode the exact layout. They go with the flow:

- Ticket needs a dependency branch and the worktree already exists -> just
  create/checkout the branch there, bookmark that path as the dependency row's
  cwd.
- It does not exist yet -> Claude offers to set it up (add the worktree, remind
  to point the compose mount at it), then proceeds. One time per dependency repo.

So the behaviour degrades gracefully whether or not the setup is in place, and
there is no subcommand and no per-ticket mount editing. Just start-ticket +
resume checking out the right branch in a worktree that is already there.

**How resume stays safe.** The bookmark's dependency-repo row stores the
worktree path as its cwd, never the shared checkout. Resuming a worktree ticket
checks out / lands in the isolated worktree and cannot disturb the main checkout.
The resolver's existing "branch already checked out in another worktree" prompt
covers any leftover collision instead of a blind checkout.

## Context (so a fresh agent has it)

- `issue-tracker.md` is NOT native to Claude Code. It's part of the Matt Pocock
  skills setup: `setup-matt-pocock-skills` scaffolds a per-repo `issue-tracker.md`
  that resolves the generic "issue tracker" the other skills talk to.
- The real workflow can be two-project: tickets intake in one tracker project,
  then move to the code repo's project for dev.
- So a pasted URL may point at the intake project while work happens in the code
  repo. The bookmark key (ticket's home project) and stored cwd (where I worked)
  are already decoupled, so this is fine.

## Verified facts

- Sessions record `gitBranch` + `cwd` per message line (basis of history-scan).
- Hooks can NOT invoke skills; only add non-deterministic `additionalContext`.
  (Plus we ruled hooks out entirely.)
- The model CAN invoke skills via the Skill tool; directed (CLAUDE.md) beats
  autonomous (description match).
- Non-closing issue mention links without auto-close (~90%); that it also
  populates the issue's `related_merge_requests` API field (~80%, verify).
- `claude -r <id> "<prompt>"` prompt injection works (proven by the recap nudge
  landing on a real resume).

## Open (non-blocking, defaults in parens)

1. Issue vs MR key collision: `myapp/#1234` (issue) vs `myapp/!1234` (MR), bare
   `1234` matches either and asks if both exist. (Do this.)
2. Recap nudge: default on, `-n` to skip. (On.)
3. Bookmark file location + format. (`~/.config/claude-resume/`, TSV.) (Done.)
4. Final names: `claude-resume`, `/start-ticket`, `/to-mr`. (Keep.)

## Build order

1. `git init`, drop this plan in.
2. `claude-resume` against the EXISTING bookmark-less world: resolve by
   history-scan, landing logic, resume. Proves the hard part end to end. (Done.)
3. Bookmark file + reader, wire as the fast path ahead of the scan. Includes
   the `bookmark` subcommand; swap `/start-ticket`'s prose step 5 for it. (Done.)
4. `/start-ticket`: parse URL, fetch title, make branch, write bookmark. (Done.)
5. `/to-mr`. (Done.)
6. Config + `--repo` / `--here` / `-n` flags. (`--here` / `-n` done; `--repo` +
   roots config pending.)
7. Phase 2: tracker linked-MR enrichment + per-repo scaffolding + dependency
   worktrees.
