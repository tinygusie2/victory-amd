# VIctory-Hydra on an AMD Radeon card

How [ToLIManl/VIctory-Hydra](https://github.com/ToLIManl/VIctory-Hydra) (commit `ecbd78b`, "Stage 14")
was made to run on an AMD card where it first did not start, and what it measures there.
**No game files, saves, binaries or third-party SDK files are in this repository.**

Tested on one machine: Windows 11, **AMD Ryzen 5 7500F** (6 cores, SMT off: 6 threads),
**AMD Radeon RX 9060 XT 16 GB** (RDNA 4, driver 32.0.32029), 32 GB DDR5-6000, 2560x1440 monitor.

## Three things it needed here

| Problem on this PC | Fix |
|---|---|
| No D3D12 device: `0x887E0003`, the D3D12 SDK version configuration of the host exe is invalid. Hydra asks for Agility SDK 1.620 (`D3D12\D3D12Core.dll`), which its repository does not carry. | [`0001-in-box-d3d12.patch`](0001-in-box-d3d12.patch): drop the `D3D12SDKVersion` / `D3D12SDKPath` exports, so Windows' own D3D12 runtime is used. Nothing else needed it here. |
| With Hydra's default `--console series-s` the title stops at start (`0x80000003` in the title's allocator, right after the xmem hooks). | `--console series-x`. |
| AMD's shader compiler crashes on some pipelines (`amdxc64.dll+0x861b9f`, read of address 8). | [`amd-deny-pipelines.txt`](amd-deny-pipelines.txt), passed as `VICTORY_DENY_PIPELINES`: the list from this repository's r13 work plus `f16876929fa64f9f`. |

DLSS and FSR frame generation are off (no SDK files), ray tracing is off (`VICTORY_BVH_BUILDER=0`),
output 2560x1440. [`start-hydra-amd.ps1`](start-hydra-amd.ps1) sets all of it:

```powershell
git -C <your VIctory-Hydra clone> checkout ecbd78b
git -C <your VIctory-Hydra clone> apply <this folder>\0001-in-box-d3d12.patch
cargo build --profile diag -p victory --features diagnostics
.\start-hydra-amd.ps1 -Victory <clone>\target\diag\victory.exe -GameDir <folder with game_scarlett_master.exe>
```

## Measured here

Unattended runs on a copy of a save, standing in the open world after loading, about 12 minutes
each (diag build, frame line of the log; median over the run):

| Build | Median frame | ~fps | Slowest 10 % | Draws / frame | Crash |
|---|---|---|---|---|---|
| r13 (this repository's main build) | 265 ms | 3.8 | | ~7,700 | no |
| fxceless/victory-fork 52dfd12 ("r15") + its play.rs settings | 79 ms | 12.6 | | ~7,750 | no |
| nyalone/gta6-victory-pc 0291494 | 92 ms | 10.8 | | ~7,100 | no |
| MahanYTT/VIctory-NVIDIA-Next 3559c8a, series-x | 69 ms | 14.5 | 81 ms | ~8,550 | no |
| **VIctory-Hydra ecbd78b + the three fixes** | **61 ms** | **16.4** | **63 ms** | ~8,300 | **no** |
| VIctory-Hydra ecbd78b "Max-FPS" settings (LOD 0.25, VRS, low shadows...) | 65 ms | 15.4 | 68 ms | ~9,750 | no |

The CPU is the limit on this PC: the card is busy 2-10 ms of each frame. Settings that lower GPU
work (resolution, LOD, shadows, VRS) did not help here.

Not working here:
- **Hydra "Stage 15" (`89b2f3b`)**: twice the whole PC reset (Kernel-Power 41, no bugcheck) during
  the measured runs, last log line "host memory pressure"; 93 ms in the few minutes before. Not used.
- **FSR 3 frame generation** in VIctory-NVIDIA-Next on this card: the build keeps it off without
  DLSS upscaling ("FSR 3 needs DLSS upscaling on").
