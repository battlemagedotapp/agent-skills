---
name: handoff
description: >-
  Draft one lean, copy-paste-ready message summarizing the current discussion
  so the user can paste it into the main thread or a fresh thread. ONLY invoke
  when the user explicitly uses /handoff or asks for a handoff message / a
  prompt to paste into another thread — never auto-invoke during normal tasks.
---

# Handoff

Turn the current discussion into one clean, self-contained message that the user can copy and paste into the target thread.

## Rules
1. **Only write the message:** Stay read-only. Do not edit files or send messages to another thread unless the user explicitly asks.
2. **Capture the full intent:** Reflect all decisions, constraints, and recommendations from the discussion (not just the latest message) so nothing is dropped.
3. **Keep it lean:**
   - For steering or updating an active thread: keep it to 1–4 direct sentences unless the user asks for more detail.
   - For kicking off a new thread: stay concise and point to existing files or docs by path rather than pasting their contents inline.
4. **Keep examples directional:** If the user gave an example (e.g., "something like X" or a rough number), express the underlying goal or quality bar instead of hardcoding that example as a literal requirement.
5. **Make it self-contained:** Write it so the receiving agent understands the goal, what to change or avoid, and what "done" looks like without needing to read this chat.

## Output Format
- Put the entire handoff inside **one plain fenced `text` code block** (` ```text ... ``` `).
- Write the message inside the block in the user's own first-person voice ("I want…", "Please…") with **no `>` blockquote prefixes, no decorative headers (`Goal:`, `###`), and no preamble**.
- Add nothing outside the code block, or at most one short note if there is a caveat the user should check before pasting.
