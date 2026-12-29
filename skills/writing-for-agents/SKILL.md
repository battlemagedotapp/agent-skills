---
name: writing-for-agents
description: >-
  Keep AGENTS.md, CLAUDE.md, and SKILL.md files short, concrete, and
  high-signal: avoid restating what configs already show, delete no-ops that
  frontier models already follow, push optional details behind pointers, and
  keep each rule in one place. Invoke when creating or editing skills,
  AGENTS.md, or CLAUDE.md, or when the user calls /writing-for-agents — never
  invoke on normal coding or chat.
---

# Writing for Agents

Write concise, high-signal instructions for `AGENTS.md`, `CLAUDE.md`, and `SKILL.md` files so agents actually follow them instead of losing rules in bloat.

## Rules
1. **Respect context budget (every always-loaded line costs every turn):**
   - Keep `AGENTS.md` and skill `description` frontmatter tight—every word sits in context on every turn whether relevant or not.
   - Use **progressive disclosure**: keep core invariants at the top and push detailed references or branch-specific docs into separate files reached by clear pointers (*what the doc covers + when to read it*).
2. **Do not cache what the environment already tells the agent:**
   - Never restate directory trees, script lists, or facts obvious from `package.json`, manifests, or `--help`.
   - Document only what the agent cannot infer by looking: unwritten conventions, hard project invariants, reasons behind non-obvious choices, and real gotchas.
3. **Cut no-ops and avoid over-constraining frontier models:**
   - Delete any sentence the model already follows by default—if removing a line does not change behavior, remove the whole line.
   - Give real constraints and non-obvious context rather than rigid step-by-step micromanagement of things frontier models already handle natively.
4. **State the positive target instead of stacking negations:**
   - Prefer telling the agent what *to do* rather than writing long lists of *"never / don't"* bans. Reserve hard prohibitions for real safety guardrails, paired with the desired behavior.
5. **Keep one source of truth and prune sediment:**
   - Keep each rule in one place and keep skills self-contained (avoid cross-referencing other skills so deleting one never breaks others).
   - Never persist temporary session locks or one-off workarounds into `AGENTS.md`, and delete stale rules whenever a decision changes.
6. **Skill trigger discipline:**
   - Write sharp `description` triggers so situational skills do not fire on unrelated tasks. Add `disable-model-invocation: true` when the user wants manual `/command`-only triggering.
