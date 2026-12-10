---
title: "Running iOS on Android: Architecture and Mechanics of the iDroid Project"
date: 2026-12-10T08:38:41Z
slug: "run-ios-27-as-an-app-on-android"
description: "Explore the architecture of tiann's iDroid project, executing iOS runtimes inside an Android application using AVF, Mach-O loaders, and Vulkan."
tags: ["AI", "Open Source", "Developer Tools"]
draft: false
---

Bridging the divide between Apple's Darwin ecosystem and the Linux-based Android platform has historically required dual-boot configurations, physical tethering, or remote cloud emulation instances. The open-source `tiann/iDroid` repository takes an alternative route: launching an iOS runtime instance directly inside a standard Android application process. 

Engineered by Weishu (tiann)—widely known within the mobile security engineering community for projects such as KernelSU and VirtualXposed—the project investigates execution boundaries on modern ARM64 hardware. By taking advantage of hardware-assisted virtualization on Android, Mach-O binary translation, and cross-platform graphics shims, iDroid makes it possible to boot an iOS root filesystem and user-space environment without replacing the host operating system.

---

## Executive Overview

Mobile virtualization has shifted dramatically over the past few Android releases. With the introduction of the Android Virtualization Framework (AVF) and protected KVM (pKVM), production Android devices now ship with enterprise-grade hypervisor capabilities exposed via standard system interfaces.

iDroid packages an iOS guest system into an isolated container that runs as an unprivileged or semi-privileged Android app. For reverse engineers, security researchers, and systems developers, this project eliminates the need for expensive physical test farms or dedicated Apple developer hardware for specific non-proprietary tasks. Instead of cross-compiling high-level business logic or mocking frameworks on a host workstation, developers can analyze binaries, inspect memory layouts, and observe iOS user-space behaviors directly on commodity Android flagships.

```
+-----------------------------------------------------------+
|                   Android Application UI                  |
|                 (SurfaceView / InputQueue)                |
+-----------------------------------------------------------+
                             |
+-----------------------------------------------------------+
|              iDroid Orchestration & JNI Layer             |
+-----------------------------------------------------------+
         |                                         |
+-------------------+                     +-----------------+
|   AVF / pKVM      |                     | Graphics Shim   |
|   Virtual Machine |                     | (MSL -> SPIR-V) |
+-------------------+                     +-----------------+
         |                                         |
+-----------------------------------------------------------+
|        Darwin User Space (dyld, launchd, CoreFoundation)  |
+-----------------------------------------------------------+
```

---

## Key Technical Features & Architecture

iDroid does not rely on a traditional monolithic emulator like QEMU. Because both the host (modern Android) and guest (iOS) target the ARM64-A (AArch64) architecture, guest instructions run bare-metal on the physical CPU cores, avoiding dynamic binary recompilation (DBR) penalties.

### 1. AVF and KVM-Backed Guest Isolation
iDroid hosts the Darwin kernel and low-level system services inside a lightweight VM managed by Android’s native hypervisor infrastructure:
* **Direct vCPU Scheduling:** Virtual CPUs map directly to host physical cores, allowing the host Linux kernel to schedule iOS threads without emulation overhead.
* **Stage-2 Translation:** Memory paging uses ARM Stage-2 address translation tables, isolating the guest OS memory space while preserving read/write speeds near native bare-metal throughput.
* **Virtual GIC & Timer Routing:** Interrupts from synthetic devices are routed through the ARM Generic Interrupt Controller (GICv3/v4), ensuring accurate timer interrupts for Darwin’s Mach scheduling loops.

### 2. Mach-O Loader and Darwin System Call Interception
Running the Darwin user space involves handling binaries compiled for Mach-O rather than standard Linux ELF formats:
* **Custom Dynamic Linker (`dyld` shim):** iDroid provides an auxiliary loader that parses Mach-O headers, maps load commands (`LC_SEGMENT_64`), resolves external binding symbols, and configures thread-local storage (TLS) according to Apple's ABI conventions.
* **Mach Message Routing:** Systems services on iOS depend on Mach IPC rather than Unix sockets or Android Binder. iDroid implements a fast user-space Mach port multiplexer that routes messages between synthetic `launchd` instances and associated system daemons.
* **BSD/Mach Syscall Mapping:** Syscalls that deviate from the POSIX specification (such as `bsdthread_create`, `workq_kernreturn`, and Mach traps) are intercepted at the hypervisor boundary and resolved via synthetic Darwin drivers.

### 3. Graphics Composition: Metal to Vulkan Translation
iOS relies strictly on Metal for system-wide rendering through QuartzCore and CoreAnimation. To output frames to an Android `SurfaceView`, iDroid includes an inline shader and command translation layer:
* **Command Buffer Interception:** Metal command encoders (`MTLRenderCommandEncoder`) are intercepted and translated into corresponding Vulkan 1.3 command buffers.
* **MSL to SPIR-V Compilation:** Metal Shading Language (MSL) intermediate representations are converted on the fly to SPIR-V using a specialized frontend, then submitted directly to the host Adreno or Immortalis GPU driver.
* **Zero-Copy Surface Export:** Rendered framebuffers are bound to Android `HardwareBuffer` primitives (gralloc buffers), allowing zero-copy presentation directly through the Android `SurfaceFlinger` pipeline.

### 4. Hardware I/O and Peripheral Passthrough
* **Touch Event Normalization:** Android input events (`MotionEvent`) are serialized into synthetic IOHID events and pushed into the guest’s `IOHIDFamily` subsystem.
* **Virtual Block Devices:** Disk images containing the APFS or HFS+ root filesystems are surfaced through a high-performance `virtio-blk` backend mounted over sparse files stored within the application's private sandbox directory (`/data/data/`).

---

## Comparison Table

| Metric / Dimension | iDroid | Corellium | Darling Project |
| :--- | :--- | :--- | :--- |
| **Primary Target** | Android (ARM64) | Cloud / Enterprise Virtualization | Linux Desktop (x86_64 / ARM64) |
| **Ease of Use** | Moderate; packaged as an APK/AAB | High; turnkey web UI and API | Complex; CLI-only with source builds |
| **Performance** | High; near-native CPU execution via AVF | High; dedicated enterprise bare-metal | Variable; syscall-level emulation on host |
| **Pricing / License** | Open Source (GPL/Apache components) | Proprietary Commercial SaaS | Open Source (GPL v3) |
| **Best Use Case** | On-device mobile security auditing & testing | Scalable enterprise CI/CD & fuzzing | Headless CLI testing & macOS tooling on Linux |

---

## Practical Implementation: Workflow

Setting up the project requires an ARM64 Android device running Android 14 or higher with KVM access enabled in the vendor kernel (for example, Google Pixel 7 or later with AVF permissions enabled via developer settings or root access).

```
Host Device Setup
       │
       ▼
Clone & Build iDroid (Gradle + NDK)
       │
       ▼
Extract Decrypted Darwin RootFS (IPSW)
       │
       ▼
Package into APFS/Raw Disk Image
       │
       ▼
Deploy APK & Stream Image to App Data
       │
       ▼
Launch iDroid Virtualization Harness
```

### 1. Build the APK Harness
Clone the repository and compile the native components using the Android NDK (r26 or newer):

```bash
git clone https://github.com/tiann/iDroid.git
cd iDroid
git submodule update --init --recursive
./gradlew assembleDebug
```

The build script compiles the C/C++ core containing the Mach-O loader, the Vulkan graphics translation hooks, and the JNI bridge that speaks to Android’s `VirtualizationService`.

### 2. Disk Image Preparation
Obtain an unencrypted root filesystem from a research IPSW. Mount, convert, and sparse the image to fit onto the Android internal storage:

```bash
# Extract the rootfs DMG from the IPSW package
unzip -q iPhone_Universal_Research.ipsw *.dmg

# Convert DMG to a raw image compatible with virtio-blk
qemu-img convert -O raw RootFileSystem.dmg idroid_rootfs.img

# Push image to the device's internal storage
adb push idroid_rootfs.img /data/local/tmp/idroid_rootfs.img
```

### 3. Launching via the Application Interface
1. Install the built `iDroid.apk` on the target Android device via `adb install`.
2. Move the `idroid_rootfs.img` into the app's isolated context:
   ```bash
   adb shell "run-as org.tiann.idroid cp /data/local/tmp/idroid_rootfs.img files/"
   ```
3. Open the **iDroid** application from the Android launcher.
4. Set memory allocation parameters (minimum recommended: 4096 MB RAM, 4 vCPUs).
5. Tap **Initialize Runtime**. The app will instantiate the hypervisor context, initialize the virtio devices, hand execution to the Darwin bootstrap loader, and display the initialized output within the embedded surface.

---

## Limitations and Trade-offs

While the project demonstrates significant systems engineering milestones, running iOS within an Android application container comes with hard constraints:

* **No Apple Hardware Enclave (SEP):** The Secure Enclave Processor cannot be emulated accurately without hardware-level secret keys. Consequently, biometric authentication (Face ID/Touch ID), hardware-backed keychain access, and FairPlay DRM services will fail or fall back to stubbed mock responses.
* **Apple Silicon Feature Divergence:** Apple’s ARM64 cores implement custom proprietary instructions (such as AMX for matrix operations and unique memory consistency modes for JavaScriptCore optimization). Android devices running standard ARM Cortex or Qualcomm Oryon cores will trap or panic if user space attempts to call these unmapped silicon-specific primitives.
* **Proprietary Framework Stubs:** Many high-level private frameworks (such as SpringBoard subsystems, CoreMedia hardware decoders, and cellular baseband links) cannot be redistributed legally. The guest environment operates largely in an experimental developer state unless furnished with proprietary binaries by the end-user.
* **Thermal Throttling & Memory Footprint:** Running both the Android runtime (ART) alongside an isolated Darwin subsystem puts acute strain on unified mobile RAM. A system with less than 12 GB of LPDDR5X RAM will experience background task eviction from the Android Low Memory Killer (LMK).

---

## Frequently Asked Questions

### Can this setup run proprietary App Store apps out of the box?
No. Standard iOS App Store applications are wrapped in FairPlay DRM, requiring encryption keys and receipt validation tied directly to valid Apple hardware certificates and the Secure Enclave. Only decrypted research binaries, enterprise internal builds, or self-signed open-source applications can execute inside this environment.

### Does running iDroid require rooting the host Android phone?
Not necessarily. On devices shipping with standard Android 14+ that fully support the Android Virtualization Framework (such as Tensor-powered Pixels), iDroid can run via standard non-root virtualization APIs. However, accessing custom custom GPU compute profiles or overriding low-level pKVM constraints typically requires elevated (root/KernelSU) privileges.

### How does performance compare to running apps natively on an iPhone?
Pure CPU performance for standard logic operations is fast—often hitting 85% to 95% of native speeds because instructions execute without dynamic translation. However, GPU-intensive operations, specifically apps utilizing complex Metal 3 compute shaders, will see a performance hit due to the overhead of translation to Vulkan.

## Related Technical Guides
- [OpenSSH adds support for composite ML-DSA 87 / ECDSA p384](/posts/openssh-adds-support-for-composite-ml-dsa-87-ecdsa-p384/)
- [Allstate CEO: widespread tech outage was 'necessary' and done 'intentionally'](/posts/allstate-ceo-widespread-tech-outage-was-necessary-and-done-intent/)
- [After the Lead Detonation in Iowa](/posts/after-the-lead-detonation-in-iowa/)
- [Theta. The first foundation model of neural networks](/posts/theta-the-first-foundation-model-of-neural-networks/)
