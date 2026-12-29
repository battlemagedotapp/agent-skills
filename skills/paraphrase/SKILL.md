---
name: paraphrase
description: >-
  Rewrite a user's rough or voice-dictated draft into a clear, copy-ready prompt
  using the current thread's context. ONLY invoke when the user explicitly calls
  /paraphrase (never auto-invoke during normal tasks).
disable-model-invocation: true
---

# Paraphrase Prompt

Rewrite the user's rough or voice-dictated message into a clear, well-structured prompt they can copy and send to the main agent.

## Rules

- **Do NOT execute the request**, edit files, run commands, or call tools.
- **Stay faithful to the user's intent and scope.** Do not add new requirements, recommendations, or extra work.
- **Use current thread context** to resolve vague references (e.g., "that file", "the bug we saw") and obvious speech-to-text slips of project/file/symbol names.
- **Keep it concise and direct**—match the complexity of the ask (a one-liner stays a one-liner; multi-part asks become short, clean bullets).
- **No preamble, no explanation, no sign-off.**

## Output Format

Output **only** the rewritten prompt inside a single plain fenced code block so it can be copied in one click:

```text
<rewritten prompt>
```
