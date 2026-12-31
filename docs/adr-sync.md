# ADR sync in rusty_wiki

Status: built and running: 2026-12-31 the Windows mount showed rusty-remind-me's 44 ADRs and index from hive. App: rusty_mill#2707. Scripts: `homelab-images`
`containers/remind-me-hive` (`adr-export.sh`, `wiki-adr/wiki-adr.cmd`). Read from `rusty_mill` `351884f60` and `rusty-remind-me` `d6551e0eb`.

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
* Each project's last whole export is kept in its own file beside the store, so a mount shows only
  that project, and it still shows when hive is unreachable.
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

The script on the PC saves the tar before unpacking it, so a failed `ssh` fails the script (a
pipeline would report `tar`'s status). The app replaces the last copy only with a whole export:
every file matching its seal, and the index naming exactly the other files, at least one.

## Alternative: fetch over HTTPS

Add `template` and `project` to `GET /api/export`, and an HTTP fetch beside `cli_fetch`.

* For: no SSH, script or hive account change; works from any machine that reaches the server.
* Against: a public API change in rusty-remind-me, a TLS client in the app, an API key on the PC,
  and it needs the REST server reachable from the PC (not confirmed).

Choose this if a second machine or another person needs the view.

## Verified

2026-12-31 on Windows: the mount showed the ADRs from hive, and served the last copy when the fetch
program was missing.

rusty-remind-me's 44 ADRs were imported into the hive store on 2026-12-31.
