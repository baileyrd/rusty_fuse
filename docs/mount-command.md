# Design: a mount command

Status: proposal, not approved. Read from `Rusty-Mill/rusty_mill` `ec2a60de1`; nothing built or run.

## Problem

Mounting a markdown store works today only through `cargo run --example`. There is
nothing to install.

## Proposal

One small app crate under `crates/apps/`, composing code that already exists.
No new filesystem code and no new third-party dependency.

```text
<app> import <folder> <store.db>
<app> mount  <store.db> <mount point>
<app> export <store.db> <folder>
```

| Command | Comes from |
|---|---|
| `import`, `export` | `rusty_vmd_sqlite/examples/vmd_transfer.rs`, moved, not copied |
| `mount` | the read-only path of the two `mount_vmd` examples |

* **Read-only.** To change a page, edit the folder and `import` again with the mount closed.
* **Foreground.** No daemon, `status` or `unmount` command in v1.
  * Linux: `Mount::wait`, ended by `fusermount3 -u`, so a service manager can run it
    without stdin. Ctrl-C leaves a dead mount that needs the same command.
  * Windows: Enter unmounts, as in the example.
* **Windows** is behind a `winfsp` feature, off by default (D1176). It needs WinFsp
  installed. A build with it is for own use until Q1036 (licence) is settled.
* **Flat modules:** `cli` (parse only), `transfer`, `mount` (one file per platform).

## Left out of v1

`--write`, ADR sync, reports, the union with a real folder (card #1999), background
running. The examples already do the first two, so adding them later is wiring.

## Tests

Argument parsing; import and export (moved with their code); a store that is missing
or not a store is refused and untouched. A real mount needs a machine with FUSE or
WinFsp and is checked by hand.

## Open

1. Which system first: Windows or Linux? Recommended: Windows (D1, and where the
   author works). Not checked: whether Windows programs can see a FUSE mount made
   inside WSL2.
2. The app's name.
