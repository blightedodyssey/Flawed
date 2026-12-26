# Handoff — Pixel 7 Pro Custom ROM

**Status:** Parked  
**Target:** Google Pixel 7 Pro (`cheetah`, `GP4BC`)

## Current Objective
Project is parked as a clean spec/doc scaffold before hardware acquisition and design lock. No code or AOSP checkout has been created yet.

## Completed Changes
- Captured Pixel 7 Pro buying guidance (Canada: prefer `GP4BC`, avoid unverified/Verizon `GE2AE`, skip `GFE4J`, verify clickable **OEM unlocking** toggle).
- Created parked project scaffold with blank templates: `README.md`, `docs/SPEC.md`, `docs/MASTER_VISUAL_BLUEPRINT.md`, `docs/CONTRACTS.md`, `docs/ROADMAP.md`.
- Staged parked-project note in Obsidian `00_Inbox/pixel7pro-custom-rom-parked.md`.

## Open Decisions (All TBD)
- ROM working name & primary goal
- Base (pure AOSP + `adevtool` / LineageOS / GrapheneOS)
- Google stack (de-Googled / microG / sandboxed Play)
- Visual direction, palette, typography, launcher, SystemUI, boot animation
- Core apps keep/replace/remove list
- Kernel tweaks, custom features, AVB relock strategy, build host, OTA plan

## Exact Next Action
1. Acquire a **`GP4BC`** Pixel 7 Pro and verify **OEM unlocking** is clickable after Wi-Fi check-in.
2. Fill out `docs/SPEC.md`, `docs/MASTER_VISUAL_BLUEPRINT.md`, and `docs/CONTRACTS.md` (or run `/grill-me`).
3. Rename repo folder if a final ROM name is chosen, then set up the Linux build host (32–64 GB RAM, 400–500 GB SSD).
