# Custom Kext Patches (ASUS ExpertBook B1 `B1403CVA`)

All binaries included under `EFI/OC/Kexts/` were compiled directly from upstream sources with `xcrun clang++` + `MacKernelSDK` + `xcrun ld -kext` (macOS Command Line Tools, no full Xcode required).

## 1. `WhateverXe.kext` (`0.9.0`)

- **Upstream baseline:** `b00t0x/WhateverXe` tag `0.9.0`
- **Problem:** The `B1403CVA` VBT (BDB v253, Block 2 stride 39) defines an unused secondary `LFP2` entry (`handle=0x0080`, `type=0x1806`, DDI B) alongside the real internal eDP (`handle=0x0008`, `type=0x1806`, DDI A) and HDMI (`handle=0x0040`, `type=0x60d2`, DDI B). This causes `WhateverXeFirmwarePorts` `Status::Conflict` and `N97NativeRoutingUnavailable`.
- **Patch (`WhateverXe/kern_vbt.hpp`, right after `if(d==PortCount){++r.unmapped;continue;}`):**
  ```cpp
  if(displayAdapter(family)==DisplayAdapter::ADLP && d==1 && (type&0x1004)==0x1004 && u16(c)==0x0080 && (r.present&1) && r.port[0].internal() && r.port[0].dp())continue;
  ```
- **Result:** `WhateverXeFirmwarePorts` = Valid, `WhateverXeFirmwarePanel` = `valid=1, type=2, ddi=0`, HDMI DDI B + TC1/TC2 preserved, **1536 MB Metal 2** on `MNE001BS1-4` (`1920x1080 @ 60 Hz`).
- **Binary SHA-256 (`Contents/MacOS/WhateverXe`):** `b956c119418a887f05f3f8d12dbbc219a87d1e5f3eba50082feb6480fbb8e1a7`

## 2. `VoodooI2C.kext` (`2.9.1`)

- **Source:** `Yuuenn/VoodooI2C` branch `codex/gu603zm-controller-polling` (commit `0d3ad7541c63d20e5df567f2a2643fedbae61e88`)
- **Problem:** `I2C1@15,1` (`8086:51E9`) uses **APIC GSI `52`**, which fails `nub->registerInterrupt(0, ...)` during `VoodooI2CControllerDriver::start()` (see `VoodooI2C/VoodooI2C#593`). `-vi2c-force-polling` only polls the HID *device*, not the DesignWare *controller*.
- **Activation:** Per-controller property in `EFI/OC/config.plist`:
  - `DeviceProperties -> Add -> PciRoot(0x0)/Pci(0x15,0x1) -> controller-polling = <01>` (Data)
  - Keeps `I2C0@15,0` (IRQ `27`) on the normal interrupt path; keep `-vi2c-force-polling` in `boot-args`.
- **Binary SHA-256 (`Contents/MacOS/VoodooI2C`):** `45e3520fa6c1b9e20708684b8e55c1b607333de92923fffc218cc886aee78980`

## 3. `VoodooI2CHID.kext` (`1`)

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
