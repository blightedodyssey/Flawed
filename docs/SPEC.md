# SPEC — Pixel 7 Pro Custom ROM

**Status:** `TBD / PARKED`  
**Target Device:** Google Pixel 7 Pro (`cheetah`, Tensor G2 `gs201`, SKU `GP4BC`)

---

## 1. Identity & Purpose
- **Working name:** 
- **Primary goal:** *(daily driver / stripped-down minimal / privacy & hardening / visual overhaul / power-user / bespoke AI or vault integration)*
- **Non-goals:** 

## 2. Base & Google Strategy
- **Base:** *(Pure AOSP + `adevtool` / LineageOS / GrapheneOS)*
- **Android version target:** 
- **Google stack:** *(Fully de-Googled / microG / Sandboxed Google Play)*
- **Bootloader relock (custom AVB keys):** *(Yes / No / Later)*

## 3. Core Apps (Keep / Replace / Remove)
| Category | Choice | Notes |
|---|---|---|
| Phone / Dialer | | |
| SMS / Messaging | | |
| Camera | | *(Pixel Camera vs. open-source camera)* |
| Browser | | |
| Files | | |
| Clock / Calendar / Contacts | | |
| Settings | | |
| App Store | | *(F-Droid / Obtainium / Aurora / other)* |
| Launcher | | |

**Remove completely:**
- *(e.g., bloat, telemetry, Google Discover, Assistant, unused AOSP stubs, printing, SIM toolkit)*

## 4. Behavior & Custom Features
- **Navigation:** *(Gestures / 3-button / custom)*
- **Privacy & security defaults:** *(MAC randomization, USB-off-when-locked, firewall, sensor/permission kill switches, etc.)*
- **Custom system features:** *(automation, toggles, tiling/windowing, local AI/Hermes hooks, etc.)*
- **Battery / thermal / performance profile:** 

## 5. Build & Maintenance
- **Build host:** *(Dedicated Linux / Cloud VM / WSL2 — 32–64 GB RAM, 400–500 GB SSD)*
- **Update delivery:** *(Manual `fastboot` USB / Self-hosted OTA server)*
- **Kernel scope:** *(Stock GKI + vendor kernel / custom patches / KernelSU / WireGuard / sysfs tweaks)*
