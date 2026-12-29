---
name: diagnose-thread
description: >-
  Inspect a running or recent thread strictly read-only to report real progress,
  realistic ETA, hidden wall-clock bottlenecks (slow scripts, tool calls,
  repeated verification, straggler subagents, host contention), shortcuts, and
  latest visual outputs. ONLY invoke when the user uses /diagnose-thread or
  explicitly asks for progress, completion %, ETA, bottlenecks, or why a thread
  is slow — never auto-invoke during normal implementation tasks.
---

# Diagnose Thread

Inspect an active or recent thread strictly read-only to report honest progress, realistic ETA, hidden wall-clock bottlenecks, and any silent shortcuts—without disturbing the running work.

## Rules
1. **Strictly read-only:** Never edit files, run builds/tests, kill processes, or send messages to the running thread. Inspect only thread history/activity timestamps, subagent durations, git status/log/diff, project scripts, host load (`ps`/CPU/RAM/swap), and already-generated artifacts.
2. **Measure real progress and ETA, not labels:** Ignore inflated chapter or wave numbers. Estimate realistic % complete and time remaining from actual completed vs. remaining scope and the thread's observed pace so far.
3. **Diagnose wall-clock time (Core Work vs. Overhead):** Because the main thread has no sense of elapsed time, measure real timestamps across runs, tool calls, project scripts, and subagents. Separate actual core work (business logic / feature progress) from hidden overhead (repeated full verification, uncached reruns, cold containers/builds, straggler subagents waiting on barriers, polling/retries, host resource contention). Name exact culprits with observed durations and counts.
4. **Spot silent risks or shortcuts:** Flag if the thread is looping, stuck, drifting off scope, or cutting corners (e.g., hardcoding around the real engine, skipping real verification, or relying on static screenshots).
5. **Surface visuals when relevant:** If the user asks for visuals (or UI/rendered outputs exist on disk/in thread), embed or link the latest real screenshots instead of only describing them.

## Output Format (Keep Scannable — Under 30 Seconds to Read)
- **Liveness:** Active (last meaningful step X min ago) vs. Stalled / looping.
- **Real Progress:** Short **Done**, **In Progress**, and **Remaining** lists + realistic **% complete**.
- **ETA:** Realistic time remaining based on observed pace (plus whether it fits the user's time budget if one was mentioned).
- **Time Breakdown & Top Bottlenecks:** Core work vs. overhead, then the exact scripts, tool calls, or subagent waits burning time (with numbers and why the main thread missed them).
- **Risks / Shortcuts Spotted:** Real issues observed (omit if clean).
- **Visuals:** Latest rendered screenshots/links (only when relevant).
- **Bottom-Line Call & Highest-Leverage Fix:** One-line verdict (*let it run* / *steer now* / *wind it down*) + 1–3 concrete changes that cut wasted time without touching core scope.
