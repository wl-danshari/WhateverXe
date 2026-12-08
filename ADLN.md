# WhateverXe on Alder Lake-N / Twin Lake — `adln` branch

This fork tracks [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe) and carries a small patch stack aimed at debugging and stabilising WhateverXe on **Alder Lake-N / Twin Lake** (N100, N150, N200, N305 …), with a focus on **idle power for laptop/tablet use**. Everything here is tested on one machine; reports from other ADL-N / Twin Lake hardware are welcome.

- Upstream base: **0.8.7** (`9092eb4`)
- Branch: `adln` — `main` mirrors upstream unchanged
- Patches are kept small and opt-in so they can be offered upstream one by one.

## Test machine
| | |
|---|---|
| Board | CWWK P6 (mini PC) |
| CPU / iGPU | Intel N150 (Twin Lake), Xe-LP 24 EU, device 0x46D4 |
| Memory | 32 GB DDR5 SO-DIMM (runs at 4800) |
| Storage | Kioxia BG4 NVMe |
| Wi-Fi / BT | Broadcom BCM94360 (`brcmfx-aspm=02000000`) |
| Display | HDMI → ViewSonic VA2432, 1920×1080 @ 100 Hz |
| macOS | Tahoe 26, OpenCore |
| Reference OS | Linux Mint 22.3 (kernel 7.0), dual boot |

Boot-args used: `-allow3d -disablegfxfirmware -wex-s3-hpd-arm wexgtpg=0x1e` (plus debug args).

## Patches
| # | Patch | Default | Status |
|---|---|---|---|
| 1 | Arm fixed-port hotplug detection after S3 power loss (`-wex-s3-hpd-arm`) | off | **Fixes dark HDMI after S3 wake.** In daily use. |
| 2 | Admit packed YUV 4:2:2 primary planes to WM/DDB | — | Lets WM/DDB accept packed YUV 4:2:2 primaries (video direct scanout) instead of rejecting them. In daily use. |
| 4 | Add `GT0_PERF_LIMIT_REASONS` to `N97GTPowerSample` | — | Read-only diagnostic. Shows the GT capped at 750 MHz by a pcode limit (bit 8). |
| 5 | Opt-in GT power gating (`wexgtpg=<mask>`) | off | Programs PG_ENABLE 0xA210 / media PG hysteresis 0xA0C4 like Linux (0x1E / 0x19). Applies cleanly; effect on the 750 MHz cap under test. |
| 6 | Live pipe-A watermark readout (`N97FBWMLive`) | — | Read-only diagnostic for DDB/WM state across display wakes. |

(Patch 3, an opt-in CDCLK ceiling, was dropped: lowering CDCLK saved no measurable power.)

## Idle power results (package power, RAPL)
| State | macOS before | macOS now | Linux |
|---|---|---|---|
| Display on, idle | ~1.0 W | **0.46–0.51 W** | ~0.45 W |
| Display off | ~0.8 W | **~0.30 W** (uncore 0.20 W) | 0.14–0.2 W (DC5) |

Main contributors found:
- **TCSS (Type-C subsystem) never idled under macOS** (~0.5 W). Fixed outside WhateverXe by a small kext that cycles the TCSS xHCI through TC-cold once after boot and after every wake.
- **Fresh-boot display power wells (~0.7 W)**: GOP leaves PWR_WELL_CTL2 = 0xFC0F (PW1, PW2, PW_A, PW_B, PW_C); the adopted boot path keeps them until the first display power-down (then 0x0C03). Work in progress: release boot-only wells through the native refcounted path.
- Ruled out: MSR/XCPM settings, CDCLK, FBC, SAGV (disabled in BIOS), watermarks, NVMe L1.2, GT RC6 (100 % parked at idle).

## Known issues on ADL-N
- **Black desktop (cursor only) after display wake, rare.** Primary plane switches to a Y-tiled surface (likely direct scanout of a full-screen app, e.g. Screen Sharing); the WM latch proof reports Conflict, and the sticky fault blocks all further updates until reboot. Captures and analysis available; fix under investigation.
- GT frequency capped at 750 MHz (RP0 1000 MHz) — pcode limit reason bit 8.
- No DMC / GuC / HuC firmware loading (Linux uses DMC for DC5 with the display off).

## Build
```
git clone -b adln https://github.com/wl-danshari/WhateverXe.git
cd WhateverXe
git clone https://github.com/acidanthera/MacKernelSDK.git
# Lilu 1.7.2+ DEBUG kext into ./Lilu.kext
python3 tools/build.py --release
```
