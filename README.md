# obsidian-sync-bridge

A minimal, zero-dependency HTTP trigger bridge between mobile Obsidian (via Nutstore WebDAV) and a Linux VPS vault. Tap a bookmark on your phone to sync your VPS vault without VPN or LLM token overhead.

> Note: Source code is kept private. This repository documents the architecture, constraints, and setup pattern.

## Architecture

```text
Mobile Obsidian ── Nutstore Sync ──> Nutstore WebDAV
                   (official plugin)       │
                                           │ rclone
                                           ▼  (triggered by this bridge)
                              VPS Local Obsidian Vault
                                           │
                                           └──> Local tools / assistant access
```

The core service is a single-file Python standard-library HTTP server (~140 lines, zero third-party dependencies), managed by `systemd`, fronted by `nginx` with HTTP Basic Auth, and exposed through a Cloudflare-proxied subdomain.

## Two Hard Constraints

1. **No VPN required on mobile.** Direct TCP connections to overseas VPS instances can be unreliable; routing through Cloudflare lets a single phone browser bookmark trigger sync reliably.
2. **Zero AI / API token involvement.** Routine note syncing should never pass through an agent or consume tokens. The bridge is a self-contained HTTP trigger.

## Key Design Decisions

- **Pull uses `rclone sync`; push uses `rclone copy`.**
  - Pull treats WebDAV as the source of truth so stale local files are removed.
  - Push intentionally uses `copy` (never `sync`) so notes created on mobile are never wiped by a VPS-side push.
- **Concurrency & failure safety.**
  - File lock (`/tmp/obsidian-sync.lock`) returns `409 Conflict` on overlapping triggers, with automatic stale-lock cleanup after 15 minutes.
  - `subprocess.run(timeout=600)` prevents hung `rclone` runs.
  - Every HTTP response includes `last_result` (previous mode, success state, and exit code) so failures are immediately visible without tailing logs.
- **Secrets kept out of git.**
  - Random endpoint path (`OBSIDIAN_SYNC_ROUTE`), `rclone.conf`, and `htpasswd` live only on the VPS; repository configs use `.example` templates and placeholders.

## Usage Endpoints

| Action | Request | Behavior |
|---|---|---|
| Pull (default) | `https://sync.example.com/$ROUTE` | WebDAV → VPS (`rclone sync`) |
| Push | `https://sync.example.com/$ROUTE?push=1` | VPS → WebDAV (`rclone copy`) |
| Force push | `https://sync.example.com/$ROUTE?push=1&force=1` | Skip staleness guard since last pull |

Responses return `202 Accepted` when a background sync starts (typically 2–3 seconds), or `409 Conflict` if a sync is already running or a push guard triggers.

## Known Limitations

- **No conflict merging:** Last-write-wins semantics on both sides; avoid simultaneous edits on the same note.
- **Manual mobile pull:** After triggering sync, pull once inside the Obsidian Nutstore Sync plugin.
- **Pull-side visibility without push alerts:** Errors appear in `last_result` on the next request; active notifications are not yet wired up.
