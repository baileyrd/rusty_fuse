# remind-me wiki: compile recent work first

Status: approved 2026-12-27 (D1289). Part 1 (the recent lane) is built in `Rusty-Mill/rusty-remind-me`, branch `claude/stoic-ramanujan-p2oww4` (`3c25754`), not merged or deployed. Part 2 (backlog behind the lane, then merge) is not built.

## Problem

Compiling takes memories oldest first from one saved position (`last_compile_at`, `wiki_fs.rs`). That position is at 2026-02-27, so recent work waits behind the whole backlog.

## Proposal: compile from a date, then fill in behind it

`rusty-remind-me wiki-compile --since 2026-11-01 --auto`

Two lanes share the existing pipeline:

| Lane | Reads | Position |
|---|---|---|
| Recent | From the `--since` date forward | New |
| Backlog | From today's position up to that date | Existing, unchanged |

* While a recent lane exists, compiling serves it. When it has nothing pending, compiling serves the backlog. New memories therefore always come first.
* When the backlog reaches the `--since` date, the existing position jumps to the recent one and the recent lane is deleted.
* Both lanes still run oldest first inside themselves.

### State

One `wiki_meta` value, present only while there are two lanes: `{floor, position, issued}`. One value means there is no half-configured state, and no schema migration.

The lane needs its **own** `issued` boundary. Today one high-water mark guards marking. A recent brief would raise it far ahead, and a backlog mark could then skip sources nobody saw.

### Marking

No new argument. The `through` a brief returns says which lane it belongs to: after `floor` is recent, otherwise backlog. Backlog batches are cut at `floor`.

### Old sources must not replace new facts

Filling in the backlog writes older sources into pages that already hold newer ones. In the backlog lane, the writer prompt (`wiki_llm.rs`) and the manual brief add:

> These sources are older than material already in this page. Do not replace a current statement with them. Add what is missing, and date anything that has since changed.

**This is an instruction, not a guarantee.** The existing guards refuse deleted headings, links and large cuts, but not a reworded fact.

### Before starting

`wiki-compile --since <date> --count` prints how many sources each lane holds, without writing. At about 30 s per source (measured 2026-11-06), 1,000 sources is about 8 hours.

### Refusals

`--since` is refused when the date is not after the current position, or when a recent lane with another date already exists. `--since none` drops the recent lane; its pages stay, and those sources are compiled again later.

## Delivery

1. Count, recent lane, separate boundary. Backlog stays paused behind it.
2. Backlog lane with the older-sources instruction, and the jump when the lanes meet.
3. `since` on `remind_me_wiki_compile` and on the dashboard.

Slice 1 alone gets recent work into the wiki.

## Tests

Recent lane starts at the date; a mark in one lane never moves the other; a recent `through` cannot authorise a backlog mark; lanes meeting leaves one position with no source skipped or repeated; a failed batch leaves both positions unchanged; refused dates.

## Alternatives

| Option | Why not |
|---|---|
| Newest first, walking backwards | Every batch writes older facts over newer ones |
| Move the position forward and drop the backlog | Smallest change, but March to the chosen date never reaches the wiki |
| Timed compiles | Still oldest first; also reverses the 2026-11-06 choice of manual runs |

## Open

1. **Skip all raw dialogs?** Compiling still includes `dialog` transcripts, except untrusted ones and those of a flagged capture. Leaving the rest out would cut the volume, but anything with no summary or extracted fact would be missed. Neither share is measured.
2. **Approval:** this adds a CLI flag, an MCP argument and a stored value.

## Settled since this was written

Compiling at `5d396d3` also took sensitive and quarantined memories. This was confirmed by test and fixed on `main` by `rusty-remind-me` [#570](https://github.com/Rusty-Mill/rusty-remind-me/pull/570), [#571](https://github.com/Rusty-Mill/rusty-remind-me/pull/571) and [#573](https://github.com/Rusty-Mill/rusty-remind-me/pull/573). Any build of this proposal starts from a version that includes all three, and both lanes use the same source filter.
