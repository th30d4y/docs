---
title: "How the mirrors work"
description: "The pieces behind a mirror: GitHub Pages, a Cloudflare Worker, a registry and a scheduled crawl."
draft: false
---

One repository, [0x5t4l1n/0d4y-mirror](https://github.com/0x5t4l1n/0d4y-mirror), runs everything on free tiers.

```
config/mirrors.json  (the registry)
        |
        +--> GitHub Pages: landing page, docs, status page, and the crawled snapshots
        |
        +--> Cloudflare Worker: answers each mirror hostname from those snapshots
```

## The parts

| Part | What it does |
|------|--------------|
| Registry (`config/mirrors.json`) | The only list of mirrors: original host, mirror host, status, allow and deny rules. |
| Crawler (`scripts/sync-mirrors.mjs`) | Reads each original site's sitemap, downloads its pages and files, hashes them (SHA-256) and writes a `mirror-manifest.json`. |
| GitHub Pages | Publishes the landing page and the snapshots as plain files. |
| Cloudflare Worker | Receives every request for a mirror hostname, applies the guardrails, then returns the matching snapshot file. |
| Takedown list (Cloudflare KV) | Addresses that must return 410 or 404, checked before anything else. |
| GitHub Actions | Rebuilds everything on every push and every 6 hours, and redeploys the Worker when the registry changes. |

## Host names

| Original | Mirror |
|----------|--------|
| `w4nn4d13.in` | `w4nn4d13.0d4y.dev` |
| `<name>.w4nn4d13.in` | `<name>-w4nn4d13.0d4y.dev` |

The mirror name is flat (one label) because the free Cloudflare certificate covers one level under `0d4y.dev`.

## What happens on a request

1. The Worker checks the hostname against the registry. Unknown or planned hosts get 404.
2. Only `GET` and `HEAD` are allowed.
3. The path and query are checked, and private or admin paths are refused.
4. The takedown list is consulted.
5. The snapshot file is read from the Pages site. HTML pages get the canonical link to the original address inserted.
6. One structured log line is written, without the visitor's IP address.

## Cost

Everything runs on free plans: GitHub Pages and Actions for a public repository, and Cloudflare Workers with one KV namespace. Nothing needs a payment method.
