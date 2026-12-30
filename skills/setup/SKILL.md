---
name: setup
description: Check that the Login for AI browser extension is installed, signed in and unlocked in the browser Claude is using, and tell the user how to set it up if it is not. Use right after installing the plugin, or when a page has no Login for AI ready flag.
---

# Login for AI setup

This skill only checks and explains. It never asks for a password, master password or code.

## Procedure

1. Check that you can drive the user's browser with a tool that runs JavaScript on a page
   (Claude in Chrome). If you cannot, go to **A**.
2. On any normal website tab (not a `chrome://` page), run:
   `document.documentElement.dataset.loginforaiReady === '1'`
   - `true`: go to **C**.
   - anything else: go to **B**.

### A — No browser tool

Tell the user that Login for AI signs in inside their own Chrome or Brave, so Claude needs
Claude in Chrome: install it from https://claude.com/chrome, and in Claude Code start with
`claude --chrome`. Then run this skill again.

### B — The extension is not on the page

Tell the user:

1. Install **Login for AI** from the Chrome Web Store:
   https://chromewebstore.google.com/detail/login-for-ai/jfnknikegbpahjakfokmjlegojjcgbfn
2. Click its toolbar icon. A tab opens: sign in with your email (a code is sent, no password).
3. Login for AI is a paid membership. Without one, that tab shows the plans
   (https://loginforai.com/pricing).
4. Type your master password once in that tab. Claude never sees it.
5. Reload the website tab, then ask Claude to run setup again.

### C — Ready

Say in one or two lines that Login for AI is ready on this browser, and that the user can ask
things like "log in to example.com as me@example.com" or "sign up on example.com with
me@example.com". The first request tells you whether the vault has a password for that site.

If a request later fails with "Login for AI is signed out" or "needs an active subscription",
or a status about the master password, quote it and send the user to the extension's tab
(toolbar icon) to fix it. Support: https://loginforai.com/support or admin@minosin.com.
