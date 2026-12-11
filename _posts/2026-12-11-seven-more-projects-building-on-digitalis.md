---
title: "Seven more projects building on Digitalis"
summary: "Waydroid Manager, AnvilDroid, Droiduin's out-of-Soong glibc bridge, Leptronator on Steam Deck, OpenWSA, Oh-My-ArknightsEmu and QivPlayer"
---

Since our [late-November roundup]({% post_url 2026-11-25-three-more-projects-using-digitalis %}),
seven more public GitHub repositories have turned up integrating, backporting or
customizing Digitalis (or its derivative [Teto](https://github.com/denialwm/teto)) across
Linux containers, containerless Wayland desktops and Windows hypervisors.
[Waydroid Manager](https://github.com/felipeoes/waydroid-manager) now ships our prebuilt
archives as a one-click option for Android 16 and 17 containers, while
[AnvilDroid](https://github.com/anvildroid/anvildroid) exposes SHA-256-pinned Teto bundles
for Android 13 Waydroid instances.
[Droiduin](https://github.com/allenguarnes/droiduin) compiles Digitalis out-of-Soong for a
Linux glibc host with 31 patches so ARM64 `.so` libraries run directly inside an OpenJDK +
Rust Wayland app process with no VM or container.
[Leptronator](https://github.com/pjohno/leptronator) forks Digitalis back to Android 14
for Lepton on Linux PCs and the Steam Deck. On Windows,
[OpenWSA](https://github.com/Xtopia5616/openWSA) adopts Digitalis as the default ARM64
NativeBridge in its AOSP 17 `crosvm` subsystem,
[Oh-My-ArknightsEmu](https://github.com/long45343/Oh-My-ArknightsEmu) carries a large
custom optimization patchset on top of our Android 17 branch inside a `crosvm` +
`gfxstream` emulator, and [QivPlayer](https://github.com/redwan-cse/QivPlayer) layers a
persistent translation-cache hook over our Android 16 branch inside a stripped C++23 WHPX
microVM. We have not run these projects; everything below comes from their own
repositories.

## Linux Waydroid container managers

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

### AnvilDroid: SHA-256-pinned Teto (Digitalis-derived) for Android 13

[AnvilDroid](https://github.com/anvildroid/anvildroid)
([anvildroid.github.io](https://anvildroid.github.io/)) is an MIT-licensed Rust GUI and
runtime controller for Waydroid on Linux x86_64, supporting isolated Android devices,
per-app desktop windows on Wayland and X11, and per-app game controls.

<figure class="post-figure">
  <img src="https://raw.githubusercontent.com/anvildroid/anvildroid/main/docs/images/app-windows.jpg"
       alt="AnvilDroid alongside Play Store, Clock, Music and Calendar running in separate KDE Plasma Wayland windows"
       loading="lazy">
  <figcaption>Four Android apps running in individual windows on KDE Plasma (Wayland) next
  to AnvilDroid. From
  <a href="https://github.com/anvildroid/anvildroid/blob/main/docs/images/app-windows.jpg">the AnvilDroid repository</a>.</figcaption>
</figure>

Rather than pulling upstream Digitalis Android 16/17 prebuilts directly, AnvilDroid ships
our ecosystem via [Teto](https://github.com/denialwm/teto) — the Apache-2.0 translator
derived from Digitalis and AOSP Berberis that we covered in October. Its ARM catalog
([`services/runtime-arm-source.py`](https://github.com/anvildroid/anvildroid/blob/main/services/runtime-arm-source.py),
documented in
[`docs/TECHNICAL.md`](https://github.com/anvildroid/anvildroid/blob/main/docs/TECHNICAL.md))
offers SHA-256-pinned
[`YuryenUcahh/teto-waydroid-a13`](https://github.com/YuryenUcahh/teto-waydroid-a13)
`v1.0.0` (Teto binaries adapted to Android 13 Waydroid containers) as its open-source
option beside proprietary `libndk_translation` and `libhoudini` mirrors.
[`services/runtime-arm.py`](https://github.com/anvildroid/anvildroid/blob/main/services/runtime-arm.py)
verifies that an archive contains `system/lib64/libberberis_arm64.so` and
`system/bin/arm64/linker64`, restricts advertised ABIs to `arm64-v8a` only, checks the
container's Android SDK level before enabling Teto, and never runs installer scripts —
while allowing users to import custom `libberberis_arm64.so` archives or folders through
the same validation path. AnvilDroid is marked experimental and Linux x86_64 only, and its
built-in Teto package applies to Android 13 containers and 64-bit ARM code only.

## Running Digitalis on a glibc desktop host without a container

### Droiduin: out-of-Soong Digitalis inside an OpenJDK + Rust Wayland runtime

[Droiduin](https://github.com/allenguarnes/droiduin)
([droiduin.com](https://droiduin.com)) takes a completely different architectural path from
containers and virtual machines: it is an Apache-2.0 Linux Wayland runner that translates
an APK's Android bytecode to standard Java bytecode once at install time and runs each app
directly as a regular Linux process on OpenJDK plus a Rust desktop runtime — no VM, no
Android system image, no container and no kernel modules.

<figure class="post-figure">
  <img src="https://droiduin.com/assets/og.png"
       alt="Droiduin banner reading Android apps, at home on Linux — Native windows, No emulator, Open source"
       loading="lazy">
  <figcaption>Droiduin overview graphic from
  <a href="https://droiduin.com/">droiduin.com</a>.</figcaption>
</figure>

To handle apps whose native libraries exist only for ARM64 (or whose x86_64 splits are
incomplete), Droiduin maintains a standalone, out-of-Soong build of Digitalis under
[`bridge/`](https://github.com/allenguarnes/droiduin/tree/main/bridge).
[`bridge/build.sh`](https://github.com/allenguarnes/droiduin/blob/main/bridge/build.sh)
pins Digitalis `android17` (`5d66dd11`) alongside the matching SHA-256-verified
`digitalis_prebuilts` guest libraries (`android17-2026-11-23-5d66dd11`), generates a
Makefile directly from upstream `Android.bp` files via
[`bridge/tools/bp.py`](https://github.com/allenguarnes/droiduin/blob/main/bridge/tools/bp.py)
with system Clang and `libc++`, and adds a complete
[`bridge/glibc_host/`](https://github.com/allenguarnes/droiduin/tree/main/bridge/glibc_host)
integration layer:

- `host_signal_chain.cc` to chain Berberis's fault handlers with HotSpot/OpenJDK;
- `bionic_host_thread.cc` to provide bionic-layout thread records and guest static TLS on
  glibc threads; and
- `proxy_libc` (`libc_proxy.cc`, `pthread_thunks.cc`, `netdb_thunks.cc`,
  `system_properties.cc`), `proxy_ndk` (`ndk_forward.cc`), and a JVMTI-free `jni_bridge`.

Just as notable for upstream translator development,
[`bridge/patches/`](https://github.com/allenguarnes/droiduin/tree/main/bridge/patches)
holds 31 numbered patches on top of `5d66dd11`. About half address glibc and JVM host
realities (such as creating guest `CLONE_THREAD` threads via `pthread_create` so glibc TLS
is never shared, and falling back from the 1–4 GiB address windows when HotSpot has
already mapped its heap and class space there). The other half (`0020`–`0033`) are ARM64
translator fixes verified against Droiduin's own instruction test suite: scalar SIMD
`SIGILL`, `FPSR.QC`, floating-point NaN propagation, `FRINTA`/`FCVTAS` ties-away rounding,
`FRECPE`/`FRSQRTE` interpreter fallback, `MRS` CPU ID registers, an `OptimizeReadFlags`
carry/masking bug after loops, unallocated branch `SIGILL` handling for `0xf4ccffcc` libc
hooks, and synchronous `ILL_ILLOPC` signal delivery with `si_addr`. Several of these (like
inline-asm constant operands, `FPSR` flag handling, FP NaN rules, `FRINTA` and `FRECPE`)
independently echo fixes we have also been landing upstream.

Release packages let users download the ~4 MB ARM translation component from Droiduin Hub
(or build it locally with `droiduin component build arm64-bridge`). Its
[features guide](https://github.com/allenguarnes/droiduin/blob/main/docs/features.md#arm-translation-experimental)
reports ARM-only F-Droid games and apps built with Godot, LÖVE, libGDX, SDL, Bevy
(Vulkan), Qt and libVLC reaching their main screens. ARM translation remains experimental
and off by default, Droiduin requires x86_64 Linux on Wayland, 32-bit ARM code is not
translated, and some ARM system libraries (including camera and MIDI) are not yet present.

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

## Customizing and shipping Digitalis inside Windows hypervisors

### OpenWSA: Digitalis as the default NativeBridge in an AOSP 17 `crosvm` subsystem

[OpenWSA](https://github.com/Xtopia5616/openWSA) is a GPL-3.0 Windows 11 Android 17
subsystem built on `crosvm`/WHP and `gfxstream`, with a Rust `openwsa` / `openwsa-gui`
launcher and downloadable prebuilt bundles (currently
[v0.2.3](https://github.com/Xtopia5616/openWSA/releases/tag/v0.2.3)) targeting an
open-source successor to Windows Subsystem for Android. In
[`ADR-0004`](https://github.com/Xtopia5616/openWSA/blob/main/docs/adr/0004-arm-translation-digitalis.md),
OpenWSA selects Digitalis as its default ARM64 NativeBridge (`libberberis_arm64.so`),
leaving closed-source `libndk_translation` as an optional user-supplied package, and
exposes `--native-bridge berberis | libndk | off` via bootconfig so the same image can
benchmark and compare translation modes.

Its
[Digitalis integration record](https://github.com/Xtopia5616/openWSA/blob/main/docs/status/2026-12-02-digitalis-integration.md)
also surfaced a concrete upstream packaging issue on Android 17: dropping our
`digitalis_prebuilts` tarball into an AOSP 17 tree failed inside Soong's `fsgen`
(`prebuilt_etc_modules_gen.go`) because `digitalis-prebuilts.mk` copies nested ELF files
via `PRODUCT_COPY_FILES`. OpenWSA switched to source integration
(`OPENWSA_DIGITALIS_SOURCE=1` in `image/aosp17.sh`, pinning Digitalis `android17` at
`5d66dd11` and inheriting `enable_arm64_to_x86_64.mk`), and instead of disabling artifact
path checks globally, allowed `system/lib64/libblasV8.so` and the four `ro.berberis.*` /
`ro.dalvik.vm.*` properties through AOSP's
`PRODUCT_ARTIFACT_PATH_REQUIREMENT_ALLOWED_LIST` and
`PRODUCT_ARTIFACT_PATH_REQUIREMENT_SYSPROP_ALLOWED_LIST`.

Its integration notes and
[compatibility report](https://github.com/Xtopia5616/openWSA/blob/main/docs/compat/COMPATIBILITY.md)
verify WHP boots of its `openwsa_x86_64` image with `dm-verity` and `SELinux` enforcing,
Vulkan and ANGLE GLES 3.2 passing on Intel Arc B390, and an ARM64-only probe APK
(`org.openwsa.arm64probe`) translating under Digitalis (`berberis: trans#5100`). As noted
in its [CHANGELOG](https://github.com/Xtopia5616/openWSA/blob/main/CHANGELOG.md), OpenWSA
is `x86_64_only` (no 32-bit ARM apps), `v0.2.3` still has an open window-resize projection
bug, and its automated compatibility table currently covers its two probe APKs with
broader real-world ARM64 app testing still ahead.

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

These seven projects show how broadly Digitalis is now being stretched beyond our own
Android emulator gate. Waydroid Manager and AnvilDroid bring open ARM64 translation into
desktop container managers (via `digitalis_prebuilts` on Android 16/17 and Teto on Android
13), while OpenWSA adopts Digitalis as the default NativeBridge in an AOSP 17 Windows
subsystem and highlights an Android 17 `fsgen` packaging gap we should address in our
prebuilts. At the same time, Droiduin, Leptronator, Oh-My-ArknightsEmu and QivPlayer are
building Digitalis out-of-Soong for glibc/OpenJDK hosts, backporting it to Android 14,
prototyping backend passes like `OptimizeTbi` and async two-gear queues, finding subtle
instruction edge cases, and hooking persistent translation caches into the loader. Seeing
those experiments in the open gives us concrete ideas — and bug reports — for where
upstream Digitalis should improve next.

We have not run these projects. Questions about them belong with their maintainers; if a
bug narrows down to ARM64 translation, that part is ours and we want to hear about it.
Digitalis is Apache-2.0, and that licence governs use of our code.

- Waydroid Manager: [github.com/felipeoes/waydroid-manager](https://github.com/felipeoes/waydroid-manager)
  ([PR #115](https://github.com/felipeoes/waydroid-manager/pull/115))
- AnvilDroid: [github.com/anvildroid/anvildroid](https://github.com/anvildroid/anvildroid)
  ([anvildroid.github.io](https://anvildroid.github.io/))
- Droiduin: [github.com/allenguarnes/droiduin](https://github.com/allenguarnes/droiduin)
  ([droiduin.com](https://droiduin.com))
- Leptronator: [github.com/pjohno/leptronator](https://github.com/pjohno/leptronator)
- OpenWSA: [github.com/Xtopia5616/openWSA](https://github.com/Xtopia5616/openWSA)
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
- Java and OpenJDK are trademarks or registered trademarks of Oracle and/or its affiliates.
- OpenGL and Vulkan are registered trademarks of The Khronos Group Inc.
- NVIDIA is a trademark of NVIDIA Corporation; Intel and Intel Arc are trademarks of Intel
  Corporation; AMD and Radeon are trademarks of Advanced Micro Devices, Inc.
- Firefox is a trademark of the Mozilla Foundation.
- Qt is a registered trademark of The Qt Company Ltd.
- Rust is a trademark of the Rust Foundation.
- KDE and KDE Plasma are trademarks of KDE e.V.
- Waydroid, Wayland, AnvilDroid, Droiduin, OpenWSA, crosvm, crDroid, Mesa, SuperTuxKart,
  Arknights, Crossy Road, Subway Surfers, Lepton, Godot, LÖVE, libGDX, SDL, Bevy, VLC and
  F-Droid are the marks of their respective projects or owners.
- Any other product or company name used here is used only to identify the thing it names.
