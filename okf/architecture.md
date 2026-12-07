---
type: Architecture
description: Structure and runtime flow of expand-shortlinks.user.js.
tags: [userscript, architecture, shortlinks]
generated: { by: claude-code, at: 2026-12-07 }
---

# Architecture

The repo is one file: `expand-shortlinks.user.js`. There is no build, package manifest or test suite.

## Metadata block

- Runs on `*://*/*` at `document-end`.
- Grants: `GM_xmlhttpRequest`, `GM_getValue`, `GM_setValue`, `GM_registerMenuCommand`.
- `@connect *` so redirect chains can cross any domain.
- `@updateURL` and `@downloadURL` point at the raw file on `main` of `chirag127/expand-shortlinks-userscript`.

## Constants

| Name | Value | Role |
|---|---|---|
| `SHORT_HOSTS` | 16 hostnames | Exact hostname match list |
| `CACHE_PREFIX` | `esl:` | Key prefix in GM storage |
| `CACHE_TTL_MS` | 7 days | Cache lifetime |
| `MAX_HOPS` | 10 | Redirect hop limit |
| `HOVER_DELAY_MS` | 250 | Dwell before resolving |

## Flow

1. A capturing `mouseover` listener finds the nearest `a[href]`.
2. `isShort()` checks the lowercased hostname against `SHORT_HOSTS`. Subdomains do not match.
3. After 250 ms, the tooltip shows `Resolving…`.
4. `resolveCached()` reads `esl:<url>` from GM storage. A fresh hit returns at once.
5. Otherwise `resolve()` sends a `HEAD` with `redirect: 'manual'` and an 8 s timeout. It parses `Location:` from the response headers and recurses.
6. Errors, timeouts or no `Location` end the chain at the current URL.
7. The tooltip shows the final URL, or `(no redirect)` when it equals the original.
8. A capturing `mouseout` on the active anchor cancels the timer and hides the tooltip.

## Tooltip

One reusable fixed-position `div`, created lazily. It sits below the link, or above when near the viewport bottom. It has `pointer-events: none` and uses `textContent`, so URLs are not parsed as HTML.

## Settings

`GM_getValue('enabled', true)` is the master toggle. The menu command flips it and reloads the page.
