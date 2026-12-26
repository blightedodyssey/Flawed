# ROADMAP — Pixel 7 Pro Custom ROM

**Status:** `PARKED`

---

## Phase 0 — Hardware Acquisition
- [ ] Buy Pixel 7 Pro **`GP4BC`** (avoid unverified/Verizon `GE2AE`; skip `GFE4J`)
- [ ] Confirm clean IMEI
- [ ] Connect to Wi-Fi and verify **OEM unlocking** toggle is clickable

## Phase 1 — Design Lock
- [ ] Choose final ROM name (optionally rename repo folder)
- [ ] Complete `docs/SPEC.md`
- [ ] Complete `docs/MASTER_VISUAL_BLUEPRINT.md`
- [ ] Complete `docs/CONTRACTS.md`

## Phase 2 — Build Environment & Baseline Boot
- [ ] Provision Linux build host (32–64 GB RAM, 400–500 GB fast SSD)
- [ ] Sync base manifest + kernel tree + vendor blobs (`cheetah`)
- [ ] Produce first clean unmodified build and flash to device
- [ ] Verify cellular, Wi-Fi, Bluetooth, camera, audio, sensors, fingerprint

## Phase 3 — Custom Kernel & Userspace
- [ ] Apply visual system (overlays, launcher, SystemUI, typography, boot animation)
- [ ] Apply app keep/replace/remove list
- [ ] Apply privacy/security defaults and custom system features
- [ ] Apply any kernel customizations (`defconfig`, modules, patches)

## Phase 4 — Hardening & Packaging
- [ ] Generate private signing / AVB keys (if relocking bootloader)
- [ ] Validate SELinux enforcing mode with no critical denials
- [ ] Set up reproducible build / fastboot package (or OTA server)
