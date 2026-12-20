---
title: "Guardrails"
description: "The limits the Worker and the crawler enforce on every mirror."
draft: false
---

| Guard | Behaviour |
|-------|-----------|
| Unknown or planned host | 404. Only hosts in the registry marked active are served. |
| Methods | `GET` and `HEAD` only; anything else gets 405. |
| Paths | Decoded and checked. Traversal, control characters and paths over 512 characters get 400. |
| Private and auth paths | `/admin`, `/api`, `/login`, `/logout`, `/account`, `/auth`, `/oauth`, `/private`, `/wp-admin`, `/.git`, `/.env`, `/cdn-cgi` and every dotfile return 404, and the crawler never fetches them. |
| Query loops | More than 4 parameters, a repeated parameter or a query over 200 characters gets 400. |
| File types | An allow-list (HTML, CSS, JS, JSON, XML, text, common images, fonts, PDF). Anything else gets 415. |
| Canonical link | Every HTML page carries `<link rel="canonical">` pointing at the original address, plus a matching `Link` header. |
| Takedowns | Checked before the cache. See [Removals and takedowns](/mirrors/takedowns/). |
| Crawler | Timeouts, three tries with exponential backoff, page and file size caps, same host only. It refuses to publish an empty mirror, or one that lost more than 10% of its pages. |
