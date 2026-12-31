---
name: handoff
description: Draft a short, paste-ready kick-start prompt for another session to take over the work. Use when the user asks to hand this over to a new thread, write a handoff note, or prepare the next orchestrator.
---

# Handoff

Write the **first user message of the next session**, in the user's voice and language. The successor needs to know what they own, where to look, and what to do first. They can read the project themselves.

## Before drafting

- Read the opening assignment and the latest decisions, corrections and unanswered questions. If you inherited a kick-start prompt, use its shape.
- Identify the session handing off, normally **this session**. Use the harness's full session ID when available.
- Check the few project records and artifacts that matter for the next decision. Verify any live, stopped, saved, committed or pushed state you claim; otherwise say when it was last known or what to check.

## What to send

**One fenced `text` block** to copy. Keep it short, and expect the next session to be smart enough to read the relevant materials themselves. Example:

```text
You're the new orchestrator for this project, and you report directly to me. You take over from [harness and role of the session below].

Your job is [whole remaining assignment]. Stop [at the user's exact boundary].

Start with the repo: [rules, index, specific entries and latest report]. Then use `thread read` on the last session, mainly its latest turns, for context the docs don't give you. If the docs and the thread disagree, tell me.

Where things stand: [decisive result, main blocker, anything live or interrupted].

What I've decided: [settled choices and constraints that change the next step].

Still open: [previous proposal, strongest counterevidence, what to check independently].

Reuse [specific paths or existing work]. [Applicable limits on time, resources, delegation and approvals.]

Don't start or resume anything yet. First, tell me briefly:
1. where we stand and what's blocking us
2. what you'd do next and why
3. what you need me to decide
```

- Point to actual paths (e.g. `docs-ai/README.md` and the relevant entry numbers), not a digest of project rules. If `thread` is unavailable, give the best accessible source instead.
- Keep attribution exact. Flag what needs confirmation.
