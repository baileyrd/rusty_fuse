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
* No new server API, client library or credential file. SSH key login is the only requirement.

Script shape (**untested**; the container name is a placeholder):

```bat
:: %5 = project, %7 = output folder
ssh -o BatchMode=yes hive "d=$(mktemp -d); podman exec CONTAINER rusty-remind-me export --template adr --project %5 --out /tmp/adr >&2 && podman cp CONTAINER:/tmp/adr/. $d && tar -C $d -c .; rm -rf $d" | tar -x -C "%7"
```

The project name reaches a shell on hive, so `rusty_wiki` must refuse names outside
`A-Z a-z 0-9 . _ -` before passing one on.

A pipeline's exit status is `tar`'s. The script must fail when `ssh` fails, or a broken fetch
could replace a good snapshot with an empty one. This is the first thing to test.

## Alternative: fetch over HTTPS

Add `template` and `project` to `GET /api/export`, and an HTTP fetch beside `cli_fetch`.

* For: no SSH or script; works from any machine that reaches the server.
* Against: a public API change in rusty-remind-me, a TLS client in the app, an API key on the PC,
  and it needs the REST server reachable from the PC (not confirmed).

Choose this if a second machine or another person needs the view.

## Work

1. Flags, reports store and project-name check in `rusty_wiki`, with tests on a fake program.
2. The script, tested against hive by the owner.

## Open

1. Can the PC log in to hive over SSH with a key?
2. Are there ADRs to show? Only decisions marked `metadata.adr=true` are exported. Card #1881
   planned the import; whether it ran on hive is not checked.
