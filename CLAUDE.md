# CLAUDE.md

Guidance for Claude Code (or any AI coding agent) picking up work on this repository. This file
documents *this specific reference deployment* (its real hostnames, network names, folder names,
server paths) for continuity across sessions — it is not the public-facing guide. Someone else
following `README.md`/`docs/SETUP.md` to deploy their own instance will have different specifics
throughout; don't treat values here (e.g. `home_server`, `n8n_n8n_internal`, `Index Inbox`) as
requirements for anyone else's deployment.

## What this project is

An automated research pipeline: a voice note recorded on a **Core Devices Pebble Index 01** ring is
transcribed by the [Pebble mobile app](https://github.com/coredevices/mobileapp) and saved into an
Obsidian vault. This project watches for that new note, has an **n8n AI Agent** research the topic on
the web, and writes a titled, tagged "research note" back into the same vault — fully self-hosted, no
Docker Desktop, no paid Obsidian Sync, no third-party search API key required.

Read `README.md` first, then `docs/ARCHITECTURE.md` for the full design rationale — don't re-derive the
architecture from scratch, it's already been researched and decided (see "Key decisions" below).

## Current state (as of this writing)

**The full pipeline is working and validated against a real ring recording on the real server**
(`home_server`, hostname `delta-server`): the full `docker/docker-compose.yml` stack (`livesync-cli`,
`searxng`, `mcp-obsidian`, `mcp-searxng`) is deployed, and the n8n workflow
(`n8n/workflows/pebble-index-research-agent.json`, model backend on **OpenRouter** per user preference;
the live model is `deepseek/deepseek-v4-flash-0731` with zero-data-retention provider routing, since 2026-12-06)
is imported, activated, and confirmed working end-to-end with a real recorded note — trigger fired,
agent researched and wrote a correctly-tagged note with a backlink, `livesync-cli` pushed it to MinIO
(confirmed by checking the bucket directly, not the daemon's — misleadingly silent — console logs).
Also confirmed: sync works with **zero Obsidian instances live on any device** — Journal Sync is an
async, per-device-cursor log over object storage, not live replication.

Two real bugs surfaced and fixed against real usage (not caught by any infra-level test — both are
documented in full in `docs/TROUBLESHOOTING.md`):
- Two of n8n's own default security restrictions (`NODES_EXCLUDE`, `N8N_RESTRICT_FILE_ACCESS_TO`)
  silently killed the trigger with no UI error — required overriding both on n8n's own shared
  `compose.yml`.
- The agent itself would sometimes make an unnecessary extra tool call that overwrote its own
  just-created research note with a stray fragment, while n8n still reported `"status": "success"` —
  an agent-*behavior* bug invisible to any infra check, only caught by reading the actual execution
  trace (`get_workflow_execution` via n8n's own MCP server, `includeData: true`) and the actual note
  content. Fixed with an explicit "stop after step 7, no further tool calls" instruction in the system
  prompt; re-tested against the same real note and confirmed clean afterward.

Sessions now run directly on `home_server` (no `ssh home_server` hop needed) — see
`docs/ARCHITECTURE.md`/`docs/SETUP.md`/`docs/TROUBLESHOOTING.md` for the real findings behind every
service. When building/editing n8n workflow JSON, don't guess node schemas — read them from
`.../dist/node-definitions/nodes/**/v<N>.ts` inside the running `n8n` container (see
`docs/TROUBLESHOOTING.md`); don't assume a published/active workflow's trigger is actually running — a
restart is needed after every publish/activate while n8n is already running; and prefer n8n's own MCP
server's `update_workflow` (`setNodeParameter`) for single-field edits to a live, customized workflow
over re-importing the whole file, which silently clobbers credentials/model/active-state.

**Manual Watch Inbox trigger added and validated end-to-end (2026-09-10)**: a second, manually-fired
webhook trigger (`Watch Inbox (Manual)`) now shares the same live workflow, `Research Agent`, and tools —
it researches whichever note in `Watch Inbox/` is currently newest, on demand, rather than watching a
folder automatically. `Watch Inbox/` is written by a separate, deliberately decoupled sibling project,
[`pebble-watch-obsidian-notes`](https://github.com/Delta-43/pebble-watch-obsidian-notes) ("Delta Notes"),
which happens to share this project's own vault mirror. Built and edited live via the n8n MCP connector's
`update_workflow` operations (not a full re-import), then re-exported into
`n8n/workflows/pebble-index-research-agent.json`. Two real findings surfaced along the way, both fully
documented in `docs/TROUBLESHOOTING.md`:
- `obsidian-mcp` hardcodes `0600` on every file it writes (affecting `Research/` notes too, previously
  unnoticed since nothing needed to read those back) — fixed with a background `inotifywait`-based chmod
  watcher added to `docker/mcp-obsidian/Dockerfile`'s entrypoint, not a config change (there isn't one).
- The n8n MCP connector's `setNodeParameter`/`updateNodeParameters` operations are scoped to
  `node.parameters` only — attempting to set a true top-level node field (e.g. `notes`) silently writes a
  functionally-inert duplicate key instead of erroring. This cost two full publish-and-retest cycles
  before a `403`/`200` webhook probe surfaced it; `updateNodeParameters` with `replace: true` is the fix
  once a node is in this state.

**Sync outage fixed (2026-11-03)**: the phone stopped uploading for about five weeks. The bucket held
journals encrypted with two different keys, left over from a passphrase change and a reset that didn't
delete old journals, so any device starting fresh failed on the oldest journal. Fixed by rebuilding the
remote from the Desktop and resetting `livesync-cli`. At the same time `livesync-cli` was upgraded from
1.0.18 to **1.0.44** and pinned to the `1.0.44-cli` tag. Full write-up and the CLI reset procedure are in
`docs/TROUBLESHOOTING.md`.

**Agent timeout fixed and token use cut (2026-11-07)**: execution #53 failed with `Request timed out.`
after search engines blocked SearXNG (DuckDuckGo CAPTCHA, Brave and Google CSE rate limits) and the agent
kept rewording empty searches until its 20th model call hung for 10 minutes. Fixed in SearXNG's engine list,
the agent prompt (batched parallel searches, stop on empty results, vault id and date given), the Obsidian
MCP tool filter (2 of 12 tools), and the OpenRouter node (120 s timeout, 2 retries). The retry used 7 calls
and 35,719 tokens instead of 20 calls and 158,590+. Full write-up in `docs/TROUBLESHOOTING.md`.

**Reliability work (2026-11-07)**: alerts, sweep, lock and pinning, after a failure-point review. All
triggers now run one sweep (oldest unresearched `Index Inbox/` note, lock in n8n data table
`pebble_research_lock`, attempts in `pebble_research_notes`, backlink read back before marking done).
`Watch Inbox/` stays opt-in (webhook only, newest first) per the user's decision. Alerts go through
Healthchecks.io (project "Pebble Automation"; checks `pebble-research`, `pebble-watchdog`,
`pebble-host`). Ping URLs live in the live n8n workflows and in `docker/.env` (`HEALTHCHECKS_HOST_PING_URL`),
and the project API key is `HEALTHCHECKS_API_KEY` in `docker/.env`. None of these are in git.
`Pebble Research → Alerts` is the error workflow; `Pebble Research → Watchdog` runs every 6 hours;
`scripts/pipeline-healthcheck.sh` runs from host cron every 15 minutes. Images and packages are pinned (SearXNG and the Dockerfile base images by digest too);
Renovate opens update PRs every Monday morning. PRs get no CI (the only workflow publishes images on
pushes to `main`), so build and smoke-test a Renovate PR yourself before merging it, and check for
conflicts with the other open ones (several touch the same `FROM` or `image:` line). The n8n, MinIO and cloudflared
compose files outside this repo (`~/.docker_configs/`) were pinned by hand on 2026-11-07, but on
2026-12-06 n8n and cloudflared went back to `:latest` (n8n with `pull_policy: always`). They only update
when recreated (`docker compose pull && docker compose up -d` in their folder), so check them during
maintenance: on 2026-12-18 n8n went from 3.4.4 to 3.6.6 (forward-only database migrations, so keep a
database backup, not an old image, as the way back) and cloudflared from 2026.12.0 to 2026.12.2. MinIO
stays pinned to `RELEASE.2026-09-19T17-05-25Z`, still the newest stable AIStor release on 2026-12-18
(the 11.0.x tags are edge builds). SearXNG: Bing disabled (off-topic results), Yahoo enabled, `default_lang: en`.

**Stack update (2026-12-07, deployed 2026-12-18)**: SearXNG 2026.12.16, `livesync-cli` 1.0.56-cli, and `mcp-obsidian`/`mcp-searxng` now come only from the CI-published GHCR images (`pull_policy: always`; `docker/docker-compose.build.yml` is the opt-in local-build override). SearXNG needs `SEARXNG_CONTACT_URL` in `docker/.env`; Brave is off upstream, and DuckDuckGo still gives CAPTCHAs, so the engine set is Yahoo, Google CSE and Wikipedia. The CLI upgrade needs a one-time `fetch --force --write-settings` (daemon refuses legacy state): see `docs/TROUBLESHOOTING.md`.
Deployed 2026-12-18: the fetch processed 158 files (0 failed), the vault came out identical to the
backup, and a test note uploaded and deleted within 5 s each. Pre-upgrade backups of the vault mirror and
the bucket are in `/data/vault-mirror-backups/2026-12-18/` (`/data/backups` is root-only), and the old
images were removed after the checks passed (1.0.44 cannot read the new state anyway). Details in
`docs/TROUBLESHOOTING.md`.

**Research webhook for the ring (2026-12-25)**: Pebble app 2.0.0 (2026-11-17) answers general questions
itself and saves no note, so questions stopped reaching `Index Inbox/`. The user chose a separate gesture:
double click & hold → "Webhook only" → `Pebble Index → Research Webhook` (id `tB9losTtBUIgxQGQ`, path
`/webhook/index-research-note`, same Header Auth credential as the manual triggers), which writes the
transcript to `Index Inbox/`; the main workflow is unchanged. Tested through the public URL: 403 without the
token, 200 without a note for test events, and a real question researched in 29 s. Setup is in
`docs/SETUP.md` Phase 8, rejected options in `docs/ARCHITECTURE.md`.

Track work via the project's todo list (ask the user for the current SQL-backed todo state, or check
for a synced task list if one has been added to this repo). As of this writing, the phase order is:

1. `spike-livesync-s3` — ✅ done
2. `spike-mcp-bridge` — ✅ done
3. `server-base-setup` — ✅ done
4. `vault-mirror-service`, `searxng-service` (parallel) — ✅ both done (searxng-service deliberately did
   **not** reuse the pre-existing `n8n-searxng-1`; see `docs/ARCHITECTURE.md`)
5. `mcp-obsidian-service`, `mcp-searxng-service` (parallel) — ✅ both done, deployed as real standing
   compose services (not just spike scratch containers) and re-validated end-to-end
6. `n8n-workflow-trigger`, then `n8n-workflow-agent` — ✅ both done, built, imported, activated
7. `e2e-testing` — ✅ done: agent half, sync-back half (both confirmed via manually-dropped notes), and
   a real ring recording, all confirmed on the live server, see `docs/TROUBLESHOOTING.md` — this last
   round surfaced and fixed a real agent-behavior bug (the agent overwriting its own good work with an
   unnecessary extra tool call)
8. `docs-repo` — ✅ done: repo generalized for other users (parameterized n8n network name, called out
   vault-specific values, `docs/SETUP.md` rewritten as a linear guide)
9. `publish-github` — ✅ done (repo public: `Delta-43/pebble-index-research-agent`)
10. `manual-watch-inbox-trigger` — ✅ done: added, tested end-to-end on the live server, and documented
    (see above), landed in #8
11. `reliability` — ✅ done: alerts, sweep, lock and pinning (#12, #14), then the 2026-12 stack update
    (#15, #16, #17, #19). No phase is open; Renovate PRs are the routine work.

## Environment / access notes

- The target deployment server is a headless Ubuntu machine, historically reachable over SSH as
  `home_server` (an SSH config alias). Some agent sessions run directly on that server already (check
  `hostname` — `delta-server` means you're on it); in that case skip the `ssh home_server` hop entirely
  and run `docker`/`git` commands directly.
- MinIO is already running on that same server, backing the user's Obsidian **Self-hosted LiveSync**
  plugin.
- n8n is already running and reachable from that server.
- Docker on that server should be plain `docker-ce` + `docker-compose-plugin` — **no Docker Desktop**,
  and nothing in this project should assume it's available.

## Key decisions already made (don't re-litigate without new evidence)

- **Vault mirror mechanism**: `vrtmrz/obsidian-livesync`'s official CLI (`src/apps/cli`, aka
  `livesync-cli`), run in `daemon` mode, mirrors the vault to plain `.md` files on disk against the same
  MinIO/S3 remote already used by the phone. This was chosen over running headless Obsidian (Electron)
  and over parsing the MinIO bucket directly (LiveSync doesn't store plain files there — see
  `docs/ARCHITECTURE.md`).
- **Obsidian tool for the agent**: `StevenStavrakis/obsidian-mcp` (v2) — filesystem-based, no REST API
  plugin or running Obsidian process required. Operates directly on the mirrored vault directory.
- **Web research tool**: self-hosted **SearXNG** + `SecretiveShell/MCP-searxng`, chosen over a full
  browser-automation MCP (Playwright) and over paid search APIs (Tavily/Brave), per explicit user
  preference for simplicity and self-hosting.
- **stdio→HTTP bridge**: both MCP servers above are stdio-based; `sparfenyuk/mcp-proxy` wraps each as
  an SSE endpoint for n8n's built-in **MCP Client Tool** node. This keeps every tool as an independent
  container reachable over the network, rather than bundling node/python tooling into the n8n image.
- **LLM**: [OpenRouter](https://openrouter.ai/) (`@n8n/n8n-nodes-langchain.lmChatOpenRouter`), a single
  API key with free choice of underlying model — not a local/Ollama model, and not a single locked-in
  provider — per explicit user preference for customizability. The node's `model` parameter is a plain
  string (e.g. `openai/gpt-5-mini`, `anthropic/claude-sonnet-4.6`, `google/gemini-3.1-pro-preview`), so
  swapping models never requires touching the node graph — see `docs/SETUP.md` Phase 4.
- **Trigger**: n8n's built-in **Local File Trigger** node, watching the ring-notes subfolder inside the
  mirrored vault directory (mounted into the n8n container). A second, manually-fired **Webhook** trigger
  (Header Auth-protected) was added later for the sibling Delta Notes project's `Watch Inbox/` folder —
  see "Manual Watch Inbox trigger" above and `docs/ARCHITECTURE.md`'s Trigger section. Both feed the same
  `Research Agent`. **Updated 2026-11-07**: the file event is only a hint; a 30-minute sweep against the
  vault's backlinks is the source of truth (a missed file event lost notes otherwise). `Watch Inbox/`
  stays opt-in.

If you find any of the above is wrong once tested against real infrastructure, update
`docs/ARCHITECTURE.md` and this file's "Key decisions" section together, and record the correction in
`docs/TROUBLESHOOTING.md`.

## Working conventions for this repo

- This repo is meant to be **published documentation of a real, working setup**, not just working code.
  Whenever you get something working, update `docs/SETUP.md` (check off the relevant step, replace
  `_Pending_` placeholders with real instructions) and `docs/TROUBLESHOOTING.md` (record any real
  gotchas hit along the way) in the same change.
- Keep `docker/docker-compose.yml` deployable as a standalone file/overlay — don't assume it's the only
  compose file on the server (the user's existing `n8n`/`minio` services live elsewhere).
- Never commit real secrets. `docker/.env.example` documents required variables; the real `.env` is
  gitignored.
- Once the n8n workflow is built, export it as JSON into `n8n/workflows/` so it's versioned and
  reproducible for anyone following the guide.
- Prefer validating assumptions against the real server (`ssh home_server`) over trusting documentation
  or web search summaries — several details in this space (e.g. exact CLI flags, MCP bridging behavior)
  were not fully verifiable ahead of time and are flagged as spikes for a reason.
- `mcp-obsidian`/`mcp-searxng` publish to GHCR on every push to `main` that touches their Dockerfiles
  (`.github/workflows/docker-publish.yml`). **Confirmed (2026-08-26, first real publish + anonymous
  pull test)**: both packages came up public automatically — `docker pull` worked with zero
  authentication immediately after the first workflow run, no manual visibility step needed. (Docs
  elsewhere online say GHCR packages built via `GITHUB_TOKEN` default to private regardless of repo
  visibility — that either doesn't apply here or has changed; trust this repo's own confirmed behavior
  over that general advice. If a *future* publish ever comes up private, check the package's own
  Settings on GitHub — Profile → Packages → the package — and set visibility to Public.)
