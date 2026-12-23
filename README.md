<div align="center">

```text
  __                              
 / _| ___   __ _  ___  ___        
| |_ / _ \ / _` |/ _ \/ __|       
|  _| (_) | (_| | (_) \__ \       
|_|  \___/ \__, |\___/|___/       
           |___/                  
   moto g34 5G  ·  moto g45 5G
```

# Motorola `fogos` — Hardened Device Tree

**Forked from [`JNWSG/android_device_motorola_fogos`](https://github.com/JNWSG/android_device_motorola_fogos) (branch `17`)** — audited, bug-fixed, and tuned for smoother 120 Hz performance, reliable hardware bring-up, and clean LineageOS-aligned configuration.

[![Device](https://img.shields.io/badge/Device-fogos-00b4d8?style=flat-square&logo=android&logoColor=white)](https://github.com/SirHussayn/android_device_motorola_fogos)
[![Platform](https://img.shields.io/badge/SoC-SM6375%20%2F%20holi-e63946?style=flat-square&logo=qualcomm&logoColor=white)](#hardware-specs)
[![Branch](https://img.shields.io/badge/Branch-17-2a9d8f?style=flat-square&logo=git&logoColor=white)](#paired-repositories)
[![Upstream](https://img.shields.io/badge/Fork%20of-JNWSG%2Ffogos-6c757d?style=flat-square&logo=github&logoColor=white)](https://github.com/JNWSG/android_device_motorola_fogos)
[![Vendor Base](https://img.shields.io/badge/Vendor-V1UGS35H.75--14--9--3--1--4-f4a261?style=flat-square)](#hardware-specs)

</div>

---

> **About This Fork**  
> This repository is an improved fork of [`JNWSG/android_device_motorola_fogos`](https://github.com/JNWSG/android_device_motorola_fogos) (`17`). It keeps full compatibility with the paired `JNWSG` common/vendor trees, `FogosLab` kernel/hardware repos, and `hardware/dolby`, while fixing concrete bugs discovered during a line-by-line audit against `JNWSG/android_device_motorola_sm6375-common` (`17`) and upstream [`LineageOS/android_device_motorola_fogos`](https://github.com/LineageOS/android_device_motorola_fogos) (`lineage-24.0`).

---

## Hardware Specs

| Component | Specification |
| :--- | :--- |
| **Codename** | `fogos` |
| **Models** | Motorola Moto G34 5G (`XT2363-1`, `XT2363-2`, `XT2363-3`, `XT2363-5`) · Moto G45 5G (`XT2363-8`) |
| **Chipset** | Qualcomm Snapdragon 695 5G (G34) / Snapdragon 6s Gen 3 (G45 `XT2363-8`) — `sm6375` (`holi`) |
| **CPU** | Octa-core (6× Little up to `1.80 GHz` G34 / `2.02 GHz` G45 + 2× Big up to `2.21 GHz` G34 / `2.30 GHz` G45) |
| **GPU** | Adreno 619 (`840 MHz` max G34 / `900 MHz` max `XT2363-8`) |
| **Display** | `720 × 1600` (HD+, `280 dpi`), 120 Hz IPS LCD (90 Hz adaptive zone), centered punch-hole |
| **Battery** | `5000 mAh` |
| **Biometrics** | Side-mounted power-button fingerprint sensor (Goodix / FPC dual-vendor) |
| **NFC** | Samsung SEC NFC (`android.hardware.nfc@1.2-service.samsung`) on `XT2363-1`, `XT2363-2`, `XT2363-3` |
| **SIM / eSIM** | Dual physical slots (`slot 1` embedded eUICC) |
| **Shipping API** | Android 14 (API `34`) · Virtual A/B · Dynamic partitions (`super`: `5,905,580,032` B) |
| **Vendor Base** | `fogos_g V1UGS35H.75-14-9-3-1-4` · Security Patch `2026-09-01` · AVB Rollback Index `34` |

---

## What Was Fixed & Tuned in This Fork

| Area | Before (Upstream `9084bd4`) | After (This Fork) | Impact |
| :--- | :--- | :--- | :--- |
| **Virtual A/B (`device.mk`)** | `TARGET_IS_VAB := true` & `PRODUCT_SHIPPING_API_LEVEL := 34` set *after* inheriting `common.mk` | Moved *before* inheriting `common.mk` + added `720×1600` bootanim dims | `virtual_ab_ota.mk` is actually inherited; clean native-res boot animation |
| **Camera Shim (`device.mk`, `extract-files.py`)** | Packaged `libgui_shim_vendor` while fixup required `libgui_buffer_shim_vendor.so`; listed missing 32-bit `libmot_chi_desktop_helper.so` | Packages `libgui_buffer_shim_vendor`; dropped nonexistent 32-bit fixup entry | Prevents missing-shim camera crash on MotoCamera4 |
| **PowerHAL `FP_BOOST` (`configs/power/`)** | Copy-paste bug from `Flipendo` **capped `MaxFreq`** (`1651200`/`1516800`) during unlock | Boosts **`MinFreq`** (`1651200`/`1804800`) for `250 ms` | Fixes fingerprint unlock throttling |
| **Moto G34 Power Profile (`configs/power/`)** | Non-`XT2363-8` SKUs fell back to common tree's broken `powerhint.json` | Dedicated `powerhint-fogos.json` (`840 MHz` GPU cap) selected on `on init`; `XT2363-8` keeps `powerhint-blairpro.json` | Better thermal stability and lower drain across `LAUNCH` (`2s`), `EXPENSIVE_RENDERING`, `GAME`, and `INTERACTION` (`UclampTAMin=50`) |
| **Fingerprint Script (`init.oem.fingerprint2.sh`)** | Hardcoded `/vendor/lib/modules/` path; unquoted `[ ... ]` tests and `==` | Honors `ro.vendor.mot.gki.path` (with empty/`.` fallback); quoted POSIX-safe checks | Prevents broken module lookup & empty-prop abort during Goodix→FPC fallback |
| **NFC SKU Config (`NfcOverlay`)** | Listed `XT2343-1` (Moto G84 / `bangkk`) | Fixed to `XT2363-1` (Moto G34 5G) | Restores Secure NFC on `XT2363-1` |
| **NFC Node & Init Hygiene** | `/dev/sec-nfc` `0770` + dead `on boot`; `0666` on display/debugfs nodes + stray `;` | `/dev/sec-nfc` `0660`; `0660` on `system:system`-owned display/debugfs nodes; cleaned syntax & indentation | Proper least-privilege permissions and cleaner init parsing |
| **Display & SurfaceFlinger (`vendor.prop`)** | `set_idle_timer_ms=200`, `set_touch_timer_ms=1000`, no `uclamp.min` | `set_idle_timer_ms=500`, `set_touch_timer_ms=500`, `ro.surface_flinger.uclamp.min=512`, `debug.sf.high_speed_scroll_factor=0` | Eliminates aggressive 120↔60 Hz thrashing and boosts SF scheduling responsiveness |
| **Audio, Touch & eSIM Props** | Missing LineageOS `fogos` voice/stereo/FPS/eSIM props | Added `fluence.voicecomm=true`, `voicecall.speaker.stereo=true`, `vendor.false_touch_quality=38`, `ro.vendor.radio.imei.sv=20`, `ro.telephony.esim_slot_id=1` | Cleaner VoIP/call audio, stereo speakerphone, fewer accidental side-FPS wakes, consistent eSIM slot config |
| **Brightness & Cutout Overlays** | Conflicting `config_autoBrightnessLcdBacklightValues` + `<array>` tags; crude rectangular cutout | Removed conflicting array, typed `<integer-array>`, added float brightness defaults & `90 Hz` zone, circular punch-hole path + rect approx + `fillMainBuiltInDisplayCutout=true` | Accurate auto-brightness curve and crisp punch-hole alignment |
| **Status Bar, Side-FPS & Battery Profile** | `105px` status bar, `700px` FPS center, missing `.display0` on `XT2363-8` `power_profile.xml` | `86px` portrait / `28dp` landscape, `665px` side-FPS/power button, `lock_icon_padding=32px`, `screen.on.display0` / `screen.full.display0` | Pixel-accurate UI alignment and proper battery stats attribution |
| **Partition Comment & `vendorsetup.sh`** | Comment claimed `SUPER / 2 - 4MB`; `vendorsetup.sh` pointed to upstream repo | Corrected comment (`BOARD_SUPER_PARTITION_SIZE - 4194304`); points to `SirHussayn/android_device_motorola_fogos` | Accurate documentation and self-consistent fork sync |

---

## Commit Log (On Top of Upstream `9084bd4`)

- `ec2d073` — `fogos: Fix VAB inheritance order, camera shim, and repo metadata`
- `be8425d` — `fogos: Fix FP_BOOST throttling, fingerprint GKI path, and init hygiene`
- `dcbd940` — `fogos: Align SurfaceFlinger, audio, fingerprint, and eSIM props with LineageOS`
- `de17b2a` — `fogos: Fix NFC SKU typo, brightness arrays, cutout, and power profile`

---

## Paired Repositories

This tree is synced and built alongside the following repositories (configured in [`vendorsetup.sh`](vendorsetup.sh)):

| Path | Repository | Branch |
| :--- | :--- | :--- |
| `device/motorola/fogos` | [`SirHussayn/android_device_motorola_fogos`](https://github.com/SirHussayn/android_device_motorola_fogos) | `17` |
| `device/motorola/sm6375-common` | [`JNWSG/android_device_motorola_sm6375-common`](https://github.com/JNWSG/android_device_motorola_sm6375-common) | `17` |
| `vendor/motorola/fogos` | [`JNWSG/android_vendor_motorola_fogos`](https://github.com/JNWSG/android_vendor_motorola_fogos) | `17` |
| `vendor/motorola/sm6375-common` | [`JNWSG/android_vendor_motorola_sm6375-common`](https://github.com/JNWSG/android_vendor_motorola_sm6375-common) | `17` |
| `kernel/motorola/sm6375` | [`FogosLab/android_kernel_motorola_sm6375`](https://github.com/FogosLab/android_kernel_motorola_sm6375) | `sedona` |
| `hardware/motorola` | [`FogosLab/android_hardware_motorola`](https://github.com/FogosLab/android_hardware_motorola) | `sedona` |
| `hardware/dolby` | [`JNWSG/hardware_dolby`](https://github.com/JNWSG/hardware_dolby) | `16.0` |

---

## Quick Start & Build

From the root of your Android / LineageOS source tree:

```bash
# Clone this fork into place
git clone -b 17 https://github.com/SirHussayn/android_device_motorola_fogos.git device/motorola/fogos

# Pull paired device, vendor, kernel, hardware, and Dolby trees (if missing)
bash device/motorola/fogos/vendorsetup.sh

# Initialize build environment and compile
source build/envsetup.sh
breakfast fogos
mka bacon
```

---

## SKU Overview

| SKU | Marketing Name | Notes |
| :--- | :--- | :--- |
| `XT2363-1`, `XT2363-2`, `XT2363-3` | moto g34 5G | NFC enabled (`config_skuSupportsSecureNfc` + `config_disableApkUnlessMatchedSku_skus_list`) |
| `XT2363-5` | moto g34 5G | Regulatory overlay included |
| `XT2363-8` | moto g45 5G | Higher CPU/GPU bins (`powerhint-blairpro.json` + `FrameworksXT2363-8` + `SettingsProviderXT2363-8`) |

---

## Notes & Known Items Outside This Repo

- **Upstream `sm6375-common`:** `JNWSG/android_device_motorola_sm6375-common` (`17`) still contains older SurfaceFlinger phase-offset settings relative to `LineageOS/android_device_motorola_sm6375-common` (`lineage-24.0`), as well as the original unpatched `powerhint.json` (bypassed here on `fogos` via `powerhint-fogos.json`).
- **DT2W Compatibility:** Keeps `/sys/devices/virtual/touchscreen/primary/double_tap_enabled` to match `jnwsg-common`'s SELinux `file_contexts` and `libperfmgr` setup.
- **`RemovePackages/Android.mk`:** Left untouched to preserve upstream debloat choices (`Aperture`, `Camera2`, GApps stubs, `SafetyHubPrebuilt`, `GoogleOneTimeInitializer`). Note that stripping `GoogleOneTimeInitializer` can affect GApps post-setup/updates on some ROM bases.
- **Validation Status:** All XML overlays, JSON powerhints, `.prop` files, `extract-files.py`, `setup-makefiles.py`, and shell scripts passed static validation. Full ROM compilation and on-device testing (camera shim `libgui_buffer_shim_vendor`, DT2W, fingerprint, NFC, 120 Hz timers) should be verified after building.

---

## Credits

- [**JNWSG**](https://github.com/JNWSG) — Upstream [`android_device_motorola_fogos`](https://github.com/JNWSG/android_device_motorola_fogos), `sm6375-common`, vendor trees, and `hardware_dolby`.
- [**FogosLab**](https://github.com/FogosLab) — `android_kernel_motorola_sm6375` and `android_hardware_motorola`.
- [**The LineageOS Project**](https://github.com/LineageOS) — Reference [`android_device_motorola_fogos`](https://github.com/LineageOS/android_device_motorola_fogos) & `sm6375-common` (`lineage-24.0`).
- [**Motorola-SM6375-Devs**](https://github.com/Motorola-SM6375-Devs) — Community SM6375 bring-up and maintenance.
- [**SirHussayn**](https://github.com/SirHussayn) — Fork maintainer.
