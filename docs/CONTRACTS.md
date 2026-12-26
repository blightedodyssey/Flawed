# CONTRACTS — Pixel 7 Pro Custom ROM

**Status:** `TBD / PARKED`

Lock down technical interfaces and invariants here before creating build manifests or writing patches.

---

## 1. Hardware & Partition Contract
- **Device codename:** `cheetah` (Pixel 7 Pro, Tensor G2 / `gs201`)
- **Preferred SKU (Canada):** `GP4BC`
- **Hard requirement:** Unlockable bootloader (**OEM unlocking** toggle active after Wi-Fi check-in)
- **Kernel/boot partitions:** `boot`, `init_boot`, `vendor_boot`, `vendor_dlkm` (exact pinning TBD)

## 2. Source & Proprietary Blob Contract
- **Base manifest / revision:** TBD
- **Vendor blob extraction method:** TBD *(e.g., `adevtool` / LineageOS extract scripts)*
- **Kernel build toolchain:** TBD *(Kleaf / Bazel / Clang version)*

## 3. Signing & Verified Boot (AVB) Contract
- **Signing keys:** TBD *(test-keys for bringup vs. private release keys for AVB relock)*
- **Bootloader relock policy:** TBD

## 4. Userspace / App / Service Contracts
- **Privileged apps & SELinux policy additions:** TBD
- **SystemUI / Framework overlay boundaries:** TBD
- **OTA endpoint / payload format (if used):** TBD
