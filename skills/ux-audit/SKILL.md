---
name: ux-audit
description: >-
  Verify and stress-test a running web, desktop, or component-library UI using
  worst-case realistic data (English and Japanese only), live human interaction,
  async chaos, zoomed-in pixel inspection, and desktop/mobile viewports without
  polluting the codebase with hardcoded seeding. Invoke automatically before
  declaring UI work ready, or when the user uses /ux-audit or asks to audit or
  stress-test a UI — never invoke on backend, CLI, ML, docs, or non-UI chat.
---

# UX Audit

Stress-test and verify a live UI the way real-world usage breaks it—never certify readiness from happy-path fixtures, code reads, unit tests, or static thumbnails.

## Mode
- **Autonomous verification (after implementing UI changes):** Run this audit before claiming the UI is ready; fix root-cause defects at the shared token, primitive, or layout layer and re-verify before reporting back.
- **Explicit audit requested by the user:** Stay read-only on application code and report the full findings first unless the user asked to fix issues immediately.

## Rules
1. **Keep the repository strictly neutral (zero tangled seeding):**
   - Never hardcode demo/stress seed data or test-only UI flags inside application source code.
   - Inject worst-case data externally as if importing real production data (via the real import flow, API, or a temporary external database/fixture) and clean up temporary test records afterward.
2. **Stress-test worst-case data (English and Japanese ONLY):**
   - Test **empty (0 items)**, **single-item**, and **dense/high-volume** states (long lists, many rows/tabs/tags/models).
   - Test worst-case text in **English and Japanese only** (never Arabic/RTL or unrelated scripts): long unspaced Japanese strings, long English titles, and mixed EN/JA labels—hunting specifically for broken wrapping, clipped text, overflow, and action buttons getting pushed off-screen or disappearing.
3. **Cover every surface (never just landing pages):**
   - Enumerate all routes, tabs, edit forms, dialogs/modals, drawers/sheets, popovers/dropdowns, tooltips, settings, and secondary views so nothing is skipped.
   - Grade forms, overlays, and empty/loading/error states against the exact same bar as primary pages.
4. **Interact like a human and test async chaos:**
   - Launch the exact build the user opens (live web or desktop app) and leave it running cleanly for the user.
   - Actively click, hover, right-click, type, drag, scroll (horizontal and vertical), toggle sidebars/panels, dismiss overlays (`Escape`/outside click), reload to confirm persistence, and interrupt animations mid-motion.
   - Exercise slow and concurrent asynchronous processes (background updates, saving, streaming, errors/retries) to catch layout shifts pushing controls under the cursor, missing loading/error feedback, stale state, or flicker.
   - Check subtle real-world failures: hover/focus flicker, checkbox/button text-selection leaks, clipped or jumping popovers/dropdowns, double scrollbars, non-scrolling modals/sheets, header shift on toggle, low-contrast ghost buttons, and console/network/JSON errors.
5. **Inspect full-res, zoomed-in, and in-motion across viewports:**
   - Inspect desktop (standard and narrow widths) and phone (portrait and landscape) with navigation/side panels both open and closed.
   - Inspect **zoomed-in crops** of icons, borders, spinners/loaders, badges, and alignment (never judge from tiny thumbnails), and capture short motion clips or frame sequences when verifying animations, scrolling, or interactive components.
6. **Audit token adherence and coherence:**
   - Flag any screen that drifted off the shared design tokens (spacing, padding, surface colors, contrast, elevation) or invented one-off controls instead of using shared primitives, plus any "Wikipedia UI" clutter, raw internal IDs, or hardcoded stubs.

## Output Format
- **Live Access & Artifacts:** Clickable URL / launch state (plus credentials if needed) and links to any visual gallery, zoomed crops, or motion captures.
- **Honest Split Score (0–10):** Separate **Happy-Path Static Look** vs. **Worst-Case Live Interactive Feel** (never inflate grades).
- **Coverage Summary:** Exact routes, forms, overlays, viewports, EN/JA worst-case states, and async scenarios tested vs. anything left unverified.
- **Prioritized Defects (Root-Cause Grouped):** Concrete defects ordered by severity, naming the shared token, primitive, or layout layer to fix.
