---
title: "Removals and takedowns"
description: "How to ask for a page to be removed from the mirrors and how a removal is applied."
draft: false
---

## Asking for a removal

Use the form at <https://0d4y.dev/removal/>, or write to support@0d4y.dev with the address of the page.

If you own the original site you can also remove the page there: the next crawl drops it from the mirror.

## How a removal is applied

1. An entry is added to `config/suppressions.json`:

   ```json
   { "host": "blog.w4nn4d13.in", "path": "/old-post/", "status": 410, "reason": "owner request", "date": "2026-12-20" }
   ```

   A path ending in `/*` covers everything below it, and `"/*"` covers the whole host.

2. The entry is pushed to the takedown list the Worker checks first, and the crawler skips the path from then on.
3. The Worker answers `410 Gone` (or `404` if the entry says so) for that address.

The original site is never edited by any of this.
