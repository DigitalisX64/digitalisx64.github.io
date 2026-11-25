---
title: "Three more projects using Digitalis"
summary: "Android 17 GPU VMs from our prebuilts, an Android 15 backport, and an in-game phone inside Minecraft"
---

Since our [November roundup]({% post_url 2026-11-13-five-more-projects-using-digitalis %}),
three more public repositories have turned up running Digitalis in very different places.
Guesthouse ships Digitalis in its Android 17 GPU virtual machines straight from our new
prebuilt releases. Open Mobile Emulator backports Digitalis to an experimental Android 15
image on Windows. MCAndroidPhone has an open pull request validating an AMD64 Digitalis
image inside a playable Android phone mod for Minecraft. We have not run these projects;
everything below comes from their own repositories.

## Android 17 GPU VMs from our prebuilts

### Guesthouse: LineageOS 24 on the host GPU

[Guesthouse](https://github.com/ruxnhq/guesthouse) runs Windows and Linux virtual machines
that share the host's graphics card, and in
[PR #366](https://github.com/ruxnhq/guesthouse/pull/366) it added Android machines as a
preview on Linux hosts. Each machine boots Guesthouse's own build of LineageOS 24
(Android 17, `virtio_x86_64`) over QEMU's virtio GPU — OpenGL ES 3.2 through virgl and
Vulkan through Venus — with an optional microG toggle passed from the app via SMBIOS. Its
[Android notes](https://github.com/ruxnhq/guesthouse/blob/main/docs/android.md) and PR
summary report testing on an NVIDIA RTX 5090 and an AMD Radeon 610M, including an
ARM64-only GLES app and an ARM64 binary launched from the shell.

What stands out for us is how it integrates the translator. Guesthouse is the first
downstream project we have seen pulling directly from
[`DigitalisX64/digitalis_prebuilts`](https://github.com/DigitalisX64/digitalis_prebuilts)
instead of syncing and compiling `binary_translation` from source: its
[`android/build.sh`](https://github.com/ruxnhq/guesthouse/blob/main/android/build.sh)
downloads `digitalis-prebuilts-android17-2026-11-23-5d66dd11.tar.gz`, checks its SHA-256,
and inherits `digitalis-prebuilts.mk` into its vendor layer.

Reading that script is useful feedback on our prebuilt layout. To drop our archive into a
LineageOS 24 tree, Guesthouse had to rewrite `LOCAL_PATH` in `digitalis-prebuilts.mk` for
`inherit-product-if-exists`, hand four shared config files (`etc/ld.config.arm64.txt`,
`etc/binfmt_misc/arm64_dyn`, `etc/binfmt_misc/arm64_exe` and `etc/init/berberis.rc`) back
to the tree's existing `binary_translation` modules so each path has one owner, and enable
`BUILD_BROKEN_DUP_RULES` and `BUILD_BROKEN_ELF_PREBUILT_PRODUCT_COPY_FILES` in
`BoardConfig.mk`. Those are packaging seams we can clean up on our side.

Android guests in Guesthouse are still marked Preview and run on Linux hosts only;
Windows host support, shared folders and in-place image upgrades are listed as unfinished.

## Backporting Digitalis to Android 15

### Open Mobile Emulator: a Windows WHPX guest on API 35

[Open Mobile Emulator](https://github.com/115dkk/Open-Mobile-Emulator) is an open-source
Windows emulator for `arm64-v8a` mobile games built from a custom WHPX-accelerated QEMU
and an x86_64 Bliss OS guest. Its user-facing pre-releases (`v0.1.4`) still rely on Bliss
OS's built-in bridge, while its `P2` work tests an opt-in `OME_TRANSLATOR=digitalis` path
that compiles Digitalis (pinned at `f5f1c90b`, our Android 16 QPR2 branch) inside an
Android 15 (`android-15.0.0_r14`) tree.

<figure class="post-figure">
  <img src="https://raw.githubusercontent.com/115dkk/Open-Mobile-Emulator/main/docs/evidence/P2/p2d-game-title.png"
       alt="Trickcal Revive running on Open Mobile Emulator's experimental Android 15 Digitalis image, showing the animated title scene and Korean update prompt"
       loading="lazy">
  <figcaption>Trickcal Revive (an <code>arm64-v8a</code> Unity 6 build) reaching its title
  screen and update prompt on Open Mobile Emulator's experimental Android 15 image with
  Digitalis and user-assembled GApps. From
  <a href="https://github.com/115dkk/Open-Mobile-Emulator/blob/main/docs/evidence/P2/p2d-game-title.png">the Open Mobile Emulator repository</a>.</figcaption>
</figure>

Their build and crash records
([`digitalis-api35-build.md`](https://github.com/115dkk/Open-Mobile-Emulator/blob/main/docs/evidence/P2/digitalis-api35-build.md)
and
[`trickcal-digitalis-api35.md`](https://github.com/115dkk/Open-Mobile-Emulator/blob/main/docs/evidence/P2/trickcal-digitalis-api35.md))
document three AOSP release-boundary gaps they had to bridge to get a real Unity 6 game
past startup on API 35:

- **Android 15 bionic and generator compatibility:** porting the `libm` proxy and guest
  stubs (`expf`, `powf`) onto API 35 bionic and fixing a Python 3.11 syntax error in the
  code-generation scripts (seven patches total), yielding all 74 upstream artifact paths
  and passing their `hello_arm64` and `arm64-probe` smoke tests in a live WHPX boot.
- **Explicit `JNIEnv*` proxy signatures:** Android 15's `native_bridge_support` still
  declared `AAssetManager_fromJava` as taking `void*` arguments instead of `JNIEnv*`, so
  Digitalis skipped `ToHostJNIEnv` conversion and segfaulted inside
  `art::JNI::GetLongField`. Backporting AOSP's explicit `JNIEnv*` proxy regeneration
  (15 headers, 25 symbols) got the game into `IL2CPP: JNI_OnLoad`.
- **NativeBridge v8 in Android 15 ART:** cross-classloader `RegisterNatives` calls from
  `libswappywrapper.so` left the guest ARM64 function pointer unwrapped, causing
  `art_jni_trampoline` to jump directly into AArch64 code. Backporting
  `isNativeBridgeFunctionPointer` (NativeBridge interface v8) into Android 15 ART resolved
  that crash; paired with user-assembled GApps and a host minigbm YUV patch, the game
  reached its title screen.

This remains an off-by-default experiment rather than the default translator in released
installers, and gameplay beyond the title and update screen has not been benchmarked on
the API 35 Digitalis ISO yet.

## An ARM64 guest inside Minecraft

### MCAndroidPhone: a QEMU Android phone mod

[MCAndroidPhone](https://github.com/zhongbai2333/MCAndroidPhone) is a standalone NeoForge
mod for Minecraft that manages a QEMU Android guest in the background and projects the
screen and touch input onto a handheld phone inside the game.

<figure class="post-figure">
  <img src="https://raw.githubusercontent.com/zhongbai2333/MCAndroidPhone/main/docs/handoff-evidence/2026-09-13/download-release/android-phone-focused.png"
       alt="A Minecraft player holding an in-game smartphone displaying the LineageOS welcome screen"
       loading="lazy">
  <figcaption>MCAndroidPhone's in-game LineageOS phone display from its 0.2.1 release
  evidence. From
  <a href="https://github.com/zhongbai2333/MCAndroidPhone/blob/main/docs/handoff-evidence/2026-09-13/download-release/android-phone-focused.png">the MCAndroidPhone repository</a>.</figcaption>
</figure>

In open [PR #1](https://github.com/zhongbai2333/MCAndroidPhone/pull/1), the author wires
a pinned Digitalis source snapshot (`cf584216`) into an AMD64 LineageOS 23.2 image using
`prepare-digitalis.py` and builds an experimental Windows WHPX template (~31 MB larger
than their plain x86_64 image). According to the PR's
[native-bridge notes](https://github.com/zhongbai2333/MCAndroidPhone/blob/codex/windows-wsl-handoff-20260909/android/native-bridge/README.md)
and
[verification record](https://github.com/zhongbai2333/MCAndroidPhone/blob/codex/windows-wsl-handoff-20260909/docs/handoff-evidence/2026-09-13/digitalis/verification.json),
the clean image boots under WHPX, installs an `arm64-v8a`-only JNI probe APK
(`libmcphone_arm64_probe.so`, with no x86 libraries or Java fallback) through Android's
package installer with SELinux enforcing and ADB disabled, prints `ARM64 JNI PASS: 42`
([screenshot](https://github.com/zhongbai2333/MCAndroidPhone/blob/codex/windows-wsl-handoff-20260909/docs/handoff-evidence/2026-09-13/digitalis/arm64-jni-pass.png)),
and passes again after a clean power cycle.

The pull request is still open and explicitly experimental: it does not change the mod's
default image catalog, and the author notes that GLES, Vulkan, media and full game
compatibility on their virtio/VirGL stack have not been established yet.

---

Taken together, these three hit different corners of the integration surface. Guesthouse
exercises our prebuilt archive directly on LineageOS 24 and immediately surfaced concrete
packaging rough edges in `digitalis-prebuilts.mk`. Open Mobile Emulator illustrates how
much of cross-version ARM64 support lives around the translator — bionic `libm`, proxy
`JNIEnv*` signatures and ART's NativeBridge v8 hook — rather than inside instruction
translation itself. And MCAndroidPhone is a reminder that once the translator builds
cleanly into a standard x86_64 image, it can end up inside places we never anticipated.

We have not run these projects. Questions about them belong with their maintainers; if a
bug narrows down to ARM64 translation, that part is ours and we want to hear about it.
Digitalis is Apache-2.0, and that licence governs use of our code.

- Guesthouse: [github.com/ruxnhq/guesthouse](https://github.com/ruxnhq/guesthouse)
- Open Mobile Emulator: [github.com/115dkk/Open-Mobile-Emulator](https://github.com/115dkk/Open-Mobile-Emulator)
- MCAndroidPhone: [github.com/zhongbai2333/MCAndroidPhone](https://github.com/zhongbai2333/MCAndroidPhone)
  ([PR #1](https://github.com/zhongbai2333/MCAndroidPhone/pull/1))
- Digitalis prebuilts: [github.com/DigitalisX64/digitalis_prebuilts](https://github.com/DigitalisX64/digitalis_prebuilts)
- Digitalis source: [github.com/DigitalisX64](https://github.com/DigitalisX64)

## Names and trademarks

Digitalis is not affiliated with, endorsed by or sponsored by any of the companies or
projects named in this post, and nothing here is a claim on their names or their software.

- Android is a trademark of Google LLC.
- Windows is a trademark of Microsoft Corporation.
- Minecraft is a trademark of Mojang Synergies AB.
- Linux is a registered trademark of Linus Torvalds in the U.S. and other countries.
- OpenGL and Vulkan are registered trademarks of The Khronos Group Inc.
- NVIDIA is a trademark of NVIDIA Corporation; AMD and Radeon are trademarks of Advanced
  Micro Devices, Inc.
- Unity is a trademark of Unity Technologies or its affiliates.
- LineageOS, QEMU, Bliss OS, microG and Trickcal Revive are the marks of their respective
  projects or owners.
- Any other product or company name used here is used only to identify the thing it names.
