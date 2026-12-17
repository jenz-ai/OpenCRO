# CRO test readout

Reads a finished or running A/B test from your testing tool's export or numbers you paste. It checks that the result
can be trusted before it says what the result is, and it never calls a winner on a peek.

**What you get:** a check of the traffic split, the length and the sample, the result with a 95% range, guardrails like
revenue per visitor, device and new vs returning splits marked as exploratory, and a plain decision: ship it, run it
longer or stop it. Plus the lesson to keep and a short brief for whoever builds the winner. The math is shown step by step.

**Install:** `npx skills add jenz-ai/cro-skills --skill cro-test-readout`

**Run it:** ask *"Here is my A/B test export. Did the new version win?"*

Read-only: it never stops or changes a test. The skill itself is [SKILL.md](SKILL.md).
See [all skills](../../../../README.md).
