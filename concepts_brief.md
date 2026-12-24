# rusty_fuse: a mounted virtual markdown wiki

* **Author:** baileyrd (drafted with Claude)
* **Date:** 2026-12-24

## Overview

The goal, in the author's words: "Fuse is a standard application in Linux that I want to cross port for windows as well but also to use for a virtualized file manager like with the virtualized markdown application, and things similar to this. Like instead of an LLM wiki of markdown it could be the virtualized markdown wiki."

Working hypothesis: `rusty_fuse` mounts the owner's own backends on Linux (raw FUSE) and Windows (optional WinFsp driver) and ships as one installable program. Its first use is a markdown wiki. Pages are stored in a database, or rendered from sources such as remind-me, and the owner, agents and editors use them as ordinary `.md` files. It succeeds if one command mounts it and it replaces a folder of LLM-written markdown.

"Cross-port FUSE" is read as *your backends run on both systems*, not *run third-party FUSE programs on Windows*. WinFsp already has a FUSE-compatible layer for the second.

## Analysis

Seven review lenses read the code at `Rusty-Mill/rusty_mill` `852f939`. Nothing was run or benchmarked. Paths are under `crates/libs/storage/`.

### Already built

The port trait, Linux and WinFsp adapters, a writable SQLite document store with history (`rusty_vmd_sqlite`), a mount backend for it (`rusty_fuse_vmd`), folder import and export, a real-plus-virtual union, and sync of ADR reports from remind-me. The missing part is mostly the product around these, not a new filesystem layer.

### Objections, strongest first

1. **A folder export may be enough.** For pages that are mostly read, a timed export to a plain folder works on every system with no driver and no daemon. A mount earns its place only for content rendered fresh on read, or for edits kept with history.
2. **There is nothing to install.** The only mounts are `cargo run --example mount_vmd`. It unmounts when stdin closes, so a background service would exit at once. Ending the process loses open drafts.
3. **Agents can overwrite each other without notice.** Conflict detection runs from open-for-write to commit. An agent that reads, thinks, then opens and saves replaces a newer version silently (history keeps it). From reading the code, a temporary file whose name is not on the scratch list also skips the base check when renamed over a page.
4. **Failed saves are hard to see.** WinFsp can report success for a refused close. Conflicts, recovery files and failures are reported at unmount, or once without a path.
5. **Listing cost grows with the wiki.** Name lookups list the whole store, the SQLite query filters every revision row, file sizes need the body or a render, and one lock guards the store. Agents running `rg` walk everything.
6. **remind-me is not connected.** `sync_adr` and `cli_fetch` have no caller outside tests, cover ADRs only, and leave pages deleted upstream in place.
7. **Windows is blocked on paper.** The default Windows build mounts nothing (D1176), and the interim answer to Q1036 bars distributing a WinFsp-enabled build until its licence is settled.
8. **No editor or agent tool has been run against a mount** (`writable-mount.md`).
9. **Upgrade is one-way.** A writable open moves the database to format 2 before mounting, and older builds then refuse it.

### Contradictions and ways around them

| Trade-off accepted today | Possible way around | Cost |
|---|---|---|
| Plain files, or safe concurrent editing | Merge non-overlapping edits from the draft's base | A clean text merge can still be wrong. Changes D1109 |
| Fresh listings, or fast ones | An index of paths and sizes, rebuilt when the store changes | Memory, and it must notice other writers |
| Offline reads, or current reports | Serve the last snapshot and refresh beside the mount, showing its age | A second loop to run |
| One revision per save, or surviving a crash | A small draft journal replayed on mount | Extra writes and plaintext on disk |

**Ideal end state:** `mount <store> <point>`. Unchanged tools see a folder, no save is lost or diverted without notice, and source pages stay current on their own.

## Candidate features

None of these duplicates cards #1938–#1946, though F9 extends #1939 from the union to ordinary drafts.

| # | Feature | Answers objection |
|---|---|---|
| F1 | One app: `mount`, `unmount`, `status`, `import`, `export`, `log`, `restore`; background run; clean shutdown | 2 |
| F2 | Persistent log, plus `reports/status.md` listing conflicts, recovery files, render failures and snapshot ages | 4 |
| F3 | A stated multi-writer rule, then read-version tracking or merge | 3 |
| F4 | Source refresh: wire up ADR sync, then other remind-me pages, read-only and dated | 6 |
| F5 | A page-count and latency target, then a store index if measurements call for it | 5 |
| F6 | Backlinks and broken links as rendered reports | Wiki, not just a folder |
| F7 | `reports/changes.md`: what changed, newest first, so agents need not rescan | Agent token cost |
| F8 | Read-only mount of the wiki as of a past time (`--at`) | History |
| F9 | Draft journal | 2 |
| F10 | `inbox/`: a file saved there is submitted to remind-me | New write path; last |

### Order of work

The author chose to test a plain folder against a mount first (2026-12-24).

1. The one-week folder test below.
2. Only if the test shows a need: F1 on Linux, read-only, with logging.
3. Record what your editors and agents do when saving; then writable, with F2 and F3.
4. F4.
5. F6 and F7, with F5 as measurements require.
6. Windows packaging, once Q1036 is answered.

### The folder test

remind-me's wiki is already a folder of plain `.md` files, by default `~/.remind-me/wiki` (or `REMIND_ME_WIKI_DIR`) on the machine running remind-me. The files are the source of truth; the database index is rebuilt from them. It also has `[[links]]` and full-text search, so there is nothing to build for this test. (Read from `Rusty-Mill/rusty-remind-me` `5d396d3`, `wiki_fs.rs` and `README.md`; not run.)

**Setup.** Point your editor and agents at that folder, over whatever file share or sync you already use. Compile as you normally do. For decisions or ADRs as files, add `rusty-remind-me export --template ... --out`.

**For one week, note each time that:**

| Code | What happened |
|---|---|
| A | A page was out of date when you or an agent read it |
| B | An edit was lost, overwritten, or changed by a compile |
| C | You needed an older version of a page |
| D | You needed content that only exists if rendered at the moment of reading |
| E | A machine or agent that needed the folder could not reach it |

**Snapshot check, 2026-12-24** (row A only; not the one-week test). Read through the remind-me connection:

* 29 pages. Their files were last modified between 2026-11-05 and 2026-11-09. All were re-indexed on 2026-12-13.
* No page mentions `rusty_fuse` or virtualized markdown, and one mentions `rusty_mill`.
* Two pages give 15 remind-me tools; the connection used for this check lists 33.

**Cause.** The compile never caught up with its backlog.

* A compile brief requested on 2026-12-24 shows the compile position at sources created 2026-02-27. Compiling runs oldest first, so newer work is reached last.
* Runs are manual by the author's choice (2026-11-06: manual runs from the dashboard, not background ones). The backlog was then about 22,200 sources, about a week of local-model time at roughly 30 s each.
* The newest page file is dated 2026-11-09. I found no record of a run after that.
* Not checked: whether the current server still has the compile model configured, how large the backlog is now, or whether any run failed.

**Reading the result** (proposed, not yet agreed):

* **A or D:** a mount with rendered pages may help. First clear the compile backlog, or A measures the backlog and not the folder. Timed compiles would reverse the 2026-11-06 choice of manual runs.
* **B or C:** history is the gap. Compare keeping the folder in git with the document store plus a mount.
* **E:** a mount does not fix this by itself. It is a sharing problem.
* **None:** stop the wiki-on-mount work, and judge `rusty_fuse` features on the union mount and other uses.

## Goals vs. Non-Goals

* **In-Scope Goals** (proposed): one installable program over the existing port; a markdown wiki of authored pages plus read-only rendered pages; Linux first, Windows with WinFsp after Q1036.
* **Out-of-Scope Non-Goals** (proposed): a graphical file manager; running third-party FUSE programs; a first-party Windows kernel driver; macOS and ProjFS; editing a rendered page to change its source (F10 is the only write path into a source).

## Alternatives Weighed

The author has not rejected any option yet.

| Option | Position | Reason |
|---|---|---|
| Plain folder (remind-me's wiki directory, or a timed export) | Under test | Covers read-mostly use with no driver |
| Agents read through MCP only | Open | No mount needed, but editors and `grep` lose direct access |
| A FUSE-compatible API for Windows | Recommended against | WinFsp already provides one |
| A graphical file manager | Recommended against | Explorer, shells and editors already manage files |
| WinFsp on the default Windows build | Ruled out by D1169 and D1176 | No third-party kernel driver on the default build |

## Key Decisions & Staging for Next Steps

Stated by the author: FUSE-style mounting on Linux and Windows, and a virtualized markdown wiki as a use of it.

Still open:

1. Does the wiki need a mount, or is a plain folder enough? (Under test.)
2. Can WinFsp be installed where Windows use matters?
3. Which comes first: this wiki, or the High-priority union mount (card #1886)? The wiki does not need the union.
4. Which editors and agents must work, and how many pages?
5. May an agent's save replace a newer version silently?
