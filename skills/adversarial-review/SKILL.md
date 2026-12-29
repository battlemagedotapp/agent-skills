---
name: adversarial-review
description: >-
  Run proportional, independent, multi-perspective adversarial review of plans,
  diagnoses, or implementations against the user's real goal and upstream
  references—never taking docs, tests, or author summaries at face value.
  Invoke automatically for ambitious implementations, re-architectures, major
  refactors, or deep diagnoses, or whenever the user calls /adversarial-review
  or asks for an adversarial review or value-parity check — skip completely for
  trivial edits (e.g., styling tweaks or small localized fixes).
---

# Adversarial Review

Challenge ambitious plans, diagnoses, or implementations through fresh, independent perspectives whose only job is exposing real flaws, blind spots, and fake parity before work is declared done.

## 1. Scale Review Depth to Ambition and Budget (Never Rigid)
- **Trivial changes** (small localized fixes, copy/color tweaks): Skip adversarial review completely.
- **Moderate changes:** Run **1** fresh, independent read-only reviewer.
- **Ambitious / high-stakes work** (new subsystems, major refactors, re-architectures, deep diagnoses): Fan out **multiple independent reviewers** covering distinct perspectives—preferring cross-family model diversity when available (e.g., one reviewer from each available frontier family), or multiple parallel reviewers on the user's preferred high-throughput model when conserving quota. Always respect any model or budget constraints the user specifies.

## 2. Cover Multiple Independent Perspectives
Do not rely on a single generic "looks good" pass. Across reviewers (or distinct passes), actively challenge the work from separate angles:
- **User value & reference parity:** When upstream references exist (e.g., `_refs/`), inspect reference source code directly and judge real user/developer value parity—reject shallow stubs, hardcoded bypasses, and test-only shortcuts.
- **Architecture & root complexity:** Challenge over-abstraction, layers fighting each other, fragile assumptions, lock-in, and silent feature loss.
- **Edge cases & failure modes:** Inspect real runtime paths for concurrency, security, error handling, missing negative controls, and performance cliffs.
- **Real runtime / interactive reality:** Never sign off code-only on UI, 3D, rendering, CLI ergonomics, or live assistant work—verify real interactive behavior or explicitly mark it **UNVERIFIED**.

## 3. Stay Independent and Unbiased
- **Strictly read-only:** Reviewers must not edit code during review unless the user explicitly asks to fix findings afterward.
- **Unanchored briefing:** Give reviewers the user's raw goal, live code/plan (or diff/patch), and relevant reference paths—never frame the brief around the author's defense or treat READMEs, comments, or passing tests as proof. Put any prior-issues checklist in a secondary note (*"verify briefly, then hunt independently"*).

## Output Format (Concise and Direct)
- **Verdict:** `Pass` / `Hold` / `Needs Rethink` + honest assessment against the user's goal and references.
- **Strongest Objection:** The single highest-risk flaw that could make this fail in real use.
- **Critical Findings (Must Fix):** Concrete `file:line` or plan flaws, why they matter, and the cleanest root fix.
- **Secondary Notes:** Non-blocking improvements kept separate from blockers.
