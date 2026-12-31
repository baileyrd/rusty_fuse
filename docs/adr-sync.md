# ADR sync in rusty_wiki

Status: proposal, not built. Read from `rusty_mill` `351884f60` and `rusty-remind-me` `d6551e0eb`.

## Goal

A project's ADRs appear read-only under `reports/adr/<project>/` in the mounted drive and stay
current.

## Already built

| Piece | Where |
| --- | --- |
| Periodic sync, stale snapshot on failure | `rusty_fuse_vmd::spawn_adr_sync` |
| Fetch by running `rusty-remind-me export --template adr` (60 s limit) | `rusty_vmd_remind_me::cli_fetch` |
| `--adr`, `--remind-me`, `--adr-every`, `--reports` | `mount_vmd` example of `rusty_fuse_winfsp` |

## The problem

`cli_fetch` reads a database on the same machine. remind-me is one server holding one store
(ADR-0032, no multi-node sync), and that server is on hive. The mount runs on Windows. Wiring the
existing flags into `rusty_wiki` as they are would show whatever the PC's local database holds,
not the decisions in use.

The REST route `GET /api/export` has no `template` parameter. The `adr` template is reachable
through the CLI and the MCP tool `remind_me_export_memories`.

## Proposal: wire the flags, fetch through a script

```
rusty_wiki mount <store.db> <point> --adr <project> --remind-me <program> [--adr-every <seconds>]
```

* `<program>` is called as `<program> export --template adr --project <p> --out <dir>` and writes
  `.md` files into `<dir>`. A local `rusty-remind-me` already does this. For hive, a `.cmd` script
  does it over SSH.
* Snapshots go to `<store.db>.reports.db`, so the last one still shows when hive is unreachable.
  The example keeps them in memory unless `--reports` is given.
* No new server API or client library.

### Reaching the store on hive

remind-me runs rootless in the `remindme` account (`homelab-images`
`containers/remind-me-hive`), so the everyday SSH user cannot see its containers, and `sudo` would
stop at a password prompt. Give the PC a key that can do one thing only, in `remindme`'s
`authorized_keys`:

```
command="/home/remindme/remind-me/adr-export.sh",restrict ssh-ed25519 <public key> wiki-adr
```

`adr-export.sh` takes the project name from `SSH_ORIGINAL_COMMAND`, refuses anything outside
`A-Z a-z 0-9 . _ -`, runs the export in `remind-me-daemon` and writes a tar of the files to
stdout. It exits non-zero, writing nothing, if the export fails. The key cannot open a shell or
read anything else.

The script on the PC is then (**untested**):

```bat
:: %5 = project, %7 = output folder
ssh -o BatchMode=yes -i "%USERPROFILE%\.ssh\wiki-adr" remindme@hive %5 | tar -x -C "%7"
```

A pipeline's exit status is `tar`'s. A failed `ssh` must still fail the script, or an empty result
could replace a good snapshot. This is the first thing to test, with whether `remindme` accepts
SSH logins at all.

## Alternative: fetch over HTTPS

Add `template` and `project` to `GET /api/export`, and an HTTP fetch beside `cli_fetch`.

* For: no SSH, script or hive account change; works from any machine that reaches the server.
* Against: a public API change in rusty-remind-me, a TLS client in the app, an API key on the PC,
  and it needs the REST server reachable from the PC (not confirmed).

Choose this if a second machine or another person needs the view.

## Work

1. Flags, reports store and project-name check in `rusty_wiki`, with tests on a fake program.
2. `adr-export.sh` and the key on hive (`homelab-images`), the script on the PC, tested by the owner.

## Open

1. Are there ADRs to show? Only decisions marked `metadata.adr=true` are exported. Card #1881
   planned the import; whether it ran on hive is not checked.
2. Is a key on the `remindme` account acceptable?
