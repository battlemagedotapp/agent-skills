---
name: rearchitect
description: >-
  Redesign and replace a crooked layer, subsystem, or whole repository top-down
  from product value with aggressive 10x–100x performance and 2x–10x code
  reduction targets, zero backwards compatibility, and deterministic core-plus-
  adapter coverage. ONLY invoke when the user uses /rearchitect or explicitly
  asks to re-architect, consolidate, or rethink a layer or repository from
  scratch — never auto-invoke during normal feature or bugfix tasks.
---

# Rearchitect

Replace accumulated, contradictory layers (in a target layer/subsystem or across a whole repository) with one unified, deterministic architecture built top-down around the actual value delivered to the user.

## Core Posture
- **Assume zero prior audit:** Treat existing code as vibe-coded on the spot without proper upfront planning. Never protect old abstractions or patch bottom-up when the underlying layer is the real problem.
- **Value the user outcome, not the old mechanism:** Preserve real user-facing value, not the historical code path that produced it. Assume **zero backwards compatibility** by default—delete legacy shims, migration bridges, and dead eras cleanly unless the user explicitly requires compatibility.
- **Push aggressively for step-function gains:** Target **2x–10x structural code reduction** and **10x–100x performance or reliability wins** by eliminating whole categories of bugs and glue code, shifting to official library/framework defaults, and replacing layers that fight each other with one unified architecture that engulfs all required capabilities.
- **Make coverage deterministic:** Centralize shared truth into one clean core so every delivery surface (UI, API, CLI, MCP, native) derives mechanically as a thin adapter rather than drifting out of sync across manual spot-fixes.

## Workflow
1. **Clean baseline and deterministic inventory:** Confirm or create a clean git checkpoint, then mechanically enumerate every surface and capability in scope (apps, routes, actions, tools, adapters) so nothing gets forgotten or silently dropped.
2. **Design top-down before editing:** Unless the user explicitly authorized immediate unattended execution, present a concise plan before mutating code:
   - *Current Contradictory Layers vs. New Unified Core* (showing what whole categories of complexity disappear)
   - Expected simplification and performance wins
   - **Questionable / Overcomplicated Features to Discuss:** Flag any tangled or potentially agent-invented feature holding the architecture back and propose a simpler alternative—never silently delete real user capabilities.
3. **Build the unified core first, then migrate every surface:**
   - Implement the clean core abstraction and contracts first.
   - Migrate every inventoried surface onto it in cohesive, non-overlapping batches (fanning out parallel subagents across disjoint surfaces when large) rather than running slow full checks after tiny edits.
   - Delete superseded code, wrappers, and legacy paths completely instead of bridging old and new.
4. **Verify deterministic parity and prevent drift:**
   - Diff against the baseline checkpoint and deterministic inventory to prove every intended surface and capability works with value parity.
   - Add or update a mechanical check/test where practical so future additions cannot silently drift out of sync across surfaces, then run the repository's verification gate.
