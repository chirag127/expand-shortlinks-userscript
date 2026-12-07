---
type: Playbook
description: Install and verification commands for expand-shortlinks.
tags: [userscript, commands]
generated: { by: claude-code, at: 2026-12-07 }
---

# Commands

There is no package.json, so there are no npm scripts or tests.

## Install

Open the raw URL in a browser with Tampermonkey, Violentmonkey or ScriptCat:

`https://raw.githubusercontent.com/chirag127/expand-shortlinks-userscript/main/expand-shortlinks.user.js`

The manager shows its install dialog.

## Syntax check (offline)

```sh
node --check expand-shortlinks.user.js && echo SYNTAX_OK
```

Healthy output, verified 2026-12-07:

```text
SYNTAX_OK
```

This only checks syntax. GM APIs are not exercised.

## Manual test

Install the script, then hover a `bit.ly` or `tinyurl.com` link on any page. A dark tooltip should show `Resolving…`, then the destination URL.
