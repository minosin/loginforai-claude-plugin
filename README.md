# Login for AI — Claude plugin

<img src="https://loginforai.com/loginforai/icon-512.png" alt="Login for AI" width="96" align="right">

Let Claude sign in to websites **without ever seeing your passwords**.

[Login for AI](https://loginforai.com/?source=claude-plugin) is a password manager built for
AI agents. When Claude reaches a login page in your browser, it asks the Login for AI browser
extension. The extension fills the form from your own encrypted vault and submits it. Claude
gets signed in, but the password never enters the chat.

This plugin teaches Claude how to ask the extension. It has no server of its own and stores
nothing.

## What Claude can do with it

- **Log in** with a password saved in your vault.
- **Sign up** with a new strong password, saved in your vault before the form is sent.
- **Reset a password** from the site's recovery email, and save the new one.
- **Log in with a code sent by email.**
- **Sign in with Google** by picking a named account in Google's own chooser.

Claude never types, reads or asks for a password or code, and never opens the recovery email
itself. The extension fills a login only into the website it was saved for, in the tab that
asked.

## What you need

1. **Claude in Chrome**, so Claude works in your own Chrome or Brave
   ([claude.com/chrome](https://claude.com/chrome)). In Claude Code, start with `claude --chrome`.
2. **The Login for AI extension** from the
   [Chrome Web Store](https://chromewebstore.google.com/detail/login-for-ai/jfnknikegbpahjakfokmjlegojjcgbfn).
   Click its icon, sign in with your email, and type your master password once.
3. **A Login for AI membership**: $60 a year or $8 a month, with a 14-day money-back
   guarantee ([pricing](https://loginforai.com/pricing?source=claude-plugin)).

## Install

### Claude Code

```
/plugin marketplace add minosin/loginforai-claude-plugin
/plugin install login-for-ai@login-for-ai
```

Then run `/login-for-ai:setup` with Claude in Chrome connected. It checks that the extension is
on the page and tells you what is missing.

### Claude Desktop and Cowork

Install Login for AI from the plugin directory, then run `/login-for-ai:setup`. Claude needs
Claude in Chrome to reach your browser.

Claude may call this plugin unverified third-party software when you install it. That is the
usual notice for any independent plugin.

## Try it

- "Log in to example.com as me@example.com."
- "Sign up for an account on example.com with me@example.com."
- "I forgot my password on example.com. Reset it with the recovery email."
- "Sign in to example.com with Google as me@gmail.com."

## Privacy and security

Your vault is encrypted in your browser with your master password (Argon2id and AES-256-GCM).
Login for AI stores only the encrypted entries and cannot read your websites, usernames or
passwords. The master password is never sent anywhere. Details:
[loginforai.com/security](https://loginforai.com/security?source=claude-plugin).

- Privacy policy: https://loginforai.com/privacy
- Terms: https://loginforai.com/terms
- Support: https://loginforai.com/support or admin@minosin.com
- Security issues: admin@minosin.com

## License

MIT. Made by Minosin AB - Sweden.
