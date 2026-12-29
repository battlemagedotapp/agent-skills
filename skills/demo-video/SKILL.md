---
name: demo-video
description: >-
  Record clean, human-paced product walkthroughs, collaborator tutorials, or
  gameplay demo videos—strictly isolated from production code, silent by
  default, non-blocking on urgent releases, and visually self-checked frame by
  frame before delivery. ONLY invoke when the user uses /demo-video or
  explicitly asks to record a demo or walkthrough video — never auto-invoke
  during normal coding tasks.
---

# Demo Video

Produce clean, realistic, ready-to-share demo videos without polluting the repository, blocking urgent releases, or handing over choppy/broken footage unchecked.

## Rules
1. **Never pollute production code or git history:** Keep recording scripts, temporary fixtures, and output videos strictly outside application source code. Never alter production CSS, UI behavior, or fake staged chats inside the app just to make a recording work.
2. **Never block primary deliverables:** If a build, release archive, or urgent fix is ready to ship, deliver that first and record the video in parallel or afterward—never hold up a release waiting on video rendering.
3. **Record clean, realistic human flows:**
   - Capture at crisp native HD resolution and smooth framerate without awkward zooming or cropped panels.
   - Keep videos **silent by default**—never add AI voiceover/dubbing unless the user explicitly asks.
   - Start from a natural entry point (e.g., Home screen) with clear context; pre-warm heavy scenes/assets before recording; use realistic human-paced interactions and verified cursor hit targets (never robotic raw-coordinate entry or pre-filled fake dialogs).
   - Keep transitions minimal and clean—avoid generic AI title slides or bloated overlay chrome.
4. **Mandatory self-watch QA before delivery (never deliver blind):**
   - Extract frame contact sheets and check actual unique framerate across the whole clip.
   - Visually inspect frames for unloaded textures/foliage, geometry clipping, off-target clicks, blurry/unreadable narrow panels, or awkward pauses. Fix defects before notifying the user.
5. **Version outputs and align language cleanly:**
   - Save exports in clean versioned output folders (compressed cleanly for sharing).
   - For bilingual demos, align and verify the **English** video first, then produce the **Japanese** edition with both UI chrome and visible domain data localized.
   - Upload only to storage explicitly approved by the user.
