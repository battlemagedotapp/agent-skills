---
name: diagnose-repo
description: >-
  Audit a repository or a specific layer/subsystem strictly read-only with a
  deterministic inventory to uncover vibe-coded tech debt, layers fighting each
  other, broken contracts, overcomplicated features, and aggressive 10x–100x
  performance or 2x–10x simplification opportunities. ONLY invoke when the user
  uses /diagnose-repo or explicitly asks to diagnose a repo or layer for bloat,
  architectural rot, missing coverage, or major performance/simplification
  opportunities — never auto-invoke during normal feature or bugfix tasks.
---

# Diagnose Repo

Perform an aggressive, strictly read-only, deterministic diagnosis of an entire repository or a specific layer/subsystem to expose architectural rot and find where 2x–10x code reduction and 10x–100x performance or reliability wins are hiding.

## Core Posture
- **Assume zero prior audit:** Treat existing code as if it were vibe-coded on the spot without proper upfront planning. Never give past implementation choices the benefit of the doubt.
- **Value the outcome, never the current mechanism:** What matters is the value delivered to the user, not how the current code achieves it. Assume zero backwards compatibility unless the user explicitly requires it.
- **Hunt for architecture fighting itself:** As features accumulate, older choices actively contradict newer ones. Look specifically for places where layers fight each other with workarounds and glue code instead of one unified architecture cleanly engulfing all required capabilities.

## Rules
1. **Strictly read-only:** Never edit files, commit, or mutate state. Inspect code, configs, git history, build/test scripts, and runtime surfaces only (fanning out parallel read-only subagents across subsystems when the scope is large).
2. **Build a deterministic inventory first (never spot-check):** Mechanically enumerate every relevant surface in scope (apps, routes, actions, tools, adapters, packages, checks/scripts) with real counts so nothing gets forgotten or evaluated from vibes.
3. **Hunt aggressively for step-function wins:** Do not settle for timid 5–10% tweaks. Explicitly look for:
   - **10x–100x performance opportunities** (algorithmic, I/O, caching, concurrency, cold-start, build/test-layer bottlenecks)
   - **2x–10x structural code reduction** (sedimentary layers where later surfaces like CLI, API, MCP, or native were bolted onto an older core; custom wrappers replaceable by official library defaults; duplicated domain logic)
   - **Missing deterministic contracts** (surfaces drifting out of sync instead of deriving mechanically from one core source of truth)
   - **Dead weight** (obsolete eras, pre-1.0 backwards-compatibility shims, docs that only restate code)
   - **Verification & test-pyramid waste** (empirically slow build/test steps, pure logic trapped in slow E2E/browser/container/VM suites, cold container restarts, duplicate or brittle hardcoded-timeout tests, and test-only production shortcuts)
4. **Question overcomplicated or agent-invented features:** Flag any feature or abstraction that looks disproportionately complex or appears to have been over-engineered by past agent cycles and is holding the architecture back—explain what untangles if it is simplified or dropped.

## Output Format (Concise, Evidence-Backed, Scannable)
- **Scope & Deterministic Inventory:** Exact counts of surfaces/layers audited and where coverage is inconsistent or drifting.
- **Where the Architecture Fights Itself:** Contradictory past decisions, sedimentary layers, and missing single sources of truth—with concrete file/module evidence.
- **Aggressive Wins Table (Ranked by Leverage):** Specific 10x–100x performance and 2x–10x simplification opportunities, what whole category of bugs each eliminates, and rough impact.
- **Questionable / Overcomplicated Features to Discuss:** Features worth challenging with the user (plus simpler alternatives).
- **Recommended Intervention Level:** Clear verdict for each area:
  - **Fix in place** (boundary is healthy; targeted fix gets the win)
  - **Rearchitect this layer** (keep the rest of the repo; replace this crooked layer with one unified core + thin adapters that engulf the capabilities)
  - **Clean-room rebuild in a new repo** (core assumptions across multiple layers are rotten)
