---
title: "Adding a mirror"
description: "How to add another site to the mirror directory."
draft: false
---

1. Add an entry to `config/mirrors.json`:

   ```json
   {
     "name": "blog",
     "upstream_host": "blog.w4nn4d13.in",
     "mirror_host": "blog-w4nn4d13.0d4y.dev",
     "description": "One sentence about the site.",
     "status": "active",
     "added": "2026-12-20",
     "sync": { "schedule": "0 */6 * * *", "sitemap": "/sitemap.xml" },
     "allow": ["/"],
     "deny": []
   }
   ```

2. Run `python scripts/render_landing.py` and `python scripts/render_docs.py`, then commit and push to `main`.
3. Create a proxied `AAAA` record `blog-w4nn4d13` with the value `100::` in the `0d4y.dev` DNS zone. Without it the hostname never reaches the Worker. This step is manual today.

Pushing to `main` redeploys the Worker (the registry is bundled into it) and rebuilds the site, which crawls and publishes the new mirror. CI fails if a host breaks the naming rule, is listed twice, or points outside `w4nn4d13.in`.

`status` can be `planned`: the site is listed without a link and the Worker answers 404 until it is switched to `active`.
