# Pixel 7 Pro Custom ROM (Parked)

**Status:** `PARKED` (design & decisions intentionally left blank until ready to build)  
**Target device:** Google Pixel 7 Pro (`cheetah` / Tensor G2 `gs201`)  
**Preferred SKU (Canada):** `GP4BC` (avoid unknown/Verizon `GE2AE`; skip `GFE4J`)

## Hardware Checklist (Before Building)
- Model label shows **`GP4BC`** (or `GE2AE` only if OEM unlocking is verified clickable)
- Clean IMEI (not blacklisted or financed)
- Connected to Wi-Fi → Developer Options → **OEM unlocking** is **clickable / not greyed out**

## Project Scaffold
- [docs/SPEC.md](docs/SPEC.md) — Identity, base, Google stack, apps, behavior, build target (blank template)
- [docs/MASTER_VISUAL_BLUEPRINT.md](docs/MASTER_VISUAL_BLUEPRINT.md) — Aesthetic, palette, typography, launcher, SystemUI, boot animation (blank template)
- [docs/CONTRACTS.md](docs/CONTRACTS.md) — Base tree, kernel/AVB signing, app keep/replace/remove matrix, OTA contract (blank template)
- [docs/ROADMAP.md](docs/ROADMAP.md) — Phased plan from buying hardware to daily driver
- [HANDOFF.md](HANDOFF.md) — Current state and exact next action when unparking

## Unparking
Fill in `docs/SPEC.md`, `docs/MASTER_VISUAL_BLUEPRINT.md`, and `docs/CONTRACTS.md` (or run `/grill-me`), then rename this folder to the chosen ROM name and move the Obsidian note from `00_Inbox/` into `10_Projects/`.
