# Hermes Agent

[Hermes Agent](https://github.com/NousResearch/hermes-agent) as a Telegram ops assistant for this
homelab. The model is your choice — any provider Hermes supports; see
[Choosing a model](#choosing-a-model) for free options. It can look at containers, logs, host health and Postgres
statistics, and restart or update the Docker Compose projects on the host — the stacks in this
repo and any other app deployed there. Nothing more.

Unlike the other folders this is **not a compose stack**: Hermes runs on the host as an
unprivileged `hermes` user, so that Linux (not the agent's own judgement) enforces what it can do.
Running it in Docker would mean mounting the Docker socket (root on the host), and Hermes skips its
dangerous-command checks on container backends.

## Security model

| Allowed | How |
|---------|-----|
| Project list, container list, per-project status and logs, `git-status` (pending commits), filtered `inspect`, `docker.service` journal, which database each container uses (`databases`) | `sudo -n homelab-manage.sh <action>` — the only sudo rule `hermes` has; `databases` prints only the database name taken from a container's env (`DB_NAME`, `POSTGRES_DB`, or the path of a Postgres URL) |
| `restart` / `update` (git pull + pull + up --build) / `update-images` (git pull + pull + up -d, no build), whole project or one service, of any Compose project; `restart-docker` | Same wrapper; it finds the project's folder and compose files from Docker's own labels |
| `uptime`, `free`, `df`, `top`, `systemctl status docker`, `systemctl --failed`, `systemctl list-timers` | Plain commands, no privilege needed |
| Disk health (`disk-health`), HTTPS certificate expiry (`cert-status`) | Wrapper runs `smartctl` as root and prints a summary per disk; reads the certificates Nginx Proxy Manager serves (`/etc/letsencrypt`, `/data/custom_ssl`) — public certificates only, never the private keys |
| Home Assistant: entity states (`ha-states`, `ha-state`), history (`ha-history`), logbook (`ha-logbook`), automations and their definitions (`ha-automations`, `ha-automation`), log (`ha-log`), switching lights and switches (`ha-light`, `ha-switch`) | The wrapper holds a token Hermes never sees; its only writes are `turn_on/off/toggle` on `light.*` and `switch.*`; tokens, image URLs, GPS coordinates and webhook ids are filtered out |
| Backups (`backup-status`): latest local backup, checksum check, backup log, copies on Google Drive; starting one now (`backup-run`) | Wrapper reads the archives folder as root and runs `rclone` inside the `backup` container; the rclone config never leaves it. `backup-run` starts the container's own `backup.sh` detached, and is refused while its lock is held |
| Media (`media-health`, `media-queue`, `media-stuck`, `media-title`, `media-releases`, `media-import-preview`, `vpn-status`); removing a stuck download (`media-queue-remove`) | Wrapper calls Sonarr/Radarr/Prowlarr on `127.0.0.1` with the API keys taken from their containers' env, passed to `curl` through a file descriptor (never on a command line). `media-releases` makes the apps search the indexers but grabs nothing. The only write is `media-queue-remove`: deletes one queue item (and its download in qBittorrent), optionally blocklisting the release, which makes the app search for another. `vpn-status` asks `ipinfo.io` for gluetun's and the host's public IP |
| Monitoring: Loki log search (`loki-search`, `loki-errors`), Prometheus queries (`metrics`), firing alerts (`alerts`) | Wrapper queries `127.0.0.1:3100` / `:9090` read-only; it builds the LogQL itself, PromQL is length-capped with a timeout. Alert rules stay code in `monitoring/prometheus/rules/` — Hermes only drafts them |
| Postgres: reading `crypto_ambush`, `sharedledger`, `tradelog` and `tradeschool`, plus connections, locks and stats | `hermes_ro` role: `pg_read_all_data` + `pg_monitor`, read-only transactions, 30 s timeout, 3 connections; `CONNECT` granted only on those databases |
| Project source code (`code-ls`, `code-show`, `code-grep`) and `git-pull` | Read from git `HEAD` as the folder's owner — gitignored files (`.env`…) are unreachable and secret-looking files (`.env*`, `*.key`, `*secret*`…) are refused even if committed |
| AliExpress product search and price watches (`price-hunt`) | Unprivileged CLI in `/usr/local/bin` (root-owned), stdlib Python; reads the public AliExpress site over 443, no API key needed |
| Page watches and reminders (`page-watch`) | Unprivileged CLI in `/usr/local/bin` (root-owned), stdlib Python; fetches the page you name over 443 like a browser without JavaScript, never logs in |
| Messages from your Telegram account only | `TELEGRAM_ALLOWED_USERS`; everyone else is ignored silently |

| Denied | How |
|--------|-----|
| Any direct Docker command (`prune`, `down -v`, `rm -f`, `run -v /:/host`, …) | `hermes` is not in the `docker` group and has no socket access |
| Root shell, `/etc`, firewall, formatting disks | sudoers allows only the wrapper; the wrapper rejects any other argument |
| `.env` files (of every project), `ha_token`, Vaultwarden data, rclone config | The installer sets `chmod 600` on `.env` files in each project folder (`ha_token` gets `640` group `65534`, the only group Prometheus needs) and checks that the project owners' homes are closed to other users |
| Container env vars via `docker inspect` (`POSTGRES_PASSWORD`, `ADMIN_TOKEN`, …) | The wrapper's `inspect` prints a fixed template that never includes env |
| `INSERT` / `UPDATE` / `DELETE` / `DROP` / `ALTER` / `TRUNCATE`; reading Vaultwarden | `hermes_ro` has read-only grants only; `vaultwarden` DB revokes `CONNECT` from `PUBLIC` and `hermes_ro` gets no `CONNECT` grant on it |
| LAN, other host services, Docker networks | nftables egress rule for the `hermes` uid: DNS, `127.0.0.1:5432` and outbound 443 only |

Hermes' own settings in [`config.yaml`](./config.yaml), installed root-owned as its managed config
so the agent can't change them, add a second layer: `approvals.mode: manual`
(you approve dangerous commands from Telegram), `deny` globs for Docker/firewall/secrets, no
auto-approval in cron or one-shot sessions, and `HERMES_WRITE_SAFE_ROOT` limiting file writes to
its own directories. Treat these as a seatbelt, not the wall.

The files that steer the agent — `AGENTS.md`, the scheduled jobs' pre-run scripts and the repo's
skills — sit in its own home, where owning the folder would let it rename even a root-owned file
and drop in its own. `install-host.sh` makes them root-owned **and immutable** (`chattr +i`), so
the kernel refuses to change, rename or delete them for anyone but root; it lifts the flag while it
reinstalls them and sets it again on exit. The agent can still write its own memory and skills
(held for your approval) and its own Hermes install in `~/.local`, which `hermes update` needs
writable.

The `browser`, `connections` and `cronjob` toolsets are left available on purpose. Keep in mind
that a browser session logged into a web UI (Home Assistant, Grafana, Nginx Proxy Manager) with
your credentials sidesteps every wrapper limit. Scheduled jobs get **no tools** by default
(`platform_toolsets.cron: []`): a pre-run script gathers their data, so a run nobody watches
can't restart anything. The bot creating its own scheduled jobs from chat (`cronjob` toolset) is a
deliberate choice: such a job runs its prompt unattended, with whatever tools it opts into, and can
also edit or remove the jobs `install-host.sh` made (re-running the script recreates removed ones,
not edited ones). `approvals.cron_mode: deny` refuses dangerous commands in those runs, but wrapper
calls aren't among them. To switch a toolset off, list it under `agent.disabled_toolsets` in
`config.yaml`.

### What to know before relying on it

- **Wrapper actions are not prompted, on purpose.** Hermes' approval prompt only fires on its
  built-in dangerous patterns; `sudo -n homelab-manage.sh restart media` doesn't match any. This is
  deliberate so Hermes can update images on its own; there is no approval gate or out-of-band
  notification for wrapper writes, and none is planned. Every call is still logged
  (`journalctl -t homelab-manage`). The hard guarantee is only that the worst it can do is restart
  or update an existing Compose project (or the Docker daemon). That includes any app you deploy
  on the host, so live bots or anything with state you care about are in reach of a restart.
- **Logs are attacker-controlled text.** Nginx access logs carry strings from the internet; a
  crafted line could try to steer the agent into a restart. That is why the wrapper is so narrow.
- **`update` and `update-images` pull the whole git checkout** the project lives in (`git pull --ff-only` as the
  folder's owner; skipped if it isn't a checkout), then pull and redeploy that one project (or
  only the named service when `[service]` is used). `update` runs `pull --ignore-buildable` and
  `up -d --build`; `update-images` runs `pull` and `up -d` without `--build`, so prebuilt/registry
  images are pulled and started without rebuilding. Hermes cannot push or edit any checkout — it
  cannot even read them.
- **Every `restart`, `update` and `update-images` waits for health.** Up to 2 minutes for containers
  that are still starting, then it fails unless each one is running (and `healthy`, if it has a
  healthcheck) or is a one-shot that exited 0, listing the state of each. `restart` takes an
  optional service like `update`. A slow build plus that wait can exceed Hermes' 180 s command
  timeout (`terminal.timeout`): the deploy still finishes, but the bot sees a timeout.
- **Compose runs as the project folder's owner**, who must be in the `docker` group (you are, if you
  run `docker compose` without sudo). That keeps everything it writes — `~/.docker/buildx`, build
  output — owned by you, and uses your registry logins.
- **Only projects that have containers are reachable.** The folder comes from the labels Compose
  puts on its containers, so a project that was taken `down` completely can't be found until you
  bring it up once by hand. Hermes can never start a project that was never deployed.
- **Open internet on 443 is a deliberate choice.** The agent (terminal, browser, `page-watch`,
  `price-hunt`) may reach any HTTPS site; there is no host allowlist or filtering proxy, and none
  is planned. The accepted cost: an agent steered by injected text could send what it reads
  (database rows, logs) to any server, and services you publish on a public domain are reachable
  like any other site, still behind their own login. The firewall only keeps it off the LAN,
  Docker networks and this host's own ports.
- **`restart-docker` restarts every container**, Postgres included.
- Every wrapper call is logged: `journalctl -t homelab-manage`.

## Files

| File | Installed as |
|------|--------------|
| `install-host.sh` | Run once as root; sets up everything below |
| `homelab-manage.sh` | `/usr/local/bin/homelab-manage.sh` (root, 0755) |
| `hermes.sudoers` | `/etc/sudoers.d/hermes` |
| `hermes-egress.nft`, `hermes-egress.service` | `/etc/hermes/hermes-egress.nft`, a oneshot unit that loads it at boot |
| `hermes-gateway.service` | `/etc/systemd/system/hermes-gateway.service` |
| `config.yaml` | `/etc/hermes/config.yaml` — Hermes' managed config (root-owned; wins over its own config) |
| `.env.example` → `.env` | `/home/hermes/.hermes/.env` and `/home/hermes/.pgpass` |
| `AGENTS.md` | `/home/hermes/workspace/AGENTS.md` (root-owned, immutable), hard-linked as `/home/hermes/AGENTS.md` because the Telegram gateway loads context from the home dir, not `terminal.cwd` — the agent's operating instructions (loaded at session start; `/new` after changing it) |
| `price-hunt/` | `/usr/local/lib/price-hunt` + `/usr/local/bin/price-hunt` (root-owned) — [price hunting](#price-hunting) |
| `page-watch/` | `/usr/local/lib/page-watch` + `/usr/local/bin/page-watch` (root-owned) — [page watching](#page-watching) |
| `homelab-manage-tests/` | Not installed: tests of `homelab-manage.sh` ([Testing the wrapper](#testing-the-wrapper)) |
| `agent-context/` | `/usr/local/lib/agent-context` (root-owned) — what both CLIs read about Hermes: its model and key, timezone and Telegram chats |
| `skills/price-hunter/SKILL.md` | `/home/hermes/.hermes/skills/shopping/price-hunter/` (root-owned, immutable folder) |
| `skills/page-watcher/SKILL.md` | `/home/hermes/.hermes/skills/productivity/page-watcher/` (root-owned, immutable folder) |
| `scripts/*.sh` | `/home/hermes/.hermes/scripts/` (root-owned, immutable folder) — pre-run scripts of the [scheduled jobs](#scheduled-jobs), plus a generated `price-watch-<chat>.sh` / `page-watch-<chat>.sh` per chat |
| [`../postgres/hermes_ro.sql`](../postgres/hermes_ro.sql) | Run once inside `postgresdb` |

## Install

Prerequisites: the `postgres` stack is up and the app stacks have created their databases, and you have a Telegram bot token
([@BotFather](https://t.me/BotFather)), your numeric Telegram user id
([@userinfobot](https://t.me/userinfobot)) and an API key for the model provider you pick ([Choosing a model](#choosing-a-model)).

1. **Read-only database role** (pick a password):

   ```bash
   docker cp postgres/hermes_ro.sql postgresdb:/tmp/hermes_ro.sql
   docker exec -it postgresdb psql -U root -d postgres \
     -v ro_password='<password>' -f /tmp/hermes_ro.sql
   ```

2. **Secrets:**

   ```bash
   cd hermes
   cp .env.example .env    # fill in all four values; same DB password as step 1
   ```

3. **Host setup** (user, wrapper, sudoers, firewall, units, secrets):

   ```bash
   sudo ./install-host.sh
   ```

   It stops if your home directory is readable by other users or if `hermes` is in a privileged
   group, and tells you the fix.

4. **Install Hermes as the `hermes` user.** Read the installer first; it needs no root:

   ```bash
   curl -fsSL https://hermes-agent.nousresearch.com/install.sh -o /tmp/hermes-install.sh
   less /tmp/hermes-install.sh
   sudo -iu hermes bash /tmp/hermes-install.sh --non-interactive --skip-browser --skip-computer-use
   ```

   The browser tool still works: Hermes downloads its headless Chromium on first use, and
   `install-host.sh` (step 3) installs the system libraries it needs, which `hermes` can't
   (without them it fails with `libasound.so.2` missing).

5. **Check the model and start the gateway:**

   ```bash
   sudo -iu hermes /home/hermes/.local/bin/hermes config    # managed keys from /etc/hermes/config.yaml
   sudo ./install-host.sh                                   # again, now that Hermes exists: creates the scheduled jobs
   sudo systemctl enable --now hermes-gateway
   journalctl -u hermes-gateway -f
   ```

   Don't use `hermes gateway install` — the repo's unit already runs it as `hermes`, behind the
   egress firewall, with the write root set.

## Verify

Run these on the host after installing; each line says what you should see.

```bash
sudo -iu hermes docker ps                              # permission denied on the Docker socket
sudo -iu hermes sudo -n /usr/bin/id                    # "a password is required" — no other sudo
sudo -iu hermes sudo -n /usr/local/bin/homelab-manage.sh ps              # container table
sudo -iu hermes sudo -n /usr/local/bin/homelab-manage.sh restart foo     # no compose project 'foo'
sudo -iu hermes sudo -n /usr/local/bin/homelab-manage.sh inspect postgresdb | grep -i password  # nothing
sudo -iu hermes cat /home/juanjo/docker/homelab/postgres/.env  # permission denied (adjust to your repo path)
sudo -iu hermes psql service=homelab -c 'select count(*) from pg_stat_activity'  # a number
sudo -iu hermes psql service=homelab -c 'create table t(x int)'      # read-only transaction error
sudo -iu hermes psql "service=homelab dbname=vaultwarden" -c 'select 1'  # permission denied for database
sudo -iu hermes curl -sS -m 5 http://192.168.1.1        # times out (LAN blocked)
sudo -iu hermes curl -sS -m 5 https://api.telegram.org  # responds
sudo -iu hermes mv /home/hermes/.hermes/scripts /home/hermes/.hermes/s  # Operation not permitted
sudo -iu hermes rm /home/hermes/AGENTS.md               # Operation not permitted
```

Then from Telegram: message the bot from your account (it answers) and from another account
(silence).

## Home Assistant

Hermes can read entity states ("¿está encendida la luz del salón?", "temperature in the
bedroom?"), read the logbook (what changed when, and what caused it) and state history, check
automations and the Home Assistant log for problems, explain why an automation didn't do what
you expected, and switch **lights** and **switches** (smart plugs) on or off. It can't touch other devices, automations or configuration. A Home Assistant token can do far
more than that, so it never reaches Hermes: `install-host.sh` stores it root-only in
`/etc/homelab-manage/ha_auth_header`, and only the wrapper uses it — reads, plus
`turn_on` / `turn_off` / `toggle` on `light.*` and `switch.*` entities. The log comes from the
`homeassistant` container's output (`docker logs`), since the compose file discards the log file.

### Why didn't my automation work?

Ask "¿por qué no se encendió la luz del pasillo anoche?" and Hermes reads the automation's
definition (`ha-automation`), whether and when it ran (`ha-logbook`), and the history of the
entities in its triggers and conditions around that time (`ha-history`, which unlike the logbook
includes numeric sensors such as lux or temperature). From that it tells you which trigger didn't
fire or which condition failed, and proposes the YAML fix; it can't apply it.

- The definition is read by the wrapper (as root) from `automations.yaml` in the folder mounted
  at `/config` in the `homeassistant` container — the file the automation editor writes.
  Automations defined elsewhere in YAML (`configuration.yaml`, packages) aren't found. Values of
  keys like `password`, `api_key`, `webhook_id` or `latitude` are replaced with `<hidden>`;
  everything else in the automation (messages, entity names) goes to the model provider.
- Home Assistant's automation **traces** (the step-by-step record of each run) would be more
  precise, but its API only serves them to administrators, and the `hermes` user is not one on
  purpose.

1. In Home Assistant, create a user `hermes` (Settings → People → Users; **not** an administrator).
   Log in as it, open its profile → Security → **Long-lived access tokens** → Create token.
2. Put it in `hermes/.env` as `HA_TOKEN=…`, then:
   ```bash
   sudo ./install-host.sh && sudo systemctl restart hermes-gateway
   sudo -iu hermes sudo -n /usr/local/bin/homelab-manage.sh ha-states light
   ```
3. `/new` in each chat so the agent sees the new actions.

The non-admin user limits what the token could do if it ever leaked (no configuration changes),
but it could still switch any device — which is why it stays root-only. Every `switch.*` is
switchable, whatever it powers (a heater, the plug of this server): if one must never be switched
from chat, expose it in Home Assistant under another domain or hide it from the `hermes` user.

## Monitoring and alerts

Hermes reads the monitoring stack through the wrapper (Grafana itself isn't needed — it only
displays these): Loki for logs of every container over the last 30 days, including containers that
were since recreated, and Prometheus for metrics and currently firing alerts. Try "¿qué errores ha
habido hoy?", "has tradelog had timeouts this week?" or "memory trend of the backend".

It doesn't create alerts. Ask it for one and it tests a PromQL expression against real data and
replies with a rule in the format of `monitoring/prometheus/rules/home-automation.yml`. Add it to
a file there, commit, pull on the host, then reload Prometheus
(`docker compose restart prometheus` in `monitoring/`); Alertmanager delivers it to Telegram as
described in [monitoring/README.md](../monitoring/README.md#alerts--telegram).

Continuous checking stays with Prometheus: the [alert diagnosis job](#scheduled-jobs) only calls
the model when one of its alerts starts firing, so it barely touches the Gemini quota.

## Backups and media

"¿funcionó el backup de anoche?" → `backup-status`: the newest dated folder, its files checked
against `SHA256SUMS`, the backup log and the copies on Google Drive. The backup also exports
`homelab_backup_*` metrics, and `monitoring/prometheus/rules/backup.yml` alerts when a run fails,
no run has succeeded for 26 hours, or the Google Drive upload keeps failing (see [backup/README.md](../backup/README.md#monitoring)).

"haz un backup ahora" → `backup-run` starts the nightly `backup.sh` in the `backup` container
right away, detached (a full run outlasts the bot's command timeout), including the Google Drive
upload. It is refused while another run holds the backup lock; check the result with `backup-status`.

## Disks and certificates

"¿cómo están los discos?" → `disk-health`: `smartctl` on every disk it finds, with the overall
SMART verdict, temperature, power-on hours, NVMe wear and media errors, and the ATA counters that
predict failure (reallocated, pending and uncorrectable sectors). It needs `smartmontools`, which
`install-host.sh` installs.

"¿caducan los certificados?" → `cert-status`: every certificate Nginx Proxy Manager serves, fewest
days left first. It renews them 30 days before expiry, so one under 21 days means renewal is
failing; the morning summary lists those too.

"¿por qué no se descargó el último episodio de X?" → Hermes follows the chain: is it in the
library and monitored (`media-title`), what its history says (grabbed, failed, imported), whether
it is stuck in the queue and why (`media-queue`), whether indexers or the download client are
failing (`media-health`), and — if nothing was ever grabbed — runs an interactive search
(`media-releases`) to show why each release was rejected (quality profile, custom formats, size,
seeders). `vpn-status` checks that gluetun is up and that torrents leave through the VPN and not
the host's IP. It can't grab or change profiles.

"¿qué pasa con las descargas atascadas?" → `media-stuck` lists them with their queue ids and the
reason. Fake releases (`.exe`/`.zip`) get removed and blocklisted (the app then searches for
another), already-imported ones just removed — both with `media-queue-remove`, only after you say
yes. Season packs Sonarr can't map (`Invalid season or episode`) are shown file by file with
`media-import-preview`; mapping them stays a Manual Import in Sonarr's UI.

## Scheduled jobs

Each job gathers its data in a pre-run script (`scripts/`, run as `hermes` through the wrapper) so
the model gets one prompt and **no tools**:

| Job | Schedule | Model requests |
|-----|----------|----------------|
| Morning summary (`daily-report.sh`) | daily | 1 per day |
| Holdings report (`holdings-report.sh`) | daily | 1 per day; none while the household holds nothing |
| Capacity report (`capacity-report.sh`) | weekly (Mon 09:00) | 1 per week |
| Alert diagnosis (`alert-watch.sh`) | every 5 min | only when an alert starts firing; quiet runs exit without calling the model |
| Price watch (`price-watch.sh`), one per chat | hourly | only when one of the chat's watches reaches its target, hits a new low, or a product disappears |
| Page watch (`page-watch.sh`), one per chat | every 5 min | only when one of the chat's watches is met, a reminder is due, or a page keeps failing; each watch fetches its page at its own interval |

Price and page watches alert the chat they were set from. Hermes runs a job's script without
arguments and delivers to one fixed target, so `install-host.sh` creates a `price-watch-<chat id>`
and a `page-watch-<chat id>` job for every chat in `TELEGRAM_ALLOWED_USERS` (your private chat)
and `TELEGRAM_ALLOWED_CHATS`, each with a two-line `<job>-<chat id>.sh` script that passes its chat
id to the shared one. A watch set from a chat outside those lists is refused, since no job would
deliver it. After adding a chat to `TELEGRAM_ALLOWED_CHATS`, re-run `install-host.sh` to get its
jobs; after removing one, remove its two jobs with `hermes cron remove <name>`. Watches from before
this change stay with your private chat, and `install-host.sh` removes the old single
`price-watch` job.

The alert watcher sends a diagnosis next to Alertmanager's own message: which container, its
state and recent logs, errors across projects, and backup/media/Home Assistant/host details when
the alert is about those. It remembers what it already reported, so each alert is diagnosed once
(again only if it resolves and fires again). If Prometheus itself can't be queried, that is
reported once as `AlertWatcherCannotQueryPrometheus`.

`install-host.sh` creates them once Hermes is installed, the reports delivered to the first id in
`TELEGRAM_ALLOWED_USERS` and the watch jobs to their own chats; it holds their prompts and leaves jobs that already exist alone. The
bot can also create jobs from chat ("every Monday, tell me…"); jobs that must survive a reinstall
or need a pre-run script belong in `install-host.sh`.
Check them with `sudo -iu hermes /home/hermes/.local/bin/hermes cron list`.

Besides health, the summary lists projects whose folder has commits upstream that aren't pulled
yet (and whether `git pull --ff-only` can apply them), and containers on a floating tag (no tag,
`latest`, or a major version like `postgres:18`) whose tag now points to a newer image. Exact
versions (`1.37.4`) count as deliberate pins and aren't checked. The image check asks each
registry anonymously with HEAD requests, which don't count against Docker Hub's pull limit, so
private images show up as "could not check". Nothing is pulled or redeployed by the report: ask
Hermes to `update <project> [service]` (or `update-images <project> [service]` to skip building) for that.

The summary only mentions what needs a look; unavailable Home Assistant entities are left out as
noise (Zigbee/Wi-Fi drops), low batteries are kept.

The holdings report (08:10, after the hourly crypto price refresh) reads the Shared Ledger household
`casa` (`HOUSEHOLD` in the script) through the read-only `hermes_ro` role and values its active
crypto and ETF/stock holdings today and yesterday the way the app does: net quantity of BUY minus
SELL lots traded up to that day × latest price up to that day × FX into the household currency.
ETF/stock prices are taken one day earlier (yesterday's close vs the day before's, dates shown in
the output): at 08:10 there is no close for today yet, so each session's move shows up exactly once,
the morning after (Tuesday to Saturday), and Sunday and Monday show no ETF/stock change.
Snapshots aren't used (Casa takes them monthly). Because Shared Ledger overwrites crypto's daily
row in `price_history` on every hourly refresh (leaving only yesterday's closing price), the script
also saves each day's totals to `~/.hermes/state/holdings-report-<household>.tsv` and prints a
`vs the previous report` section comparing today's run against the previous saved report at the
same time of day. It flags crypto prices older than 3 hours, ETF/stock
prices older than 4 days and holdings with no price or FX rate; while nothing is held it sends
nothing. All jobs follow `timezone: Europe/Madrid` in `config.yaml`, whatever the host clock says.

Change the summary's language or contents by editing its prompt: `hermes cron edit <job_id>
--prompt '…'`. Pause one with `hermes cron pause <job_id>`.

## Price hunting

Ask in chat where something is cheapest, delivered to the Netherlands — "find a Shelly Plus 1PM
cheaper" — send a photo of a product/model label on Telegram to price-check it against online
offers, or ask for an alert — "tell me when it drops below €14". The `price-hunter` skill drives
[`price-hunt`](./price-hunt):

| Shop | Search | Price alerts |
|------|--------|--------------|
| AliExpress | Reads the public site, no API key needed; NL delivery, EUR, cheapest first | `price-hunt watch add "<name>" <€>` or `<link> <€>`; the chat's `price-watch-<chat id>` job checks hourly for the cheapest verified offer across sellers and messages that chat once per new low |
| Amazon EU (`.nl`, `.de`, `.es`, `.fr`, `.it`) | Search links (Amazon answers scripts with captchas); Hermes opens them with its browser tool. For a product (ASIN or link), `price-hunt keepa` gives Keepa's price-history chart per store, which Hermes reads to report current, lowest and highest price | Not from Hermes: set a tracker on the Keepa page `price-hunt keepa` links to |

Watches match listings with the help of the model (the same one Hermes chats with, read from
its managed config): each hourly check searches the product's name, and the model classifies
new listings as the product or as accessories/variants — verdicts are cached in `prices.db`, so
a quiet hour makes no model call. Alerts fire when the cheapest verified offer reaches the
target, undercuts the last notified price, or sets a new 30-day low even while above the target. Prices may leave out
shipping, and unverified cheap results are often a variant or an accessory; the skill tells
Hermes to filter those and say so.

The tool works out of the box after installation — no API keys or affiliate program signup
required. The Keepa charts come from Keepa's public chart image (`graph.keepa.com`), not its paid
API, so Hermes reads the numbers off the image with the model's vision: good for "is this a good
price?", not exact to the cent. Check it: `sudo -iu hermes price-hunt search shelly plus 1pm` and
`sudo -iu hermes price-hunt keepa B09B8X9RGM`.

Develop and test it with `uv` from `price-hunt/`: `uv run pytest`, `uv run mypy`,
`uv run ruff check`. The tests run the CLI against a fake AliExpress site, no network needed.

## Page watching

Ask for anything a web page will show later — "let me know when tickets for The Band on 14 March
go on sale", "tell me when the Pi 6 is back in stock at Kiwi" — or for a reminder — "remind me on
Friday at 09:55 to book". The `page-watcher` skill drives [`page-watch`](./page-watch): Hermes finds
the official page (or uses your link), writes the condition as one precise sentence, and picks how
often to check (hourly by default; every 5 minutes from just before an announced sale time).

Each check costs a model call only when the page actually changed:

1. The page is fetched like a browser without JavaScript and reduced to its visible text.
2. Only the lines around the event or product (the anchors the model picked when the watch was
   added) are compared with the last check; a change elsewhere on the page is ignored.
3. If they changed but the "not yet" wording the model noted ("Coming soon", "Sold out") is all
   still there and no "Buy tickets"-like wording appeared, nothing is asked either.
4. Otherwise the model reads that part and answers whether the condition is met. Verdicts are cached
   per version of the page, so a page that flips back and forth is judged once per version.

A met condition is reported once and the watch stops. A page that fails 3 checks in a row is
reported once (FAILING), and so is a page that costs 6+ model calls a day (NOISY), with the hint to
check less often or pick a simpler page. Reminders are sent at their local time (`timezone:` in
`config.yaml`) and cost no model call until then.

Limits:

- Big resellers and marketplaces (Ticketmaster, Eventim, large web shops) often answer scripts with
  Cloudflare, captchas or a queue, and many sites render with JavaScript. `page-watch add` refuses
  those pages and Hermes offers another page that will show it (the original source, an
  announcement page) or a reminder at the announced time instead.
- It tells you the page shows it; it can't book, buy, register or keep a place in a queue.
- With 5-minute checks the alert arrives up to ~5 minutes after the change, plus the model's reply.

Check it: `sudo -iu hermes page-watch list --all`. Develop and test it with `uv` from
`page-watch/` (and `agent-context/`): `uv run pytest`, `uv run mypy`, `uv run ruff check`. The tests
run the CLI against a fake site and a fake model endpoint, no network needed.

## Web dashboard

Hermes' own [web dashboard](https://hermes-agent.nousresearch.com/docs/user-guide/features/web-dashboard)
lets you browse, search, rename, export and delete sessions, chat with the agent, and see its logs,
scheduled jobs, skills and memory. It runs as `hermes-dashboard.service` (user `hermes`) behind
Nginx Proxy Manager and directly at `http://<host LAN IP>:9119`, **LAN only**, with its
username/password login.

1. In `hermes/.env`, set the address you'll give it, a username and a password:

   ```bash
   HERMES_DASHBOARD_PUBLIC_URL=https://hermes.example.com
   HERMES_DASHBOARD_BASIC_AUTH_USERNAME=juanjo
   HERMES_DASHBOARD_PASSWORD=<a long password>
   ```

2. Install and start it:

   ```bash
   sudo ./install-host.sh     # prints the address: http://<host LAN IP>:9119
   sudo systemctl enable --now hermes-dashboard
   journalctl -u hermes-dashboard -f
   ```

3. In Nginx Proxy Manager (`:81`):
   - **Access Lists → Add**: no authorization users; under **Access**, *allow* your LAN
     (e.g. `192.168.1.0/24`) and *deny* `all`.
   - **Proxy Hosts → Add**: the domain from `HERMES_DASHBOARD_PUBLIC_URL`, scheme `http`,
     forward to the address the script printed, port `9119`, **Websockets Support** and **Block
     Common Exploits** on, the access list above; on the SSL tab, a certificate and **Force SSL**.

How it fits the rest of the setup:

- **Where it listens.** On the host's LAN address (the source address of its default route), so
  LAN browsers can open it by IP and Nginx Proxy Manager, a container that can't reach the host's
  loopback, proxies to the same address. Hermes accepts only the bound address or the
  `HERMES_DASHBOARD_PUBLIC_URL` host in the `Host` header (DNS-rebinding guard), so `localhost` or
  another name won't work. The direct address is plain HTTP and skips the Nginx Proxy Manager
  access list: never forward port 9119 on the router, and give the host a DHCP reservation.
  `install-host.sh` writes the address to `/etc/hermes/dashboard.env` and adds the `all_dockers`
  network as `dashboard.trusted_proxies` to the installed `/etc/hermes/config.yaml`. Don't add a
  `dashboard:` block to `config.yaml` yourself; the script stops if you do.
- **Login.** On any non-loopback address Hermes refuses to start without a login. Only a scrypt
  hash of the password reaches Hermes' `.env`. Without a signing secret, logins reset whenever the
  dashboard restarts. The username/password login is meant for trusted networks only, so the
  access list is what keeps it off the internet. Exposing it beyond the LAN needs OAuth/OIDC
  instead.
- **The agent can't reach it.** The egress firewall drops the `hermes` user's traffic to Docker
  networks, the LAN and loopback below the ephemeral range (the host's own LAN address goes out
  through loopback), so the agent (and its browser tool) can't
  open the dashboard. The `hermes` user can read the password hash in its own `.env`.
- **The Chat tab is the full agent**, with the same tools and manual approvals as Telegram; you
  approve in the browser.
- **Settings stay in the repo.** The Config page writes `~hermes/.hermes/config.yaml`, which every
  key in this folder's `config.yaml` overrides. The API Keys page writes Hermes' `.env`, which
  `install-host.sh` rewrites from `hermes/.env` on every run. Change both here.
- After changing the password, run `sudo ./install-host.sh` and restart **both**
  `hermes-gateway` and `hermes-dashboard`. Remove `HERMES_DASHBOARD_PASSWORD` to turn the
  dashboard off: the script then disables the service.

## Choosing a model

Whatever model you use receives your logs, container names and DB stats, so its data terms matter
as much as its price.

| Provider (`model.provider`) | Model id | Cost | Catch |
|---|---|---|---|
| Google Gemini, OpenAI-compatible (`custom:gemini`) | `gemini-helium` *(default)*; any id from `https://generativelanguage.googleapis.com/v1beta/openai/models` | Free tier, or paid per token on a billed project | Free-tier content **is used to improve Google's products**; low quotas, and an agent turn makes several calls |
| OpenRouter (`openrouter`) | `nvidia/nemotron-3-ultra-550b-a55b:free` *(fallback)*; other `:free` models with tool support, e.g. `minimax/minimax-m3.1-flash:free` | Free | 50 requests/day (20/min) until you buy 10 credits once, then 1,000/day. Free providers may log or train on prompts — check the model page and OpenRouter's privacy settings |

This setup runs Gemini on a **billed** Google project: on paid services Google doesn't use
prompts or responses to improve its products, so the free-tier catch above doesn't apply. Only the
OpenRouter free fallback has that kind of catch.

Prices and free tiers change; check [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing)
and [OpenRouter models](https://openrouter.ai/models?max_price=0). One OpenRouter key also covers paid models, so
moving off a free model is just a different model id. Small models are weaker at multi-step tool use:
if the bot calls the wrapper wrongly or stops asking before restarts, try a stronger one.

Gemini runs as the custom provider `gemini` declared under `providers:` in `config.yaml`, pointed at
Google's OpenAI-compatible endpoint rather than Hermes' native `gemini` provider: that way
`price-hunt` and `page-watch` (which only speak OpenAI-style `/chat/completions`) use the same model
and key as the bot.

To switch, edit `model:` in this folder's `config.yaml` (the key always goes in `LLM_API_KEY`):

```bash
nano hermes/config.yaml                               # model.provider / model.default / model.base_url
nano hermes/.env                                      # LLM_API_KEY=<that provider's key>
sudo ./install-host.sh                                # from hermes/; prints which variable it used
sudo systemctl restart hermes-gateway
```

Always change `model.base_url` together with the provider (each provider's URL is in its docs;
OpenRouter's is `https://openrouter.ai/api/v1`). It is pinned because managed keys merge per
leaf: a `base_url` left in Hermes' own `config.yaml` by an earlier provider would otherwise be
sent with the new one's key — the symptom is `401 Missing Authentication header` and
`base_url=<the old URL>` in `~hermes/.hermes/logs/agent.log`.

`hermes model` / `hermes config set` refuse to change these keys: `config.yaml` is installed as
Hermes' managed config (`/etc/hermes/config.yaml`). `install-host.sh` reads the provider from it
and saves `LLM_API_KEY` as that provider's variable. It knows `gemini`, `custom:gemini`, `openrouter`,
`anthropic`, `openai-api`, `deepseek` and `custom:groq`; for any other provider it stops and asks you
to put the provider's own key variable in `hermes/.env` instead (any variable there is passed through as-is).

`/model <id>` in Telegram switches only the current chat. Cloud APIs need nothing else; a local model (Ollama on the LAN or host) is blocked by the
egress firewall until you add a rule for it in `hermes-egress.nft`.

Background tasks (context compression, session titles, the curator that writes memories and
skills) run on the main model. A task whose provider or key doesn't resolve falls back to
OpenRouter and logs a warning in `~hermes/.hermes/logs/errors.log`.

To spend fewer tokens, `config.yaml` sets `agent.reasoning_effort: low` (thinking is billed as output)
and `compression.threshold_tokens: 100000` (long chats are summarized from that size on). `price-hunt`
and `page-watch` send the same reasoning effort. Raise them
if the bot diagnoses worse or forgets details of a long chat; `/usage` shows what a chat has spent.

### Fallback model

When the primary fails (rate limit, outage), Hermes tries the entries of `fallback_providers` in
`config.yaml` in order and goes back to the primary once its limit resets. The only entry is
**OpenRouter's free `nvidia/nemotron-3-ultra-550b-a55b:free`**, within OpenRouter's 50 free
requests a day.

The fallback must be a **different provider** than the primary: an outage or a spent key takes
down every model of that provider, and OpenRouter's `free-models-per-day` limit is per account.
Groq's free plan doesn't work there: its tokens-per-minute cap is smaller than a single Hermes
request, which fails with `413 Request payload too large`.

Change the fallbacks in this folder's `config.yaml` (`fallback_providers:`). Entries on the primary's
provider use `LLM_API_KEY`; the key of the first other provider goes in `FALLBACK_API_KEY`, which
`install-host.sh` maps like `LLM_API_KEY`:

```bash
nano hermes/.env                                              # FALLBACK_API_KEY=<OpenRouter key>
sudo ./install-host.sh           # prints: FALLBACK_API_KEY -> OPENROUTER_API_KEY (provider openrouter)
sudo systemctl restart hermes-gateway
sudo -iu hermes /home/hermes/.local/bin/hermes fallback list
```

Don't use `hermes fallback add` / `hermes model` for this: the managed config wins anyway, and their
custom-endpoint picker stores keys in generated variables in Hermes' own `.env`, which the next
`install-host.sh` run wipes.

## Using it

Talk to the bot in plain language: "¿qué contenedores están caídos?", "últimos 200 logs de
monitoring", "¿hay bloqueos en Postgres?", "actualiza media". It proposes a restart or update and
waits for your yes.

### In a Telegram group

- Keep **your user id** in `TELEGRAM_ALLOWED_USERS`: it matches the sender, so it is what lets you
  command the bot in a group too. A group id there does nothing.
- Optionally pin the bot to that group with `TELEGRAM_ALLOWED_CHATS=-100…` (see `.env.example`).
  Don't use `TELEGRAM_GROUP_ALLOWED_CHATS`: it authorizes every member of the group.
- With BotFather's privacy mode on (the default) Telegram delivers only `/commands@yourbot`,
  replies to the bot and service messages — **not** `@mentions` or plain text, and the member list
  says the bot "has no access to messages". Turn it off: @BotFather → `/setprivacy` → your bot →
  Disable, then **remove the bot from the group and add it back** (the change only applies to
  groups joined afterwards).
- `TELEGRAM_REQUIRE_MENTION=false` (the default here) answers every message you send in the group;
  `true` answers only `@yourbot …` and replies to it — useful if you also chat with people there,
  since every message you send otherwise spends model requests.
- Other members' messages then reach the gateway but are dropped (`Blocked unauthorized user` in
  the journal) and don't enter the model's context.
- Quick delivery test: `/help@yourbot` in the group answers even with privacy mode on.
- Everyone in the group can read its replies (log excerpts, container names, DB stats).
- For price and page alerts set from the group to arrive there, the group id must be in
  `TELEGRAM_ALLOWED_CHATS`: that is where `install-host.sh` gets the chats it creates alert jobs for
  ([Scheduled jobs](#scheduled-jobs)).
- After editing `hermes/.env`: `sudo ./install-host.sh && sudo systemctl restart hermes-gateway`.

### Asking for data

"¿cuánto gané por mes en Tradelog este año?", "list the students of the last exam in curset": Hermes
finds the app's database with `databases` (names don't always match the project), reads the
tables with `\d`, then the app's own entities, models and migrations from the code committed in the
project's folder (`code-grep '@Entity'`, `'__tablename__'`, `'CREATE TABLE'`), so it knows enum
values, units and relations before writing SQL. It answers with the query it ran and any assumption
it took from the code. The code comes from the folder's git `HEAD`, so `git pull` there (or
`update`) when the schema has changed.

Hermes reads every database it can connect to (`pg_read_all_data`). The app databases revoke
`CONNECT` from `PUBLIC`, so [`postgres/hermes_ro.sql`](../postgres/hermes_ro.sql) grants it on each
one Hermes may read. To add another, grant it and add the line to that file:

```sql
GRANT CONNECT ON DATABASE <database> TO hermes_ro;
```

Vaultwarden gets no grant, so Hermes can't open it.

Whatever it reads goes to the model provider — keep that in mind for financial data on free tiers.

## Testing the wrapper

`homelab-manage-tests/` runs the real `homelab-manage.sh` inside a
[bubblewrap](https://github.com/containers/bubblewrap) sandbox (`bwrap`, unprivileged, no Docker
needed) whose `/usr/local/bin` holds fake `docker`, `curl`, `runuser`, `smartctl`…: the wrapper
pins `PATH` with `/usr/local/bin` first, so the fakes stand in without any test hook in the script.
The tests check argument validation (nothing runs on a rejected call), the secret filters of the
`code-*` actions against a real git repository, the health wait after deploys, the Home Assistant
writes, `backup-run`'s lock, `disk-health` and `cert-status` (with real certificates), and run
shellcheck on every script here.

```bash
cd hermes/homelab-manage-tests
uv run pytest && uv run mypy && uv run ruff check && uv run ruff format --check
```

## Maintenance

- **Update Hermes:** `sudo -iu hermes /home/hermes/.local/bin/hermes update`, then
  `sudo systemctl restart hermes-gateway`.
- **Changed a file in this folder:** run `sudo ./install-host.sh` again, then
  `sudo systemctl restart hermes-gateway` (Hermes reads config and `.env` at startup). For
  `AGENTS.md`, also `/new` in each chat.
- **Settings:** `hermes config` shows which keys are managed. Keys not in `config.yaml` stay
  editable with `hermes config set`; to pin one, add it to `config.yaml`.
- **Rotate a secret:** edit `hermes/.env`, re-run `install-host.sh`, restart the gateway.
- **Stop it now:** `sudo systemctl stop hermes-gateway` (or revoke the token in @BotFather).

## Uninstall

```bash
sudo systemctl disable --now hermes-gateway hermes-egress
sudo rm /etc/systemd/system/hermes-{gateway,egress}.service /etc/sudoers.d/hermes \
  /usr/local/bin/homelab-manage.sh /usr/local/bin/price-hunt /usr/local/bin/page-watch
sudo rm -r /etc/hermes /etc/homelab-manage /usr/local/lib/{price-hunt,page-watch,agent-context}
sudo systemctl daemon-reload
sudo chattr -R -i /home/hermes/AGENTS.md /home/hermes/workspace/AGENTS.md \
  /home/hermes/.hermes/scripts /home/hermes/.hermes/skills    # immutable files block userdel -r
sudo userdel -r hermes
docker exec -it postgresdb psql -U root -d postgres -c 'DROP ROLE hermes_ro'
```
