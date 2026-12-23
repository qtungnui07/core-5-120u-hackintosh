# ASUS ExpertBook B1 (B1403CVA) — Intel Core 5 120U Hackintosh

OpenCore EFI and custom patches for running **macOS Sequoia 15.8.5** (primary, `24H350`) and **macOS Tahoe 26.7.5** (tested) on the **ASUS ExpertBook B1 `B1403CVA`** with **full Intel Iris Xe (`8086:A7AC`) Metal 2 acceleration**, **hardware H.264 + 4K60 VP9 decode**, and a working **PixArt `ASUP1200` (`093A:200A`) I2C Precision Touchpad**.

> **Important:** `PlatformInfo -> Generic` (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) and `itlwm.kext`'s `WiFiConfig` have been **scrubbed** from this repo. Generate your own `MacBookPro16,2` SMBIOS with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) before signing into Apple services.

---

## Hardware Summary

| Component | Hardware | Status | Notes |
| --- | --- | --- | --- |
| Laptop | ASUS ExpertBook B1 `B1403CVA` | Working | BIOS: `Hyper-Threading = Enabled`; `VT-d`, `Secure Boot`, `Fast Boot = Disabled` |
| CPU | Intel Core 5 120U (Raptor Lake-U Refresh, 2P+8E, 12T) | Working | `CpuTopologyRebuild` + `ctrsmt=full` + `CPUFriend 1.3.0` (`epp=0x00`, `perf-bias=0x00`) |
| iGPU | Intel Iris Xe (`8086:A7AC`, rev `0x04`) | Working | **1536 MB VRAM, Metal 2** via patched `WhateverXe 0.9.0` + `WhateverXe-Graphics-0.4.6.pkg` |
| Hardware Video Decode | H.264 / HEVC / **VP9 (8-bit & 10-bit P010)** | Working | H.264 `1080p` (`4.5%` CPU, `0` drops); **VP9 `4K60` in Safari (`10.3%` CPU, `0` drops)** via `XeVP9` + Sequoia sandbox patch |
| Internal Display | `MNE001BS1-4` 1920x1080 @ 60 Hz (eDP, DDI A) | Working | Brightness control + `BrightnessKeys 1.0.4` |
| External Display | HDMI (DDI B), USB-C DP Alt Mode (TC1/TC2) | Detected | HDMI `ddc[1]=2` & TC1/TC2 recognized in VBT |
| NVMe (macOS) | KIOXIA `KBG40ZNS256G` 256 GB (M.2 2230) | Working | `NVMeFix 1.1.3` |
| NVMe (Windows 11) | `FORESEE XP2000F256G` 256 GB | Untouched | Separate dual-boot drive |
| Audio | Realtek `ALC256` (`0x10EC0256`, `layout-id = 48`) | Working | `AppleALC 1.9.9` on Sequoia 15; `SimpleHDA 1.0.3` (`MinKernel=25.0.0`) on Tahoe 26 |
| Wi-Fi | Intel AX211 CNVi (`8086:51F1`) | Working | `itlwm 2.3.0` + `HeliPort 1.5.0` |
| Bluetooth | Intel AX211 USB (`8087:0033`) | Working | `IntelBluetoothFirmware 2.5.4` + `IntelBTPatcher 2.5.4` + `BlueToolFixup 2.7.3` + `-btlfxallowanyaddr` |
| Ethernet | `IntelMausiEthernet` | Working | Included in `EFI/OC/Kexts` |
| Keyboard | Built-in PS/2 | Working | `VoodooPS2Controller` + `VoodooPS2Keyboard` |
| Touchpad | PixArt `ASUP1200` (`093A:200A`) on `I2C1` (`8086:51E9`, GSI `52`) | Working | Patched `VoodooI2C` + patched `VoodooI2CHID` (see [patches/README.md](patches/README.md)) |
| Battery | ACPI Smart Battery | Working | `SMCBatteryManager 1.3.9` |
| Sleep/Wake | Hibernation disabled | Partial | Untested long-term; `pmset` configured with `hibernatemode 0 standby 0 autopoweroff 0 powernap 0` |

---

## macOS Sequoia 15.8.5 vs Tahoe 26.7.5

**Recommended daily driver: macOS Sequoia `15.8.5` (`24H350`).**
- Much lighter `WindowServer` memory/GPU usage (no heavy *Liquid Glass* compositor overhead on Iris Xe).
- Native `AppleHDA` stack works directly with `AppleALC 1.9.9` (`layout-id = 48`).
- Avoids the macOS Tahoe `DefaultAerial.heic` HEVC 4:4:4 login-window green vertical stripe bug (`b00t0x/WhateverXe#374`).

On **macOS Tahoe `26.7.5`**, `SimpleHDA.kext 1.0.3` (`MinKernel = 25.0.0`, `DisableLinkeditJettison = true`) automatically handles audio restoration, while `AppleALC` works natively on Sequoia 15.

---

## Key Custom Fixes (Why Stock Kexts Fail on `B1403CVA`)

See [patches/README.md](patches/README.md) for exact diffs, patch files, and SHA-256 hashes:

1. **Iris Xe `8086:A7AC` (`WhateverXe 0.9.0`, [patches/whateverxe-b1403cva.patch](patches/whateverxe-b1403cva.patch))**
   - **VBT `LFP2` skip (`kern_vbt.hpp`):** The laptop's VBT lists an unused secondary `LFP2` entry (`handle=0x0080` on DDI B) alongside the real internal eDP (`handle=0x0008` on DDI A) and HDMI (`handle=0x0040` on DDI B), triggering `Status::Conflict` and `N97NativeRoutingUnavailable`.
   - **Missing `"CS"` allowlist (`#276`) & `WebKitMetal` (`kern_xe_data_policy.hpp`, `kern_xe_data_access.cpp`):** Lets `platformBinary && valid` `com.apple.WebKit.WebContent` (and `.GPU`) execute-map the 5 `AppleIntelTGLGraphicsMTLDriver.bundle` binaries including `CS`. Drops Safari `1080p` H.264 playback from `98–141%` CPU (`59` drops) down to **`4.5%` CPU (`0` drops)**.
   - **One-shot media power gating (`#292`, `-wex-pg`):** Programs `GEN9_MEDIA_PG_IDLE_HYSTERESIS` (`0xA0C4`) / `GEN9_PG_ENABLE` (`0xA210`) once per boot on `0xA7AC`, clearing `GT_PERF_LIMIT_REASONS` bit 8 (`0x1000000`).
   - **`XeVP9` kext side (`#295`, `-wex-g15-vp9`):** Publishes `IOGVAXDecode = "2"` and adds `V9` to the `WebKitGPU` VA driver allowlist. Only add `-wex-g15-vp9` **after** installing `XeVP9`!
2. **Hardware VP9 on Sequoia (`XeVP9`, [patches/xevp9-sequoia-sandbox.patch](patches/xevp9-sequoia-sandbox.patch))**
   - On Sequoia `15.8.5`, `com.apple.WebKit.GPUProcess.sb` (`ENABLE_SANDBOX_MESSAGE_FILTER`) denies `mach_vm_read_overwrite` (`kr=53`), causing `g15logcall` to miss `renderer->0x68` and fail Safari VP9 playback with `GVA error: ailed to create context` (`-12907`).
   - Probing `mach_vm_read_overwrite` once and falling back to guarded `memcpy` unlocks **YouTube 4K60 `vp09 (HW decoder)` in Safari** (`10.3%` CPU, `0` dropped / `0` late across 1,080 consecutive frames) and passes **73/73 `libvpx` MD5 frames** (8-bit + 10-bit P010).
3. **`I2C1` Controller IRQ Failure (`VoodooI2C 2.9.1`)** — `I2C1@15,1` (`8086:51E9`) uses **APIC GSI `52`**, which fails `nub->registerInterrupt(0, ...)` (matching [VoodooI2C#593](https://github.com/VoodooI2C/VoodooI2C/issues/593)). Built from `Yuuenn/VoodooI2C` (`codex/gu603zm-controller-polling`) and enabled per-controller via `DeviceProperties -> PciRoot(0x0)/Pci(0x15,0x1) -> controller-polling = <01>`, keeping `I2C0` on normal IRQ.
4. **`ASUP1200` Precision Touchpad Silent / `Transducer Count = 0` (`VoodooI2CHID`)** — Built from upstream commit `63332412` (includes PR **#82** `Surface`/`Button Switch` and PR **#86** `Latency Mode`) plus a small retry + `getLogicalMax()` fallback when `contact_count_maximum` returns `0` at boot.

---

## BIOS Settings

- **Hyper-Threading:** `Enabled` (gives 12 logical threads with `CpuTopologyRebuild` + `ctrsmt=full`)
- **VT-d:** `Disabled`
- **Secure Boot:** `Disabled`
- **Fast Boot:** `Disabled`

---

## Boot Arguments

Default in `EFI/OC/config.plist` (safe without `XeVP9` installed):

```text
debug=0x100 keepsyms=1 -allow3d -disablegfxfirmware -igfxdvmt -vi2c-force-polling ctrsmt=full slide=0 -btlfxallowanyaddr -wex-pg
```

Append **`-wex-g15-vp9`** only **after** installing `XeVP9` patched with [patches/xevp9-sequoia-sandbox.patch](patches/xevp9-sequoia-sandbox.patch). *(Do not enable `-wex-g15-vp9` without `XeVP9`, or Safari will negotiate VP9 without a decoder context.)*

---

## Post-Install Steps

1. Generate your own `MacBookPro16,2` SMBIOS (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) in `EFI/OC/config.plist`.
2. Install **[WhateverXe-Graphics-0.4.6.pkg](https://github.com/b00t0x/WhateverXe-Graphics/releases)** on macOS and reboot to enable `1536 MB Metal 2`.
3. Install **[HeliPort 1.5.0](https://github.com/OpenIntelWireless/HeliPort/releases)** to manage Intel Wi-Fi (`itlwm.kext`) and enable *Launch At Login*.
4. *(Optional — 4K60 VP9 HW decode)* Clone [rodgod-rr/XeVP9](https://github.com/rodgod-rr/XeVP9), apply [patches/xevp9-sequoia-sandbox.patch](patches/xevp9-sequoia-sandbox.patch), build `V9`, sign with your `AMFIAnchor` identity, install to `/Library/GPUBundles/AppleIntelTGLGraphicsVADriver.bundle`, then add `-wex-g15-vp9` to `boot-args`.
5. *(Recommended)* Disable hibernation and wake noise:
   ```sh
   sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0 tcpkeepalive 0 proximitywake 0 lowpowermode 0 ttyskeepawake 1
   ```
6. *(Optional)* In **System Settings -> Trackpad**, disable **Force Click and haptic feedback** and enable **Tap to click**.
7. *(Optional)* **Boot Chime on macOS**: UEFI `AudioDxe.efi` stays silent on this `ALC256` layout due to EAPD/amp init; play `OCEFIAudio_VoiceOver_Boot.mp3` via a lightweight `LaunchDaemon` running `afplay` once `coreaudiod` is ready.

---

## Measured Performance (Sequoia `15.8.5`, `B1403CVA`)

- **Safari YouTube `1440x1080` `avc1 (HW decoder)`:** `4.5%` CPU, `511 MB` RAM, `0` dropped, `0` late (before `CS` + `WebKitMetal`: `98–141%` CPU, `1.72 GB`, `59` dropped)
- **Safari YouTube `3840x2160 @ 60` `vp09 (HW decoder)`:** `10.3%` `WebKit.GPU` CPU (`366 MB` RSS), `3.5%` `WebContent`, `0` dropped / `0` evicted / `0` `>16ms late` across 1,080 consecutive frames (`on glass: 16.666 ms`)
- **`libvpx` VP9 MD5 vectors:** `73/73` frames exact match (`quantizer-00`, `size-196x196`, `lf_deltas`, `bilinear`, `segkey`, `1080p tile_1x4`, `10-bit P010`)
- **Metal 1080p 25-tap blur:** `2.68 ms` avg (`373.1 FPS`), `p95 = 2.92 ms`
- **VBlank `CVDisplayLink`:** `60.00 Hz`, `0` frames > 20 ms
- **Metal fence probe (`#130`, N=250):** `p50 = 0.47 ms`, worst `2.07 ms`, `0` stalls > 20 ms

---

## Credits

- [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) & Acidanthera (`Lilu`, `VirtualSMC`, `AppleALC`, `NVMeFix`, `CPUFriend`, `BlueToolFixup`, `BrightnessKeys`, `RestrictEvents`)
- [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe) & [WhateverXe-Graphics](https://github.com/b00t0x/WhateverXe-Graphics)
- [rodgod-rr/XeVP9](https://github.com/rodgod-rr/XeVP9)
- [CpuTopologyRebuild](https://github.com/b00t0x/CpuTopologyRebuild) & [AMFIAnchor](https://github.com/b00t0x/AMFIAnchor)
- [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA)
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C), [VoodooI2CHID](https://github.com/VoodooI2C/VoodooI2CHID), and [Yuuenn/VoodooI2C](https://github.com/Yuuenn/VoodooI2C/tree/codex/gu603zm-controller-polling)
- [OpenIntelWireless](https://github.com/OpenIntelWireless) (`itlwm`, `HeliPort`, `IntelBluetoothFirmware`, `IntelBTPatcher`)
- [USBToolBox](https://github.com/USBToolBox/tool) & [ChefKissInc/ForgedInvariant](https://github.com/ChefKissInc/ForgedInvariant)
