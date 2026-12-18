# Troubleshooting

Real issues (and their fixes) hit while building and running this stack.

## `livesync-cli` / vault mirror (`spike-livesync-s3`)

**Building:** the official Dockerfile builds cleanly from the repo root:
`docker build -f src/apps/cli/Dockerfile -t livesync-cli .` (multi-stage, ~1-2 min, compiles native
`leveldown` bindings). No local Node/npm install needed on the host.

**`init-settings` writes nowhere useful if run without a path.** The Docker entrypoint only prepends
the database-path (`/data`) for most commands — `init-settings` is special-cased to run with no leading
path, so `docker run -v host:/data livesync-cli init-settings` (no args) writes `/app/data.json`
*inside the container*, which is lost on exit. Always give it an explicit path under the mounted
volume: `livesync-cli init-settings /data/livesync-settings.json`.

**Applying the plugin's Setup URI is the easiest way to configure a remote.** Rather than typing the
MinIO endpoint/bucket/access key/secret/passphrase by hand, export "Setup URI" from the Obsidian
Self-hosted LiveSync plugin (Settings → Sync Settings) and run:
```bash
printf '%s\n' "$SETUP_URI_PASSCODE" | \
  docker run -i --rm -v <data>:/data -v <vault>:/vault livesync-cli \
    --settings /data/livesync-settings.json setup "$SETUP_URI"
```
The passcode prompt (`Enter setup URI passphrase:`) is answered via stdin — needs `docker run -i`
(interactive) or it'll hang/fail. This correctly populated `remoteType: "MINIO"`, `endpoint`, `bucket`,
`accessKey`/`secretKey`, `bucketPrefix`, `chunkSplitterVersion`, etc. verbatim from the plugin's config.

**First sync from a new device fails with a lock error**, even with correct credentials:
```
[Error] The remote database is locked and this device is not yet accepted.
[Error] Please unlock the database from the Obsidian plugin and retry.
```
This is Journal Sync's device-handshake safety mechanism (a milestone doc tracks `locked` +
`accepted_nodes`). Fix — run once per new device:
```bash
docker run --rm -v <data>:/data -v <vault>:/vault livesync-cli \
  --settings /data/livesync-settings.json --vault /vault unlock-remote <remote-id>
```
(`<remote-id>` is the key under `remoteConfigurations` in `settings.json`, e.g. `remote-mt5sbt2a-u73qoz`.)
This only flips a coordination flag and registers the device's node ID as accepted — it does not touch
note content and is safe to run against a live, in-use vault.

**`sync` alone does not write files to disk.** One-shot `sync` pulls/pushes the encrypted replication
log but logs `Replication result received, but not processed automatically in CLI mode.` and leaves the
vault directory untouched. Follow it with `mirror` (materializes DB → local `.md` files) — or just use
`daemon` mode, which does an initial mirror scan (both directions) before it starts continuously
watching.

**The `.jsonl.gz` journal objects in the bucket are not real gzip** to an outside observer — they're
gzip-then-encrypted (E2EE), so `gunzip`/`mc cat | gunzip` on them fails with `not in gzip format`. This
is expected and confirms end-to-end encryption is actually in effect at rest; only `livesync-cli` (with
the right passphrase) can decrypt them.

**Files created by the official Docker image are owned by `root`** (no non-root user is dropped to in
the image), so a plain host user can't write directly into the mirrored vault directory — use a
throwaway container (e.g. `docker run --rm -v <vault>:/vault alpine ...`) or match UID/GID when other
services need write access to the same volume.

**MinIO in this deployment requires HTTPS** even for local/internal calls (certs mounted into the
container) — `mc alias set ... http://...` fails with *"Client sent an HTTP request to an HTTPS
server"*; use `https://` (`--insecure` if the cert isn't trusted by the calling client) instead.

**`livesync-cli daemon`'s console logs are silent on routine successful syncs — don't use `docker logs`
as your evidence of whether sync is working.** During `n8n-workflow-agent` e2e testing (2026-08-25), the
daemon appeared completely unresponsive to new/edited files (no log lines at all, even ~1 minute after
files landed on disk), which looked like a real regression from `spike-livesync-s3`'s original "reacts
within seconds" finding. **It wasn't** — `showVerboseLog: false` in `livesync-settings.json` means only
the very first startup/mirror-scan cycle logs per-file detail; every subsequent successful push is
silent on stdout. Checking the actual MinIO bucket directly (not the container logs) proved it had been
working correctly the entire time:
```bash
mc alias set pebbleagent "$LIVESYNC_S3_ENDPOINT" "$LIVESYNC_S3_ACCESS_KEY" "$LIVESYNC_S3_SECRET_KEY"
mc ls "pebbleagent/$LIVESYNC_S3_BUCKET/"   # look for master-vault<timestamp>-docs.jsonl.gz, sorted by time
```
A controlled follow-up test (`livesync-cli` left running normally, one new file dropped) confirmed a
fresh journal chunk appears in the bucket **within 2 seconds** — matching the original spike's finding
exactly. **When checking whether `livesync-cli` is working, verify against the MinIO bucket (or the
`master-vault_00000000-milestone.json` doc's per-node `progress`/`last_connected` fields), not the
daemon's stdout.**

**Confirmed: sync works with zero Obsidian instances live on any device**, which matters because it's
easy to assume (wrongly) that a "sync" tool needs two live endpoints talking to each other. Journal Sync
is a durable, asynchronous, object-storage-mediated log, not live peer-to-peer replication — inspecting
`master-vault_00000000-milestone.json`'s `node_info` map shows each device (phone, desktop, this
project's `livesync-cli`) tracked independently with its own `progress` cursor (the last journal chunk
it has processed) and `last_connected` timestamp. During this entire test, neither the phone nor desktop
had connected in hours — yet `livesync-cli`'s pushes landed in the bucket perfectly. Whichever device
opens next simply compares its own cursor against the latest chunks and pulls whatever it missed.
Nothing in the protocol requires the server and a phone/desktop Obsidian instance to be online at the
same time.

### Phone stops syncing: `Could not decrypt` / `Couldn't decode! You should wrong the passphrases`

**Found 2026-11-03.** The phone stopped uploading ring notes for about five weeks with no visible error.
The phone's log showed:
```
Failed to decrypt in v2. Falling back to v1: <timestamp>-docs.jsonl.gz
Couldn't decode! You should wrong the passphrases (V2 Bin)
Receive Journal Error
Could not receive remote journal, so we prevent sending local journals to prevent unwanted mass transfers
```
The last line explains the silence: a device that can't *download* refuses to *upload*, so new notes
stay on the phone.

**How to diagnose it from the server.** Read `master-vault_00000000-milestone.json` from the bucket and
compare each device's `progress` (the last journal it processed) with its `last_connected`. A device
that connects recently but whose `progress` doesn't move is failing to process journals, not failing
to connect.

**Cause.** The E2EE passphrase and the journal sync parameters had changed during the vault's life
(around 2026-09-25 and 2026-10-20), but the reset didn't delete the old journals. The bucket then held
journals encrypted with two different keys. Devices that were already in sync (Desktop, `livesync-cli`)
only read *new* journals, so they kept working. Any device that starts from the beginning, such as a
fresh phone setup, fails on the very first, oldest journal. A correct passphrase, an exact Setup URI
and a fresh install did not help, which is how we ruled out the passphrase.

**Fix.**
1. Back up the bucket prefix and the vault mirror first (`aws s3 cp --recursive`; through the
   Cloudflare tunnel, set `default.s3.max_concurrent_requests 2` or you'll hit `TooManyRequests`).
2. On a device with a complete, current vault (here, the Desktop), run **Overwrite remote** (rebuild).
   This replaces all journals with one fresh set encrypted with the current key, and locks the remote.
3. Reset every other device against the rebuilt remote. In the plugin, use Setup URI → Fetch from
   remote. For `livesync-cli`, see below.

### `livesync-cli` after a remote rebuild, and the 1.0.44 upgrade

- After a rebuild, the daemon logs `Locked: Remote database is locked. This is due to a rebuild on one
  of the terminals` and does nothing. On CLI ≥ 1.0.44, stop the daemon and run
  `docker compose run --rm --no-deps livesync-cli --settings /data/livesync-settings.json --vault /vault fetch --force`,
  then start it again. CLI 1.0.18 has no `fetch`; there you have to move the local database
  (`/data/.livesync`, `/data/<device>-livesync-v2`) aside and run `mark-resolved <remote-id>`. Pass the
  database path `/data` as the first positional argument, or `mark-resolved` registers a different device
  ID than the daemon uses.
- **Fetch into the existing vault directory, not an empty one.** n8n's Local File Trigger fires on `add`
  events, so fetching into an empty directory and swapping it in would make every note in `Index Inbox/`
  look new and research all of them again. Fetching in place left every file untouched.
- **Upgrading from 1.0.18 to 1.0.44** makes the daemon crash-loop with
  `[Legacy state] /data/.livesync/runtime/keyvalue-db.json: database and Vault owner is unknown`. The fix
  is the same one-time `fetch --force`. Afterwards the CLI registers as a new device
  (`headless-vault-headless-app`) and keeps the old local database files.
- `fetch` rewrites `livesync-settings.json` as `root`, mode `0600`. If host tools need to read it,
  `chown` it back to your user (keep `0600`, as it holds the S3 keys).
- `docker-compose.yml` pins the CLI build to a `-cli` tag (`1.0.44-cli` at the time; now `1.0.56-cli`) instead of building from the
  plugin repository's `main` branch. Keep the CLI and the plugins on the same version or close to it,
  and upgrade on purpose.

### `livesync-cli` 1.0.54 and later (2026-12): one-time reconstruction, new chunker, new ignore syntax

The Self-hosted LiveSync plugin on all three devices was updated first; the CLI follows the plugin.

- **The daemon refuses to start on state written by 1.0.44.** CLI 1.0.54 stops with
  `[Legacy state] <db>/.livesync/runtime/keyvalue-db.json: database and Vault owner is unknown. Command
  'daemon' stopped before scanning, event replay, or synchronisation.` There is no automatic migration
  (upstream `docs/design_docs/cli_database_continuity.md`, "Legacy state"). With `restart:
  unless-stopped`, a plain `docker compose up -d` leaves the container restarting in a loop. Run one
  explicit reconstruction, after a backup:
  1. Stop the daemon and back up the vault mirror and the remote prefix (`cp -a` of
     `VAULT_MIRROR_DATA_PATH`/`VAULT_MIRROR_PATH`, and a `mc mirror` of the bucket prefix).
  2. `docker compose run --rm --no-deps livesync-cli --settings /data/livesync-settings.json --vault /vault fetch --force --write-settings`
     The remote is the authority, since the phones and desktops write the notes: this **replaces the local
     database** and keeps the old records on disk. `rebuild --force` is the opposite (the vault becomes the
     authority and the **remote** is rewritten, which hits every other device), so don't use it here.
  3. Start the daemon (`docker compose up -d livesync-cli`) and wait for it to report it is watching.
  Fetch into the existing vault directory (see above). Upstream warns that files that differ from the
  remote can stay and appear as conflict branches next to the fetched content; compare the vault with the
  backup afterwards. `fetch` rewrites `livesync-settings.json` as `root` again (see above).
  This is deliberately a manual step: nothing in `docker-compose.yml` runs it, because it replaces a database.
  **Done on this server on 2026-12-18 (1.0.44 to 1.0.56):** the image build took under a minute, the fetch
  processed 158 files (149 completed, 9 skipped, 0 failed), and `diff -r` against the backup showed no
  changes in the vault. The daemon came up with `LiveSync active`, and a test note's creation and deletion
  each reached the bucket as a new journal within 5 seconds. `/data/backups` is root-only, so the backup
  went to `/data/vault-mirror-backups/2026-12-18/` (a `cp -a` run inside a container, because part of the
  vault mirror is owned by root).
- **1.0.52 changed chunk splitting** (the V3 Rabin-Karp splitter). Chunks that the old splitter cut
  differently get new IDs, so the first sync after the upgrade can upload some notes' chunks again into the
  remote shared with the other devices. That's extra traffic, not a conflict. This deployment's settings
  already had `chunkSplitterVersion: v3-rabin-karp`.
- **1.0.54 reads ignore files with `.gitignore` syntax** (`useIgnoreFiles`, `ignoreFiles`). This repo ships
  no ignore file, and this deployment has `useIgnoreFiles: false`, so nothing changes here. If you turn it
  on, a pattern like `.obsidian/{workspace,workspace-mobile}.json` no longer works: write one line per file.
  `syncInternalFilesIgnorePatterns` and `syncIgnoreRegEx` are separate regex settings and are unaffected.
- **1.0.55 and 1.0.56 (deployed 2026-12-18)** fix Object Storage sync: an interrupted upload no longer
  skips the rest of its batch, and a change is no longer missed because a newer upload arrived first (each
  sync looks back one hour). If a change from before the upgrade is still missing, `journal-rescan send`
  on the device that made it, or `journal-rescan receive` on the device that lacks it, checks again
  without a reset. `fetch-fast --force --delete-remote-deleted` streams from CouchDB, so it does not apply
  to S3 Journal Sync; a file deleted on another device can stay in the vault after `fetch --force`.
- **1.0.47 needs Node 22.22 or newer** (the upstream Dockerfile brings its own) and 1.0.49 refuses plaintext
  CouchDB content by default. This setup uses S3 Journal Sync with E2EE, so neither applies.

## MCP stdio→SSE bridging (`spike-mcp-bridge`)

**`npx -y mcp-proxy` silently resolves to the wrong package.** There are two unrelated projects called
`mcp-proxy`: `sparfenyuk/mcp-proxy` (Python, PyPI, the one this project is built around — `--port`,
`--host`, `--pass-environment` style flags) and `punkpeye/mcp-proxy` (npm, TypeScript, `--server`,
`--sseEndpoint`, `--streamEndpoint` style flags). `npx -y mcp-proxy` installs the npm one. Confirmed via
`npm view mcp-proxy repository.url` → `git+https://github.com/punkpeye/mcp-proxy.git`. Always install
the real one with `pip`/`pipx`/`uv install mcp-proxy`, or run `ghcr.io/sparfenyuk/mcp-proxy`; never
`npx -y mcp-proxy`.

**`pip install mcp-proxy` (0.12.0) breaks with the newest `mcp` package.**
```
ImportError: cannot import name 'request_ctx' from 'mcp.server.lowlevel.server'
```
`mcp-proxy`'s own `pyproject.toml` only requires `mcp>=1.27.1` (which technically allows `mcp` 2.x), but
`mcp` 2.x renamed/removed internals `mcp-proxy` 0.12.0 depends on. Fix: pin it explicitly —
`pip install 'mcp<2' mcp-proxy` (resolves to `mcp==1.29.1`, confirmed working).

**Env vars don't reach the wrapped stdio server unless you say so.** `mcp-proxy` does not pass its own
environment through to the child process by default — `mcp-searxng`'s `search` calls failed with `All
connection attempts failed` even though `SEARXNG_URL` was correctly set on the container, because the
spawned `mcp-searxng` subprocess simply didn't see it. Fix: add `--pass-environment` (or `-e KEY VALUE`
per variable) to the `mcp-proxy` invocation.

**`pip install mcp-searxng` (PyPI `0.1.0`) is stale and fails every real search** once the env var issue
above is fixed:
```
1 validation error for Response
number_of_results
  Field required [type=missing, ...]
```
The published package's `Response` model requires `number_of_results`, a field this deployment's
SearXNG no longer includes in `/search?format=json` output (confirmed by curling the endpoint directly
and inspecting the JSON keys: `query`, `results`, `infoboxes`, `answers`, `corrections`, `suggestions`,
`unresponsive_engines` — no `number_of_results`). GitHub's `main` branch already removed that
requirement; PyPI hasn't caught up. Fix: install from source —
`pip install git+https://github.com/SecretiveShell/MCP-searxng.git`.

**`obsidian-mcp@2` refuses a vault directory without an `.obsidian/` folder.** The mirrored vault
produced by `livesync-cli` (Journal Sync only replicates content, not the `.obsidian` config folder)
won't have one. Create an empty one once: `docker run --rm -v <vault>:/vault alpine mkdir -p
/vault/.obsidian`. `vault-mirror-service` should do this as part of its bootstrap, not as a manual step.

**`obsidian_delete_note`'s permanent-delete param is `mode: "permanent"`, not a boolean `permanent`
flag** — confirmed by inspecting the tool's real JSON schema over the wire (`list_tools()`); also
requires `confirm_path` to exactly match the note's path.

**Validated end-to-end (real containers on `home_server`, real MCP protocol round-trips, not just an
SSE handshake check):**
- `obsidian-mcp` bridge: `node:22-slim` + `python3-pip` + `pip install 'mcp<2' mcp-proxy`, then
  `mcp-proxy --port 8801 --host 0.0.0.0 --pass-environment -- npx -y obsidian-mcp@2 serve --vault
  notes=/vault`. Confirmed `obsidian_list_vaults`, real `obsidian_read_note` content, and a
  create→delete round trip via a throwaway test note (cleaned up afterwards).
- `mcp-searxng` bridge: `python:3.12-slim` + `git` + `pip install 'mcp<2' mcp-proxy
  git+https://github.com/SecretiveShell/MCP-searxng.git`, then `mcp-proxy --port 8802 --host 0.0.0.0
  --pass-environment -- mcp-searxng` (`SEARXNG_URL=http://searxng:8080`, the existing `n8n-searxng-1`
  container's DNS alias on the shared `n8n_n8n_internal` network). Confirmed the `search` tool returns
  real, live web results.
- Both SSE endpoints (`http://<container>:<port>/sse`) were confirmed reachable by `wget`-ing them from
  inside the actual, already-running `n8n` container itself (not just a throwaway test client),
  validating the exact path n8n's MCP Client Tool node will use.
- `obsidian-mcp@2` logs a harmless `[LEGACY_MCP_PROTOCOL]` warning against `mcp-proxy` (2025-era
  handshake) — expected, not a bug; do not add `--legacy reject`.

## SearXNG deployment (`searxng-service`)

**Declaring a project network without `external: true` silently creates a differently-named,
duplicate network — even when a network of the intended name already exists.** `docker-compose.yml`
declared `pebble-agent-internal` as a plain `driver: bridge` network. `docs/SETUP.md` Phase 1 already
creates a real `pebble-agent-internal` network as a one-time manual step before first deploy — but
without `external: true`, Compose doesn't know that and instead creates its own
`<project-name>_pebble-agent-internal` (project name defaults to the directory the compose file lives
in, e.g. `docker` here → `docker_pebble-agent-internal`), and attaches `searxng` to *that* instead.
Confirmed on `home_server`: `docker compose up -d searxng` created `docker_pebble-agent-internal`
alongside the pre-existing (correct) `pebble-agent-internal`, silently diverging from the network every
other doc/comment in this repo references by name. Fix: mark it `external: true` in
`docker-compose.yml` so Compose reuses the network Phase 1 already created, rather than assuming
Compose will infer that from the name alone.

**Current SearXNG (2026.8.22) refuses to start at all with the default `secret_key` placeholder** —
this is new/stronger behavior than older "just rotate it before exposing publicly" guidance suggests.
Leaving `server.secret_key: "ultrasecretkey"` in a bind-mounted `settings.yml` (bind-mounting bypasses
the image's own entrypoint, which only auto-randomizes a *freshly generated* settings.yml, never one
supplied via a mount) causes an immediate, permanent crash loop:
```
ERROR:searx.webapp: server.secret_key is not changed. Please use something else instead of ultrasecretkey.
[ERROR] Unexpected exit from worker-1
```
This happens regardless of network exposure — confirmed it crash-loops even fully isolated on
`pebble-agent-internal` with no published port and no reachability from n8n or the host. Fix: generate
a real secret before first deploy — `docker/searxng/settings.yml.example` (tracked) has the placeholder
and the exact command; `docker/searxng/settings.yml` (gitignored, holds the real secret) is what's
actually mounted. After that, `docker compose up -d searxng` starts cleanly and `curl
'http://searxng:8080/search?q=...&format=json'` from another container on `pebble-agent-internal`
returns real results (confirmed with a real query — live repebble.com/pebblecart.com hits for "pebble
smartwatch", same real-result check as `spike-mcp-bridge`'s `mcp-searxng` validation). One non-fatal
warning is expected and harmless: `wikidata: engine init was not successful` (HTTP 403 from that one
upstream engine) — other engines (google cse, duckduckgo, etc.) work fine.

## n8n workflow build (`n8n-workflow-trigger`, `n8n-workflow-agent`)

**`n8n import:workflow` requires a top-level `id` field on the workflow JSON — undocumented in
`--help`, and the error doesn't say so directly.** A workflow JSON with no top-level `id` (just
`name`/`nodes`/`connections`/etc., the way many shared workflow exports look) fails with:
```
null value in column "id" of relation "workflow_entity" violates not-null constraint
```
Fix: include a top-level `"id"` (any unique string works — this project uses a random 16-hex-char
string, not necessarily a full UUID).

**Re-importing this workflow's JSON (e.g. after `git pull`-ing an updated version) silently overwrites
any live customization** — the credential you attached, the model you picked, and the active/published
state all get reset to whatever's in the file, with no warning and no diff shown. Confirmed by
re-importing this repo's own committed file over a live, working, customized instance: the credential
was dropped, the model reverted to the file's default, and the workflow was deactivated (needing a
`publish:workflow` + restart to recover — see below). If you've customized the workflow after your
first import, either re-apply your credential/model afterward, or export your current live version
first (`n8n export:workflow --id=<id>`) and diff before re-importing.

**If you only need to change one field on a live, customized workflow (e.g. tweak the system prompt),
don't re-import the whole file — patch it surgically instead.** n8n's own MCP server (if you have it
connected) exposes an `update_workflow` tool with a `setNodeParameter` operation that edits a single
node parameter by JSON-Pointer path without touching anything else — confirmed safe (credential and
model untouched) where a full re-import would have clobbered both (see above). Editing via this path
still creates a new **draft** version rather than publishing immediately — call `publish_workflow` (or
the CLI's `n8n publish:workflow`) afterward, then restart n8n, same as any other activation change.

**A real ring recording surfaced a genuine agent-behavior bug that no amount of infra testing would
catch: the agent sometimes makes an unnecessary extra tool call that destroys its own good work.**
First real end-to-end test (2026-08-26, `poolside/laguna-s-2.1:free` via OpenRouter): the agent
searched correctly and called `obsidian_create_note` with a complete, well-structured note — confirmed
via the full execution trace (`get_workflow_execution` with `includeData: true`) that the tool call's
`content` argument was the full, correct note. It then, unprompted, called `obsidian_read_note` on the
note it had just created (not instructed to), followed by `obsidian_edit_note` with `operation:
"replace"` and a single stray sentence fragment as `content` — overwriting its own good note with
near-nothing. n8n reported the execution as `"status": "success"` throughout; there was no error
anywhere, because from n8n's perspective every tool call succeeded. This is invisible to any
infrastructure-level check and can only be caught by actually reading the resulting note.
- **Diagnosis required real execution data**, which needs the workflow's "MCP access" toggle enabled
  in the n8n UI first (off by default) — without it, `search_workflow_executions`/
  `get_workflow_execution` return `"Workflow is not available in MCP"`. Once enabled, `truncateData: 1`
  and filtering by `nodeNames: ["Research Agent"]` keeps the (very large — 150k+ characters
  untruncated) response manageable.
- **Fix**: tightened the system prompt with an explicit step 8 forbidding any further tool calls on the
  research note after creation (`"Do not call obsidian_read_note, obsidian_edit_note, or any other tool
  on the research note after step 6... immediately respond with your final answer and make no further
  tool calls"`), plus emphasizing steps 6-7 happen **once**. Re-tested against the same real note after
  the fix (via the surgical `update_workflow` patch above): the agent created the note once, appended
  the backlink once, and stopped — no extra calls, confirmed via a fresh execution trace.
- This is inherently a **prompt-engineering mitigation, not a structural guarantee** — a different or
  future model could still misbehave differently. If you see a research note that looks truncated or
  wrong despite a `"success"` execution, check the full execution trace before assuming it's an infra
  problem.

**Don't guess node `type`/`typeVersion`/parameter names from memory or docs — read them out of the
running instance instead.** Every n8n node ships a declarative schema at
`.../n8n-nodes-base/dist/node-definitions/nodes/n8n-nodes-base/<nodeName>/v<N>.ts` (and the
`@n8n/n8n-nodes-langchain` equivalent for AI nodes) inside the container, with the exact `type` string,
`typeVersion`, and every parameter name/shape for that version — e.g. find it with `find / -iname
"*McpClientTool*"` inside the container, then read the highest-numbered `vN.ts`. This is how this
project's `n8n/workflows/pebble-index-research-agent.json` was built, and it's why the MCP Client Tool
node uses `serverTransport: "sse"` (default is actually `"httpStreamable"`, which would silently fail
against `mcp-proxy`'s SSE-only endpoints) and why the Agent node's default chat model is `gpt-5-mini`
rather than an older/deprecated one.

**The Local File Trigger node's output only carries `{ event, path }`, not file content.** (Confirmed
from `LocalFileTrigger.node.js`'s `trigger()` implementation — it emits exactly `{ event, path }` per
matched filesystem event, nothing else.) The workflow reads the note's content itself via
**Read/Write Files from Disk** (`operation: "read"`, `fileSelector: "={{ $json.path }}"`) →
**Extract from File** (`operation: "text"`) immediately after the trigger, rather than relying on
`obsidian_read_note` for the very note that triggered the run.

**OpenRouter Chat Model's `model` parameter is a plain string, unlike OpenAI's resource-locator
`{__rl, mode, value}` shape.** Swapped `lmChatOpenAi` for `@n8n/n8n-nodes-langchain.lmChatOpenRouter`
(per user preference — one API key, free choice of any underlying model) partway through building this
workflow. The two nodes' `model` parameter isn't a drop-in match: OpenAI's is a resource-locator object
(`{"__rl": true, "mode": "list", "value": "gpt-5-mini", "cachedResultName": "gpt-5-mini"}`), OpenRouter's
is just `"openai/gpt-5-mini"` (a plain string). Re-used the same credential-omitted pattern (left unset
for the user to attach post-import) and confirmed the swap re-imports and round-trips cleanly.

**A workflow can show "Published"/"Active" in the n8n UI with its trigger completely non-functional,
with no error surfaced anywhere in the UI.** Two separate default security restrictions in recent n8n
versions silently break the Local File Trigger node used here — neither shows up as an import error, a
publish error, or a UI warning; both only appear in the container's own logs:

1. **`NODES_EXCLUDE` defaults to `["n8n-nodes-base.executeCommand", "n8n-nodes-base.localFileTrigger"]`**
   (from `@n8n/config`'s `NodesConfig`). With this default, the node is simply never registered — at
   boot, the log shows `Issue on initial workflow activation try of "<name>" (ID: ...) (startup)`
   immediately followed by `Unrecognized node type: n8n-nodes-base.localFileTrigger`. The workflow still
   shows "Active" in the UI; the trigger just silently never starts. Fix: set `NODES_EXCLUDE` explicitly
   to override the default, e.g. `'["n8n-nodes-base.executeCommand"]'` to re-enable just
   `localFileTrigger` while keeping the more dangerous `executeCommand` blocked.
2. **`N8N_RESTRICT_FILE_ACCESS_TO` defaults to `~/.n8n-files`** (from `@n8n/config`'s `SecurityConfig`,
   *not* empty as the "only applies if you set it" framing in some docs implies). Once the trigger
   itself is fixed, the downstream **Read/Write Files from Disk** node then fails on every run with
   `Access to the file is not allowed.` (a `NodeOperationError`, visible in that node's execution error,
   not in the container logs) for any path outside that default. Fix: set `N8N_RESTRICT_FILE_ACCESS_TO`
   to a semicolon-separated list including the vault mirror path, e.g.
   `/vault-mirror;~/.n8n-files` (keeping the default alongside the addition, since other n8n features may
   rely on it).

Both are found by reading `@n8n/config`'s `nodes.config.js`/`security.config.js` source directly inside
the container (`find / -path '*@n8n/config*' -iname '*.js'`) — grepping the container's own logs for the
error text (`Unrecognized node type`, `Access to the file is not allowed`) leads to the throwing code
(`n8n-core`'s `load-nodes-and-credentials.js`, `file-system-helper-functions.js`), which leads to the
config class whose default is the actual root cause. **Both changes require restarting n8n to take
effect** — publishing/activating a workflow updates the database immediately, but the already-running
process only builds its list of "which triggers to actually start" once, at boot (confirmed: this is
literally what `n8n publish:workflow`'s own CLI output warns — `Note: Changes will not take effect if
n8n is running. Please restart n8n` — and it turned out to be true of UI-based publish/activate too).

**The same host directory is mounted at *different* container paths in different services** —
`/vault-mirror` in `n8n` (this project's addition to n8n's own `compose.yml`, read-only) vs. `/vault` in
`mcp-obsidian` (this project's own `docker-compose.yml`). A **Set** node (`Prepare Agent Input`) strips
the `/vault-mirror/` prefix off the trigger's absolute path before handing a vault-*relative* path to
the agent, since `obsidian_create_note`/`obsidian_edit_note` expect paths relative to `mcp-obsidian`'s
own vault root, not n8n's absolute filesystem path.

## Manual Watch Inbox trigger permission fix

**`obsidian-mcp@2` hardcodes `0600` (owner-only) on every file it writes, with no config override —
this silently breaks any *other* process that later needs to read that file back.** Found while adding
the manual `Watch Inbox (Manual)` webhook trigger: its `List Watch Inbox Notes` node failed with
`EACCES: permission denied` reading a note that the separate Delta Notes project had written into
`Watch Inbox/` via this same `mcp-obsidian` container. Root-caused by reading the installed package
directly inside the running container (`grep -rn "atomicWrite(" .../obsidian-mcp/dist/utils/transaction.js`)
— `atomicWrite(target, data, replace, mode = 0o600)` is a hardcoded default with no environment variable,
CLI flag, or vault-config override anywhere in the package. This affects **every** note `obsidian-mcp`
has ever written, including this project's own `Research/` notes — it just never mattered before because
nothing needed to read those back as a different user.

Two things that look like fixes but *don't* work, confirmed empirically before landing on the real fix:
- **`umask` on the container**: irrelevant. `mode` is passed explicitly to the write call; a umask can
  only ever remove permission bits, never restore ones the explicit mode already excluded, and `0600` has
  no group/other bits to begin with.
- **A POSIX default ACL on the target directory** (`setfacl -d -m u:<uid>:r <dir>`) granting the reading
  UID access: also doesn't survive it. Verified directly (`setfacl` + a plain `open(path, O_CREAT, 0o600)`
  test): when a file is created with an explicit low-permission mode, the kernel computes the new file's
  ACL mask as the intersection of the default ACL's mask and the **group-class bits of the requested
  create mode** — and `0600`'s group class is `0`, so the named-user ACL entry's *effective* permission
  gets zeroed regardless of what the directory's default ACL says (`getfacl` showed
  `user:1000:r-- #effective:---`). ACLs cannot rescue read access from an explicitly restrictive create
  mode.

**Actual fix**: since `mcp-obsidian`'s own container already runs as root — the same owner as
`obsidian-mcp`'s writes — added a background `inotifywait -m -r -e create,moved_to,close_write` watcher
to `docker/mcp-obsidian/Dockerfile`'s `ENTRYPOINT` that `chmod 644`s any new file the instant it lands,
covering both direct creates and the atomic rename-into-place pattern `obsidian-mcp`'s transaction system
uses. Requires `inotify-tools` in the image. Confirmed working live: a fresh note written immediately
came back `644`, and the previously-`600` note read successfully afterward. Existing already-written
notes need a one-time manual `chmod 644` sweep (the watcher only catches files written after it starts).

## n8n workflow-update API gotchas (`manual-watch-inbox-trigger`)

Found while adding the trigger above via the n8n MCP connector's `update_workflow` tool (operations-based
editing, not a full re-import — the safer approach this project's own `CLAUDE.md` already recommends for
editing a live, customized workflow):

- **`setNodeParameter`'s `path` and `updateNodeParameters`'s `parameters` are scoped to `node.parameters`
  only — there is no operation that reaches a node's true top-level fields** (e.g. the canvas `notes`
  annotation). A `path` of `/authentication` or `/notes` doesn't error — it silently writes into
  `node.parameters.authentication` / `node.parameters.notes` instead (a functionally-inert duplicate key,
  since n8n's UI reads `notes` from the real top-level field). This cost two full publish cycles before
  being caught: an `authentication: headerAuth` change and a `maxIterations` bump both silently failed to
  take effect this way, and a `403 → 200` webhook test was the only thing that surfaced it (the workflow
  validated and saved with no error either time). Use `updateNodeParameters` with `replace: true` and the
  full, correct `parameters` object to fix a node once it's gotten into this state — there's no
  "remove one erroneous key" operation.
- **A workflow's *draft* and *active* versions are genuinely separate — editing an already-active
  workflow via the API does not touch what's actually running until it's explicitly published.**
  `get_workflow_details`' `versionId` (draft) vs `activeVersionId` diverging after an `update_workflow`
  call is the tell. Unlike the Local File Trigger's boot-time-only registration (see above, which needs a
  full n8n *restart*), a webhook trigger's registration **does** pick up a fresh publish without
  restarting n8n — confirmed by publishing and immediately getting a `403`/`200` from the new
  `headerAuth` requirement with no container restart. Publishing this way requires user confirmation each
  time — it's gated by Claude Code's own permission classifier as a live-system change, not something an
  agent session can push through unattended.
- **`$('<TriggerNodeName>').isExecuted`** is the correct n8n expression for "did this specific node run in
  this execution" — used to make a single shared node (`Prepare Agent Input`) branch its logic depending
  on which of two upstream triggers actually fired, without needing a separate Set node per branch.



## Agent run timed out after search engines blocked it (2026-11-07)

**What happened.** Execution #53 (note: "Do all animals have seven cervical vertebrae?") failed after
11 minutes with `NodeOperationError: Request timed out.` in **Research Agent**. No research note was
created. The execution trace showed this sequence:

1. The first 5 searches returned results. The next 22 all returned `No results found`. The SearXNG logs
   for that time show the cause: DuckDuckGo showed a CAPTCHA on every query, Brave and Google CSE
   rate-limited the server (`suspended_time=180`), and Wikidata timed out at 3 seconds.
2. The agent did not notice that the search service was failing. It reworded the same query again and
   again (about 10 variants of "swan 25 cervical vertebrae"): 27 searches over 20 model calls.
3. The 20th OpenRouter call never answered. It hit the node's default timeout after 600 seconds and
   failed the whole run. That call was also the last one `maxIterations: 20` allowed, so the run would
   most likely have failed on the iteration limit anyway.

**Fixes.**

- **SearXNG engines** (`docker/searxng/settings.yml`): DuckDuckGo and Wikidata are disabled, and Bing
  is enabled. Mojeek and Startpage are not registered engines in the current SearXNG release, so a
  `disabled: false` override for them does nothing. Check `/config` to see which engines are really
  enabled after a change.
- **Fewer model calls.** The system prompt now tells the agent to send all its searches in one turn as
  parallel tool calls, with one optional follow-up turn and at most 8 searches in total. It also tells
  the agent to stop searching when most searches in a turn come back empty, and to write the note from
  what it has.
- **Fewer tokens per call.** `obsidian-mcp` exposes 12 tools, and their schemas are about 17,600
  characters. n8n sends every tool schema with every model call. **MCP: obsidian-mcp** now exposes only
  `obsidian_create_note` and `obsidian_edit_note` (`include: selected`). The prompt gives the vault id
  (`notes`, the `VAULT_NAME` default) and today's date, so the agent no longer calls
  `obsidian_list_vaults` first.
- **Model limits** (**OpenRouter Chat Model**): `timeout: 120000` and `maxRetries: 2`, so one stuck
  request is retried after 2 minutes instead of failing the run after 10. Retry at the model node, not
  with **Retry On Fail** on **Research Agent**: an agent-level retry runs every search again.
  `maxTokens: 8192` caps a runaway answer.
- **`maxIterations: 10`.** The normal plan needs about 5 model calls. 10 gives headroom, and it also
  limits how many tokens a looping agent can spend.

**Result.** The same note, retried as execution #54, succeeded in 37 seconds with 7 model calls and
35,719 tokens. Run #53 had used 158,590 tokens in its 19 completed calls before it failed. The first
call's prompt dropped from 5,361 to 1,674 tokens. The agent still sent 10 searches over 4 turns, so it
does not always respect the batching rule exactly, but `maxIterations` limits the cost.

**Gotcha: escaped line breaks in the prompt.** The first version of the new backlink step told the
agent to append `` `\nResearched: [[<title>]]` ``. The agent copied the backslash and the `n` as two
literal characters into the note. The prompt now asks for "a line break followed by
`Researched: [[<title>]]`" instead.

## Reliability: sweep, lock, alerts and pinning (2026-11-07)

A failure-point review found that most failures were silent: no alert on a failed run, no health
check on `livesync-cli` (which is how the five-week sync outage went unnoticed), and only 14 days of
n8n execution history. Notes could also be missed for good. The file trigger only fires while n8n is
running, and the manual webhooks only took the newest note. The fixes follow common practice for small
self-hosted apps, adapted to n8n. Each one was tested on the live server.

- **Level-triggered sweep.** The file event is only a hint. Every trigger, plus a new 30-minute
  schedule, runs the same steps: list `Index Inbox/` and research the oldest note without a
  `Researched:` backlink. The backlink in the vault is the source of truth, so a missed event is caught
  on the next sweep. `Watch Inbox/` stays opt-in: only its webhook researches it, newest note first.
- **Lock.** n8n has no per-workflow concurrency limit, and the instance-wide
  `N8N_CONCURRENCY_PRODUCTION_LIMIT` would also queue unrelated workflows. Instead, **Acquire Run Lock**
  updates the single row of the `pebble_research_lock` data table where `owner` is empty or the lease
  has expired. On Postgres, n8n runs this as one `UPDATE … WHERE … RETURNING` statement
  (`data-table-rows.repository.js`), so only one run gets a row back. Tested by holding the lock in a
  second workflow: the research run stopped at the lock with no output. The lease lasts 35 minutes, and
  the workflow's execution timeout is 30 minutes, so a run that dies can't hold the lock for long.
  On SQLite, n8n reads the matching rows before updating them, and this is untested.
- **Attempt limit.** `pebble_research_notes` counts attempts per note. After 3 failed attempts, the
  sweep skips the note and the watchdog reports it, so a note that always fails can't burn tokens every
  30 minutes.
- **Check the result, not the agent's report.** In one test run, the agent decided the search results
  were noise, replied *"I'll write the note from the few solid anchors found…"* and stopped without
  calling a tool. n8n counted it as a success. The workflow now reads the original note back from disk,
  and only a note with a backlink is marked done. Anything else goes down the failure path. The prompt
  now also says never to end a turn with only a plan.
- **Alerts (Healthchecks.io).** Three checks, each a dead man's switch: the research workflow pings
  `pebble-research` after every sweep, `Pebble Research → Watchdog` pings `pebble-watchdog` every 6
  hours, and `scripts/pipeline-healthcheck.sh` pings `pebble-host` from cron every 15 minutes. A
  problem sends a `/fail` ping with the details in the body. `Pebble Research → Alerts` (Error
  Trigger) is the error workflow of the research and watchdog workflows and sends their `/fail`.
  Healthchecks.io runs off the server, so missing pings also catch the server going down. A first
  version used ntfy push from the server itself, which can't report a server outage.
- **Pinning.** Every image now has an exact tag (or a digest where upstream has no version tags), and
  every package in the two Dockerfiles has an exact version. `mcp-searxng` is pinned to a fixed upstream
  commit. `obsidian-mcp` is installed at build time instead of with `npx -y obsidian-mcp@2` on every
  start, so a start needs no npm access, and a new release can't silently rename the tools the workflow
  filters on. Renovate (`renovate.json`) opens PRs for new versions.

**SearXNG 2026.12.6 (2026-12-07), then 2026.12.16 (2026-12-18).** Upstream disabled Brave web search on 2026-11-20 (cloaked result
URLs), so Brave stays off and Yahoo is no longer one of several general engines. Checked from this server
with `&engines=<name>`: Yahoo, DuckDuckGo (clean in a burst of 8 queries, after the CAPTCHAs of 2026-11) and
Mojeek returned results; Startpage returned a parsing error; Wikipedia returned results for article-like
queries. On 2026-12-18, with 2026.12.16, DuckDuckGo was back to a CAPTCHA on every query, so it is disabled
again. The engine set is Yahoo, Google CSE and the upstream default Wikipedia, with DuckDuckGo, Bing and
Wikidata off. Mojeek is left off because upstream marks it inactive (a proof-of-work CAPTCHA). `general.contact_url`
(`SEARXNG_CONTACT_URL`) is required from this version on.

Gotchas found while building this:

- **Bing in SearXNG returns the same off-topic results for different queries** on this server. Five
  different octopus questions all returned "Octopus – Wikipedia", "Octopus Energy" and Polish
  Wikipedia. That's worse than no results, because the agent trusts them. Bing is disabled, Yahoo is
  enabled, and `search.default_lang` is `en` (with `auto`, results came back in a Polish locale).
  Test a new engine with real agent queries and `&engines=<name>` before you enable it.
- **`$execution.mode` is `test` for a run started from the editor or the MCP connector**, not `manual`.
  Check `$execution.mode !== 'production'` to detect a manual run.
- **The MinIO image has no `find` (or `sed`).** The first version of the sync check ran `find` inside the
  container, got nothing back, and reported a false sync failure. The script now reads the bucket
  directory on the host side of MinIO's `/data` bind mount.
- **Top-level node notes still can't be edited through the MCP connector** (see the section above), so
  the live webhook nodes keep their old notes. The notes in the exported workflow JSON are current.
