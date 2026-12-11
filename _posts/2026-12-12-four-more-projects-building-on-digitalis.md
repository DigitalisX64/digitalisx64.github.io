---
title: "Four more projects building on Digitalis"
summary: "Waydroid Manager's prebuilt integration, an Android 14 fork for Steam Deck, a custom crosvm optimizer patchset, and a C++23 WHPX microVM"
---

Since our [late-November roundup]({% post_url 2026-11-25-three-more-projects-using-digitalis %}),
four more public GitHub repositories have turned up integrating or customizing Digitalis
across both Linux containers and Windows hypervisors.
[Waydroid Manager](https://github.com/felipeoes/waydroid-manager) now ships our prebuilt
archives as a one-click option for Android 16 and 17 containers.
[Leptronator](https://github.com/pjohno/leptronator) forks Digitalis back to Android 14
for Lepton on Linux PCs and the Steam Deck.
[Oh-My-ArknightsEmu](https://github.com/long45343/Oh-My-ArknightsEmu) carries a large
custom optimization patchset on top of our Android 17 branch inside a Windows `crosvm` +
`gfxstream` emulator. And [QivPlayer](https://github.com/redwan-cse/QivPlayer) layers a
persistent translation-cache hook over our Android 16 branch inside a stripped C++23 WHPX
microVM. We have not run these projects; everything below comes from their own
repositories.

## Linux containers from our prebuilt archives

### Waydroid Manager: checksum-pinned Digitalis for Android 16 and 17

[Waydroid Manager](https://github.com/felipeoes/waydroid-manager) is a GTK desktop app and
CLI for running multiple isolated Android 11–17 containers on Linux with Waydroid,
including hardware GPU acceleration on NVIDIA. In
[PR #115](https://github.com/felipeoes/waydroid-manager/pull/115) (shipped in
[v1.6.0 / v1.6.1](https://github.com/felipeoes/waydroid-manager/releases/tag/v1.6.1)), it
added Digitalis (`libberberis_arm64.so`) as an opt-in, checksum-pinned ARM64-only
translation layer alongside Houdini and `libndk`.

<figure class="post-figure">
  <img src="https://raw.githubusercontent.com/felipeoes/waydroid-manager/main/docs/screenshots/multi-instance.png"
       alt="Waydroid Manager running three Android container instances side by side on a Linux desktop"
       loading="lazy">
  <figcaption>Waydroid Manager running three side-by-side Android containers on Linux.
  From
  <a href="https://github.com/felipeoes/waydroid-manager/blob/main/docs/screenshots/multi-instance.png">the Waydroid Manager repository</a>.</figcaption>
</figure>

Like Guesthouse before it, Waydroid Manager pulls directly from
[`DigitalisX64/digitalis_prebuilts`](https://github.com/DigitalisX64/digitalis_prebuilts),
but targets both active branches at once:
[`waydroid_manager/daemon/armtrans.py`](https://github.com/felipeoes/waydroid-manager/blob/main/waydroid_manager/daemon/armtrans.py)
pins `android16-2026-11-23-246557a3` for SDK 36 and `android17-2026-11-23-5d66dd11` for
SDK 37 by SHA-256. The GTK dialog exposes `"Digitalis (ARM64 only)"` dynamically whenever
an Android 16 or 17 image is selected.

Its container plumbing handles the practical conflicts that show up when overlaying an
open ARM64-only bridge onto existing Waydroid images: it validates archive entries under
`<top>/system/` before unpacking, whites out conflicting Houdini, `libndk`,
`berberis_arm_or_arm64`, 32-bit `binfmt_misc` and static `cpuinfo` files, sets
`ro.berberis.flags=disable-ir-check`, skips Houdini's `cpuinfo` template override, and
advertises `arm64-v8a` without 32-bit ARM ABIs. According to the PR's test notes, throwaway
Android 16 and Android 17 container boots both reached `sys.boot_completed=1`, confirmed
`zygote64` mapped `/system/lib64/libberberis_arm64.so` while 32-bit `zygote` stayed clean,
and ran ARM64 `app_process64` (`rc=0`) with over 4,200 JIT-compiled basic blocks
(`interp=0`). Digitalis is restricted to Android 16 and 17 instances and does not cover
32-bit `armeabi-v7a`-only apps.

## Backporting and customizing Digitalis for Android 14

### Leptronator: Digitalis on Android 14 for Linux PCs and the Steam Deck

[Leptronator](https://github.com/pjohno/leptronator) is an Apache-2.0 fork of Digitalis
(`android16` at `246557a3`) adapted for [Lepton](https://github.com/pjohno/lepton-x86_64)
and Android 14 (`android-14.0.0_r75`). It preserves Digitalis's full Git history and
`berberis`/`libberberis_*` internal names so divergence stays easy to review, paired with
a companion
[`native_bridge_support`](https://github.com/pjohno/platform_frameworks_libs_native_bridge_support)
fork for the guest side.

The [README](https://github.com/pjohno/leptronator/blob/main/README.md) breaks its
modifications into four clear layers:

- **Android 14 Soong build:** builds inside `android-14.0.0_r75` using `clang-r510928`,
  statically linking a translator-private `libc++ 18` whose symbols are hidden behind
  [`leptronator_hide_cxx_runtime.map`](https://github.com/pjohno/leptronator/blob/main/leptronator_hide_cxx_runtime.map)
  so no platform library is replaced.
- **Unified guest CPU and container semantics:** one Cortex-A55 CPU model drives
  `AT_HWCAP`, `/proc/self/auxv`, `/proc/cpuinfo`, a generated `/system/etc/cpuinfo.arm64.txt`
  and emulated ID registers, alongside dirfd-aware procfs views and `openat2`, `AT_RANDOM`
  placed on the guest stack, and Android 14 `RegisterNatives` pointer wrapping.
- **Translator and GLES proxy additions:** ports FPCR rounding/FP16 handling, ARM64
  `BRK`/`SIGTRAP` + materialized `ptrace` regsets and an opt-in container
  memory-reservation policy from [Teto](https://github.com/denialwm/teto); wraps
  `glGetInteger64vEXT` and `glShadingRateQCOM` for `eglGetProcAddress` and resolves
  fallback GL procs ahead of the upstream trampoline; and removes the pointer-range
  heuristic from host-call trampolines (a cleanup we independently landed upstream as
  well).
- **Audits and tooling:** host crash backtraces, payload C++ ABI and ELF dependency
  audits, and a Soong reference check under `leptronator/tools/`.

The repository reports passing `berberis_arm64_host_tests` plus JNI, NEON, Go runtime,
GLES and Vulkan fixtures on three Linux x86_64 hosts — an Intel Core i7-8700 with an AMD
RX 6700 XT (Mesa RADV), an Intel Core i5-9500 with Intel UHD 630 (Mesa ANV), and a Steam
Deck (AMD Van Gogh APU, Mesa RADV) — along with SuperTuxKart 1.5 (GLES and Vulkan) on the
RX 6700 XT and Crossy Road and Subway Surfers (with Google Play Services) reaching gameplay
on the Steam Deck. It remains explicitly experimental: camera2 and NNAPI proxies are not
shipped, Vulkan is capped at 1.3, and advertised CPU features stay conservative.

## Customizing Digitalis inside Windows hypervisors

### Oh-My-ArknightsEmu: a custom Android 17 optimizer patchset on `crosvm` + `gfxstream`

[Oh-My-ArknightsEmu](https://github.com/long45343/Oh-My-ArknightsEmu) is a GPL-3.0
Windows 11 emulator built from WHPX, `crosvm`, `gfxstream`, and ANGLE's Vulkan backend,
aimed at running pure ARM64 mobile games (starting with Arknights) without a custom kernel
driver. Rather than committing nested AOSP trees, its
[`scripts/build/fetch-berberis-deps.sh`](https://github.com/long45343/Oh-My-ArknightsEmu/blob/main/scripts/build/fetch-berberis-deps.sh)
pins Digitalis `android17` (`5d66dd11`) alongside `digitalis_prebuilts` and applies two
local translator patches from `patches/`.

The interesting piece for translator work is
[`patches/0018-digitalis-optimizations.diff`](https://github.com/long45343/Oh-My-ArknightsEmu/blob/main/patches/0018-digitalis-optimizations.diff)
— a 49-file, ~218 KB customization layer on top of our AOSP 17 `cpu_emulation/` tree
(paired with `0016-digitalis-build-glue.diff` to include `intrinsics-inl.h` inside
`berberis::intrinsics`). Per its
[architecture guide](https://github.com/long45343/Oh-My-ArknightsEmu/blob/main/docs/ARCHITECTURE_AND_GUIDE.md),
that patchset experiments with five backend and runtime optimizations:

- an `OptimizeTbi` backend pass (`cpu_emulation/backend/x86_64/optimize_tbi.cc`) for
  ARM64 Top-Byte-Ignore address masking;
- an asynchronous two-gear translation queue;
- indirect-branch-cache (IBC) epoch fixes;
- leaf-call inlining; and
- a `read_flags_optimizer` undefined-behavior fix.

Its [progress log](https://github.com/long45343/Oh-My-ArknightsEmu/blob/main/PROGRESS.md)
reports pre-cleanup 4-core Arknights combat runs reaching 57.51 FPS on an Android 17
Cuttlefish image and 55.53 FPS on a crDroid 13.1 tablet image with zero audio dropouts
after `crosvm` LAPIC frequency and `virtio-snd` period-event fixes. The author is upfront
about current status: after stripping personal local paths for public release, `crosvm.exe`
and `gfxstream_backend.dll` compile cleanly with passing Rust unit tests, while the
cleaned-up Digitalis fetch/build, image-patching and launch scripts have only passed
syntax and patch checks and have not yet been re-verified end-to-end on a clean machine.

### QivPlayer: a C++23 WHPX microVM with a persistent translation cache hook

[QivPlayer](https://github.com/redwan-cse/QivPlayer) takes a different Windows route: a
custom C++23 paravirtualized WHPX microVM with its own shared-memory bus (`qiv_bus`),
async block storage, loopback ADB and zero-copy DXGI flip-model window backed by ANGLE
Direct3D 11 and Vulkan 1.3. It boots a stripped, GMS-free Android 16
(`android16-qpr2-release`) image under `androidboot.selinux=enforcing`.

Its [`tools/sync_digitalis.sh`](https://github.com/redwan-cse/QivPlayer/blob/main/tools/sync_digitalis.sh)
syncs Digitalis `android16` (`66b3fa60`) out-of-tree into its AOSP checkout, and
[`guest/android/patches/digitalis/apply_digitalis_patches.sh`](https://github.com/redwan-cse/QivPlayer/blob/main/guest/android/patches/digitalis/apply_digitalis_patches.sh)
idempotently injects a persistent translation-cache hook
([`qiv_pcache.hpp`](https://github.com/redwan-cse/QivPlayer/blob/main/guest/android/patches/digitalis/qiv_pcache.hpp),
inspired by OpenBook's `berberis.pcache`) into `NdktNativeBridge::LoadGuestLibrary` while
preserving single-threaded pre-fork Zygote safety.

QivPlayer is currently in pre-release beta and keeps an explicit
[known-issues log](https://github.com/redwan-cse/QivPlayer/blob/main/docs/BETA_STATUS_AND_BACKLOG.md):
it is built from source via CMake and WSL2/Docker rather than a standalone installer,
Play Store Google Chrome still crashes on launch (while bundled Chromium M153 and Play
Store Firefox run), full Vulkan 1.3 command-buffer and pipeline forwarding is still on the
roadmap, and `armeabi-v7a`-only apps are out of scope because Digitalis is 64-bit only.

---

These four projects show a noticeable shift in how downstream teams use Digitalis.
Waydroid Manager confirms that `digitalis_prebuilts` can now drop straight into both
Android 16 and Android 17 container managers without forcing users to compile AOSP. At the
same time, Leptronator, Oh-My-ArknightsEmu and QivPlayer are no longer just wiring the
translator in unchanged — they are backporting it to Android 14, prototyping backend
passes like `OptimizeTbi` and async two-gear queues, and hooking persistent translation
caches into the loader. Seeing those experiments in the open gives us concrete ideas for
where upstream Digitalis can improve next.

We have not run these projects. Questions about them belong with their maintainers; if a
bug narrows down to ARM64 translation, that part is ours and we want to hear about it.
Digitalis is Apache-2.0, and that licence governs use of our code.

- Waydroid Manager: [github.com/felipeoes/waydroid-manager](https://github.com/felipeoes/waydroid-manager)
  ([PR #115](https://github.com/felipeoes/waydroid-manager/pull/115))
- Leptronator: [github.com/pjohno/leptronator](https://github.com/pjohno/leptronator)
- Oh-My-ArknightsEmu: [github.com/long45343/Oh-My-ArknightsEmu](https://github.com/long45343/Oh-My-ArknightsEmu)
- QivPlayer: [github.com/redwan-cse/QivPlayer](https://github.com/redwan-cse/QivPlayer)
- Digitalis prebuilts: [github.com/DigitalisX64/digitalis_prebuilts](https://github.com/DigitalisX64/digitalis_prebuilts)
- Digitalis source: [github.com/DigitalisX64](https://github.com/DigitalisX64)

## Names and trademarks

Digitalis is not affiliated with, endorsed by or sponsored by any of the companies or
projects named in this post, and nothing here is a claim on their names or their software.

- Android, Google Play and Chrome are trademarks of Google LLC.
- Windows and Direct3D are trademarks of Microsoft Corporation.
- Steam and Steam Deck are trademarks of Valve Corporation.
- Linux is a registered trademark of Linus Torvalds in the U.S. and other countries.
- OpenGL and Vulkan are registered trademarks of The Khronos Group Inc.
- NVIDIA is a trademark of NVIDIA Corporation; Intel is a trademark of Intel Corporation;
  AMD and Radeon are trademarks of Advanced Micro Devices, Inc.
- Firefox is a trademark of the Mozilla Foundation.
- Waydroid, crosvm, crDroid, Mesa, SuperTuxKart, Arknights, Crossy Road, Subway Surfers
  and Lepton are the marks of their respective projects or owners.
- Any other product or company name used here is used only to identify the thing it names.
