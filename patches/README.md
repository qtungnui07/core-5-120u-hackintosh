# Custom Kext & Driver Patches (ASUS ExpertBook B1 `B1403CVA`)

All binaries included under `EFI/OC/Kexts/` were compiled directly from upstream sources with `xcrun clang++` + `MacKernelSDK` + `xcrun ld -kext` (macOS Command Line Tools, no full Xcode required).

## 1. `WhateverXe.kext` (`0.9.0`)

- **Upstream baseline:** `b00t0x/WhateverXe` tag `0.9.0` (commit `6a92835`)
- **Full diff:** [whateverxe-b1403cva.patch](whateverxe-b1403cva.patch) (`4 files changed, 98 insertions(+), 4 deletions(-)`)
- **Included changes:**
  1. **VBT `LFP2` skip (`WhateverXe/kern_vbt.hpp`):** The `B1403CVA` VBT (BDB v253, Block 2 stride 39) defines an unused secondary `LFP2` entry (`handle=0x0080`, `type=0x1806`, DDI B) alongside the real internal eDP (`handle=0x0008`, `type=0x1806`, DDI A) and HDMI (`handle=0x0040`, `type=0x60d2`, DDI B). Skipping `LFP2` resolves `Status::Conflict` / `N97NativeRoutingUnavailable` and unlocks **1536 MB Metal 2** on `MNE001BS1-4` (`1920x1080 @ 60 Hz`).
  2. **`#276` missing `"CS"` + `WebKitMetal` (`WhateverXe/kern_xe_data_policy.hpp`, `WhateverXe/kern_xe_data_access.cpp`):** Adds `"CS"` to the `AppleIntelTGLGraphicsMTLDriver.bundle` allowlist and adds `Client::WebKitMetal` permitting `platformBinary && valid` `com.apple.WebKit.WebContent` (in addition to `com.apple.WebKit.GPU`) to execute-map only those 5 Metal driver binaries (mirroring `com.apple.WebProcess.sb:199`). Drops Safari `1080p` H.264 from `98–141%` CPU (`59` dropped frames) to **`4.5%` CPU (`0` dropped)**.
  3. **`#292` one-shot media power gating (`WhateverXe/kern_xe.cpp`, gated on `0xA7AC8086` + `-wex-pg`):** Writes `GEN9_MEDIA_PG_IDLE_HYSTERESIS` (`0xA0C4`) and `GEN9_PG_ENABLE` (`0xA210`) once per boot inside a counted native GT forcewake lease, publishing `WEXMediaPowerGatingLive` (`q[5..8]=0x19e`, `q[9..10]=0x19`, `q[11]=0x45228ab` / `1233 MHz`, `q[13]=0x1000000` with limit bit 8 = `0`).
  4. **`#295` `XeVP9` kext support (`WhateverXe/kern_xe.cpp`, `WhateverXe/kern_xe_data_policy.hpp`, gated on `-wex-g15-vp9`):** Publishes `IOGVAXDecode = "2"` when `-wex-g15-vp9` is passed and adds `V9` to the `WebKitGPU` VA driver allowlist. Only enable `-wex-g15-vp9` after installing `XeVP9` with the Sequoia sandbox patch below.
- **Verification:** `python3 tools/test.py` exited `0` (`required_skips: []`).
- **Binary SHA-256 (`Contents/MacOS/WhateverXe`):** `446297f9ac073c716134d0fa80bdfb0b76acbff3d4f8673408b115a47556c9f7`
- *(Previous VBT-only build was `b956c119418a887f05f3f8d12dbbc219a87d1e5f3eba50082feb6480fbb8e1a7`.)*

## 2. `XeVP9` (`0.2.0`) — macOS Sequoia Sandbox Fix

- **Upstream baseline:** `rodgod-rr/XeVP9` commit `717b5d1` (`v0.2.0`)
- **Patch file:** [xevp9-sequoia-sandbox.patch](xevp9-sequoia-sandbox.patch) (`2 files changed, 25 insertions(+), 6 deletions(-)`)
- **Problem:** On macOS Sequoia `15.8.5`, `com.apple.WebKit.GPUProcess.sb` (`ENABLE_SANDBOX_MESSAGE_FILTER`) denies `mach_vm_read_overwrite` (`kr=53`; only `mach_vm_copy`, `mach_vm_map_external`, and `mach_vm_remap_external` are allowlisted). `leSeguro()` in `src/g15vp9.c` and `src/vp9quadro.c` therefore returns `0` inside `com.apple.WebKit.GPU`, leaving `renderer->0x68` at 35 groups without `{1/0x1000}` and failing every Safari VP9 session with `GVA error: ailed to create context` (`-12907`).
- **Fix:** Probes `mach_vm_read_overwrite` once in `init()` (`g15LeSeguro` shared by `g15vp9.c` and `vp9quadro.c`). When denied, falls back to guarded `memcpy` (`>= 0x10000`) and skips speculative `LOGGER(N)` hexdumps.
- **Note on signing:** With `AMFIAnchor`, sign all 4 binaries (`AppleIntelTGLGraphicsVADriver`, `P`, `TGLVA`, `V9`) with `--timestamp-url none`, preserving original Mach-O identifiers, and include leaf + intermediate + root CA PEMs so `Authority` resolves the full chain (`Signature size=4674`).
- **Result on Sequoia `15.8.5` (`0xA7AC`):**
  - `73/73` `libvpx` MD5 frames match (`vp90-2-00-quantizer-00`, `size-196x196`, `lf_deltas`, `bilinear`, `segkey`, `1080p tile_1x4`, `vp92-2-20-10bit-yuv420` P010).
  - Safari YouTube `3840x2160 @ 60` `vp09 (HW decoder)`: `10.3%` `WebKit.GPU` CPU (`366 MB` RSS), `3.5%` `WebContent`, `0` dropped / `0` evicted / `0` `>16ms late` across 1,080 consecutive frames.

## 3. `VoodooI2C.kext` (`2.9.1`)

- **Source:** `Yuuenn/VoodooI2C` branch `codex/gu603zm-controller-polling` (commit `0d3ad7541c63d20e5df567f2a2643fedbae61e88`)
- **Problem:** `I2C1@15,1` (`8086:51E9`) uses **APIC GSI `52`**, which fails `nub->registerInterrupt(0, ...)` during `VoodooI2CControllerDriver::start()` (see `VoodooI2C/VoodooI2C#593`). `-vi2c-force-polling` only polls the HID *device*, not the DesignWare *controller*.
- **Activation:** Per-controller property in `EFI/OC/config.plist`:
  - `DeviceProperties -> Add -> PciRoot(0x0)/Pci(0x15,0x1) -> controller-polling = <01>` (Data)
  - Keeps `I2C0@15,0` (IRQ `27`) on the normal interrupt path; keep `-vi2c-force-polling` in `boot-args`.
- **Binary SHA-256 (`Contents/MacOS/VoodooI2C`):** `45e3520fa6c1b9e20708684b8e55c1b607333de92923fffc218cc886aee78980`

## 4. `VoodooI2CHID.kext` (`1`)

- **Upstream baseline:** `VoodooI2C/VoodooI2CHID` commit `63332412` (includes PR `#82` and PR `#86`)
- **Problem A (`#82` & `#86`):** The PixArt `ASUP1200` (`093A:200A`) HID report descriptor exposes `Latency Mode` (Report ID `0x07`, Usage `0x60`) and `Surface`/`Button Switch` (Report ID `0x05`, Usages `0x57`/`0x58`). Older `VoodooI2CHID` 2.9.1 only sets `Input Mode` (Report ID `0x03`), leaving the touchpad silent.
- **Problem B (`Transducer Count = 0`):** Even with `#82`/`#86` active and 100+ Hz PTP reports streaming (`id=4`), `getElementValue(digitiser.contact_count_maximum)` can return `0` at boot on `ASUP1200` (which has 1 finger collection). `wrapper_count = 0 / 1 = 0` leaves `Transducer Count = 0`, silently dropping all reports.
- **Patch (`VoodooI2CHID/VoodooI2CMultitouchHIDEventDriver.cpp`):**
  ```cpp
  UInt8 contact_count_maximum = getElementValue(digitiser.contact_count_maximum);
  for (int retry = 0; retry < 5 && !contact_count_maximum; retry++) {
      IOSleep(20);
      contact_count_maximum = getElementValue(digitiser.contact_count_maximum);
  }
  if (!contact_count_maximum) {
      contact_count_maximum = digitiser.contact_count_maximum->getLogicalMax();
      IOLog("%s::%s contact_count_maximum returned 0, using LogicalMax=%d\n", getName(), name, contact_count_maximum);
  }
  ```
- **Result:** `Transducer Count = 5`, smooth multi-finger gestures, click, and tap-to-click.
