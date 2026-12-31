---
title: Server, backups and updates
slug: server-backups-updates
sidebar_position: 4
tags: [administration, backups, updates, server, email]
---

The **System** pages (permission `system.admin`) manage the machine the system runs on through a small privileged
agent, `ctrl32-telemetry-agent`, that performs only a closed list of operations — it is never a general shell. Every
action asks for a reason and is audited. Every field of these pages is listed in the
[System pages reference](system-reference.md).

## What the System pages do

- **Server** — the state of the service, host, network, database and files; restart the service and its parts.
- **Domain and TLS** — HTTPS with Caddy and automatic certificates (Linux).
- **VPN** — the server's own WireGuard network for technicians, site routers and devices, with access rules
  (Linux); see [VPN](../vpn/index.md).
- **Backups** — manual and daily, optionally encrypted.
- **Redundant database** — a one-time copy, a continuous replica or a hot standby on a second PC.
- **Updates** — how new versions arrive (manually, with a notice, or automatically in a maintenance window), install
  one from the distribution point or from an uploaded offline package.
- **E-mail (SMTP)** — the outgoing e-mail of the server, with a test message.
- **License** — activate or install the licence; see the included updates and the number of cameras.

The agent is a systemd unit or a Windows service set up by the installers. Where it does not run, the pages show
read-only information and say so. On Windows, Domain and TLS and the VPN are not managed: set the certificate in
`config.toml`.

![System → Domain and TLS: the certificate and the configuration with domain, additional domains, e-mail for certificate notices, certificate challenge and a reason](img/domain-and-tls.webp)

![System → VPN: the server and licence cards, the peers and the access rules](../vpn/img/vpn-page.webp)

## Backups

A backup is one package with:

- the database;
- `config.toml` — including the secret keys without which password hashes and encrypted settings cannot be used;
- the web server and VPN (WireGuard) configuration;
- `manifest.json` — the version, the database figures and a checksum of every file, so a restore can be checked;
- `RESTORE.txt` — the steps of restoring it.

Backups are made **daily** at a set time (default 02:30) or by hand, **encrypted with a passphrase** and kept by a
grandfather–father–son rule: by default the last 14 days, one a week for 4 weeks and one a month for 12 months.
Each kept backup takes room on the server's disk: on a small disk keep fewer (for example 3 days, 2 weeks, 1 month).

![System → Backups: the state, the offsite copy and the last restore test, the daily schedule with the retention](img/backups.webp)

**Offsite copy.** A backup on the server's own disk does not survive that disk. Set a target away from the server — a
folder on another disk or a mounted network share, an **SFTP** server or **S3-compatible storage** — and every backup is
copied there encrypted and read back to check it. Only encrypted backups leave the server.

**Restore test.** Once a month the newest offsite copy is restored into a temporary database and compared with what
the backup recorded, so you know the backups can be restored before you need one. The protocol on the page shows every
step; a failed backup, copy or restore test opens an incident.

**Restoring** the live database is deliberately not a button: it is destructive and is done on the command line
following `RESTORE.txt` in the package. Keep the passphrase apart from the backups — without it they cannot be opened.

Every field is in the [System reference](system-reference.md#backups).

Camera recordings are not in the backup — they live on their own disk (see
[Recording and storage](../video-nvr/recording.md)).

## Updates

### Only signed releases

Every release carries a **signed manifest**: the version, the release date and the size and SHA-256 checksum of every
file, signed with the project's release key. The server installs a release only when the signature verifies with a
key built into the running version and every file matches the manifest — a changed file, an unknown key, a missing
signature or another version than requested refuses the update before anything on the server changes. This holds for
the distribution point, a mirror in your network and an uploaded package alike.

### Update modes

| Mode | What happens |
|---|---|
| Manual | nothing by itself; a system administrator checks and installs |
| Notify (default) | the server checks once a day; system administrators see a banner, server administrators get one e-mail per version (when e-mail works) |
| Automatic | in a weekly one-hour maintenance window the server installs **patch versions** (for example 0.76.0 → 0.76.1) — with the option also minor versions, never major ones |

The maintenance window is a day of the week and a start time in a time zone you choose (by default the server's).
An automatic update always takes a backup first. A version whose automatic installation failed is not tried again by
itself.

![The banner for system administrators: a newer version is available, with the buttons Open Updates and Later](img/update-banner.webp)

### Installation and automatic rollback

1. The release is verified (signature, files, the licence's included updates) — nothing is changed yet.
2. Optionally (always in the automatic mode) a **backup** of the database and the configuration is taken.
3. The running program is kept, the new one is put in place and the database is migrated.
4. The service restarts and the server waits until the new version reports itself healthy.

When the **database migration fails**, the previous program returns at once and the database is restored from the
backup of step 2. When the new version **does not become healthy** within the rollback time (default 10 minutes), the
previous program returns automatically. The database then keeps the new structure — migrations only add — so the
data written in the meantime is kept; if the older version cannot work with it, restore the backup named in the
history. Every installation and its result (installed, rolled back, failed) is listed in the history and written to
the [audit trail](audit.md); server administrators get an e-mail about a rollback.

With a licence, the page shows until when the licence includes updates; a version released later is not installed,
and the running system keeps working with everything it has (see [Licence](../licence/index.md#updates)). A server
without a licence can install every version. Running the installer again also updates an installation and keeps the
configuration.

![System → Updates, the status: the installed version, the available version with its release date, its signature and the step patch, the distribution point and the checks](img/updates.webp)

![System → Updates, the update mode: Manual, Notify or Automatic, the day and start of the window, the time zone, minor versions and the rollback time](img/update-mode.webp)

### Updates without the Internet

Each release has an **offline package**, `ctrl32-telemetry-<version>-offline.zip`, on the download page. It holds the
signed manifest, the programs for Linux (x86-64, ARM 64-bit, ARM 32-bit) and Windows, the checksums and the parts of
the object counting detector with their licences. Three ways to use it:

- **Upload package** on the Updates page: choose the file, give a reason and your password (and authenticator code).
  The server verifies the whole package before keeping anything, then installs it exactly like an online update —
  backup, migration, automatic rollback. Uploading is possible only in the browser, not with an API token or an AI
  assistant. The limit is 2048 MB (`[agent] max_package_mb`).
- **Command line** on the server: `ctrl32-telemetry update --file ctrl32-telemetry-0.76.0-offline.zip`. It shows what
  the package contains and asks before installing (`--yes` skips the question, `--no-backup` skips the backup). When
  the agent service does not run, the command installs by itself (run it as root or administrator).
  `ctrl32-telemetry update verify --file …` only checks a package.
- **A mirror in your network**: on a machine with the Internet, `ctrl32-telemetry update mirror --to /srv/ctrl32-mirror`
  copies the latest release with full verification (`--no-detector` leaves out the detector parts). Serve the
  directory with any web server and set `[agent] update_url = "http://mirror.example.local/ctrl32-mirror"` on each
  server. The servers then check, notify and update from the mirror; a mirror cannot change what is installed,
  because the signature is checked on every server.

![System → Updates, Upload package: the package file, the backup option, the reason, your password and the authenticator code](img/update-package.webp)

The detector installation (see [Counting with cameras](../object-counting/cameras.md#install-the-detector)) uses the
parts of an uploaded package or of the mirror when they are there.

## Operating system

**System → Operating system** (Linux servers with apt) shows how many updates of the operating system are available
and how many of them are security updates, when the package lists were downloaded, whether a reboot is required and
for which packages, and the health of the machine: software RAID (degraded, rebuilding), the network links and the
disks' own health (when smartmontools is installed; a disk that smartctl cannot read, for example behind some RAID
controllers, is shown as *unknown*).

- **Check for updates** downloads the package lists and lists what can be upgraded; nothing is installed.
- **Install updates** installs every upgrade without questions — configuration files you changed are kept — in its own
  system unit, so it finishes even when services, the agent included, restart. The page shows its log. Services that
  use upgraded libraries may restart for a moment; a new kernel needs a reboot.
- **Reboot server** asks for a reason and a confirmation and reboots in one minute; until then the reboot can be
  cancelled. It is refused while an installation, an update of telemetry.digital, a backup or a restore test runs.
  The page waits and reloads when the server is back.

Every request and every result is in the [audit trail](audit.md); a failed installation is mailed to the server
administrators. The history lists the last jobs.

![System → Operating system: the updates available with the security ones, the package lists, reboot required and the health with RAID, network and disks](img/os-updates.webp)

![System → Operating system after the installation: its log, reboot required for libssl3t64 and the history](img/os-after-upgrade.webp)

**System → Logs** shows the last lines of the logs of the service, the server agent, the reverse proxy, the database,
the VPN, the Cloudflare tunnel and the kernel, with a filter and *Follow* for new lines.

![System → Logs: the log of the service with the lines count, Follow and a filter](img/logs.webp)

For an emergency the **Server** page has a *Remote management* card with the MeshCentral address and the node of this
server, and the *Emergency remote desktop* button; see [Remote management](remote-management.md).

## E-mail (SMTP)

*System → Server → E-mail (SMTP)* sets the outgoing e-mail used for alarm notifications, scheduled reports, password
reset links and the notices of the server:

- the SMTP server and port, the **security** — STARTTLS (port 587), SSL/TLS (port 465) or none (only for a relay on
  the server itself or in the local network; the page warns about it);
- the user name and **password** — the password is stored encrypted and never shown again; leave the field empty to
  keep it;
- the sender address and name, an optional reply-to address and the recipients of alarm e-mails.

**Send test e-mail** sends a message with the values of the form, even before you save them, and shows the
conversation with the mail server — so a wrong port, a refused login or a missing encryption is visible at once. Test
messages appear in the delivery log of notifications.

Settings saved on the page take precedence over the `[smtp]` section of `config.toml`; *Use config.toml* removes them.
With `override = true` in `[smtp]` the file always applies and the page is read-only.

![System → Server → E-mail (SMTP): the outgoing e-mail settings and a test e-mail with the conversation of the mail server](img/email-smtp.webp)

## A second database server

Attach a second PC with a one-time pairing code (valid 15 minutes) for:

- a **one-time copy** with a verified, safe detach;
- a **continuous replica** offsite;
- a **hot standby** with manual failover and fencing (the former primary cannot come back as a second primary).

At most three replicas can be attached. A replica is not a backup: deleted data is copied too.

![System → Redundant database: this server's role, node, epoch and replicas, the functions one-time copy, continuous replica and hot standby, and the list of replicas with the button Attach a replica](img/redundant-database.webp)

## Health and monitoring

- `/healthz` for load balancers and monitoring.
- `/metrics` for Prometheus (needs `data.read`): data completeness, alarm latency, queues, flows, open incidents, the
  clock check.
- What the database writes and keeps, for planning the disk (since 0.99.0, in `/metrics`): `ctrl32_db_wal_bytes_total` (the
  write-ahead log; its rate is not the growth of the data), `ctrl32_db_wal_retained_bytes` (kept for the slowest
  replica), `ctrl32_db_wal_archive_failures_total` and `ctrl32_db_wal_archive_age_seconds` (when archiving is on),
  `ctrl32_db_size_bytes`, `ctrl32_replica_lag_seconds`, `ctrl32_replica_lag_bytes`, `ctrl32_disk_free_bytes` and
  `ctrl32_disk_size_bytes`.
- `/.well-known/security.txt` publishes `security.contact` and points to `/security-policy`, the security policy
  of the product served as plain text by every server.
- Logs can be forwarded to syslog (`log.syslog`); the server checks its clock against NTP (`[time]`).

### Disk space

A full disk stops the database and with it the whole server. Every minute the server checks the disks holding the
system, its data directory and the backups, and opens an incident (e-mail and Web Push to administrators):

| Incident | Severity | Raised when |
|---|:---:|---|
| Server disk is running low | major | less than 15 % of the disk is free |
| Server disk almost full | critical | less than 5 % (or less than 1 GB) is free |
| Video limit too large for the server disk | major | the recordings share the disk with the server and *Disk space for recordings*, once reached, would leave less than 15 % free |

A condition has to last two checks in a row; the incident resolves itself once the disk has 2 % more free than the
limit. Space is usually freed by keeping fewer [backups](#backups), lowering *Disk space for recordings* or giving the
recordings their own disk. A disk used only by the recordings is watched by the video incident *Video storage almost
full* ([Video settings](../video-nvr/settings.md#monitoring-incidents)).

## Reporting a vulnerability

If you find a security problem, write to **info@telemetry.digital** and do not publish it before it is fixed.
The full policy is on the `/security-policy` page of every server, for example
`https://portal.telemetry.digital/security-policy`.

## Configuration file

One file, `config.toml` (`/etc/ctrl32-telemetry/` on Linux, `C:\ProgramData\ctrl32-telemetry\` on Windows), with
sections for the web server, MQTT, database, e-mail, logs, gaps, time, security, reports, firmware, video, licence,
agent and maps. A fixed list of keys — the profile, listen addresses, database, e-mail, logs, secrets, reports and the
licence service — can also be set by environment variables `CTRL32_…`. Every key, its default and the variables are
in the [configuration reference](config-reference.md).
