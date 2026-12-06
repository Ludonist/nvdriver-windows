# Waves 17-19 — Live CUDA / llama.cpp / strata + D3D12 Bring-Up, Offline Lock & Pascal/Pre-GSP Foundation

- **Date:** 2026-12-06
- **Driver:** `nvdriver_wddm.sys` (`DriverVer = 12/06/2026,0.5.8.0`, 100% pure `#![no_std]` Rust, zero C/C++ driver code)
- **Basis:** Waves 17-19 bring-up as committed in `fc46f4e` (v0.5.7.15) and `92cb0b4` (v0.5.7.26); this change set (branch `feature/wave17-19-offline-lock-and-pascal-foundation`) adds the offline lock for those waves plus the Pascal / GTX 1050 Ti pre-GSP foundation on top.
- **Target Hardware:** live bring-up target unchanged from Waves 14-16 (VFIO-attached RTX 5090 `GB202`, `PCI\VEN_10DE&DEV_2B85`); new offline/pre-GSP target: GeForce GTX 1050 Ti (Pascal `GP107`, `PCI\VEN_10DE&DEV_1C82`).
- **Safety Record:** this change set adds no new live-hardware runs; the live bring-up claims below are quoted from the `fc46f4e` / `92cb0b4` commit records and were not re-executed here.

---

## 1. Evidence Legend

- `[A]` Static clean-room reverse-engineering / WDK specification audit
- `[O]` Live runtime observation against stock NVIDIA `621.01` driver
- `[V]` Offline automated validation (`cargo fmt`, `cargo clippy -D warnings`, `cargo test`, PE32+ kernel hygiene gate)
- `[H]` Live execution on VFIO-attached NVIDIA GPU silicon running `nvdriver_wddm.sys`

Everything verified by this change set is `[V]`. Live status carried over from the Waves 17-19 commit records is explicitly attributed.

---

## 2. Executive Summary

1. **Waves 17-19 as committed (`fc46f4e` + `92cb0b4`, `[V]` inventory):** the hardware execution engine (`HwExecManager`, 2,290 lines), exact WDK `DXGKARG_SUBMITCOMMAND` / `DXGKARG_SUBMITCOMMANDVIRTUAL` DDI wiring, `D3D12CreateDevice` + `SubmitCommand` bring-up on live RTX 5090 (per `92cb0b4`), the `UMDRIVERPRIVATE` engine/node table (`+0x77ff`) that unblocks `cuCtxCreate_v2`, SM architecture fields, D3D12 tier flags, and the D3D12 KMD escape set.
2. **Offline lock for all of it (`[V]`):** `wave17_d3d12_escapes_engine_table_and_cross_arch_sm_fields` + `wave17_boot_route_for_gtx_1050_ti_gp107_selects_pre_gsp` lock the D3D12 escape contracts, the engine table, the SM/ISA fields, the cross-arch `UMDRIVERPRIVATE` identities, and the boot-route decision — 48/48 workspace tests, `cargo clippy -D warnings` clean.
3. **Pascal / GTX 1050 Ti foundation (`[V]`):** `boot_route_for()` routes pre-GSP parts (Maxwell/Pascal/Volta) decisively away from the GSP-RM session path in `DxgkDdiStartDevice`; the INF now binds `PCI\VEN_10DE&DEV_1C82`; the GB202/GB203 comment corrupted to ~750 `?` by an editor encoding accident is restored; CI now enforces the offline gate on both Linux and Windows.
4. **Zero drift going forward (`[V]`):** `.gitattributes` pins the all-LF repo state (the `92cb0b4` CRLF→LF accident churned ~6.2k lines of `rmapi/mod.rs`), and `.github/workflows/offline-gate.yml` runs `cargo fmt --check` ×2 + `cargo clippy -D warnings` + `cargo test --workspace` on `ubuntu-latest` and the full 6/6 `tools/validate_all.ps1` gate (pure-Rust `.sys` build + PE32+ hygiene) on `windows-latest`.

---

## 3. Waves 17-19 as Committed (`fc46f4e`, `92cb0b4`) — Inventory `[V]`

### 3.1 Hardware Execution Engine (`kernel-wddm/src/hw_exec.rs`, new, 2,290 lines)

- Per-process Blackwell `GMMU_FMT_VERSION_3` 6-level page-table wrapper (`PD4 -> PD3 -> WDDM PD2`) with a private KMD 40-bit sub-window at `0x0000_00ff_ffe0_0000` (`PD2[3] -> KMD_PD1[511] -> KMD_PD0[255] -> KMD_PT_4K`).
- Live GSP-RM `FERMI_VASPACE_A` (`0x90f1`, externally owned) + `NV0080_CTRL_CMD_DMA_SET_PAGE_DIRECTORY` (`0x0080_1813`).
- Per-context live GSP-RM `KEPLER_CHANNEL_GROUP_A` (`0xa06c`) + `BLACKWELL_CHANNEL_GPFIFO_B` (`0xca6f`) + `BLACKWELL_COMPUTE_B` (`0xcec0`) / `BLACKWELL_B` (`0xce97`) / `BLACKWELL_DMA_COPY_B` (`0xcab5`) channels, with GPU-global + per-channel GR context buffers (`PROMOTE_CTX`-sized) in a private 254 MiB KMD VA window.
- Hardware GPFIFO ring submission + 64-bit WFI semaphore release + BAR0 `0x00BB_0090` doorbell; everything allocated in NonPagedPool to hold `largest_stack <= 1024` and `simd_instructions == 0`.
- RM class IDs and control commands verified against `NVIDIA/open-gpu-kernel-modules` `621.73.03` / `620.85.02`.

### 3.2 WDDM Submission DDIs (`kernel-wddm/src/dxgk.rs`)

- Exact x64 WDK `DXGKARG_SUBMITCOMMAND` (`d3dkmddi.h`, `0x60` B) and `DXGKARG_SUBMITCOMMANDVIRTUAL` (`d3dkmddi.h:5344`, `0x40` B) with compile-time `offset_of!` proofs.
- `D3D12CreateDevice` + `SubmitCommand` bring-up on live RTX 5090 per the `92cb0b4` commit record; `"NVDX"` (D3D12 / DXGI UMD) escape sub-magic handling.

### 3.3 `UMDRIVERPRIVATE` + D3D12 Escapes (`src/nvidia/src/rmapi/mod.rs`, `src/common/abi/src/wddm.rs`)

- Engine/node table for `cuCtxCreate_v2`: `+0x77ff` node count = 2 (node 0 = 3D/Compute engine_type `1 -> 0x1000`, node 1 = Copy CE0 engine_type `0x0b -> 0x2000`), per-node records at `+0x7327 + i*0x28` with `hw_queue_supported = 0` (WDDM 2.0 virtual context).
- SM architecture fields read by `nvwgf2umx.dll` during D3D12 device init: `+0x022f` SM count, `+0x024f` SM arch version, `+0x0257` warps per SM, `+0x1893` shader binary ISA arch.
- D3D12 / WDDM 2.x enable flags: `+0x189f` bit 31 (virtual addressing / tiled resources), `+0xcc9c` (TiledResourcesTier), `+0xcca4` / `+0xccb4` (D3D12 adapter enable), `+0xccf4` (ResourceHeapTier 2).
- D3D12 KMD escapes: `KMD_D3D_SET_CTX_PROP` (`0x0100_0090`), `KMD_D3D_QUERY_152` (`0x0100_0152`), `KMD_D3D_QUERY_06B` (`0x0100_006b`), plus `COMMON_QUERY_CONTEXT_CHANNEL` (`0x0200_0002`) WDDM channel/DMA buffer metadata.

### 3.4 Supporting changes

- `kernel-wddm/src/{gsp_session.rs, dma.rs, klog.rs, nt.rs, lib.rs}`: GSP shadow-handle forwarding extensions, DMA allocator updates, klog expansions (`IOCTL_NV_ADMIN_CLEAR_KLOG` family), NT imports, module wiring.
- `src/nvidia/src/{mmu.rs, fifo.rs, wddm_state.rs}`: GMMU V3 encoding helpers, FIFO doorbell constants, WDDM state tracking for the new submission paths.
- `tools/package_driver.ps1`: packaging updates (+32 lines).

---

## 4. Offline Lock + Pascal/Pre-GSP Foundation (this change set) `[V]`

### 4.1 Boot Route Selection (`src/nvidia/src/hardware.rs`)

- New `BootRoute { PreGsp, Gsp }` + `boot_route_for(pci_device_id, family)`.
- The live PCI Device ID (BAR0 `NV_PCFG` mirror at `0x88000`) refines the exact card: GTX 1050 Ti GP107 `0x1C82` → `PreGsp`. The probed `PMC_BOOT_0/42` arch family is the capability authority and must corroborate the table route (CodeRabbit security-architecture review round; the native pre-GSP path is pre-GSP silicon — Maxwell/Pascal/Volta — only): on a conflicting identity — a misread or misprogrammed PCFG mirror naming a pre-GSP part while the straps decode a GSP-mandatory or dual-capable family, or the reverse — the family decides, so a GSP-mandatory part never silently drops into local-RmServer mode and a pre-GSP part never enters the GSP/FLR path. Without a usable PCI ID (offline tests, missing mirror) the family decides alone; `Route::BothGsp` (Turing/Ampere/Ada) prefers GSP-RM, matching stock `621.47` behavior.
- Locked by `wave17_boot_route_for_gtx_1050_ti_gp107_selects_pre_gsp`: explicit GP107/Maxwell/Volta/GSP-mandatory cases, both conflict directions, plus a full consistency sweep over `PRODUCTS` + `CMP_UNLOCK_PRODUCTS` (every admitted card routes exactly as its table row says).

### 4.2 Pre-GSP Branch in `DxgkDdiStartDevice` (`kernel-wddm/src/dxgk.rs`)

- Before the GSP-RM session attempt, the miniport now resolves `boot_route_for(ctx.adapter.pci_device_id, identity.arch_family)`. Pre-GSP parts skip the GSP path entirely: no DriverStore GSP firmware load, no FSP/WPR2 waits, and no `pci.sys` FLR/SBR recovery (all GSP-specific; running them on a Pascal card would pointlessly reset the bus and burn up to ~12 s of start time).
- The branch runs a strictly read-only posted probe — `NV_PGC6_SCI_SW_INTR0_STATUS_CURR` (`0x0002_240c`) bit 1 says whether VBIOS Devinit already ran — and records a `PreGsp` klog row (device id, chip id, posted bit, error code) plus a `DbgPrintEx` line.
- The full pre-GSP pipeline (`boot_pre_gsp_gpu`: devinit → MC → ACR → PMU → GR, offline-verified since Wave 13) is deliberately NOT called yet: its ACR WPR1 config and PMU init frame inputs must be staged from the VBIOS BIT Falcon Data token first (Wave 20). Until then the adapter serves user mode from the local RmServer, exactly like an unstaged GSP box.
- `pci_bus` extraction and `rm_server.set_gpu_id()` were hoisted before the route decision so both paths share them.

### 4.3 Wave 17-19 Test Lock (`src/nvidia/src/rmapi/mod.rs`)

`wave17_d3d12_escapes_engine_table_and_cross_arch_sm_fields` covers:

1. **D3D12 KMD escapes:** all three `KMD_D3D_*` opcodes accept the 0x0c payload contract, set `NvlEscapeHeader+0x2c = NVL_ESC_STATUS_SUCCESS`, and reject short payloads with `INVALID_ARGUMENT`.
2. **`COMMON_QUERY_CONTEXT_CHANNEL` (`0x0200_0002`):** channel/context ID at payload `+0x04`, command/DMA buffer size `0x10000` at `+0x3c`, `0x4000` at `+0x40`.
3. **Engine/node table:** `+0x77ff` = 2 nodes; node 0 engine_type 1, node 1 engine_type `0x0b`, `hw_queue_supported` = 0.
4. **SM/ISA fields + D3D12 tiers for GB202:** SM count 170, SM arch `0x0a03`, warps 48, shader ISA `0x9003`, `+0x189f` bit 31, all four tier flags enabled.
5. **Cross-arch identities:** `fill_umdriver_private` now reports family-canonical PCI Device IDs (Maxwell1 `0x1380` GTX 750 Ti, Maxwell2 `0x17C8` GTX 980 Ti, Pascal `0x1C82` GTX 1050 Ti, Turing `0x1E04` 2080 Ti, Ampere `0x2204` 3090, Blackwell1 `0x2901` B200, alongside the existing Volta/Hopper/Ada arms) instead of the RTX 5090 `0x2B85` fallback for every non-listed family; pre-GSP identities carry `gsp_firmware: None`.

### 4.4 INF (`packaging/inf/nvdriver_wddm.inf`, `DriverVer = 12/06/2026,0.5.8.0`)

- **GTX 1050 Ti binding:** `%NV_GTX1050TI_DESC% = NvDriver_WDDM_Install, PCI\VEN_10DE&DEV_1C82` (+ `[Strings]` entry). Until now the INF advertised V100/P100/1080 Ti/980 Ti but not `DEV_1C82`, so a 1050 Ti could never even bind `nvdriver_wddm.sys`.
- **Corruption repair:** the `; Blackwell 2 (GB202 / GB203 … primary RTX 5090 test target)` comment had been mangled to ~750 `?` characters by a Windows editor encoding accident in `92cb0b4` (em-dash → unmappable bytes). Restored verbatim from `92cb0b4^`.
- Pascal section comment now names GP107.

### 4.5 CI + Line-Ending Policy

- **`.github/workflows/offline-gate.yml`:** `offline-gate-linux` (ubuntu-latest: `cargo fmt --check` workspace + kernel-wddm, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`) and `offline-gate-windows-full` (windows-latest: the complete `tools/validate_all.ps1` 6/6 gate — pure-Rust `.sys` build via `tools/build_sys.ps1` + PE32+ kernel hygiene gate + self-tests). `kernel-wddm/build.rs` auto-detects the WDK `km/x64` import libs and otherwise generates clean stubs from `defs/*.def` via `llvm-dlltool`/`lib.exe`; `ilammy/msvc-dev-cmd` guarantees the MSVC fallback on hosted runners. All third-party actions are pinned to full commit SHAs (resolved refs kept as comments) so upstream ref changes cannot silently alter the code running driver validation — CodeRabbit hardening review.
- **Clean-room `defs/ntoskrnl.def` completion:** the first WDK-less link (the hosted Windows CI runner) exposed 6 missing export stubs in the `build.rs` no-WDK fallback — `IoAllocateIrp`, `IoFreeIrp`, `KeSetEvent`, `PsCreateSystemThread`, `PsTerminateSystemThread`, `ObReferenceObjectByHandle` (all documented `ntoskrnl.exe` exports already declared in `kernel-wddm/src/nt.rs`). Added, bringing the clean-room import stub set to 45 exports and making the WDK-less build path complete for CI and contributor machines.
- **`.gitattributes`:** `* text=auto eol=lf` + binary exceptions. Renormalization produced zero churn — the whole tree (including `.ps1`/`.inf`) is already LF-only, and `92cb0b4`'s 6.2k-line CRLF→LF drift of `rmapi/mod.rs` cannot recur.

---

## 5. Offline Validation Gate Summary (`[V]`, Linux sandbox)

`tools/validate_all.ps1` steps 1-4 replicated on Linux:

1. `cargo fmt --check` (workspace) — **PASS**
2. `cargo fmt --check` (`kernel-wddm`) — **PASS**
3. `cargo clippy -D warnings` (workspace) — **PASS** (`0` warnings)
4. `cargo test` (workspace) — **PASS** (`7/7` `nv-win-abi` + `41/41` `nv-win-core` = **48/48** tests, including the two new `wave17_*` tests)

Steps 5-6 (pure-Rust `.sys` link + PE32+ hygiene gate) are MSVC/Windows-only; they ran green in the Windows CI job (`offline-gate-windows-full`, run `47646403633`, commit `e4d6261` — final review-round head):

5. Pure-Rust WDDM `.sys` build (`tools/build_sys.ps1`) — **PASS** (`152,576` bytes, SHA-256 `2b59b9711cf2ffc71d71fe611ed84d53e0f90a8e14979f12a64bda2694aeca2b`, clean-room `defs/*.def` import stubs — no WDK on the hosted runner)
6. PE32+ kernel hygiene gate — **PASS** (`ntoskrnl.exe` only: 42 imports, `largest_stack = 632 <= 1024`, `simd_instructions = 0`, `7/7` gate self-tests)

`kernel-wddm` additionally type-checks clean locally (`cargo check --release` against stub kernel import libs).

---

## 6. Known Boundaries & Wave 20 Targets

- **Pascal `UMDRIVERPRIVATE` values are still Blackwell defaults:** GP107 identities report SM arch `0x0a03` / 170 SMs / shader ISA `0x9003` / `0x2b85`-era class list until REA-verified GP10x values are extracted from R580 `582.78` (`nvwgf2umx`/`nvcuda64` legacy branch). The cross-arch test locks the current behavior and must be updated together with it.
- **`boot_pre_gsp_gpu` is not yet called from the kernel:** the `PreGsp` branch observes (read-only) but does not execute the pipeline — the ACR WPR1 config and PMU init frame need to be staged from the VBIOS BIT Falcon Data token (`BIT_TOKEN_FALCON_DATA` 0x70 parser already exists, Wave 13).
- **GTX 1050 Ti live bring-up (Wave 20):** install on a disposable VFIO Windows VM (`PCI\VEN_10DE&DEV_1C82`, VirtIO GPU fallback display), verify `PreGsp` klog with `posted=1`, zero GSP/FLR attempts, local RmServer WDDM stack startup, then wire `boot_pre_gsp_gpu` end-to-end.
- **Live Waves 17-19 status is carried from the commit records only** (`fc46f4e`, `92cb0b4`): `D3D12CreateDevice` + `SubmitCommand` bring-up on live RTX 5090 was recorded there; no live run in this change set. Re-verify on hardware before extending any `[H]` claim.
- **CI Windows job depends on hosted WDK/MSVC**: if the WDK `km/x64` libs are absent, `build.rs` falls back to `llvm-dlltool`/`lib.exe` import-stub generation; `ilammy/msvc-dev-cmd` keeps the fallback viable.
