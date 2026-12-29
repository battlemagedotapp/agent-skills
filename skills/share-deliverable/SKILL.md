---
name: share-deliverable
description: >-
  Create clean external human-facing deliverables—bilingual Japanese/English
  PDFs, offline HTML guides, reports, and plain-text Slack/LINE/WhatsApp/email
  messages—free of AI fluff, Markdown clutter, internal dev leaks, or broken
  print layouts. ONLY invoke when the user uses /share-deliverable or explicitly
  asks to write an external message or build a shareable PDF/document/guide for
  others — never auto-invoke during normal coding tasks.
---

# Share Deliverable

Produce external messages and shareable documents that read like a clear, respectful human wrote them—cleanly formatted, visually verified, and free of AI clichés or internal engineering leaks.

## 1. External Messages (Slack, LINE, WhatsApp, Email)
- **Plain human text:** Do not use Markdown formatting (`**bold**`, backticks, `###` headers, `>` quotes), excessive em-dashes (`—`), or emojis unless the user explicitly asks for them.
- **Natural solo voice:** Write in first person (`I`), not corporate `we`, unless the user specifies otherwise. Match the requested register (casual for friends/colleagues, polite and direct for clients/researchers) with zero awkward AI phrasing (e.g., never write *"I put together a bilingual guide…"* or forced SaaS politeness).
- **Scrub internal leaks:** Remove internal engineering/ops jargon (repo names, script names, run numbers, internal test notes) and never leak the user's meta-instructions (e.g., *"for my non-technical friend"*) into the deliverable.

## 2. Bilingual Japanese–English Protocol
- **Align in English first:** The user does not read Japanese fluently. Draft, clarify, and finalize content in **English first** before generating Japanese editions (unless the user explicitly asks for Japanese right away).
- **Always include an English back-translation:** Whenever presenting a Japanese message or text draft, include an exact English translation of what the Japanese actually says so the user can verify every detail.
- **Bilingual packaging defaults (unless specified otherwise):**
  - **Consolidated bilingual PDFs:** Put **Japanese pages on top**, followed by matching **English pages below** in one cleanly named file.
  - **Offline bilingual HTML guides:** Produce a single self-contained file with a clean **JA/EN toggle defaulting to JA**.

## 3. Shareable PDFs and Documents
- **Clean print-native layout:** Make PDFs look like crisp, calm documents—clear hierarchy, tables, real diagrams/photos, and clean human-readable filenames—not stretched web pages cluttered with badges, pills, or *"Prepared for X"* banners.
- **Verify facts and provenance:** Keep numbers, links, and source attribution accurate; never mislabel reference or draft data as official client/partner data.
- **Mandatory visual page check before sharing:** Render every PDF page to an image and inspect it visually to confirm zero clipped content, zero awkward blank voids, legible Japanese glyphs (no missing-font boxes), and clean page breaks.
