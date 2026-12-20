---
title: "Status and logs"
description: "The live status page, the request logs and the per-run sync logs."
draft: false
---

## Status page

<https://0d4y.dev/status/> shows, for every active mirror, whether the mirror answered, how long it took, and whether the original site answered. It is rebuilt on every push and every 6 hours. It is a point-in-time check made by GitHub Actions, not a continuous monitor. A machine-readable copy is at <https://0d4y.dev/status/status.json>.

## Request logs

The Worker writes one JSON line per request (Cloudflare Workers Logs), with these fields:

| Field | Meaning |
|-------|---------|
| `timestamp`, `request_id` | When, and a unique id |
| `mirror_host`, `upstream_host`, `path`, `method` | What was asked for |
| `status`, `cache_status`, `latency_ms` | What happened |
| `content_hash` | Hash of the file served |
| `reason` | Why a request was refused or how it was served |
| `ip_hash`, `country` | A daily-salted hash of the address (never the address itself), and the country |

## Sync logs

Each crawl writes `logs/YYYY-MM-DD/<mirror_host>.jsonl` with page and file counts, warnings, errors and duration. GitHub Actions keeps them as the `sync-logs` artifact for 30 days. Every mirror also publishes `mirror-manifest.json` with a SHA-256 for each file.
