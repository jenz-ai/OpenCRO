# Jenz setup

Connects Jenz MCP to the AI you already use (Claude, ChatGPT, Cursor, Claude Code or another app), checks that it
works, and asks Jenz its first three questions about your store. About 5 minutes. You need a Jenz account; no account
yet? Try the [free store audit](https://meetjenz.com/free-audit/).

**What you get:** Jenz connected to your chat, your workspace, plan and credits at a glance, and three answers from
your own store data: where conversion dropped this month and on which device, the biggest leak in your funnel, and
what to test first.

**Install:** `npx skills add jenz-ai/cro-skills --skill jenz-setup`

**Run it:** ask *"Set up Jenz in this chat."*

It never asks for a password, and the first questions only look things up. Each question to Jenz uses your workspace's Jenz credits. The skill itself is [SKILL.md](SKILL.md). See [all skills](../../../../README.md).
