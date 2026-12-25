# Setup guide

A step-by-step deployment guide, validated end-to-end on a real headless Ubuntu server. For the *why*
behind each decision, see [`ARCHITECTURE.md`](ARCHITECTURE.md); for exact error messages and fixes if
something goes wrong, see [`TROUBLESHOOTING.md`](TROUBLESHOOTING.md) — several steps below hit real,
non-obvious failure modes during development, called out inline with a link to the full details.

Commands below use placeholder paths/names in `<angle brackets>` — replace them with your own. Where
this project's own real deployment used a specific value (e.g. a folder name, a network name), that's
called out explicitly so you know it's an example, not a requirement.

## Prerequisites

- A Core Devices Pebble Index 01 ring, paired with the [Pebble mobile app](https://github.com/coredevices/mobileapp)
- An Obsidian vault with the [Self-hosted LiveSync](https://github.com/vrtmrz/obsidian-livesync) plugin
  installed and syncing through your own MinIO (or other S3-compatible) bucket
- A headless Ubuntu server reachable via SSH, with Docker Engine + Compose plugin (see Phase 0 if not)
- An existing n8n instance (self-hosted), reachable from that server
- An [OpenRouter](https://openrouter.ai/) API key (one key, free choice of underlying model — see Phase 4)

## Phase 0 — Docker Engine on the server

Skip if Docker is already installed. No Docker Desktop needed — plain Docker Engine + Compose plugin:

```bash
sudo apt-get remove docker docker-engine docker.io containerd runc

sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo systemctl enable --now docker
sudo usermod -aG docker $USER && newgrp docker

docker run --rm hello-world   # sanity check
```

## Phase 1 — Clone the repo and configure secrets

```bash
# 1. Clone this repo wherever you want it deployed from
git clone https://github.com/Delta-43/pebble-index-research-agent.git
cd pebble-index-research-agent

# 2. Create this project's own internal network (isolates searxng — see ARCHITECTURE.md)
docker network create pebble-agent-internal

# 3. Copy and fill in the real .env — never commit this file
cp docker/.env.example docker/.env
chmod 600 docker/.env
```

Now edit `docker/.env`:

- **`LIVESYNC_S3_*`** — your MinIO/S3 endpoint, bucket, access key, secret key. Get these from the
  Self-hosted LiveSync plugin's own settings (Obsidian → Settings → Self-hosted LiveSync → Sync
  Settings), or from wherever you originally configured your MinIO/S3 remote. `LIVESYNC_PASSPHRASE` can
  stay blank — the vault's E2EE passphrase isn't needed here (see Phase 2).
- **`LLM_API_KEY`** — leave blank. The OpenRouter key goes into n8n directly as a credential (Phase 4),
  not into this compose stack.
- **`SEARXNG_URL`** — leave as the default (`http://searxng:8080`) unless you change the `searxng`
  service name in `docker-compose.yml`. If another container on n8n's network answers to `searxng`, use
  `http://pebble-searxng:8080` (an alias this compose file adds).
- **`SEARXNG_CONTACT_URL`** — a contact for Wikimedia's user-agent policy, as a `mailto:` or a web form.
  Required: SearXNG 2026.11.12 and later won't load Wikipedia, Wikidata or OpenStreetMap without one, and
  `docker compose` refuses to start `searxng` while it is unset.
- **`VAULT_MIRROR_DATA_PATH`** / **`VAULT_MIRROR_PATH`** — pick two absolute host directories (e.g.
  `/data/vault-mirror/data` and `/data/vault-mirror/vault`). They'll be created if they don't exist.
- **`N8N_NETWORK_NAME`** — the Docker network your *existing* n8n container is already on. Find it with:
  ```bash
  docker inspect <your-n8n-container-name> --format '{{json .NetworkSettings.Networks}}'
  ```
  (or `docker network ls` and match by inspecting candidates). Every n8n install names this differently
  depending on its own compose project name — this project's own deployment happens to use
  `n8n_n8n_internal`, but don't assume that's yours.

Then generate the SearXNG secret (a checked-in placeholder won't work — see
[`TROUBLESHOOTING.md`](TROUBLESHOOTING.md#searxng-deployment-searxng-service) for why):

```bash
cp docker/searxng/settings.yml.example docker/searxng/settings.yml
sed -i "s/ultrasecretkey/$(openssl rand -hex 32)/" docker/searxng/settings.yml
```

## Phase 2 — Bootstrap the vault mirror

`livesync-cli` needs a one-time, interactive bootstrap before it can run unattended — it needs your
vault's E2EE passphrase once, which is why this can't be automated into `docker-compose.yml`.

```bash
# Build the CLI image (also happens automatically on first `docker compose up`, but building it once
# here lets you run the one-off bootstrap commands below directly)
docker build -f src/apps/cli/Dockerfile -t livesync-cli https://github.com/vrtmrz/obsidian-livesync.git#1.0.56-cli

DATA_DIR=<same as VAULT_MIRROR_DATA_PATH in docker/.env>
VAULT_DIR=<same as VAULT_MIRROR_PATH in docker/.env>
mkdir -p "$DATA_DIR" "$VAULT_DIR"

# 1. Create a fresh settings file
docker run --rm -v "$DATA_DIR":/data livesync-cli init-settings /data/livesync-settings.json

# 2. Apply the Setup URI exported from Obsidian (Settings → Self-hosted LiveSync → Sync Settings →
# copy/QR "Setup URI"). Needs -i (interactive) since it prompts for the URI's passphrase on stdin.
printf '%s\n' "$SETUP_URI_PASSCODE" | \
  docker run -i --rm -v "$DATA_DIR":/data -v "$VAULT_DIR":/vault livesync-cli \
    --settings /data/livesync-settings.json setup "$SETUP_URI"

# 3. One-time device acceptance — only needed the first time this specific device (this CLI install)
# connects. <remote-id> is the key under `remoteConfigurations` in the settings.json step 2 wrote.
docker run --rm -v "$DATA_DIR":/data -v "$VAULT_DIR":/vault livesync-cli \
  --settings /data/livesync-settings.json --vault /vault unlock-remote <remote-id>

# 4. Pull once and materialise real files
docker run --rm -v "$DATA_DIR":/data -v "$VAULT_DIR":/vault livesync-cli \
  --settings /data/livesync-settings.json --vault /vault sync
docker run --rm -v "$DATA_DIR":/data -v "$VAULT_DIR":/vault livesync-cli \
  --settings /data/livesync-settings.json --vault /vault mirror

# 5. Journal Sync doesn't replicate the .obsidian/ config folder, but obsidian-mcp (Phase 3) refuses a
# vault without one — create an empty one once:
docker run --rm -v "$VAULT_DIR":/vault alpine mkdir -p /vault/.obsidian
```

If step 2 instead fails with `The remote database is locked and this device is not yet accepted`, that
*is* step 3 — run it and retry. See
[`TROUBLESHOOTING.md`](TROUBLESHOOTING.md#livesync-cli--vault-mirror-spike-livesync-s3) if anything else
goes wrong here.

## Phase 3 — Deploy the stack

```bash
cd docker
docker compose up -d
```

This starts `livesync-cli` (in continuous `daemon` mode — picks up from the one-shot bootstrap above, and
builds the CLI image from the pinned upstream tag), `searxng`, `mcp-obsidian`, and `mcp-searxng`.
`mcp-obsidian` and `mcp-searxng` come from GHCR: `.github/workflows/docker-publish.yml` publishes them on
every change to `main`, and `pull_policy: always` fetches the newest on each `up`.

**Want to build them locally?** (a fork, or testing a Dockerfile change) Add the override file:
`docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build`. The base file has no
`build:` on purpose: a local build would be tagged with the same name as the published image, so what runs
could silently differ from what CI published. Both images read
their config from environment variables at runtime (`MCP_PORT` on both; `VAULT_NAME`/`VAULT_MOUNT` on
`mcp-obsidian`) — see each Dockerfile's comments, or [Reconfiguring things
later](#reconfiguring-things-later) generally.

Verify each service:

```bash
# searxng: real search results, JSON format. No host port is published (internal-only by design), so
# run the check from a throwaway container on the same network:
docker run --rm --network pebble-agent-internal curlimages/curl:latest \
  -s 'http://searxng:8080/search?q=test&format=json'

# mcp-obsidian / mcp-searxng: SSE handshake, reachable from n8n specifically
docker exec <your-n8n-container-name> wget -qO- --timeout=3 http://mcp-obsidian:8801/sse
docker exec <your-n8n-container-name> wget -qO- --timeout=3 http://mcp-searxng:8802/sse
```

Each should return `event: endpoint` / `data: /messages/?session_id=...` and then hang (that's correct —
it's a long-lived SSE stream; `Ctrl+C` or let the command time out).

## Phase 4 — Wire up n8n

**Step 1 — mount the vault mirror into n8n itself, and clear two default security restrictions.** The
Local File Trigger node runs inside n8n's own container, so it needs read access to the same host path
`livesync-cli` writes to. Edit n8n's own `compose.yml` (wherever your n8n stack lives — **not** this
repo) to add a bind mount and two environment variables. Recent n8n versions exclude
filesystem-touching nodes by default (sensible for an internet-facing instance), and this workflow
needs two of them re-enabled:

```yaml
    environment:
      # ...your existing vars...
      # Re-enable just the Local File Trigger node; leave the more dangerous executeCommand blocked.
      NODES_EXCLUDE: '["n8n-nodes-base.executeCommand"]'
      # Default only allows file-system nodes to touch ~/.n8n-files. Add the vault mirror mount path.
      N8N_RESTRICT_FILE_ACCESS_TO: '/vault-mirror;~/.n8n-files'
    volumes:
      - <your VAULT_MIRROR_PATH>:/vault-mirror:ro
```

Mount it at exactly `/vault-mirror` — that's the path baked into the workflow JSON you'll import next.
Then apply it:

```bash
docker compose up -d <your-n8n-service-name>   # or however you normally restart your n8n deployment
```

This briefly restarts n8n (a few seconds of downtime; `healthz` recovers on its own). **Both env vars
are required — missing either one makes the trigger fail silently**: the workflow shows
"Published"/"Active" in the UI with no error, but the trigger either never registers or throws `Access
to the file is not allowed.` on every run. See
[`TROUBLESHOOTING.md`](TROUBLESHOOTING.md#n8n-workflow-build-n8n-workflow-trigger-n8n-workflow-agent)
for exactly what each failure looks like if you hit it anyway.

**Step 2 — import the workflow.** First create the two data tables the workflow uses (Phase 7,
step 1). Without them, the import works but every run fails at **Acquire Run Lock**.

```bash
docker cp n8n/workflows/pebble-index-research-agent.json <your-n8n-container-name>:/tmp/wf.json
docker exec <your-n8n-container-name> n8n import:workflow --input=/tmp/wf.json
```

⚠️ If you ever re-run this later (e.g. after `git pull`-ing an updated version of this workflow), it
will silently overwrite the credential/model you set in Step 4 below and deactivate the workflow — see
[`TROUBLESHOOTING.md`](TROUBLESHOOTING.md#n8n-workflow-build-n8n-workflow-trigger-n8n-workflow-agent).

**Step 3 — check the ring-notes folder name matches your vault.** This project's own vault saves
transcribed notes to a folder called `Index Inbox/` — yours may be named differently (check your vault,
or the Pebble app's settings). If so, open the imported workflow in the n8n editor, click the **Watch
Index Inbox** node, and change its `Folder to Watch` field from `/vault-mirror/Index Inbox` to
`/vault-mirror/<your folder name>`. Nothing else needs to change — the rest of the workflow reads the
folder name through automatically.

**Step 4 — add an OpenRouter credential.** The `OpenRouter Chat Model` node's credential ships
intentionally unset. Click that node in the editor and attach (or create) an OpenRouter credential —
just an API key from [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys). To choose a
model, edit that same node's **Model** field — it's a plain string, e.g. `openai/gpt-5-mini`,
`anthropic/claude-sonnet-4.6`, `google/gemini-3.1-pro-preview`, or any other slug from
[openrouter.ai/models](https://openrouter.ai/models) (including free-tier models) — no node graph
changes needed to switch models later, just edit that field.

**Step 5 — activate the workflow**, then restart n8n once more:

```bash
docker compose up -d <your-n8n-service-name>   # or however you normally restart your n8n deployment
```

n8n only builds its list of which triggers to actually start listening for **once, at process boot** —
activating a workflow while n8n is already running updates the database immediately, but the running
process won't actually start watching until it restarts.

## Phase 5 — Test it

Drop a `.md` file into your ring-notes folder (or record a real note on the ring). The folder is
root-owned (the official `livesync-cli` image doesn't drop privileges — see
[`TROUBLESHOOTING.md`](TROUBLESHOOTING.md#livesync-cli--vault-mirror-spike-livesync-s3)), so write it
via a throwaway container rather than a plain shell redirect, which will hit `Permission denied` for
most users:

```bash
printf -- '---\ntags: [index, index_note]\n---\n\nWhat is the best way to brew pour-over coffee at home?\n' | \
  docker run --rm -i -v <your VAULT_MIRROR_PATH>:/vault alpine sh -c \
    "cat > '/vault/<your folder name>/test-note.md'"
```

Within a few seconds, check (if the file trigger missed the note, the 30-minute sweep picks it up):

- **n8n's Executions list** — a new run of "Pebble Index → Research Note" should appear.
- **Your vault's `Research/` folder** — a new, titled, tagged note with a `source` link back to the
  original.
- **Your phone/desktop Obsidian** — the new note should sync down automatically via
  Self-hosted LiveSync, next time it connects. This works even if no Obsidian instance was open on any
  device while the note was created — see
  [`TROUBLESHOOTING.md`](TROUBLESHOOTING.md#livesync-cli--vault-mirror-spike-livesync-s3) for how to
  verify sync directly against your MinIO bucket if you want independent confirmation before waiting on
  your phone.

## Phase 6 — Add the manual Watch Inbox trigger (optional)

If you've also deployed [`pebble-watch-obsidian-notes`](https://github.com/Delta-43/pebble-watch-obsidian-notes)
("Delta Notes" — a separate, deliberately decoupled project that lets you dictate notes from a Pebble
watch straight into your vault's `Watch Inbox/` folder), you can add a second, **manually-fired** trigger
to this same workflow: a webhook that researches the newest `Watch Inbox/` note that has no backlink
yet, the moment you call it. `Watch Inbox/` is opt-in by design: the 30-minute sweep and the file
trigger only research `Index Inbox/`, so quick dictated reminders never cost a research run. The
webhook shares the same lock, retry limit, result check and alerts as the automatic path.

This is already included in `n8n/workflows/pebble-index-research-agent.json` (the **Watch Inbox
(Manual)** node). Nothing extra to import — just:

**Step 1 — create a Header Auth credential.** The webhook ships with `authentication: headerAuth` but no
credential attached (same "ships unset" pattern as the OpenRouter credential in Phase 4). In the n8n
editor: **Settings → Credentials → New → Header Auth**, then pick a header name (e.g.
`X-Watch-Inbox-Token`) and a random secret value (`openssl rand -hex 32` is fine). Click the **Watch
Inbox (Manual)** node and attach this credential.

**Step 2 — check the folder name.** This project's own vault uses `Watch Inbox/` for Delta Notes' notes
(that project's own default). If yours differs, change the folder name in two places: the **List Inbox
Notes** node's glob (`/vault-mirror/{Index Inbox,Watch Inbox}/*.md`) and the `FOLDER` line in the
**Pick Next Note** Code node.

**Step 3 — publish.** Unlike the Index Inbox trigger, a webhook doesn't need an n8n restart to register
after publishing — just Publish/Activate the workflow as usual.

**Step 4 — fire it:**

```bash
curl -X POST https://<your-n8n-host>/webhook/watch-inbox-research \
  -H "X-Watch-Inbox-Token: <your secret value>"
```

A `403` means the header's missing or wrong; a `200` with `{"message":"Workflow was started"}` means it's
running — check n8n's Executions list for the run.

> [!NOTE]
> **If Delta Notes writes into the same vault mirror this project already mounts** (the common case —
> both projects can share one physical vault while staying decoupled at the workflow level), you may hit
> the same permission gotcha this project's own deployment did: `obsidian-mcp` writes every note as
> owner-only (`0600`), which a non-root reader (like this trigger, or n8n's own process) can't read back.
> This repo's `docker/mcp-obsidian/Dockerfile` already includes a background fix (a small `inotifywait`
> watcher that loosens new files to `644` the instant they're written) — see
> [`TROUBLESHOOTING.md`](TROUBLESHOOTING.md#manual-watch-inbox-trigger-permission-fix) for the full story
> if you're running an older `mcp-obsidian` image built before this fix landed (`docker compose pull
> mcp-obsidian && docker compose up -d mcp-obsidian` picks it up).

### Triggering it without a terminal

"Manually" should mean one tap, not SSH-ing in to run `curl`. A few ways to make that one tap happen:

- **iOS**: the built-in **Shortcuts** app — a "Get Contents of URL" action, method `POST`, one header
  (your token). Add it to your Home Screen, a Lock Screen/Action Button widget, or trigger it by Siri
  phrase. Free, built-in, and the token never leaves your phone.
- **Android**: there's no first-party Shortcuts equivalent, but **[HTTP
  Shortcuts](https://github.com/Waboodoo/HTTP-Shortcuts)** (open-source, Play Store/F-Droid) does exactly
  this — one tap, a POST request with headers, pinnable as a home-screen icon or widget. **Tasker** works
  too if you already use it.
- **Desktop (macOS/Windows/Linux)**: skip IFTTT — routing your webhook URL and auth token through a
  third-party cloud service just to fire one POST cuts against this whole project's self-hosted, no
  exposed-attack-surface design (see the README's "Why this design"). Instead, wrap the same `curl`
  command from Step 4 in something one-click:
  - **macOS**: the Shortcuts app (same recipe as iOS, on Ventura+), or a `.command` file bound to a
    Raycast/Alfred custom command.
  - **Windows**: a `.bat`/`.ps1` script (curl ships with Windows 10+) pinned to the taskbar, or Windows
    11's built-in **Power Automate Desktop** for a no-script button.
  - **Linux**: a shell script + a `.desktop` launcher, or bound to a keyboard shortcut.

## Phase 7 — Alerts, health checks and update PRs

Without this phase, a failed run or a stopped sync is silent: you only find out by checking n8n. This
phase uses [Healthchecks.io](https://healthchecks.io) (the free plan is enough), which runs off your
server. Each part of the pipeline pings a check. When a part reports a failure, or its pings stop,
Healthchecks.io notifies you by email, or by phone push or chat if you add those under
**Integrations**. Because the alerting runs elsewhere, it also catches the whole server going down.
See [`TROUBLESHOOTING.md`](TROUBLESHOOTING.md#reliability-sweep-lock-alerts-and-pinning-2026-11-07) for
why each part exists.

**Step 1 — create the two data tables** (n8n editor → **Overview → Data tables → Create**). The
research workflow finds them by name:

| Table | Columns |
|---|---|
| `pebble_research_lock` | `lockName` (string), `owner` (string), `leaseUntil` (date) |
| `pebble_research_notes` | `notePath` (string), `status` (string), `attempts` (number), `lastExecutionId` (string), `lastError` (string) |

Add one row to `pebble_research_lock`: `lockName` = `research`, `owner` empty, `leaseUntil` any past
date. The research workflow uses it as a lock, so only one run works at a time. The lock is safe
against two runs starting in the same instant on Postgres (tested). On SQLite this is untested.

**Step 2 — create three checks** in a Healthchecks.io project (**Add Check**, then set the period
and grace time):

| Check | Period | Grace | Pinged by |
|---|---|---|---|
| `pebble-research` | 30 minutes | 30 minutes | Research workflow at the end of every sweep; `/fail` from the alerts workflow when a run fails |
| `pebble-watchdog` | 6 hours | 1 hour | Watchdog workflow; `/fail` when it finds a problem |
| `pebble-host` | 15 minutes | 15 minutes | `scripts/pipeline-healthcheck.sh` from cron; `/fail` when a host check fails |

Each check has a ping URL like `https://hc-ping.com/<uuid>`. Treat these like passwords. Put the
`pebble-host` URL in `docker/.env` as `HEALTHCHECKS_HOST_PING_URL`.

**Step 3 — import the alerts and watchdog workflows**, the same way as Phase 4 step 2:
`n8n/workflows/pebble-research-alerts.json` and `n8n/workflows/pebble-research-watchdog.json`. Replace
the placeholder ping URLs with your own:

- `YOUR-PEBBLE-RESEARCH-CHECK-UUID`: in the research workflow's **Ping Healthchecks** node and in the
  alerts workflow.
- `YOUR-PEBBLE-WATCHDOG-CHECK-UUID`: in the watchdog's **Report To Healthchecks** node and in the
  alerts workflow.

In the watchdog, attach your OpenRouter credential to **Check OpenRouter Credits**, and change its
timezone in **Settings** if you're not in Europe/Warsaw.

**Step 4 — connect them.** Publish **Pebble Research → Alerts**. Then open **Settings** on both the
research workflow and the watchdog, set **Error Workflow** to *Pebble Research → Alerts*, and publish
both. Run the watchdog once from the editor: the `pebble-watchdog` check should turn green.

What you get:

- **An alert for every failed run**, with the error, the node and a link to the execution in the ping
  body. The next clean sweep marks the check up again.
- **A watchdog every 6 hours** that reports low OpenRouter credit (under $2), notes that failed 3
  times, notes marked done without a backlink, and `Index Inbox/` notes waiting over a day.
- **An alert when pings stop**: n8n is down, the sweep or watchdog is broken, cron stopped, or the
  server is off.

**Step 5 — schedule the host check.** `scripts/pipeline-healthcheck.sh` covers what n8n can't check
about itself: whether n8n and the other containers are running and healthy, whether SearXNG returns
results, and whether `livesync-cli` uploaded the newest research note to MinIO. Add it to your
crontab (`crontab -e`):

```cron
*/15 * * * * /path/to/repo/scripts/pipeline-healthcheck.sh >> $HOME/.pebble-pipeline-healthcheck.log 2>&1
```

It reads `HEALTHCHECKS_HOST_PING_URL` and `VAULT_MIRROR_PATH` from `docker/.env`, and the container
names from the top of the script. Run it by hand first: it prints `OK` or the problems it found.

**Step 6 — turn on update PRs.** Every image and package is pinned to an exact version, so nothing
changes under you. To hear about new versions, install the free [Renovate](https://github.com/apps/renovate)
GitHub app on your fork. `renovate.json` makes it open PRs on Monday mornings for the Dockerfiles,
`docker/docker-compose.yml` and the pinned packages. Renovate only sees files in this repo, so pin
your own n8n, MinIO and tunnel compose files by hand.

## Phase 8 — Research on double click & hold (Pebble app 2.0.0 and later)

Since app 2.0.0 (2026-11-17) the Index agent answers general questions itself with a short web search and
saves no note, so those questions never reach `Index Inbox/`. This phase gives research its own gesture:
**double click & hold** sends the transcript straight to n8n, and a normal hold keeps working as before.

**Step 1 — import the workflow** `n8n/workflows/pebble-index-research-webhook.json`. Attach the Header
Auth credential from Phase 6 (or a new one) to **Index Research Webhook**. If your inbox folder isn't
`Index Inbox/`, change it in the **Build Note** node. Set the alerts workflow from Phase 7 as this
workflow's error workflow, then publish. A webhook needs no n8n restart.

**Step 2 — set up the gesture** in the Pebble app's Index settings. Set **Double click & hold** to
**Webhook only**, then fill in its webhook:

| Setting | Value |
|---|---|
| Webhook URL | `https://<your-n8n-host>/webhook/index-research-note` |
| What to send | Transcription |
| Send as JSON | On |
| Header | your credential's header name and secret value |

**Step 3 — test it.** **Send test event** should show `200 OK`; it saves no note on purpose. Then double
click & hold and ask a question: the note appears in `Index Inbox/` and is researched like any other.

The webhook replies only after the note is written, so the app retries if saving fails. File names come
from the recording time (to the second), so a retry can't create a second note: `obsidian-mcp` refuses to
overwrite a file. A retry of a note that was already saved therefore gets a `500` and raises an alert;
check `Index Inbox/` before assuming the recording was lost.

## Reconfiguring things later

Everything below is a one-off edit + restart, not a redeployment — you don't need to repeat Phases 0-5.

**Rotate/update MinIO credentials** — edit `LIVESYNC_S3_*` in `docker/.env`, then
`docker compose up -d livesync-cli` (from `docker/`). Note the vault's own E2EE passphrase is separate
from these S3 credentials and isn't stored in `.env` at all (see Phase 2) — rotating your MinIO access
key doesn't touch it.

**Switch the LLM model or provider** — open the workflow in the n8n editor, click the
`OpenRouter Chat Model` node, edit the **Model** field (any OpenRouter slug — see Phase 4 step 4).
Whether this needs a restart to take effect wasn't specifically verified (only trigger-registration
behavior was confirmed to require one) — restart to be safe:
`docker compose up -d <your-n8n-service-name>`. It's fast (a few seconds) and always safe.

**Change the ring-notes folder name** (e.g. your Pebble app config changes, or you're adapting this
for a different note-taking source) — edit the **Watch Index Inbox** node's `Folder to Watch` field in
the n8n editor (see Phase 4 step 3), then restart n8n. This one likely *does* need the restart even more
than the model change above: the trigger's filesystem watcher is set up once when the trigger activates,
so an in-place path edit probably won't move an already-running watcher without a
deactivate/reactivate-equivalent cycle — restarting is the one path confirmed to work.

**Customize the tags every note gets, or the research note's structure/instructions** — edit the
`Research Agent` node's **System Message** in the n8n editor (or `n8n/workflows/pebble-index-research-agent.json`
directly, then re-import — see the re-import warning in `docs/TROUBLESHOOTING.md` before doing that on a
live, customized workflow). By default every note gets `interests` and `questions` tags in addition to
2-5 topical ones (step 7 of the prompt) — change or remove that instruction if you want different
defaults.

**Move the vault-mirror host paths** — edit `VAULT_MIRROR_DATA_PATH`/`VAULT_MIRROR_PATH` in
`docker/.env`, move the actual directories on disk to match, then `docker compose up -d` (from
`docker/`) to pick up the new mounts. Remember n8n's own `compose.yml` also bind-mounts
`VAULT_MIRROR_PATH` (Phase 4 step 1) — update that mount too, and restart n8n.

**Regenerate the SearXNG secret** (e.g. you suspect it leaked) —
`sed -i "s/<old-value>/$(openssl rand -hex 32)/" docker/searxng/settings.yml`, then
`docker compose up -d searxng`.

**n8n's Docker network changed name** (e.g. you recreated its compose project) — update
`N8N_NETWORK_NAME` in `docker/.env`, then `docker compose up -d` (from `docker/`) to reattach
`mcp-obsidian`/`mcp-searxng`.

**Change the internal port `mcp-obsidian`/`mcp-searxng` listen on, or `mcp-obsidian`'s vault name** —
set `MCP_PORT` (both images) or `VAULT_NAME`/`VAULT_MOUNT` (`mcp-obsidian` only) as `environment:`
entries on the relevant service in `docker/docker-compose.yml`, then `docker compose up -d`. These are
internal-only (no host port published — see the security note in `docker-compose.yml`), so there's
rarely a reason to change them, but both images read their config from env vars rather than baking it
into the image specifically so this doesn't require a rebuild.
If you change `VAULT_NAME`, also change the vault id in the `Research Agent` node's **System Message**
("The vault id is always `notes`"). The agent uses that id instead of calling `obsidian_list_vaults`.

**Change the Watch Inbox folder name, or rotate its webhook token** — edit the **List Watch Inbox
Notes** node's glob (folder name) or swap the Header Auth credential on the **Watch Inbox (Manual)** node
(token rotation) in the n8n editor, then Publish. Unlike the Index Inbox trigger, this one doesn't need
an n8n restart — see Phase 6.

**Pulling an updated version of this repo** — `git pull`, then re-run any changed Dockerfile/compose
steps (`docker compose up -d`, from `docker/`; a new `livesync-cli` tag needs a rebuild, `docker compose up -d --build livesync-cli`). If `n8n/workflows/pebble-index-research-agent.json`
changed, **don't blindly re-import it** if you've customized your live workflow (model, credential,
system prompt) — re-importing silently overwrites all of that with whatever's in the file. See
`docs/TROUBLESHOOTING.md` for the safer surgical-edit approach, or just manually re-apply the specific
change from the diff.
