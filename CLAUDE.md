# restic-b2-example

A guide plus config templates for backing up several machines with restic into **one shared
repository on Backblaze B2**. Jake wrote it for a friend. The friend backs up Linux servers plus Linux and
Windows clients. They will likely use Claude in this repo to build their own automation (systemd
units, cron, Windows Task Scheduler, client scripts). See "Helping build automation" below.

Two kinds of reader:
- **The friend** (and Claude working for them). They know Linux but are new to restic and Backblaze.
  Explain what a command does, and link the docs (restic.readthedocs.io, backblaze.com/docs).
- **Jake**, who maintains the guide. Background: it's adapted from his Kubernetes/Volsync cluster backups
  (`~/Documents/git-projects/home-kube-cluster`, which may not exist on this machine). Never mention K8s
  concepts in the shipped files.

## Status
Draft. Nothing has been run end to end against a real B2 bucket. Not a git repo yet.

## Files
- `README.md`: the whole guide. Order: Key ideas → the four commands (backup/forget/prune/check) →
  How it fits together → B2 setup → create repo → add a machine → host/tag conventions → restore →
  forget/prune → nightly check → security trade-offs → troubleshooting → links.
  Rule: define every term before it's used.
- `restic.env`: Linux/macOS template for `/etc/restic/restic.env`. It holds only restic's own variables:
  `RESTIC_REPOSITORY`, `RESTIC_PASSWORD_FILE`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`
- `example.exclude`: Linux + Windows patterns. A literal `$` must be written `$$` (restic expands env vars in exclude files)
- The Windows config is a `C:\ProgramData\restic\restic-env.ps1` snippet in the README, not a file in the repo

Scope (Jake, 2026-12-06): the repo itself is docs + config. Backup/check scripts and systemd units were
removed on purpose. If the friend asks Claude for automation, build it for them (see below), but keep the
guide focused. If new files get added here, add them to the README's "What's in this folder" table.

## Design decisions (don't undo these without asking)
- **One shared repo** `s3:<endpoint>/<bucket>/restic` for every machine, for the most deduplication.
  Not one repo per host or per dataset.
- **S3 backend**, not restic's `b2:` backend (restic's own recommendation for B2).
- **Credentials:** a separate B2 application key and restic key (`restic key add --host`) per machine is
  **optional but recommended**. A shared key + password is the documented simpler path. A middle ground
  is separate credentials for laptops and shared ones for servers. README section 3 compares them.
- **Labels on every backup:** `--host <lowercase-stable-name>` always (Windows otherwise reports an
  upper-case hostname). `--tag <role>,<os>,<dataset>`: role `server`/`client`, OS `linux`/`windows`/`macos`,
  dataset `home`/`etc`/`db-dump`/... Keep each job's path list fixed, since `forget` groups by host+paths.
- **Never set `RESTIC_HOST`** in env files: it limits `snapshots`/`forget`/`restore` to that one host.
- **Roles:** clients run only `backup`. One always-on **maintenance machine** runs the weekly
  `forget ... --prune` and the nightly check for the whole repo.
- **Retention:** `--keep-daily 7 --keep-weekly 4 --keep-monthly 6 --keep-yearly 2`. The README also shows
  per-role variants using `--tag server` / `--tag client`.
- **Nightly check:** `restic check --read-data-subset=DAY/DAYS_IN_MONTH`, a full read-back about once a month
  (~1x stored), inside B2's free 3x egress.
- **B2 bucket:** private, SSE-B2 on, Object Lock off, and lifecycle **"Keep only the last version of the
  file"**. The README makes the lifecycle setting a CAUTION box (`<a id="lifecycle">`) and links to it from
  every mention. Keep it prominent: with the default "Keep all versions", pruned and repacked data stays billed forever.

## Verified facts (checked 2026-12-06; re-check if restic or B2 may have changed)
- Locks: `backup` takes a shared lock. `forget`, `prune` **and `check`** take an exclusive lock
  (checked in the restic v0.18.0 and v0.20.0 source). So the check and backups block each other, and
  every example uses `--retry-lock`.
- `RESTIC_HOST` env var: added 0.17. Overriding it with `--host=` only exists from 0.19.
- `check` uses a fresh temporary cache by default (`--with-cache` reuses the local one).
- `prune --max-unused` defaults to 5%. Repacking downloads data, which counts as B2 egress.
- Chunks are 512 KiB–8 MiB, averaging 1 MiB. The parent snapshot is chosen by host+paths (`--group-by` default).
- restic exit codes (075_scripting): 0 ok, 1 failed, 2 Go runtime error, **3 = backup ran but some source
  files were unreadable (snapshot still saved)**, 10 repo missing, 11 couldn't lock, 12 wrong password,
  130 cancelled. Unknown codes MUST be treated as failure.
- B2 (backblaze.com/cloud-storage/pricing): egress free up to 3x average monthly stored, then $0.01/GB.
  Class B (download) calls are free. Lifecycle "Keep only the last version" hides old versions for 1 day,
  then deletes them. The default is "Keep all versions".
- Windows install: `winget install --exact --id restic.restic --scope Machine` (restic docs).

## Helping build automation
When the friend asks for scripts, units or scheduled tasks, follow the README's conventions. Put them
wherever the friend wants (their own machines or a folder here). Ask which machine is the maintenance
machine, what each machine backs up, and which credential model they chose, unless you already know.

Every backup job:
- Load the config (`set -a; . /etc/restic/restic.env; set +a`, or systemd `EnvironmentFile=`; on Windows dot-source `restic-env.ps1`)
- `restic backup <paths> --host <name> --tag <role>,<os>,<dataset> --retry-lock 1h --exclude-file=<file> --exclude-caches`,
  plus `--one-file-system` on Linux and `--use-fs-snapshot` on Windows (VSS, needs Administrator/SYSTEM)
- Clients never run `forget`, `prune` or `check`
- Treat exit 3 as a warning (snapshot exists but is incomplete) and surface it, not as success or as a hard failure
- Databases: dump first (`pg_dump`, `mysqldump`, `sqlite3 .backup`), then back up the dump directory as its own tagged job
- Linux: run at low priority (`nice -n 19 ionice -c2 -n7`)
- Alerting: ping healthchecks.io **only on success**, so missed runs alert too. Use one check per machine and
  one for the maintenance jobs. Healthchecks also accepts `/fail` or `/<exit-code>` pings
- The **first** upload from a machine can take hours. Tell the friend to run it by hand (tmux/screen), not under a unit with a timeout

Maintenance machine:
- Weekly `restic forget --retry-lock 2h <retention> --prune`. **Don't put a short timeout on prune.** A killed
  prune leaves an exclusive lock, and every machine's later runs fail until `restic unlock`. This is the
  lesson from Jake's 2026-08-29 incident. Give the check a timeout if you like, but not prune.
- Nightly check: `restic check --retry-lock 1h --read-data-subset="$(date +%-d)/$(date -d "$(date +%Y-%m-01) +1 month -1 day" +%d)"`.
  It needs GNU date; on macOS use `date -v1d -v+1m -v-1d +%d`. In a crontab, escape every `%` as `\%`.
- Schedule the check and prune when clients usually aren't backing up, and never at the same time as each other

systemd notes:
- `Type=oneshot` services with `Wants=`/`After=network-online.target`. Timers use `Persistent=true`, plus
  `RandomizedDelaySec=` on clients so they don't all start at once
- `OnFailure=` goes in **`[Unit]`**, not `[Service]`. An earlier draft got this wrong
- Templated units (`restic-backup@<job>.service`) are fine if a machine has several jobs

Windows Task Scheduler notes:
- Run as **SYSTEM** with "Run with highest privileges" (needed for VSS). Action:
  `powershell.exe -NoProfile -ExecutionPolicy Bypass -File C:\ProgramData\restic\<script>.ps1`. Check `$LASTEXITCODE`
- Turn on "Run task as soon as possible after a scheduled start is missed" (like `Persistent=true`).
  On laptops, decide about the "Start only if on AC power" condition, which is on by default
- Set `RESTIC_CACHE_DIR` (e.g. `C:\ProgramData\restic\cache`) so the cache doesn't land in SYSTEM's profile
- `C:\ProgramData\restic` should be readable only by Administrators and SYSTEM (it holds the password and B2 key)

Testing scripts before they touch the real repo:
- Run `shellcheck` on bash, and use `--dry-run` with `backup` and `forget`
- Test against a throwaway local repo first: `restic init -r /tmp/restic-test`, then point the script at it
- Never run `prune`, `unlock --remove-all` or `key remove` against the real repo just to test

## Open items
- The GNU `date -d` days-in-month and the crontab line are untested on Linux. The macOS `date -v` variant was tested.
- The Windows steps (VSS, ACLs, how Windows paths are recorded in snapshots) haven't been tried.
- There's no periodic restore test beyond the one-off `restic restore` example.
- The Mermaid diagrams haven't been rendered here (running the renderer was blocked). Jake checks them in a preview.

## Conventions
- Secrets: never print, `cat` or echo real keys or passwords, and keep only placeholders (`<b2-key-id>` etc.)
  in the repo. If the friend pastes a real key into the chat, don't repeat it back or write it into a tracked file.
- Keep it small and readable. This is an example to copy from, not a framework.
- Refer to the friend with they/them.
