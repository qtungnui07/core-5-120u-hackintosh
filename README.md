# ASUS ExpertBook B1 (B1403CVA) — Intel Core 5 120U Hackintosh

OpenCore EFI and custom patches for running **macOS Sequoia 15.8.5** (primary) and **macOS Tahoe 26.7.5** (tested) on the **ASUS ExpertBook B1 `B1403CVA`** with **full Intel Iris Xe (`8086:A7AC`) Metal 2 acceleration** and a working **PixArt `ASUP1200` (`093A:200A`) I2C Precision Touchpad**.

> **Important:** `PlatformInfo -> Generic` (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) and `itlwm.kext`'s `WiFiConfig` have been **scrubbed** from this repo. Generate your own `MacBookPro16,2` SMBIOS with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) before signing into Apple services.

---

## Hardware Summary

| Component | Hardware | Status | Notes |
| --- | --- | --- | --- |
| Laptop | ASUS ExpertBook B1 `B1403CVA` | Working | BIOS: `Hyper-Threading = Enabled`; `VT-d`, `Secure Boot`, `Fast Boot = Disabled` |
| CPU | Intel Core 5 120U (Raptor Lake-U Refresh, 2P+8E, 12T) | Working | `CpuTopologyRebuild` + `ctrsmt=full` + `CPUFriend 1.3.0` (`epp=0x00`, `perf-bias=0x00`) |
| iGPU | Intel Iris Xe (`8086:A7AC`, rev `0x04`) | Working | **1536 MB VRAM, Metal 2** via patched `WhateverXe 0.9.0` + `WhateverXe-Graphics-0.4.6.pkg` |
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

See [patches/README.md](patches/README.md) for exact diffs and SHA-256 hashes:

1. **Iris Xe `8086:A7AC` (`WhateverXe 0.9.0`)** — The laptop's VBT lists an unused secondary `LFP2` entry (`handle=0x0080` on DDI B) alongside the real internal eDP (`handle=0x0008` on DDI A) and HDMI (`handle=0x0040` on DDI B), triggering `Status::Conflict` and `N97NativeRoutingUnavailable`. A 1-line filter in `kern_vbt.hpp` skips `LFP2`, unlocking full **1536 MB VRAM + Metal 2**.
2. **`I2C1` Controller IRQ Failure (`VoodooI2C 2.9.1`)** — `I2C1@15,1` (`8086:51E9`) uses **APIC GSI `52`**, which fails `nub->registerInterrupt(0, ...)` (matching [VoodooI2C#593](https://github.com/VoodooI2C/VoodooI2C/issues/593)). Built from `Yuuenn/VoodooI2C` (`codex/gu603zm-controller-polling`) and enabled per-controller via `DeviceProperties -> PciRoot(0x0)/Pci(0x15,0x1) -> controller-polling = <01>`, keeping `I2C0` on normal IRQ.
3. **`ASUP1200` Precision Touchpad Silent / `Transducer Count = 0` (`VoodooI2CHID`)** — Built from upstream commit `63332412` (includes PR **#82** `Surface`/`Button Switch` and PR **#86** `Latency Mode`) plus a small retry + `getLogicalMax()` fallback when `contact_count_maximum` returns `0` at boot.

---

## BIOS Settings

- **Hyper-Threading:** `Enabled` (gives 12 logical threads with `CpuTopologyRebuild` + `ctrsmt=full`)
- **VT-d:** `Disabled`
- **Secure Boot:** `Disabled`
- **Fast Boot:** `Disabled`

---

## Boot Arguments

```text
debug=0x100 keepsyms=1 -allow3d -disablegfxfirmware -igfxdvmt -vi2c-force-polling ctrsmt=full slide=0 -btlfxallowanyaddr
```

*(Add `-v` while debugging or during initial installation.)*

---

## Post-Install Steps

1. Generate your own `MacBookPro16,2` SMBIOS (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) in `EFI/OC/config.plist`.
2. Install **[WhateverXe-Graphics-0.4.6.pkg](https://github.com/b00t0x/WhateverXe-Graphics/releases)** on macOS and reboot to enable `1536 MB Metal 2`.
3. Install **[HeliPort 1.5.0](https://github.com/OpenIntelWireless/HeliPort/releases)** to manage Intel Wi-Fi (`itlwm.kext`) and enable *Launch At Login*.
4. *(Recommended)* Disable hibernation and wake noise:
   ```sh
   sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0 tcpkeepalive 0 proximitywake 0 lowpowermode 0 ttyskeepawake 1
   ```
5. *(Optional)* In **System Settings -> Trackpad**, disable **Force Click and haptic feedback** and enable **Tap to click**.
6. *(Optional)* **Boot Chime on macOS**: UEFI `AudioDxe.efi` stays silent on this `ALC256` layout due to EAPD/amp init; play `OCEFIAudio_VoiceOver_Boot.mp3` via a lightweight `LaunchDaemon` running `afplay` once `coreaudiod` is ready.

---

## Credits

- [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) & Acidanthera (`Lilu`, `VirtualSMC`, `AppleALC`, `NVMeFix`, `CPUFriend`, `BlueToolFixup`, `BrightnessKeys`, `RestrictEvents`)
- [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe) & [WhateverXe-Graphics](https://github.com/b00t0x/WhateverXe-Graphics)
- [CpuTopologyRebuild](https://github.com/b00t0x/CpuTopologyRebuild) & [AMFIAnchor](https://github.com/b00t0x/AMFIAnchor)
- [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA)
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C), [VoodooI2CHID](https://github.com/VoodooI2C/VoodooI2CHID), and [Yuuenn/VoodooI2C](https://github.com/Yuuenn/VoodooI2C/tree/codex/gu603zm-controller-polling)
- [OpenIntelWireless](https://github.com/OpenIntelWireless) (`itlwm`, `HeliPort`, `IntelBluetoothFirmware`, `IntelBTPatcher`)
- [USBToolBox](https://github.com/USBToolBox/tool) & [ChefKissInc/ForgedInvariant](https://github.com/ChefKissInc/ForgedInvariant)
