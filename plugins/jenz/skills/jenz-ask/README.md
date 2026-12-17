# Jenz ask

A routine for asking Jenz about your store's data right from Claude, ChatGPT or Cursor, and turning each answer into a
decision. Needs Jenz MCP connected (the [jenz-setup](../jenz-setup/README.md) skill does that).

**What you get:** sharper questions (one question, a time window, a page or device), follow-ups that keep the
context, answers that wait for Jenz instead of guessing, and a clear call on each one: fix now, test it, watch it or
leave it. Test ideas come with a traffic check, so you know when a test would take too long. Plus a Monday check-in:
what changed last week, where you lose buyers, what to test next.

**Install:** `npx skills add jenz-ai/cro-skills --skill jenz-ask`

**Run it:** ask *"Ask Jenz where we lost buyers last week."* or *"Monday check-in with Jenz."*

Questions only look things up by default, and each one uses your workspace's Jenz credits. The skill itself is [SKILL.md](SKILL.md). See [all skills](../../../../README.md).
