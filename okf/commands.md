---
type: Playbook
description: Local checks for the userscript.
tags: [userscript, commands, test]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

There is no build, package manager or test suite.

## Syntax check

```
node --check tiktok-compression-bypass.user.js
```

Healthy output: nothing, exit code 0. Verified 2026-12-07.

## Copy check

```
cmp tiktok-compression-bypass.user.js tiktok-compression-bypass-userscript.user.js
```

Healthy output: nothing, exit code 0 (files identical). Verified 2026-12-07.
