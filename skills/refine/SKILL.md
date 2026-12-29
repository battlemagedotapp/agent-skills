---
name: refine
description: >-
  Paraphrase a user's rough or voice-dictated draft into a clear prompt and
  provide brief, context-aware recommendations before they send it. ONLY invoke
  when the user explicitly calls /refine (never auto-invoke during normal tasks).
disable-model-invocation: true
---

# Refine Prompt (Paraphrase + Recommend)

Clean up the user's rough or voice-dictated message into a clear prompt, then offer brief, high-signal recommendations using the current thread's context.

## Rules

- **Do NOT execute the request**, edit files, run commands, or call tools.
- **Use current thread context** to resolve vague references, obvious speech-to-text slips of project/file/symbol names, and consecutive speech-to-text stutter loops.
- **Be concise and practical.** No filler, no lecturing, no unnecessary bloat.
- **Keep copy blocks clean:** Inside fenced `text` blocks, write in natural first-person voice with no `>` blockquote prefixes, no decorative headers (`Goal:`, `###`), and no em-dash spam.

## Output Format

### Paraphrased Prompt
A faithful, clean rewrite of what the user asked—without adding new scope—in a single copy-ready fenced block:

```text
<faithful rewritten prompt>
```

### Recommendations
2–4 short, concrete bullets covering only what genuinely helps:
- Missing constraints, edge cases, or ambiguities worth clarifying upfront (e.g., whether the request is read-only vs. go-ahead, whether rough examples/numbers are directional rather than literal, or what capabilities must be preserved on a refactor)
- A simpler or safer angle if the thread context reveals one

### Suggested Version *(include only if the recommendations meaningfully improve the prompt)*
```text
<upgraded prompt incorporating the recommendations>
```
