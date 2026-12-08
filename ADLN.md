# WhateverXe on Alder Lake-N / Twin Lake — `adln` branch

This fork tracks [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe) and tests whether WhateverXe is ready to be a **daily driver on Alder Lake-N / Twin Lake** (N100, N150, N200, N305 …). It records what works, what does not, and carries a small patch stack for the problems found. Everything here is tested on one machine; reports from other ADL-N / Twin Lake hardware are welcome.

- Upstream base: **0.8.7** (`9092eb4`)
- Branch: `adln` — `main` mirrors upstream unchanged
- Patches are kept small and opt-in so they can be offered upstream one by one.
- Tuning of the whole N150 build (BIOS, ACPI, kexts, idle power) is out of scope here and will be published in a separate repository.

## Test machine
| | |
|---|---|
| Board | CWWK P6 (mini PC) |
| CPU / iGPU | Intel N150 (Twin Lake), Xe-LP 24 EU, device 0x46D4 |
| Memory | 32 GB DDR5 SO-DIMM (runs at 4800) |
| Storage | Kioxia BG4 NVMe |
| Wi-Fi / BT | Broadcom BCM94360 |
| Display | HDMI → ViewSonic VA2432, 1920×1080 @ 100 Hz |
| macOS | Tahoe 26, OpenCore |
| Reference OS | Linux Mint 22.3 (kernel 7.0), dual boot |

Boot-args used: `-allow3d -disablegfxfirmware -wex-s3-hpd-arm` (plus debug args).

## Daily-driver status
| Area | Status | Notes |
|---|---|---|
| HDMI output | Works | 1920×1080 @ 100 Hz. |
| Display sleep / wake | Works, with a rare failure | See the black-desktop issue below. |
| System sleep (S3) / wake | Works with patch 1 | Without it, HDMI stays dark after wake. |
| Video playback | Works | Patch 2 lets direct scanout of packed YUV 4:2:2 video planes through. |
| Metal | Works | GT capped at 750 MHz under load (see below). |
| Idle power | On par with Linux | Display-on idle 0.46–0.51 W package vs ~0.45 W on Linux. |
| HDMI audio | Not available | The iGPU HDMI codec (8086:281c) is present, but WhateverXe and macOS provide no path for it on this platform. |

### Known issues
- **Black desktop (cursor only) after display wake, rare.** The primary plane switches to a Y-tiled surface (likely direct scanout of a full-screen app, e.g. Screen Sharing); the WM latch proof reports Conflict, and the sticky fault blocks all further updates until reboot. Patch 3 exists to capture this; fix under investigation.
- **GT frequency capped at 750 MHz under load** (requests 1000 MHz): GT0_PERF_LIMIT_REASONS bit 8 (PL4), a firmware limit, not WhateverXe. ~135 G FMA/s in a Metal compute loop = 24 EU × 8 lanes × 750 MHz.
- No DMC / GuC / HuC firmware loading (Linux uses DMC for DC5 with the display off).

### Not a WhateverXe issue, but looks like one
- **Higher power after a fresh boot until the first display sleep** (~0.7 W on this machine): caused by the **Audio DSP** being enabled in BIOS with no macOS driver for it. Disable the Audio DSP (HD Audio itself can stay enabled). The boot display power wells were tested and ruled out.

## Patches
| # | Patch | Default | Status |
|---|---|---|---|
| 1 | Arm fixed-port hotplug detection after S3 power loss (`-wex-s3-hpd-arm`) | off | **Fixes dark HDMI after S3 wake.** In daily use. |
| 2 | Admit packed YUV 4:2:2 primary planes to WM/DDB | — | Lets WM/DDB accept packed YUV 4:2:2 primaries (video direct scanout) instead of rejecting them. In daily use. |
| 3 | Live pipe-A watermark readout (`N97FBWMLive`) | — | Read-only diagnostic for DDB/WM state across display wakes. Kept while the black-desktop issue is open. |

Dropped after testing:
- CDCLK ceiling (`wexcdclk`): lowering CDCLK saved no measurable power.
- `GT0_PERF_LIMIT_REASONS` in `N97GTPowerSample`: read-only; its job (finding the reason for the 750 MHz GT cap) is done.
- GT power gating (`wexgtpg=<mask>`, PG_ENABLE 0xA210 / 0xA0C4 like Linux): no effect on the 750 MHz cap (same frequency and Metal throughput with and without).
- Early release of the boot display power wells (`-wex-boot-pw-release`): worked, but saved no power.

## Build
```
git clone -b adln https://github.com/wl-danshari/WhateverXe.git
cd WhateverXe
git clone https://github.com/acidanthera/MacKernelSDK.git
# Lilu 1.7.2+ DEBUG kext into ./Lilu.kext
python3 tools/build.py --release
```
