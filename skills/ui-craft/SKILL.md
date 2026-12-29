---
name: ui-craft
description: >-
  Design-system-first UI implementation standard covering design tokens
  (spacing, padding, typography, surface color hierarchy, borders, elevation),
  shared primitives, first-class forms and overlays, chrome stability, async
  states, and English/Japanese resilience. Invoke automatically when building
  or redesigning frontend, desktop, or component-library UI, or when the user
  calls /ui-craft — never invoke on backend, CLI, ML, docs, or non-UI chat.
---

# UI Craft

Build coherent, production-grade user interfaces from a real design system so every screen, form, and overlay feels designed by one person—never patched together screen by screen.

## 1. Design Tokens First (Zero Ad-Hoc Styling)
- Establish or follow one canonical token layer before building screens:
  - **Surface color hierarchy:** Distinct, intentional tiers (app canvas, sidebar/rail, content panel, card, elevated overlay/popover, input field) with crisp, readable contrast between surfaces, borders, text, and interactive buttons.
  - **Spacing, padding, and sizing scale:** Consistent control heights, container padding, and section rhythm—never invent arbitrary one-off margins or paddings per page.
  - **Typography and borders:** Clear visual hierarchy (page title, section label, body, muted metadata) and restrained hairline borders instead of heavy box-in-box nesting.
  - **Elevation and z-index layers:** Explicit stacking tiers for sticky headers, drawers/sheets, dialogs, popovers, dropdowns, and tooltips so overlays never collide or clip behind sibling panes.
  - **Motion tokens:** Restrained, smooth transitions for state changes—never abrupt flickering or sluggish animations.

## 2. Shared Primitives, Never Per-Screen Reinvention
- Reuse and extend centralized primitives (buttons, inputs, selects/dropdowns, switches, badges, tables, headers, sheets, modals, popovers, empty/loading/error states).
- Never build ad-hoc inline buttons, custom dropdowns, or one-off form controls inside individual pages—fix or improve the shared primitive so every screen benefits together.
- Keep analogous surfaces consistent (e.g., identical controls, avatars, cards, and action patterns across views that serve similar roles).

## 3. First-Class Forms, Overlays, and Secondary Views
- Treat edit forms, creation flows, settings pages, dialogs, drawers, popovers, and tooltips as primary surfaces—never leave them rough or unstyled while polishing index views.
- **Forms:** Group fields logically with consistent label/input/helper/error spacing, clear required/invalid feedback, clean keyboard focus order, and obvious primary vs. secondary actions.
- **Overlays & Popovers:** Anchor cleanly within viewport bounds (flip/shift before clipping), support scrollable bodies for tall content, trap or return focus properly, and dismiss cleanly on `Escape` and outside clicks.

## 4. Chrome Stability and Micro-Interaction Hygiene
- **Zero layout jump:** Toggling sidebars, tabs, loading spinners, or inline controls must never shift neighboring icons, headers, or scroll positions.
- **Consistent chrome:** Keep headers clean and single-line across hierarchy levels; do not repeat the same title three times (sidebar, top bar, and page body).
- **Predictable interactive states:** Every interactive element must cleanly handle **Idle, Hover, Focus, Active, Pending/Async, Success, and Error** states with clear visual feedback (avoid chaotic multi-color hover clashes).
- **Interaction hygiene:** Apply `user-select: none` on checkboxes, toggles, and interactive controls so clicking never accidentally selects text; prevent double scrollbars and horizontal overflow; avoid adding unsolicited keyboard shortcuts for non-technical end-user apps.

## 5. Content Clarity, EN/JA Resilience, and Repo Neutrality
- **Self-evident UI (no "Wikipedia UI"):** Communicate structure and next actions visually instead of writing helper paragraphs to explain confusing layouts. Never expose raw internal IDs, debug chrome, or placeholder stubs on user-facing screens.
- **English and Japanese layout safety:** Design containers, headers, tables, buttons, and forms to survive long English titles and long unspaced Japanese strings without clipping, broken wrapping, or pushing action buttons off-screen.
- **Async stability:** Reserve space or use clean skeletons/inline states so background async updates never violently push controls around under the user's cursor.
- **Keep the repo neutral:** Never tangle hardcoded demo/test seed data into application source code—keep app code data-agnostic and load fixtures externally when previewing.
