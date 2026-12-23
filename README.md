# Browser skill

Teaches Claude Code and other agents to test web pages with `z-agent-browser`: a private headless Chrome, driven from the shell.

## Install

If you have the older `z-agent-browser` package, remove it first. Both install the same command, so the new one cannot install over it. Saved sessions in `~/.z-agent-browser/sessions/` keep working.

```bash
z-agent-browser close; npm uninstall -g z-agent-browser
```

Then:

```bash
npm install -g @zmerchant/agent-hands
```

```
/plugin marketplace add zm2231/browser-skill
/plugin install browser-skill@browser-skill-marketplace
```

You need Node.js 22 or later and Google Chrome.

## What is in it

- [skill.md](skills/browser-automation/skill.md): what the agent reads.
- `/browser <url> [what to check]`: the same, on request.

For your own Chrome, with your logins, use the [agent-hands](https://github.com/zm2231/agent-hands) MCP server.

## License

MIT
