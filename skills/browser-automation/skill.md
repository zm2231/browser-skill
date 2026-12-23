---
name: browser-automation
description: Opens and tests web pages from the shell in a private headless Chrome. Use to check a local app, click through a flow, fill forms, take screenshots, read console errors or requests, or extract data from a page. It can sign in with a test account, but has none of the user's own logins. Use it instead of writing a one-off Playwright script. Playwright selectors work, and `z-agent-browser --help` starts with the matching commands.
requires:
  bins: [z-agent-browser]
---

# z-agent-browser

A private Chrome for shell scripts. It has none of the user's logins and never shows a window or touches their Chrome.

**Page behind the user's login, or their open tabs?** Use the agent-hands `browser` tool instead. If you have that tool, its `browser` name parameter opens headless browsers too; use this command when you want a shell script.

Needs version 0.9 or later: check once with `z-agent-browser --version`. If the command is missing, install it with `npm install -g @zmerchant/agent-hands`; it needs Node.js 22 or later and Google Chrome. An older one is another program that can attach to the user's Chrome, so do not use it. Ask the user to replace it: `z-agent-browser close; npm uninstall -g z-agent-browser && npm install -g @zmerchant/agent-hands`.

## The loop

```bash
unset AGENT_BROWSER_STATE AGENT_BROWSER_PERSIST AGENT_BROWSER_HEADED   # settings that would load logins or open a window
export AGENT_BROWSER_SESSION=checkout-7f3a   # make up your own name and ending: it is your private browser
z-agent-browser open localhost:3000
z-agent-browser snapshot -i                    # - button "Save" [ref=e5]
z-agent-browser fill @e3 "Ann"
z-agent-browser click @e5
z-agent-browser wait --text "Saved"
z-agent-browser get text "#status"
z-agent-browser errors                         # uncaught errors in the page
z-agent-browser screenshot /tmp/saved.png
z-agent-browser close                          # always, when done
```

- Never copy the session name above or use a plain one. A name that is already open gives you that browser, with its logins, tabs and settings, and may be in use by another agent. `z-agent-browser session list` shows the open ones.
- Shell state does not last between tool calls, so repeat the first two lines in each one.
- Refs such as `@e5` or `@f1e5` work until the next snapshot, `open` or page change. Then take a new snapshot. Refs inside an iframe work the same way. CSS selectors work everywhere too, but only see the page itself, not its iframes.
- `open` and actions wait for the page to load and settle, but a page can update later, for example after a slow request. Before you call something broken, wait for the result: `wait --text "Saved"`, or `--fn`, `--url`, a selector. It gives up after 30 s; `--timeout <ms>` makes that shorter.
- `errors`, `console` and `network requests` keep the latest 500 entries of the session, across pages. `errors --clear` prints what is there and then empties it: run it before the step you want to check.
- A failed command exits with a non-zero status and says what is wrong. Chain with `&&` so a script stops there.

## Pick the cheapest read

| You want | Use |
|---|---|
| Something to click or fill | `snapshot -i` |
| One value or a list | `eval "[...document.querySelectorAll('h2')].map(e => e.textContent)"` |
| One element's text | `get text "#total"` |
| How it looks | `screenshot out.png`, add `--full` for the whole page |
| Why it fails | `errors`, `console`, `network requests --filter api` |
| The page as text | `snapshot`, or `snapshot -s main` for one part |

## Common needs

```bash
# Phone size
z-agent-browser set viewport 390 844

# Signed in with a token: these headers go to that site only, on every request
z-agent-browser open https://app.test --headers '{"Authorization":"Bearer …"}'

# Signed in with a cookie
z-agent-browser cookies set session abc123 --url http://localhost:3000

# Keep a login between runs, or use it in another session. Loading starts the session over, so open the page after it
z-agent-browser state save auth.json
z-agent-browser state load auth.json && z-agent-browser open localhost:3000

# Fake or block a request
z-agent-browser network route "**/api/items" --body '[]'
z-agent-browser network route "**/analytics/**" --abort

# Accept dialogs from now on (they are dismissed otherwise); go back with dialog dismiss
z-agent-browser dialog accept && z-agent-browser click @e7

# Read what an API answers, with the page's cookies
z-agent-browser eval "fetch('/api/items').then(r => r.text())"

# A site that shows a bot check
z-agent-browser start --stealth && z-agent-browser open https://example.com
```

A click that opens a new tab says so, but you stay on the old one until you switch. Tabs count from 0, so `tab 1` is the second.

Test accounts are fine here; the user's own accounts are not. And do not use `--headed` unless the user asked to watch: it opens a window on their screen.

Everything else: `z-agent-browser --help`, or `z-agent-browser <command> --help`.
