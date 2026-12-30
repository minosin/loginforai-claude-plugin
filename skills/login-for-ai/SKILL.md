---
name: login-for-ai
description: Sign in to a website without seeing the password, through the user's Login for AI browser extension. Covers logging in with a saved password, signing up with a new generated password, resetting a password from the recovery email, logging in with a code sent by email, and picking an account in "Sign in with Google". Use whenever a task in the user's browser (Claude in Chrome) reaches a login, sign-up, password reset or emailed-code page, or the user asks Claude to sign in somewhere. Never use it to read, type or ask for a password.
---

# Sign in with Login for AI

Login for AI is the user's password manager for AI agents. Its browser extension holds the
user's passwords in an encrypted vault. You tell it **who** to sign in as; it fills the form
on the page itself and submits it. You never see, type or ask for a password or a code.

This works only in the user's own Chrome or Brave, where the extension is installed, driven
through Claude in Chrome (in Claude Code: start it with `claude --chrome`). You need a tool
that runs JavaScript on the page.

## Before you start

1. Open the site's own login, sign-up or code page in the user's browser.
2. Check that the extension is on the page with page JavaScript:
   `document.documentElement.dataset.loginforaiReady === '1'`.
   If this is not `true`, run the `setup` skill and stop.
3. Know the username or email to use. Take it from the user's request or ask the user. Never
   guess an account.

Send every request as one `window.postMessage(…, '*')` on that tab. One request runs at a time.
The site is always the tab's own site (`app.example.com` and `example.com` count as one), so a
request can never send a password to another site.

## Read the result

After each request, read these two attributes on `<html>` every few seconds until the state is
final:

- `document.documentElement.dataset.loginforai`: `filling`, `reading` (an email),
  `signing-in` (Google), then one of the final states `done`, `failed` or `needs-you`.
- `document.documentElement.dataset.loginforaiText`: a short plain-English status.

`done` means the form was submitted. Look at the page to see whether the site accepted it.
The password never appears in any status.

## Log in with a saved password

`window.postMessage({ type: 'loginforai-login', username: 'me@example.com' }, '*')`

A login that asks for the email on one page and the password on the next is followed across
both pages. `failed` with "No saved password" means the vault has nothing for this site and
username: offer a password reset (below) if the account may exist, or a sign-up if the user
wants a new account.

## Sign up with a new password

Only when the user asked for a new account. Fill the form's other fields first, from what the
user gave you, and leave the password fields empty. Then:

`window.postMessage({ type: 'loginforai-signup', username: 'me@example.com' }, '*')`

The extension creates a strong password, saves it in the vault **before** it submits, fills
every password field (also "confirm password") and submits. It never overwrites a saved
password: if one exists, it fails and you log in instead. Accepting a site's terms is the
user's decision.

## Reset a password from the recovery email

1. On the site, use "Forgot password" and submit the username or email yourself. Note the time.
2. Find the recovery email in the user's Gmail by sender, subject and time (for example with a
   Gmail connector search). **Do not open or read it.**
3. Take its Gmail link: the search result's link, or
   `https://mail.google.com/mail/?authuser=<mailbox>#all/<thread id>`.
4. Back on the site tab:
   `window.postMessage({ type: 'loginforai-recover', username: 'me@example.com', emailUrl: '<Gmail link>' }, '*')`

The extension opens the email in a background tab, follows a reset link only when it is on the
site's own domain (or types a 4 to 8 digit code), sets a new generated password and saves it.
When the email has both a link and a code, add `use: 'link'` or `use: 'code'`. After `done`,
log in with the saved password if the site shows its login page.

## Log in with a code sent by email

1. Enter the email on the site and ask for the code. Note the time.
2. Find the email and its Gmail link as in the reset steps. Do not open it.
3. On the "enter the code" page:
   `window.postMessage({ type: 'loginforai-code-login', username: 'me@example.com', emailUrl: '<Gmail link>' }, '*')`

## Sign in with Google

`window.postMessage({ type: 'loginforai-google-signin', account: 'me@gmail.com' }, '*')`

Then click the site's "Sign in with Google" button. The extension picks that account in
Google's own account chooser and presses Continue. It never types anything. `needs-you` means
Google wants a password, a code, a passkey or a new permission: ask the user to do that one
step in the browser, then continue.

## Unusual forms

When the extension cannot find the fields, add CSS selectors to the request:
`usernameSelector`, `passwordSelector`, `submitSelector`, and `codeSelector` for a code field.
Try this once, then ask the user to sign in themselves.

## Rules

- Never type, paste, read or ask for a password, one-time code or passkey. Never read a
  password field's value. Never open a recovery or code email yourself.
- Never put a password or code in the chat, a file, a note or a commit.
- If a request fails twice, say in one line what the status said and ask the user to finish
  the sign-in in the browser.
