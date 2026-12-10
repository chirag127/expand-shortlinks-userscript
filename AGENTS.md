# expand-shortlinks

A single-file userscript for Tampermonkey, Violentmonkey and ScriptCat.
When you hover a link on a known shortener host (`bit.ly`, `t.co`,
`tinyurl.com` and others), a tooltip shows the final destination before
you click. It follows redirects with `HEAD` requests and caches results
for 7 days in GM storage.

This repo is a child of the `chirag127/userscripts` collection. The
collection includes it as a submodule at `scripts/expand-shortlinks/`.

## Layout

| Path | Purpose |
| --- | --- |
| `expand-shortlinks.user.js` | The userscript (metadata block plus code) |
| `README.md` | User-facing install and behavior docs |
| `okf/` | Knowledge bundle (architecture, commands, decisions) |
| `LICENSE` | MIT |

## Commands

There is no `package.json`, no build, no test suite and no CI.

Syntax check (works offline; this is the only automated check):

```sh
node --check expand-shortlinks.user.js && echo SYNTAX_OK
```

Healthy output:

```text
SYNTAX_OK
```

Manual test: install the raw file in a userscript manager. Then hover a
`bit.ly` or `tinyurl.com` link. The tooltip should show `Resolving…` and
then the destination URL.

## Constraints

- Keep it one file with no dependencies and no build step.
- Bump `@version` in the metadata block on every behavior change. Managers
  auto-update through `@updateURL` and `@downloadURL`, which point at the
  raw file on `main`.
- Keep the toggle in the userscript manager menu
  (`GM_registerMenuCommand`). Do not add floating launchers or unrequested
  panels to pages.
- The tooltip must use `textContent`, never `innerHTML`, because URLs come
  from untrusted pages and redirect headers.
- Network calls run only for exact hostnames in `SHORT_HOSTS`. Do not
  widen that to all links.
- `@connect *` is required because redirect chains can cross any domain.
  The README tells users about it.
- Commit on `main` and push here first. Then update the gitlink in the
  parent `userscripts` collection and rebuild its catalog there.

## Knowledge

Read `okf/index.md` (OKF v0.3) for architecture, commands and known gaps
before you change behavior.
