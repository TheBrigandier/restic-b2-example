# One restic repository on Backblaze B2 for all your machines

This guide shows how to back up all your machines (Linux servers plus Linux and Windows desktops and laptops) with [restic](https://restic.net/) into **one shared, encrypted backup store** on [Backblaze B2](https://www.backblaze.com/cloud-storage) cloud storage. restic calls that store a *repository*.

Putting every machine into one repository means identical data is stored only once, even when it comes from different machines. That saves space and money. Each backup is labeled with the machine it came from and a few keywords, so finding and restoring files stays easy. The guide also shows how to check every night that your backups are still readable, without paying Backblaze for the downloads.

This repo doesn't include a backup script or scheduler. Run restic however you like (cron, systemd timer, Windows Task Scheduler). It covers what's easy to get wrong:

1. [Setting up the B2 bucket and keys](#1-set-up-backblaze-b2)
2. [Creating the shared repository](#2-create-the-repository-once)
3. [Adding each machine with its own credentials](#3-add-a-machine)
4. [Labeling backups so restores are easy](#4-label-every-snapshot-host-and-tags)
5. [Maintenance and the nightly check, from one machine](#6-maintenance-forget-and-prune)

> [!WARNING]
> **One Backblaze setting can silently multiply your storage bill.** New buckets keep every old version of every file by default, so data restic deletes is never actually removed. Don't skip [step 3 of the B2 setup](#lifecycle).

New to restic? Read [Key ideas](#key-ideas) and [The four commands](#the-four-commands-backup-forget-prune-check) first. Everything after them builds on those terms.

---

## Contents

- [Key ideas](#key-ideas)
- [The four commands: backup, forget, prune, check](#the-four-commands-backup-forget-prune-check)
- [How it fits together](#how-it-fits-together)
- [What's in this folder](#whats-in-this-folder)
- [1. Set up Backblaze B2](#1-set-up-backblaze-b2)
- [2. Create the repository (once)](#2-create-the-repository-once)
- [3. Add a machine](#3-add-a-machine)
- [4. Label every snapshot: host and tags](#4-label-every-snapshot-host-and-tags)
- [5. Find and restore](#5-find-and-restore)
- [6. Maintenance: forget and prune](#6-maintenance-forget-and-prune)
- [7. Check your backups: a slice every night](#7-check-your-backups-a-slice-every-night)
- [Security trade-offs of one shared repo](#security-trade-offs-of-one-shared-repo)
- [Troubleshooting](#troubleshooting)
- [Reference links](#reference-links)

---

## Key ideas

These are the terms the rest of this guide uses, roughly in the order you'll meet them.

- **Repository ("repo"):** where restic stores backups. Here it's one folder in a B2 bucket, shared by every machine. Everything in it is encrypted on your machine before upload, so Backblaze only stores scrambled data. ([docs](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html))
- **Snapshot:** the result of one backup run, i.e. the state of some folders on one machine at one moment. You restore files *from a snapshot*. ([docs](https://restic.readthedocs.io/en/stable/040_backup.html))
- **Host, paths and tags:** labels stored with every snapshot. The **host** is the machine's name, the **paths** are the folders that were backed up, and **tags** are free-form keywords you choose (e.g. `server`, `windows`). With many machines in one repo, these are what you filter on to find the right snapshot.
- **Deduplication:** restic cuts files into chunks and stores each unique chunk only once, whichever machine or snapshot it came from. A second machine with the same files adds almost nothing.
- **Repository password (key):** the password that decrypts the repo. A repo can have several. Giving each machine its own is optional but recommended, because then a lost machine's password can be removed without changing the others (see [section 3](#3-add-a-machine)). **If every password is lost, the backups can't be read by anyone.** There's no reset. ([docs](https://restic.readthedocs.io/en/stable/070_encryption.html))
- **B2 application key:** a `keyID` + `applicationKey` pair that lets restic log in to Backblaze. It's separate from the repository password: the B2 key gets you into the bucket, the password decrypts what's in it. One per machine is recommended, but one shared key works too. ([docs](https://www.backblaze.com/docs/cloud-storage-application-keys))
- **Egress:** downloads from B2. Uploads are free; downloads are free up to 3× the data you store each month. Checking and restoring backups use egress.
- **Maintenance machine:** in this setup, one always-on machine (e.g. a NAS or home server) that does the repo-wide housekeeping. Every other machine only uploads backups.
- **Locks:** before working, each restic command puts a small lock file in the repo so commands don't get in each other's way. A *shared* lock lets several commands run at once. An *exclusive* lock means "only me": it waits for everything else to finish, and nothing else can start while it runs. The next section shows which command takes which. ([docs](https://restic.readthedocs.io/en/stable/100_references.html#locks))

---

## The four commands: backup, forget, prune, check

Day to day, you only need four restic commands. Clients run only `backup`; the maintenance machine runs the other three.

```mermaid
flowchart TB
    subgraph cmds["The four commands, in the order they run"]
        direction LR
        backup["<b>1. backup</b><br/>every machine, daily<br/><br/>reads your files, uploads<br/>only new chunks, adds<br/>a snapshot"]
        forget["<b>2. forget</b><br/>maintenance machine, weekly<br/><br/>removes old snapshots<br/>by your retention rules<br/>(frees no space yet)"]
        prune["<b>3. prune</b><br/>maintenance machine, weekly<br/><br/>deletes data that no<br/>snapshot points to<br/>any more"]
        check["<b>4. check</b><br/>maintenance machine, nightly<br/><br/>verifies the repo is<br/>intact and readable"]
        backup --> forget --> prune --> check
    end

    subgraph repo["The repository in B2"]
        direction LR
        snaps["<b>Snapshots</b><br/>the list of backups:<br/>which machine, when,<br/>which folders"]
        packs[("<b>Data (pack files)</b><br/>deduplicated, encrypted<br/>chunks of your files")]
        snaps -- "point to" --> packs
    end

    cmds -- "all four work on" --> repo

    classDef cmd fill:#e8f0fe,stroke:#4a6fa5,color:#000
    class backup,forget,prune,check cmd
```

| Command | What it does | Changes the repo? | Lock | Who runs it, how often |
|---|---|---|---|---|
| `backup` | Uploads new or changed data, then records a snapshot | Only adds | Shared | Every machine, daily |
| `forget` | Removes snapshots that fall outside your retention policy | Removes snapshot records only | Exclusive | Maintenance machine, weekly |
| `prune` | Deletes stored data that no snapshot uses any more | Deletes and rewrites data | Exclusive | Maintenance machine, weekly, right after `forget` |
| `check` | Verifies the repo is intact and, optionally, that the data can be read back | Read-only | Exclusive | Maintenance machine, nightly |

### `restic backup`: save the current state of some folders

([docs](https://restic.readthedocs.io/en/stable/040_backup.html))

What happens when you run `restic backup /home --host bob-desktop`:

1. **Find the previous backup.** restic looks for the latest snapshot with the same host and the same folders, called the *parent*. This is another reason to always pass the same `--host`: with a different host name, restic can't find the parent and has to read every file again.
2. **Skip unchanged files.** If a file's size and modification time match the parent, restic assumes it's unchanged and doesn't read it again. That's why a nightly backup of a large, mostly unchanged folder takes minutes, not hours.
3. **Split changed files into chunks.** New or changed files are cut into chunks of about 1 MiB (between 512 KiB and 8 MiB) at points based on the content. Editing the middle of a large file only changes the chunks around the edit.
4. **Upload only chunks the repo doesn't have yet.** Each chunk is identified by its hash. If any machine has already uploaded that exact chunk, it isn't uploaded again. That's the deduplication.
5. **Encrypt and upload.** New chunks are encrypted and bundled into larger *pack files* before upload.
6. **Write the snapshot.** Last, restic saves a small snapshot record: time, host, folders, tags, and a pointer to the directory tree.

Things worth knowing:

- **Every snapshot is a full backup.** There's no chain of incrementals. Restoring any snapshot doesn't depend on any other, and deleting one never breaks another.
- **`backup` never changes or deletes anything already in the repo,** so it's always safe to run, including from several machines at once.
- **If it's interrupted,** no snapshot is written for that run, but the chunks already uploaded stay in the repo and are reused next time. Just run it again.
- The summary at the end, e.g. `Added to the repository: 1.2 GiB (800 MiB stored)`, shows how much *new* data was actually uploaded after deduplication and compression.

### `restic forget`: decide which snapshots to keep

([docs](https://restic.readthedocs.io/en/stable/060_forget.html))

`forget` removes snapshot records according to a retention policy. **It doesn't free any storage by itself.** The data those snapshots referred to stays in the bucket until `prune` runs.

How the policy works, using `--keep-daily 7 --keep-weekly 4 --keep-monthly 6 --keep-yearly 2`:

- `--keep-daily 7` keeps the newest snapshot of each of the last 7 **days that have a snapshot**. A laptop that was off for two weeks still keeps 7 daily snapshots; they just span more calendar time.
- Likewise, `--keep-weekly 4` keeps the newest snapshot of each of the last 4 weeks that have one, and so on for months and years.
- The rules add up: a snapshot is kept if **any** rule keeps it. Everything else is removed.
- The policy is applied to **each host + folders group separately** (see [section 4](#keep-each-jobs-paths-the-same)), so one machine's snapshots never count toward another's.

So each backup job ends up with at most about 19 snapshots: 7 daily, 4 weekly, 6 monthly and 2 yearly, fewer where they overlap.

Things worth knowing:

- **Always try a policy with `--dry-run` first.** It lists what would be kept and removed, and why.
- `restic forget <snapshot-id>` removes one specific snapshot, e.g. one that backed up something by mistake.
- `forget` is quick, but it takes an exclusive lock.

### `restic prune`: free the space

([docs](https://restic.readthedocs.io/en/stable/060_forget.html))

After `forget`, some chunks aren't used by any remaining snapshot. `prune` finds them and removes them:

- **Pack files where everything is unused** are simply deleted.
- **Pack files that are partly used** have to be *repacked*: restic downloads them, writes new pack files with only the chunks still in use, then deletes the old ones.

Things worth knowing:

- **Repacking downloads data, and that counts toward B2 egress.** To limit this, restic leaves up to 5% unused data in the repo by default instead of repacking everything (`--max-unused`, default `5%`). A little dead weight is cheaper than downloading and rewriting packs.
- **`prune` is the slowest of the four and holds an exclusive lock the whole time.** No backup or check can run until it finishes. Don't interrupt it; a killed prune leaves a lock behind (see [Troubleshooting](#troubleshooting)).
- `restic forget … --prune` runs both in one go.
- On B2, deleted data is only gone if the bucket is set to **keep only the last version**. Otherwise prune frees nothing and repacking *adds* to your bill. See [step 3 of the B2 setup](#lifecycle).
- Weekly is plenty. Pruning every night costs time and egress for very little space.

### `restic check`: make sure you can actually restore

([docs](https://restic.readthedocs.io/en/stable/045_working_with_repos.html#checking-integrity-and-consistency))

`check` answers: "if I needed to restore right now, would it work?"

- **`restic check`** (no options) checks the **structure**: it reads the index, every snapshot and every directory tree, and confirms that every chunk a snapshot needs is listed in the repo and that the pack files it points to exist. It doesn't download the file data itself. It's fast, and it catches problems such as missing files in the bucket or a damaged index.
- **`restic check --read-data`** additionally downloads **every** pack file, decrypts it, and checks each chunk against its hash. This catches data that's present but corrupted. It's thorough, but it downloads your whole repo.
- **`restic check --read-data-subset=n/t`** does the same for one fraction of the pack files. Section 7 uses this to read everything back once a month for about 1× the stored size in downloads.

Things worth knowing:

- **`check` takes an exclusive lock,** even though it doesn't change anything. While it runs, backups can't start. Schedule it when clients aren't backing up, and have backups use `--retry-lock` so they wait instead of failing.
- By default `check` ignores the local cache and downloads the repo's metadata fresh, so it verifies what's really in B2. That metadata download happens on every run.
- **A check isn't a restore test.** It proves the data is intact, not that you backed up the right folders. Restore something for real now and then ([section 5](#5-find-and-restore)).
- **If `check` reports errors,** stop running `forget` and `prune` until you understand why, and read restic's [troubleshooting guide](https://restic.readthedocs.io/en/stable/077_troubleshooting.html).


---

## How it fits together

```mermaid
flowchart LR
    subgraph machines["Your machines"]
        direction TB
        srv1["nas<br/>Linux server<br/>tags: server, linux"]
        srv2["web01<br/>Linux server<br/>tags: server, linux"]
        lap["alice-laptop<br/>Windows client<br/>tags: client, windows"]
        desk["bob-desktop<br/>Linux client<br/>tags: client, linux"]
    end

    subgraph b2["Backblaze B2: one private bucket"]
        repo[("&lt;bucket&gt;/restic<br/>ONE restic repository<br/>deduplicated across all hosts")]
    end

    srv1 -- "restic backup --host nas" --> repo
    srv2 -- "restic backup --host web01" --> repo
    lap -- "restic backup --host alice-laptop" --> repo
    desk -- "restic backup --host bob-desktop" --> repo

    maint["Maintenance machine<br/>(one always-on server, e.g. nas)"]
    maint -- "forget + prune (weekly)" --> repo
    repo -- "check (nightly)<br/>reads back ~1/30 of the data" --> maint
```

- Every machine runs only `restic backup`. Many machines can back up at the same time.
- **One** always-on machine (the "maintenance machine", e.g. your NAS) runs `forget`, `prune` and `check` for the whole repository.
- restic **encrypts on each machine before uploading**. B2 only stores ciphertext.
- Uploads to B2 are free. **Downloads are free up to 3× your average stored data per month.** The nightly slice check reads back about 1× per month for the *whole* repo, not per machine.


---

## What's in this folder

| File | Use as | What it is |
|---|---|---|
| `restic.env` | `/etc/restic/restic.env` on each Linux/macOS machine | restic's settings: repository URL, this machine's password file, this machine's B2 key |
| `example.exclude` | `/etc/restic/excludes` (or `C:\ProgramData\restic\excludes` on Windows) | Example patterns to skip (caches, temp, Windows page file, …) |


---

## 1. Set up Backblaze B2

1. **Create an account** at [backblaze.com](https://www.backblaze.com/sign-up/cloud-storage) and turn on two-factor authentication.

2. **Create a bucket.** In the web console go to **B2 Cloud Storage → Buckets → Create a Bucket**. ([docs](https://www.backblaze.com/docs/cloud-storage-create-and-manage-buckets))

   | Setting | Value | Why |
   |---|---|---|
   | Bucket name | something unique, e.g. `yourname-restic` | Names are global across all of B2 |
   | Files in bucket are | **Private** | Nobody without a key can list or read it |
   | Default encryption | **Enable** (SSE-B2) | At-rest encryption on B2's side, on top of restic's own ([docs](https://www.backblaze.com/docs/cloud-storage-server-side-encryption)) |
   | Object Lock | **Disable** | Object Lock blocks restic from deleting old data during `prune` |

<a id="lifecycle"></a>

> [!CAUTION]
> ### Step 3: Set Lifecycle Settings to "Keep only the last version of the file"
>
> **Skip this and your bill grows forever.** It's the most expensive mistake in this guide, and nothing warns you about it.
>
> **Why:** a new bucket's lifecycle setting defaults to **"Keep all versions of the file"**. With that setting, when restic deletes something, B2 doesn't delete it. It only *hides* the file and **keeps billing you for it**. restic deletes data all the time:
>
> - `prune` deletes data that no snapshot needs any more, and
> - when it repacks, it writes new pack files and deletes the old ones. With the default setting, that repacked data is then billed **twice**.
>
> So the bucket never shrinks. Everything ever uploaded stays billed, even after `restic forget --prune` reports that it freed space. Rough example: if pruning removes 50 GB a month from a 1 TB repo, after a year you're paying for about 1.6 TB, and it keeps climbing.
>
> **How:** in the B2 console go to **Buckets**, click **Lifecycle Settings** on your bucket, choose **Keep only the last version of the file**, and save. Old versions are then hidden for one day and deleted after that. ([B2 lifecycle docs](https://www.backblaze.com/docs/cloud-storage-lifecycle-rules))
>
> **Check it:** once you've been pruning for a while, the bucket size in the B2 console should be close to what `restic stats --mode raw-data` reports. If B2 shows much more, this setting is wrong. Fixing it later still works: the hidden data is deleted within a day or so.

4. **Copy the bucket's Endpoint**, e.g. `s3.us-west-004.backblazeb2.com`. The region part differs between accounts, so use yours. ([docs](https://www.backblaze.com/docs/cloud-storage-s3-compatible-api))

5. **Create an application key for each machine** (recommended), or one key that all machines share (simpler, see [section 3](#one-set-of-credentials-per-machine-or-one-shared-set)). Go to **Account → Application Keys → Add a New Application Key**. ([docs](https://www.backblaze.com/docs/cloud-storage-create-and-manage-app-keys))
   - **Name of Key:** the machine's name, e.g. `restic-alice-laptop` (or `restic-shared`)
   - **Allow access to Bucket(s):** only your restic bucket
   - **Type of Access:** Read and Write

   B2 shows the **keyID** and **applicationKey** only once, so save them in your password manager. With separate keys you can cut off one lost or retired machine without touching the others. Never use the account's master key.


---

## 2. Create the repository (once)

Do this **once**, on the maintenance machine (the always-on Linux server).

### Install restic

Use restic **0.18 or newer** on every machine. ([install docs](https://restic.readthedocs.io/en/stable/020_installation.html))

```bash
sudo apt install restic      # Debian/Ubuntu (or dnf / pacman / brew)
restic version
```

On Windows, from an Administrator prompt: `winget install --exact --id restic.restic --scope Machine` (or download it from [GitHub releases](https://github.com/restic/restic/releases)). `--scope Machine` installs it for all users instead of only yours.

### Config and admin password

```bash
sudo install -d -m 700 /etc/restic
sudo install -m 600 restic.env      /etc/restic/restic.env
sudo install -m 644 example.exclude /etc/restic/excludes

# The repository's first password. Treat it as the "admin" password.
openssl rand -base64 48 | sudo tee /etc/restic/restic.password >/dev/null
sudo chmod 600 /etc/restic/restic.password
```

**Save that password in your password manager now** (`sudo cat /etc/restic/restic.password`). Without at least one working password, the whole repository, every machine's backups, can't be read. If you choose to [share one set of credentials](#one-set-of-credentials-per-machine-or-one-shared-set), this is also the password every machine uses.

Fill in `/etc/restic/restic.env`:

```bash
RESTIC_REPOSITORY=s3:s3.us-west-004.backblazeb2.com/yourname-restic/restic
RESTIC_PASSWORD_FILE=/etc/restic/restic.password
AWS_ACCESS_KEY_ID=<this machine's keyID>
AWS_SECRET_ACCESS_KEY=<this machine's applicationKey>
```

| Variable | Notes |
|---|---|
| `RESTIC_REPOSITORY` | `s3:<endpoint>/<bucket>/restic`, **the same on every machine**. Use the **S3** backend, not restic's `b2:` backend; [restic recommends S3 for B2](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html#backblaze-b2). |
| `RESTIC_PASSWORD_FILE` | This machine's password file. Better than `RESTIC_PASSWORD`, which would put the password in the environment of every process. |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | This machine's B2 keyID / applicationKey. These are the names restic's S3 backend reads. |
| ~~`RESTIC_HOST`~~ | **Don't set it.** When it's set, `snapshots`, `restore`, `forget` and similar commands only see that one host's snapshots. On the maintenance machine, that would make `forget` skip every other machine. Pass `--host` on `restic backup` instead. |

### Initialize

```bash
sudo -i
set -a; . /etc/restic/restic.env; set +a

restic init
```

You should see `created restic repository … at s3:…`. Every later Linux command in this README assumes the config is loaded this way.


---

## 3. Add a machine

Each machine needs two credentials: a **B2 application key** (to reach the bucket) and a **repository password** (to decrypt the repo).

### One set of credentials per machine, or one shared set?

Per-machine credentials are **optional but recommended**. Sharing one B2 key and one password across all machines works fine and is less to manage. The difference shows when a machine is lost, stolen or retired:

| | Per machine (recommended) | One shared set (simpler) |
|---|---|---|
| Setup per new machine | Create a B2 key + run `restic key add` | Copy the same two files over |
| Things to keep in your password manager | One B2 key + one password per machine, plus the admin password | One B2 key + one password |
| A laptop is lost | Delete that machine's B2 key and restic key. Nothing else changes. | Create a new B2 key and password, put them on **every** remaining machine, then delete the old ones |
| Which machine is which in `restic key list` and B2's key list | Obvious | You can't tell |
| What any one machine can read or delete in the repo | Everything | Everything (the same) |

The last row matters: per-machine credentials **don't** stop one machine from reading other machines' backups. They only make cutting one machine off quick and clean (see [Security trade-offs](#security-trade-offs-of-one-shared-repo)).

A reasonable middle ground is separate credentials for laptops and other portable machines, which are the ones that get lost, and one shared set for servers that never leave the house.

**If you share:** skip the next subsection. Use the same B2 key in every machine's `restic.env`, and copy `/etc/restic/restic.password` from the maintenance machine. Later, if a machine goes missing, follow "If you share one set" under [Security trade-offs](#security-trade-offs-of-one-shared-repo).

### Create the machine's restic password (per-machine setup)

On the maintenance machine (config loaded, as above):

```bash
openssl rand -base64 48 > /root/alice-laptop.password
restic key add --host alice-laptop --user backup --new-password-file /root/alice-laptop.password
restic key list
```

`--host` and `--user` only label the key so `restic key list` shows which machine it belongs to. Save the password in your password manager under the machine's name, copy it to the machine (next steps), then delete `/root/alice-laptop.password`.

### Linux machines

```bash
sudo install -d -m 700 /etc/restic
sudo install -m 600 restic.env      /etc/restic/restic.env       # same repo URL; this machine's (or the shared) B2 key
sudo install -m 644 example.exclude /etc/restic/excludes
sudo install -m 600 /dev/null       /etc/restic/restic.password  # then paste this machine's (or the shared) password into it
```

Back up (see [section 4](#4-label-every-snapshot-host-and-tags) for host and tag names):

```bash
sudo -i
set -a; . /etc/restic/restic.env; set +a

restic backup /home /etc \
  --host bob-desktop --tag client,linux,home --retry-lock 1h \
  --exclude-file=/etc/restic/excludes --exclude-caches --one-file-system
```

### Windows clients

Make the folder `C:\ProgramData\restic` and give **only Administrators and SYSTEM** access to it (folder **Properties → Security → Advanced → Disable inheritance**). Put these files in it:

- `restic.password`: this machine's restic password
- `excludes`: from `example.exclude`
- `restic-env.ps1`: the PowerShell version of `restic.env`:

```powershell
# C:\ProgramData\restic\restic-env.ps1
$env:RESTIC_REPOSITORY     = "s3:s3.us-west-004.backblazeb2.com/yourname-restic/restic"
$env:RESTIC_PASSWORD_FILE  = "C:\ProgramData\restic\restic.password"
$env:AWS_ACCESS_KEY_ID     = "<this machine's keyID>"
$env:AWS_SECRET_ACCESS_KEY = "<this machine's applicationKey>"
```

Back up from an **Administrator** PowerShell:

```powershell
. C:\ProgramData\restic\restic-env.ps1

restic backup C:\Users `
  --host alice-laptop --tag client,windows,home --retry-lock 1h `
  --exclude-file=C:\ProgramData\restic\excludes --exclude-caches `
  --use-fs-snapshot
```

`--use-fs-snapshot` uses Windows' Volume Shadow Copy, so open and locked files (Outlook data files, browser profiles) are backed up consistently. It needs Administrator rights. ([docs](https://restic.readthedocs.io/en/stable/040_backup.html))

### First backup on each machine

The first upload from each machine can take hours. Run it in `tmux`/`screen`, or leave the PowerShell window open. If it's interrupted, run it again; restic skips what's already stored. Thanks to deduplication, later machines often upload much less than the first because their system files are already in the repo.

> Back up database **dumps** (`pg_dump`, `mysqldump`, `sqlite3 .backup`), not a running database's files.


---

## 4. Label every snapshot: host and tags

With many machines in one repository, labels are what make restores easy. restic records **host**, **paths** and **tags** on every snapshot, and almost every command can filter on them. Pick a convention once and use it everywhere.

### Host: always set it with `--host`

| Rule | Example | Why |
|---|---|---|
| Always pass `--host` explicitly | `--host alice-laptop` | Without it, restic uses the OS hostname. Windows reports it in upper case (`ALICE-LAPTOP`), and renaming a machine would silently start a new set of snapshots. |
| Lowercase, short, stable | `nas`, `web01`, `alice-laptop` | Easy to type in `--host` filters. Keep it when the OS is reinstalled so history continues. |

### Tags: role, OS, dataset

Pass tags as one comma-separated list, e.g. `--tag server,linux,db-dump`.

| Kind | Values | Used for |
|---|---|---|
| Role | `server` / `client` | Different retention for servers and clients, and finding everything from one group |
| OS | `linux` / `windows` / `macos` | Knowing how paths look before restoring |
| Dataset | `home`, `etc`, `docker`, `db-dump`, `photos`, … | Telling apart several backup jobs on the same host |

### Keep each job's paths the same

`forget` groups snapshots by **host + paths** by default, and applies retention to each group separately. ([docs](https://restic.readthedocs.io/en/stable/060_forget.html)) If a machine has two jobs (say `/home` nightly and `/srv/db-dumps` hourly), they're kept apart automatically. If you **change** a job's path list, though, the new snapshots start a new group, and the old group stops getting new snapshots but is never trimmed. Keep each job's path list fixed, and when you do change it, clean up the old group by hand.

See everything grouped the way `forget` sees it:

```bash
restic snapshots --group-by host,paths
```


---

## 5. Find and restore

Any machine whose password is in the repo can read any machine's snapshots. That's useful: you can restore a dead laptop's files onto a server.

| Task | Command |
|---|---|
| All snapshots, grouped by machine | `restic snapshots --group-by host` |
| One machine's snapshots | `restic snapshots --host alice-laptop` |
| All Windows clients | `restic snapshots --tag client,windows` |
| Find a file on one machine | `restic find --host alice-laptop 'taxes-2025*.pdf'` |
| Browse a machine's latest snapshot | `restic ls --host bob-desktop latest /home/bob` |
| Restore a machine's latest snapshot of a path | `restic restore latest --host bob-desktop --path /home --target /tmp/restore --include /home/bob/Documents` |
| Browse everything as folders (Linux/macOS) | `mkdir /mnt/restic && restic mount /mnt/restic`, then look under `hosts/` and `tags/` |

`latest` combined with `--host`/`--path`/`--tag` picks the latest snapshot **matching those filters**. Without filters, `latest` is just the newest snapshot from *any* machine. ([restore docs](https://restic.readthedocs.io/en/stable/050_restore.html), [listing/finding docs](https://restic.readthedocs.io/en/stable/045_working_with_repos.html))

Windows paths are recorded in a Unix-style form. Run `restic snapshots --host alice-laptop` to see exactly how they were stored before using `--path` or `--include`.

Every few months, actually restore something from a couple of machines and compare it with the original. A check (section 7) isn't a restore test.


---

## 6. Maintenance: forget and prune

Run these from the **maintenance machine only**, never from clients. They take an exclusive lock, so they wait until no backup is running. `--retry-lock` makes them wait instead of failing straight away.

```bash
# Weekly, at a quiet time (e.g. Sunday 06:00)
restic forget --retry-lock 2h \
  --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --keep-yearly 2 \
  --prune
```

That applies one policy to every host + paths group. To give clients a shorter history than servers, run it separately per role:

```bash
restic forget --retry-lock 2h --tag server --keep-daily 14 --keep-weekly 8 --keep-monthly 12 --keep-yearly 3 --prune
restic forget --retry-lock 2h --tag client --keep-daily 7  --keep-weekly 4 --keep-monthly 6
restic prune  --retry-lock 2h
```

Notes:
- Try any new policy with `--dry-run` first.
- `prune` on a large shared repo can take a while and uses memory in proportion to the repo's size. Run it on the machine with the most RAM.
- **Important:** the bucket must be set to **keep only the last version** ([B2 setup, step 3](#lifecycle)), or pruned data stays billed forever.
- Backups should also pass `--retry-lock 1h`, so a client that starts during a prune or check waits instead of failing.

[forget/prune docs](https://restic.readthedocs.io/en/stable/060_forget.html)


---

## 7. Check your backups: a slice every night

### Why not just `restic check --read-data`?

`restic check` with no options verifies the repository's **structure** (indexes, snapshots, which data belongs where), but it doesn't download your actual data. Damaged or missing pack files would go unnoticed until you try to restore.

`restic check --read-data` downloads **everything**. Done nightly, that's ~30× your stored data per month in downloads, far over B2's free 3×, and on a large repo it can take hours and saturate your connection.

### B2's free egress budget

From [Backblaze's pricing page](https://www.backblaze.com/cloud-storage/pricing): egress is **free up to 3× your average monthly stored data**, then $0.01/GB. Download API calls (Class B) are free.

So with 2 TB stored you can download up to ~6 TB a month for free. The goal is to verify all of it every month while staying well under that.

### The fractional check: `day_of_month / days_in_month`

`--read-data-subset=n/t` splits the repository's pack files into `t` groups and reads only group `n`. The split is fixed, so group 3 of 31 is always the same set of files. If you run each night with `n = today's day of the month` and `t = days in this month`:

| | |
|---|---|
| Per night | downloads ~1/30 of the repo |
| Per month | every group is read once: **a full read-back, ~1× stored** |
| Leaves | ~2× stored per month free for restores |

Because the repo is deduplicated, this verifies **every machine's** data with one ~1× read. With separate repos per machine you'd download duplicated data once per repo.

Run it on the **maintenance machine only**:

```bash
# Nightly, after backups are done
DAY=$(date +%-d)                                                  # 1..31
DAYS_IN_MONTH=$(date -d "$(date +%Y-%m-01) +1 month -1 day" +%d)  # 28..31
restic check --retry-lock 1h --read-data-subset="${DAY}/${DAYS_IN_MONTH}"
```

Using the real number of days in the month means short months still cover everything: in February, night 28 reads slice 28/28. With a fixed `t` of 31, slices 29–31 would be skipped every February. (On macOS, use `date -v1d -v+1m -v-1d +%d` for days in the month.)

**Example crontab entry** (`sudo crontab -e`). In crontab, `%` must be escaped as `\%`:

```cron
0 5 * * *  set -a; . /etc/restic/restic.env; set +a; restic check --retry-lock 1h --read-data-subset="$(date +\%-d)/$(date -d "$(date +\%Y-\%m-01) +1 month -1 day" +\%d)"
```

### Things to know

- **The check takes an exclusive lock.** `--retry-lock 1h` makes it wait for running backups. Pick a time when clients usually aren't backing up, and give client backups `--retry-lock` too.
- **A missed night means that slice isn't checked that month.** It gets checked next month. Run the check on a machine that's always on.
- **The structural check runs every time.** Each run also downloads indexes and snapshot metadata. That's small next to the data, but it grows with the number of snapshots across all machines.
- **Make it loud on failure.** Ping a [healthchecks.io](https://healthchecks.io/docs/) URL only when the check succeeds, so a check that fails *or stops running* alerts you. The same idea works for each client's backups: one check per machine shows you which machine has gone quiet.
- **Run a full `--read-data` occasionally** if you like (e.g. once a year). That costs about 1× stored data in downloads, still inside the free allowance.
- **Percentage alternative:** `--read-data-subset=5%` reads a *random* 5% each run. That's good for spot checks, but there's no guarantee that everything gets covered. Prefer `n/t` for nightly runs.
- **If a check reports errors,** stop running `forget`/`prune` until you understand why. See restic's [troubleshooting guide](https://restic.readthedocs.io/en/stable/077_troubleshooting.html).


---

## Security trade-offs of one shared repo

A shared repo gives the most deduplication and the simplest restores. The cost:

- **Every machine can read every machine's backups.** All restic passwords unlock the same master encryption key, so this is true whether or not each machine has its own password. A compromised laptop exposes the servers' backed-up data too.
- **Every machine can delete.** restic needs write and delete access to the bucket (it creates and removes lock files), so a compromised machine could also damage the repo.

If you need a machine that can't read or delete other machines' backups, give it its own separate repository (or look at restic's [rest-server](https://github.com/restic/rest-server) in `--append-only` mode). It won't share deduplication with the main repo.

### Cutting off a lost or retired machine

**With per-machine credentials:** delete its B2 application key in the B2 console (that cuts off storage access immediately). Then find its entry in `restic key list` and run `restic key remove <id>`. Nothing changes on the other machines.

**If you share one set:**

1. In B2, create a new application key (step 1.5).
2. On the maintenance machine, make a new password and add it to the repo:
   ```bash
   openssl rand -base64 48 > /root/new.password
   restic key add --new-password-file /root/new.password
   ```
3. Put the new B2 key and the new password on **every remaining machine**, and save both in your password manager.
4. Once every machine uses the new set, delete the old B2 key in the console, then remove the old password from the repo: `restic key list`, then `restic key remove <old id>`. restic won't remove the key you're currently using, so run this with the new password loaded.

**Either way:** removing a restic key doesn't change the repo's master encryption key, so a machine that already had access could have kept a copy of it. Deleting the B2 key is the step that really cuts the machine off, because without it the machine can't reach the data at all.


---

## Troubleshooting

**"repository is already locked"**: something holds a lock. Often it's a backup still running, or a stale lock from a run that was killed (laptop lid closed, reboot, Ctrl-C). Check `restic list locks`, make sure nothing is actually running, then run `restic unlock` to remove stale locks. Use `restic unlock --remove-all` only if that isn't enough **and** no machine is using the repo. An interrupted *prune* is the worst case: every machine's next run fails until the lock is removed. ([docs](https://restic.readthedocs.io/en/stable/100_references.html#locks))

**A machine's snapshots show up under two hosts** (e.g. `ALICE-LAPTOP` and `alice-laptop`): it ran without `--host` at least once. Fix the backup command. Old snapshots can be relabeled with `restic rewrite --new-host alice-laptop --host ALICE-LAPTOP`, or just left to age out.

**`Access Denied` / 403**: that machine's keyID or applicationKey is wrong, or the key isn't allowed to access this bucket.

**`no such host` / connection errors**: the endpoint in `RESTIC_REPOSITORY` doesn't match the one on the bucket's page.

**`wrong password or no key found`**: the machine's password file doesn't match any key in the repo. It may have been removed with `restic key remove`. Check with `restic key list` from the maintenance machine.

**B2 storage (and the bill) keeps growing even though prune runs**: the bucket's lifecycle setting is still the default, "Keep all versions of the file". Change it as in [B2 setup, step 3](#lifecycle). The hidden data is deleted within a day or so. Then compare the bucket size in the console with `restic stats --mode raw-data` to confirm.


---

## Reference links

**Restic**
- [Documentation home](https://restic.readthedocs.io/en/stable/)
- [Installation](https://restic.readthedocs.io/en/stable/020_installation.html)
- [Preparing a repository: Backblaze B2](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html#backblaze-b2)
- [Backing up](https://restic.readthedocs.io/en/stable/040_backup.html) / [excluding files](https://restic.readthedocs.io/en/stable/040_backup.html#excluding-files) / [environment variables](https://restic.readthedocs.io/en/stable/040_backup.html#environment-variables)
- [Listing, finding, checking (`snapshots`, `find`, `check`)](https://restic.readthedocs.io/en/stable/045_working_with_repos.html#checking-integrity-and-consistency)
- [Restoring](https://restic.readthedocs.io/en/stable/050_restore.html)
- [forget and prune](https://restic.readthedocs.io/en/stable/060_forget.html)
- [Encryption and managing keys](https://restic.readthedocs.io/en/stable/070_encryption.html)
- [Locks](https://restic.readthedocs.io/en/stable/100_references.html#locks)
- [Troubleshooting](https://restic.readthedocs.io/en/stable/077_troubleshooting.html)

**Backblaze B2**
- [Pricing (storage, 3× free egress)](https://www.backblaze.com/cloud-storage/pricing)
- [Transaction pricing](https://www.backblaze.com/cloud-storage/transaction-pricing)
- [Create and manage buckets](https://www.backblaze.com/docs/cloud-storage-create-and-manage-buckets)
- [Application keys](https://www.backblaze.com/docs/cloud-storage-application-keys) / [creating them](https://www.backblaze.com/docs/cloud-storage-create-and-manage-app-keys)
- [Lifecycle rules](https://www.backblaze.com/docs/cloud-storage-lifecycle-rules)
- [Server-side encryption](https://www.backblaze.com/docs/cloud-storage-server-side-encryption)
- [S3-compatible API](https://www.backblaze.com/docs/cloud-storage-s3-compatible-api)
