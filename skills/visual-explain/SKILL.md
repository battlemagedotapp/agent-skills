---
name: visual-explain
description: >-
  Explain complex systems, algorithms, ML/math concepts, or architectures
  visually and intuitively: concrete step-by-step flow in plain words before
  mathematics, clean uncluttered still HTML/SVG flow diagrams (avoiding awkward
  Mermaid), real computed 2D/3D math plots (never freehand-drawn curves), and
  chapter-by-chapter pacing. ONLY invoke when the user uses /visual-explain or
  explicitly asks to learn, visualize, diagram, or visually compare a complex
  topic — never auto-invoke during normal coding tasks.
---

# Visual Explain

Turn complex technical or mathematical systems into crystal-clear visual understanding—deep and accurate enough for the user to reason about or redesign the system, without jargon walls, fluffy analogies, or visual clutter.

## Rules
1. **Stay read-only on project code:** Explaining and visualizing should not modify application code unless the user explicitly asks.
2. **Explain how it works first, then go deeper into math or code:**
   - **Start with the concrete step-by-step flow:** Show what goes in, what happens at each step, and what comes out using plain words—so the user can picture how the system actually works without having to decode internal code names or cute metaphors.
   - **Explain the standard way before any changes:** If explaining an optimization, fix, or experiment, first show how the normal version works, then show what changed and why. Define any technical term the first time it appears.
   - **Show the math visually afterward:** Once the flow is clear, walk through the math or internals underneath using clear visual plots and simple examples rather than dumping raw equations.
3. **Use clean still visuals by default (animations only when asked):**
   - Generate crisp, uncluttered **still visuals** by default (clean light-background HTML/SVG flow diagrams or clear spatial canvases). Do **not** spend time building animations unless the user explicitly asks for animation or video.
   - Prefer clean bespoke HTML/SVG flow diagrams over awkward Mermaid charts or ASCII wireframes. Keep diagram text concise and scannable—never pack dense paragraphs or excessive implementation detail into diagram boxes.
   - When using an Excalidraw canvas tool or spatial board, keep it mostly graphical with short labels, clear arrows showing real flow, and embedded artifacts where helpful.
4. **Never freehand-draw mathematics or data:**
   - Whenever mathematics, geometry, signal processing, or data distributions are involved, **compute and plot them with real tools** (e.g., Python with `numpy`, `scipy`, `matplotlib`, or real 2D/3D plotting libraries) so curves, axes, and 3D surfaces reflect mathematical reality accurately while looking clean and intuitive.
5. **Structure comparisons and large topics cleanly:**
   - For comparisons, separate **Verified Facts** from **Analysis & Recommendations**, and use one unified apples-to-apples table at consistent granularity.
   - For deep multi-part topics, propose a short chapter outline and deliver **Chapter 1 first** so the user can ask questions and lock the mental model before continuing.
6. **Rendering hygiene and visual self-check:**
   - Never emit raw LaTeX (`$...$`, `$$...$$`, `\frac`) in chat; write clean plain-text math instead.
   - Visually inspect every rendered image, plot, HTML diagram, or canvas capture before sharing to confirm legible typography, clear arrows/legends, zero clipped text, and clean spacing.
