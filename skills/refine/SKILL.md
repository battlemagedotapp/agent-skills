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
- **Use current thread context** to resolve vague references and obvious speech-to-text slips of project, file, or symbol names.
- **Be concise and practical.** No filler, no lecturing, no unnecessary bloat.

## Output Format

### Paraphrased Prompt
A faithful, clean rewrite of what the user asked—without adding new scope—in a single copy-ready fenced block:

```text
<faithful rewritten prompt>
```

### Recommendations
2–4 short, concrete bullets covering only what genuinely helps:
- Missing constraints, edge cases, or ambiguities worth clarifying upfront
- A simpler or safer angle if the thread context reveals one

### Suggested Version *(include only if the recommendations meaningfully improve the prompt)*
```text
<upgraded prompt incorporating the recommendations>
```
