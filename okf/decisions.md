---
type: Reference
description: Design decisions and known gaps visible in expand-shortlinks.user.js.
tags: [userscript, decisions]
generated: { by: claude-code, at: 2026-12-07 }
---

# Decisions

- **Manual redirects with HEAD.** Each hop reads `Location:` itself. This avoids downloading page bodies and allows a hop limit of 10.
- **Fail soft.** Errors and timeouts return the last known URL instead of throwing.
- **Cache in GM storage for 7 days.** Re-hovers are instant and survive reloads. Entries are never pruned, only overwritten when stale.
- **Exact host allowlist.** Only listed hostnames trigger network calls. This limits traffic on normal links.
- **`@connect *`.** Needed because destinations are arbitrary domains.
- **Toggle reloads the page.** Simpler than live menu label updates.

## Known gaps

- The comment says HEAD falls back to GET, but the code uses `HEAD` on every hop (`hops === 0 ? 'HEAD' : 'HEAD'`). There is no GET fallback.
- Cache entries are keyed by full URL and are never cleaned up.
- No touch-device support (hover only).
