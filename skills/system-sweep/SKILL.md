---
name: system-sweep
description: >-
  Audit and safely clean up Linux host disk space, RAM/tmpfs pressure,
  user-installed apps, and leftover Git worktrees, branches, or finished T3
  threads using a read-only snapshot and a tiered risk menu before deleting
  anything. ONLY invoke when the user uses /system-sweep or explicitly asks to
  audit or clean up disk space, RAM, installed apps, or leftover worktrees,
  branches, and threads — never auto-invoke during normal coding tasks.
---

# System Sweep

Diagnose host disk, memory, installed-app, or repo/worktree clutter read-only first, present a clear risk-tiered menu, and clean up only what the user approves—without disturbing active work.

## Rules
1. **Strictly read-only first (never delete unapproved items):** Always inspect and present a concise tiered cleanup menu before removing files, branches, worktrees, apps, or processes.
2. **Measure real physical impact and check known culprits:**
   - **Disk & RAM/ZRAM:** Report real physical free space (accounting for Btrfs/snapshots if present), `/tmp` tmpfs RAM usage, swap/ZRAM pressure, and major rebuildable caches (e.g., `~/.cache/blood/`, `~/.t3/worktrees/`, `~/.t3/scratch/`, Rust `target/`, stale `node_modules`, Docker/Podman dangling images, and large `/tmp` dumps).
   - **User-installed apps only:** When auditing installed applications, list **only user-installed desktop and CLI programs**—never dump base OS or core system packages.
   - **Git & T3 workspace hygiene:** Identify stray local/remote branches outside `main`, `dev`, or explicit archive/checkpoint branches, orphaned worktrees (distinguishing merged vs. unmerged work), and finished clean T3 threads ready to archive.
3. **Protect active work and live processes:**
   - Never delete worktrees, caches, or temp files belonging to currently running threads, active demos, or preserved checkpoints.
   - Never kill processes by broad name (`pkill`, `killall`, `fuser -k`)—only stop exact verified PIDs when explicitly approved.
4. **Present a 3-tier risk menu for quick selection:**
   - **Tier 1 (Zero-risk safe sweep):** Stale temp files, dangling container layers, obviously orphaned rebuildable caches.
   - **Tier 2 (Rebuildable / merged):** Active build caches, merged worktrees/branches, unused user apps.
   - **Tier 3 (Confirm carefully):** Unmerged branches/worktrees, personal files, large project directories, or data folders.
   - Show exact size (GiB/MiB) and a plain 1-line description per item so the user can approve by tier or inline-quote specific lines.
5. **Execute cleanly and verify:** Remove only approved items and report exact before-and-after physical disk and RAM/tmpfs freed.
