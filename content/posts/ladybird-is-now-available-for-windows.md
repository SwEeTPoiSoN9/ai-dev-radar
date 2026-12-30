---
title: "Ladybird Arrives on Windows: Architecture, Porting Feats, and the Independent Engine"
date: 2026-12-30T18:49:01Z
slug: "ladybird-is-now-available-for-windows"
description: "Ladybird's independent browser engine officially lands on Windows. Explore its native Win32 port, multi-process architecture, and current alpha state."
tags: ["AI", "Open Source", "Developer Tools"]
draft: false
---

The web platform has spent the better part of a decade consolidating into an effective duopoly. Rendering on modern desktop computers is overwhelmingly handled by Google’s Blink (powering Chromium, Edge, Brave, and Electron runtimes) or Apple’s WebKit (Safari), with Mozilla’s Gecko standing as the sole legacy alternative. 

The arrival of the Ladybird alpha build on Windows marks a crucial development in systems programming and open web infrastructure. Started by Andreas Kling as an offshoot of SerenityOS and now backed by the non-profit Ladybird Browser Initiative, the project is building a modern, standards-compliant web browser entirely from scratch. Crucially, it reuses no code from Blink, WebKit, or Gecko. 

Bringing this code base to Windows transitions Ladybird from a Unix-centric research project into a genuinely portable platform engine, expanding its exposure to the world's largest desktop development environment.

---

## Key Technical Features & Architecture

Ladybird is not a simple UI wrapper around an existing rendering core. It implements a complete vertical stack: its own HTML and CSS parser (`LibWeb`), JavaScript virtual machine (`LibJS`), custom rasterizer and font abstraction layer (`LibGfx`), and multi-process networking harness (`LibHTTP`/`RequestServer`).

```
+-----------------------------------------------------------+
|                   Ladybird UI Process                     |
|            (Native Win32 / Qt / Swift UI Layer)           |
+-----------------------------+-----------------------------+
                              | IPC (Named Pipes / Handles)
       +----------------------+----------------------+
       |                                             |
+------v--------------------+                 +------v--------------------+
|  WebContent Process #1    |                 |  WebContent Process #2    |
|  - LibWeb (DOM / Layout)  |                 |  - LibWeb (DOM / Layout)  |
|  - LibJS (Bytecode / VM)  |                 |  - LibJS (Bytecode / VM)  |
|  - LibGfx (Rasterizer)    |                 |  - LibGfx (Rasterizer)    |
+-------------+-------------+                 +-------------+-------------+
              |                                             |
              +----------------------+----------------------+
                                     | IPC
                              +------v--------------------+
                              |   RequestServer Process   |
                              |   - TLS (BoringSSL)       |
                              |   - HTTP/1.1 & HTTP/2     |
                              |   - Cache Management      |
                              +---------------------------+
```

### Process Isolation and IPC on Windows

On Linux and macOS, Ladybird relies on standard POSIX primitives: `fork()`, `exec()`, `socketpair()`, and Unix domain sockets to orchestrate its multi-process isolation model. Windows lacks native POSIX semantics, making a direct port impossible without architecture-level adjustments:

* **Process Spawning:** Ladybird replaces POSIX process hierarchies with native Win32 process creation APIs (`CreateProcessW`). Renderer and network processes launch as independent child processes rather than forks.
* **IPC Transport:** Unix domain sockets are replaced with Win32 Named Pipes or duplex anonymous pipe handles passed across process boundaries during initialization.
* **Sandboxing Foundation:** Security boundaries on Windows increasingly rely on Windows Job Objects and restricted security tokens. While the Windows alpha is in its early stages, the underlying process model establishes clean separations: the UI orchestration process, the network service (`RequestServer`), and tab-specific renderer instances (`WebContent`). A crash or memory corruption in `WebContent` does not bring down the main user interface.

### Rendering and Text Rasterization

Rendering cross-platform web content requires abstracting operating-system-specific graphics subsystems. Ladybird approaches this via `LibGfx`:

* **Font Engine:** Text shaping relies on HarfBuzz, while font management and glyph rasterization use FreeType or DirectWrite interfaces under Windows. This prevents font-metric discrepancies when running the same CSS layout passes across operating systems.
* **Compositing and Presentation:** Ladybird builds its own display lists inside `LibWeb`, which `LibGfx` processes into bitmap surfaces. On Windows, these rendered frames are blitted directly to native Win32 windows or handled via modern compositing surfaces depending on the GUI frontend configuration.

### JavaScript Execution via LibJS

Unlike Chrome’s V8 or Safari’s JavaScriptCore, Ladybird uses `LibJS`, a clean-room ECMAScript implementation written to track the TC39 standard:

* **Bytecode VM:** `LibJS` parses source text into an Abstract Syntax Tree (AST), performs static analysis and scope allocation, and compiles scripts into bytecode executed by a register-based virtual machine.
* **Garbage Collection:** It employs a precise, mark-and-sweep garbage collector. Cell allocators manage JavaScript objects, while reference loops across the DOM and the JS runtime are resolved through unified heap tracing.
* **No JIT (Yet):** Ladybird on Windows currently avoids dynamic Just-In-Time (JIT) compilation. This simplifies multi-platform portability and eliminates a massive vector of exploitation, albeit at the expense of peak single-thread execution speed in heavy single-page applications.

### Language Transition: Modern C++ and Swift

Ladybird is actively undergoing a gradual transition from modern C++20/C++23 to Swift for high-level components and newer subsystems. Swift's support for Windows has matured significantly, allowing the Ladybird team to link Swift code and C++ libraries seamlessly through bidirectional interoperability. This mixed-language design gives developers safe systems code without sacrificing native Win32 API access.

---

## Comparison of Independent Engines

The following table evaluates Ladybird against the dominant production browser engines across critical engineering metrics:

| Metric | Ladybird (LibWeb / LibJS) | Chromium (Blink / V8) | Gecko (Gecko / SpiderMonkey) |
| :--- | :--- | :--- | :--- |
| **Ease of Local Build** | **High:** Standard CMake, Ninja, and Clang toolchain; small repo footprint; minimal dependencies. | **Low:** Requires `depot_tools`, custom Python toolchains, and tens of gigabytes of disk/RAM. | **Moderate:** Requires `mach`, Rust, Python, and a dedicated multi-gigabyte build environment. |
| **Architectural Independence** | **Complete:** Clean-room implementation; zero code shared with legacy commercial engines. | **Forked Origin:** Fork of WebKit (2013), deeply coupled to Google’s software ecosystem. | **Historical Legacy:** Decades-old codebase undergoing steady rewrites into Rust (Servo components). |
| **Performance Profile** | **Early Stage:** Bytecode interpreter without JIT; moderate rendering latency on complex pages. | **Industry Baseline:** Multi-tier optimizing JIT compilers (Sparkplug, Maglev, TurboFan); GPU-accelerated compositing. | **High:** Advanced JIT (Warp, IonMonkey); WebRender GPU-based display list pipeline. |
| **Governance & License** | **Non-Profit:** BSD 2-Clause; funded by independent donors and public sponsorships. | **Corporate:** BSD-style / Apache 2.0; steered primarily by Google project managers. | **Corporate / Foundation:** MPL 2.0; managed by Mozilla Corporation. |
| **Primary Use Case** | Systems research, independent web preservation, embedded lightweight browsing. | Mass-market browsing, enterprise web app delivery, desktop application runtimes (Electron). | Privacy-focused consumer browsing, alternative standard-setting platform. |

---

## Getting Started with the Windows Alpha

To evaluate Ladybird on Windows, developers can either download the experimental alpha releases from the official site or compile the project from source using LLVM and CMake.

### Prerequisites

* Windows 10/11 (64-bit, x86_64 or ARM64)
* Visual Studio 2022 (with "Desktop development with C++" workload installed)
* Clang/LLVM 18 or newer (Visual Studio's `clang-cl` or standard LLVM toolchain)
* CMake 3.25+ and Ninja
* Git for Windows
* Python 3.10+

### Step-by-Step Build Pipeline

1. **Clone the Repository:**
   ```powershell
   git clone --depth=1 https://github.com/LadybirdBrowser/ladybird.git
   cd ladybird
   ```

2. **Configure with CMake and Ninja:**
   Launch the **x64 Native Tools Command Prompt for VS 2022** to ensure the environment variables for Windows headers and linkers are set properly. Run the configuration step targeting Clang:

   ```powershell
   cmake -B build -G Ninja `
     -DCMAKE_C_COMPILER=clang-cl `
     -DCMAKE_CXX_COMPILER=clang-cl `
     -DCMAKE_BUILD_TYPE=Release
   ```

3. **Compile the Binaries:**
   ```powershell
   ninja -C build
   ```
   *Note: Compilation times range from 5 to 20 minutes depending on your core count, which is drastically faster than compiling Chromium.*

4. **Launch the Browser:**
   Once compilation finishes, run the main UI executable directly from the build artifacts:
   ```powershell
   .\build\bin\Ladybird.exe https://example.com
   ```

Developers debugging specific components can invoke standalone tools directly, such as the `js` shell to run raw ECMAScript files through `LibJS`, or run test suites using:
```powershell
ctest --test-dir build --output-on-failure
```

---

## Limitations and Trade-offs

Reaching an alpha state on Windows is an impressive milestone, but the release has distinct operational limitations that prevent it from functioning as a daily driver browser today:

* **No WebAssembly or JIT Acceleration:** Complex applications like Google Maps, Figma, or heavy client-side applications will exhibit high frame drops and slow script execution. WebAssembly support remains partial and lacks optimized compilation.
* **Incomplete Web Platform Tests (WPT) Coverage:** Ladybird's CSS engine has made massive progress in flexbox, modern grid, and box alignment, but fails edge-case tests involving complex CSS transforms, sticky positioning models, and emerging responsive syntax (such as full CSS Container Queries).
* **Absence of DRM and Media Codecs:** Streaming services like Netflix, Spotify, or Disney+ will not run. Ladybird intentionally avoids proprietary Digital Rights Management (Widevine) modules, and its media pipeline for H.264/AV1 relies on whatever minimal platform or bundled decoders are plumbed through at any given time.
* **Early Sandboxing Implementation:** The Windows port does not yet feature the deep OS-level sandboxing present in production Chromium or Edge installations. Memory safety relies largely on C++ hygiene, modern bounds-checking wrappers, and ongoing Swift integrations rather than locked-down AppContainers.

---

## Frequently Asked Questions (FAQ)

### Is Ladybird based on Chromium, Blink, or Electron?
No. Ladybird is written entirely from scratch. Its engine (`LibWeb`), its JavaScript interpreter (`LibJS`), and its network layer are original software components. It does not use Google's Blink, Apple's WebKit, or Mozilla's Gecko.

### Can Ladybird on Windows install Chrome or Firefox extensions?
Not at this time. Support for the WebExtensions API requires extensive IPC plumbing, permissions architectures, and browser chrome management APIs. The Ladybird team is currently prioritizing core standards compliance (HTML5, CSS3, ECMAScript) before addressing third-party extension runtimes.

### Why is Ladybird adopting Swift alongside C++?
The development team decided to adopt Swift for newer browser subsystems to improve memory safety without paying the compile-time or ergonomics penalties sometimes encountered when integrating Rust into existing C++ object models. Swift features seamless bidirectional interoperability with C++, making it well-suited for gradual, file-by-file adoption across the Windows, Linux, and macOS trees.

## Related Technical Guides
- [Removing a fraud prevention test from Claude](/posts/removing-a-fraud-prevention-test-from-claude/)
- [Google says attacker copied Gemini 4 Hydrogen and Carbon code](/posts/google-says-attacker-copied-gemini-4-hydrogen-and-carbon-code/)
- [A 26-year-old glibc bug that gives you root without a password](/posts/a-26-year-old-glibc-bug-that-gives-you-root-without-a-password/)
- [Beating Neural Nets with Code](/posts/beating-neural-nets-with-code/)
