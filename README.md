# 🌐 Best Cross-OS Compatibility

> A curated list of the best **translation layers**, **emulators**, **static recompilers**, **containers**, and **virtual machines** for running apps and games from **any OS on any OS** — covering **Linux, Unix, BSD, Windows, macOS, Android, iOS, PlayStation, Xbox, Nintendo, and Sega**.

Whether you're a gamer, a developer, a reverse engineer, or someone who just needs *that one* app from another platform, this guide covers the best way to run it without switching hardware.

---

## 🧭 Method Legend

| Tag | Meaning |
|-----|---------|
| **Translation Layer** | Runs guest binaries natively on the host CPU by translating syscalls/APIs (e.g., Wine, Linuxulator, iDroid, AnyPS5, XWine1, nxnative). Near-native speed. |
| **Recompilation** | Statically translates or relinks a binary into a native executable for modern platforms (e.g., N64Recomp, XenonRecomp, PS2Recomp, AnyPS5 relinker). |
| **Emulation** | Simulates guest hardware (CPU/GPU/peripherals) in software or via JIT (e.g., RPCS3, Dolphin, Eglantine, QEMU, Box64). |
| **Container / VM** | Runs a guest userland or full kernel inside namespaces or a hypervisor (e.g., Waydroid, WSL 2, KVM, Parallels, UTM). |

---

## 🗺️ Master Host × Guest Matrix

| Guest ↓ / Host → | 🐧 Linux | 🪟 Windows | 🍎 macOS | 🤖 Android | 📱 iOS | 😈 BSD / Unix |
|---|---|---|---|---|---|---|
| **🪟 Windows** | Wine / Proton / Bottles / WinApps | Native | CrossOver / Sikarugir / Parallels | Winlator / MiceWine / Mobox | UTM | Wine / bhyve |
| **🐧 Linux** | Native | WSL 2 / MSYS2 / Cygwin | ELFuse / Docker / UTM | Termux / `proot-distro` / AVF | iSH / a-Shell / UTM | Linuxulator / `compat_linux` / LX Zones |
| **🍎 macOS** | Darling / OSX-KVM | Darling (WSL) / VM | Native | Experimental (QEMU / VM) | Henge / UTM | bhyve / QEMU |
| **🤖 Android** | Waydroid / ATL | WSABuilds / Play Games PC | BlueStacks Air / MuMu / AVD | Native | Husk / Andarium | Linuxulator + Waydroid / VM |
| **📱 iOS** | touchHLE (32-bit) | touchHLE (32-bit) | Native (Apple Silicon) / PlayCover / touchHLE | iDroid / touchHLE | Native | — |
| **😈 BSD / Unix** | QEMU / `plan9port` / HyClone | WSL 2 / QEMU | `plan9port` / UTM | Termux + QEMU | UTM | Native |
| **🎮 PlayStation** | DuckStation / PCSX2 / RPCS3 / shadPS4 / AnyPS5 / KytyPS5 / prosper / PPSSPP / Vita3K | Same as Linux + PS2Recomp | DuckStation / PCSX2 / RPCS3 / shadPS4 / KytyPS5 / PPSSPP | DuckStation / PPSSPP / Vita3K / NetherSX2 | PPSSPP / RetroArch / Husk (PS4) | FreeBSD builds (RPCS3 / shadPS4 / RetroArch / PPSSPP) |
| **🟢 Xbox** | xemu / Xenia / XenonRecomp / PengVIn / XValkyrie / XWine1 (Wine) | xemu / Xenia / XenonRecomp / XWine1 / WinDurango / XCL / XValkyrie / OpenEra / AnyBox / XSEmu / Coroq / Kelvaroq / VODKA | xemu / XenonRecomp / MacBox GDK / Palmera / WinMac / VODKA macOS / MetalVI | xemu (experimental) / XWine1 (via Wine) | — | xemu / QEMU |
| **🍄 Nintendo** | Dolphin / Cemu / Ryubing / Eden / Eglantine / Lichii / oboromi / Azahar / N64Recomp | Same as Linux | Dolphin / Cemu / Ryubing / Eden / Eglantine / Lichii / nxnative / Azahar | Dolphin / Eden / Eglantine / Banana Native / Swap2-Native / Azahar / melonDS / mGBA | Delta / Provenance / DolphiniOS / nxnative | FreeBSD builds (Eden / Dolphin / RetroArch) |
| **🦔 Sega** | Flycast / Ymir / ares / BlastEm | Flycast / Ymir / ares / BlastEm | Flycast / Ymir / ares | Flycast / RetroArch | Flycast / Provenance / RetroArch | Ymir / Flycast / RetroArch |

---

## 📑 Table of Contents

- [🪟 Windows Apps on Other OSes](#-windows-apps-on-other-oses)
  - [On Linux](#windows-on-linux)
  - [On macOS](#windows-on-macos)
  - [On Android](#windows-on-android)
  - [On iOS](#windows-on-ios)
  - [On BSD](#windows-on-bsd)
  - [Legacy Windows (Win16 & DOS)](#legacy-windows-win16--dos)
- [🐧 Linux Apps on Other OSes](#-linux-apps-on-other-oses)
  - [On Windows](#linux-on-windows)
  - [On macOS](#linux-on-macos)
  - [On Android](#linux-on-android)
  - [On iOS](#linux-on-ios)
  - [On BSD & Unix](#linux-on-bsd--unix)
- [🍎 macOS Apps on Other OSes](#-macos-apps-on-other-oses)
  - [On Linux & Windows](#macos-on-linux--windows)
  - [On iOS](#macos-on-ios)
  - [Classic Mac OS (System 1–9)](#classic-mac-os-system-19)
- [🤖 Android Apps on Other OSes](#-android-apps-on-other-oses)
  - [On Linux](#android-on-linux)
  - [On Windows](#android-on-windows)
  - [On macOS](#android-on-macos)
  - [On iOS](#android-on-ios)
- [📱 iOS Apps on Other OSes](#-ios-apps-on-other-oses)
  - [On Android](#ios-on-android)
  - [On macOS](#ios-on-macos)
  - [On Windows & Linux](#ios-on-windows--linux)
- [😈 BSD & Unix Compatibility](#-bsd--unix-compatibility)
- [🎮 PlayStation (PS1 · PS2 · PS3 · PS4 · PS5 · PSP · Vita)](#-playstation-ps1--ps2--ps3--ps4--ps5--psp--vita)
- [🟢 Xbox (Original · 360 · One · Series X|S)](#-xbox-original--360--one--series-xs)
- [🍄 Nintendo (NES → Switch 2 · GB → 3DS)](#-nintendo-nes--switch-2--gb--3ds)
- [🦔 Sega (Master System · Genesis · Saturn · Dreamcast)](#-sega-master-system--genesis--saturn--dreamcast)
- [🔄 Cross-Architecture Translators & Universal Frontends](#-cross-architecture-translators--universal-frontends)
- [⚡ Quick Recommendations](#-quick-recommendations)
- [⚖️ Legal & Ethical Note](#-legal--ethical-note)
- [🤝 Contributing](#-contributing)
- [🔗 Related Awesome Lists](#-related-awesome-lists)

---

## 🪟 Windows Apps on Other OSes

### Windows on Linux

#### Translation Layers
| Tool | Type | Description | Link |
|------|------|-------------|------|
| **Wine** | Translation Layer | The foundation of Windows compatibility on Unix-like OSes — translates Win32/Win64 API calls natively. | [Download](https://gitlab.winehq.org/wine/wine/-/wikis/Download) |
| **Winetricks** | Helper | Installs missing DLLs, fonts, and Visual C++/.NET runtimes into Wine prefixes. | [GitHub](https://github.com/Winetricks/winetricks) |
| **Proton** | Translation Layer | Valve's Wine fork bundled with DXVK, VKD3D-Proton, and gaming patches. | [GitHub](https://github.com/ValveSoftware/Proton) |
| **ProtonTricks** | Helper | Winetricks tailored for Steam Proton prefixes. | [Flathub](https://flathub.org/en/apps/com.github.Matoking.protontricks) · [GitHub](https://github.com/Matoking/protontricks) |

#### Launchers, Managers & Seamless VMs
| Tool | Type | Description | Link |
|------|------|-------------|------|
| **Bottles** | Manager | Friendly GTK app for managing isolated Wine prefixes ("bottles") with per-app tweaks and Flatpak support. | [usebottles.com](https://usebottles.com/) |
| **Lutris** | Launcher | All-in-one game manager for Wine, Proton, and console emulators. | [lutris.net](https://lutris.net/) |
| **Heroic Games Launcher** | Launcher | Open-source launcher for Epic Games, GOG, and Amazon Games with built-in Wine/Proton management. | [GitHub](https://github.com/Heroic-Games-Launcher/HeroicGamesLauncher) |
| **WinBoat** | Container / VM | Runs Windows apps in a containerized Windows VM and integrates windows into your Linux desktop. | [winboat.app](https://www.winboat.app/) |
| **WinApps** | Container / VM | Seamlessly runs Windows apps (Microsoft Office, Adobe, etc.) via KVM/Docker/VMware as native-looking Linux windows. | [GitHub (original)](https://github.com/Fmstrat/winapps) · [GitHub (org)](https://github.com/winapps-org/winapps) |
| **CrossOver** | Commercial | CodeWeavers' polished, commercially supported Wine with official app profiles (paid, free trial available). | [codeweavers.com](https://www.codeweavers.com/crossover/) |

#### Virtual Machines & Dual Boot
- **KVM / QEMU** (`virt-manager` / **GNOME Boxes**) — Near-native performance; supports VFIO GPU passthrough for full 3D performance.
- **VMware Workstation** — Free for personal use with strong 3D acceleration.
- **VirtualBox** — Free, cross-platform, and simple to configure.
- **Dual Boot** — Maximum compatibility and native GPU/anti-cheat support at the cost of rebooting.

---

### Windows on macOS

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **CrossOver** | Translation Layer | Commercial Wine-based solution with D3DMetal/DXMT support and the best macOS app compatibility (paid, free trial). | [codeweavers.com](https://www.codeweavers.com/crossover/) |
| **Sikarugir** *(formerly Kegworks)* | Translation Layer | Free, actively maintained successor to Wineskin/Kegworks for wrapping Windows apps and games into `.app` bundles with D3DMetal/DXMT/DXVK. | [GitHub](https://github.com/Sikarugir-App/Sikarugir) |
| **Whisky** | Translation Layer | User-friendly open-source Wine + GPTK wrapper *(note: upstream development has slowed; consider Sikarugir or CrossOver for newer macOS releases)*. | [getwhisky.app](https://getwhisky.app/) · [GitHub mirror](https://github.com/ybmeng/moonshine) |
| **PlayOnMac (POM)** | Translation Layer | Classic Wine-based launcher for Windows apps and games. | [playonmac.com](https://www.playonmac.com/) |
| **Pixel Port** | Translation Layer | Focused on running Windows Steam games on Mac. | [pixelport.gg](https://pixelport.gg/) |
| **Highball** | Translation Layer | Lightweight Wine frontend for Apple Silicon Macs. | [gethighball.com](https://gethighball.com/) |
| **Parallels Desktop** | Container / VM | Most seamless Windows 11 ARM VM on Apple Silicon with Coherence mode (paid). | [parallels.com](https://www.parallels.com/products/desktop/) |
| **VMware Fusion** | Container / VM | Free for personal use; supports Windows 11 ARM and x86 VMs. | [vmware.com](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion) |
| **UTM** | Container / VM | Free, open-source QEMU/Apple Virtualization frontend for ARM and x86 Windows VMs. | [mac.getutm.app](https://mac.getutm.app/) |

> 💡 **Apple Silicon tip:** Apple's **Game Porting Toolkit (D3DMetal)** and open-source **DXMT** translate DirectX 10/11/12 directly to Metal for dramatically better performance under Wine.

---

### Windows on Android

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **Winlator** | Translation + Emulation | Combines Wine with Box86/Box64 (and FEXCore in community forks) plus Turnip/DXVK to run x86/x64 Windows apps and games directly on Android. | [GitHub](https://github.com/brunodev85/winlator) |
| **MiceWine** | Translation + Emulation | Lightweight Wine + Box64 environment designed specifically for running Windows apps and games on Android. | [GitHub](https://github.com/KreitinnSoftware/MiceWine-Application) |
| **Mobox** | Translation + Emulation | High-performance Termux-based Wine + Box64/Box86 setup for running PC games on Android. | [GitHub](https://github.com/olegos2/mobox) |

---

### Windows on iOS

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **UTM / UTM SE** | Emulation / VM | Runs full x86/x64 and ARM Windows VMs on iPhone and iPad (UTM SE runs without JIT from the App Store; full UTM with JIT via sideloading is much faster). | [getutm.app](https://getutm.app/) |

---

### Windows on BSD

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **Wine on FreeBSD** | Translation Layer | First-class Wine package (`wine`, `wine-proton`) with WoW64 support for running 32-bit and 64-bit Windows apps directly on FreeBSD. | [FreeBSD Wiki](https://wiki.freebsd.org/Wine) |
| **bhyve** | Container / VM | FreeBSD's native type-2 hypervisor; runs Windows guests cleanly with UEFI and GPU passthrough. | [FreeBSD Handbook](https://docs.freebsd.org/en/books/handbook/virtualization/#virtualization-host-bhyve) |

---

### Legacy Windows (Win16 & DOS)

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **OTVDM (WineVDM)** | Translation Layer | Runs 16-bit Windows (Win 3.1 / Win95-era) apps natively on 64-bit Windows. | [GitHub](https://github.com/otya128/winevdm) |
| **DOSBox-X** | Emulation | Accurate DOS and Windows 3.x/9x emulator for Linux, Windows, and macOS. | [dosbox-x.com](https://dosbox-x.com/) |
| **DOSEMU2** | Container / VM | Fast virtualized DOS environment for Linux. | [GitHub](https://github.com/dosemu2/dosemu2) |

---

## 🐧 Linux Apps on Other OSes

### Linux on Windows

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **WSL 2** | Container / VM | Microsoft's official lightweight Linux VM subsystem with full GUI app (WSLg) and GPU compute support. | [Microsoft Docs](https://learn.microsoft.com/en-us/windows/wsl/install) · [Setup gist](https://gist.github.com/djibe/c60f6a055779ad89b5f84f81a2d337f7) |
| **MSYS2** | Translation Layer | Modern POSIX environment with Arch's `pacman` package manager — ideal for Unix dev tooling on Windows. | [msys2.org](https://www.msys2.org/) |
| **Cygwin** | Translation Layer | Long-standing POSIX compatibility DLL providing GNU/Linux CLI tools on Windows. | [cygwin.com](https://www.cygwin.com/) |

---

### Linux on macOS

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **ELFuse** | Translation Layer | Runs Linux ELF binaries on macOS via a syscall-translation layer. | [GitHub](https://github.com/sysprog21/elfuse) |
| **Docker / Podman / OrbStack** | Container / VM | Run Linux containers and lightweight Linux VMs seamlessly on macOS. | [docker.com](https://www.docker.com/) · [podman.io](https://podman.io/) |
| **UTM** | Container / VM | Full Linux desktop and server VMs at near-native speed on Apple Silicon. | [mac.getutm.app](https://mac.getutm.app/) |

---

### Linux on Android

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **Termux** | Native Userland | Full Linux CLI environment and package ecosystem running natively on Android's Linux kernel (no root required). | [GitHub](https://github.com/termux/termux-app) |
| **proot-distro + Termux-X11** | Container / Translation | Runs full Linux distros (Arch, Debian, Ubuntu, Fedora) with GPU-accelerated X11/Wayland desktops inside Termux. | [GitHub](https://github.com/termux/proot-distro) |
| **Android Linux Terminal (AVF)** | Container / VM | Built-in Debian VM powered by the Android Virtualization Framework on supported Android 15/16+ devices. | [Android Docs](https://source.android.com/docs/core/virtualization) |

---

### Linux on iOS

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **iSH** | Emulation + Translation | Runs an Alpine Linux shell on iOS using usermode x86 emulation and syscall translation (available on the App Store). | [GitHub](https://github.com/ish-app/ish) |
| **a-Shell** | Native Userland | Native iOS terminal providing Unix/Linux utilities, Python, Lua, C/C++ (via WebAssembly), and TeX locally. | [GitHub](https://github.com/holzschu/a-shell) |
| **UTM / UTM SE** | Emulation / VM | Boots full ARM64 or x86_64 Linux distributions on iPhone and iPad. | [getutm.app](https://getutm.app/) |

---

### Linux on BSD & Unix

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **FreeBSD Linuxulator** | Translation Layer | In-kernel Linux ABI compatibility layer that runs unmodified Linux ELF binaries natively on FreeBSD. | [FreeBSD Handbook](https://docs.freebsd.org/en/books/handbook/linuxemu/) |
| **NetBSD `compat_linux`** | Translation Layer | In-kernel Linux syscall translation layer for NetBSD. | [NetBSD Manual](https://man.netbsd.org/compat_linux.8) |
| **illumos LX-Branded Zones** | Translation Layer | Runs Linux userlands natively inside Solaris/illumos zones (SmartOS, OmniOS) via in-kernel syscall translation. | [SmartOS Docs](https://docs.smartos.org/) |

---

## 🍎 macOS Apps on Other OSes

### macOS on Linux & Windows

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **Darling** | Translation Layer | Wine-style translation layer for running macOS Mach-O binaries on Linux (and on Windows via WSL 2). Best for CLI tools; GUI support is experimental. | [darlinghq.org](https://www.darlinghq.org/) · [WSL guide](https://docs.darlinghq.org/wsl-build.html) |
| **OSX-KVM** | Container / VM | Scripts and setups to run full macOS VMs under KVM/QEMU on Linux (note Apple's EULA regarding Apple-branded hardware). | [GitHub](https://github.com/kholia/OSX-KVM) |

---

### macOS on iOS

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **Henge** | Translation Layer | Experimental project for running macOS apps and environments on iOS devices. | [GitHub](https://github.com/Leviidev/Henge) |
| **UTM** | Emulation / VM | Emulates older PowerPC / Intel macOS builds on iPad and iPhone via QEMU. | [getutm.app](https://getutm.app/) |

---

### Classic Mac OS (System 1–9)

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **SheepShaver & Basilisk II** | Emulation | Run PowerPC (Mac OS 7.5–9.0.4) and 68k (System 7–8.1) Classic Mac OS apps on Linux, Windows, and macOS. | [GitHub (macemu)](https://github.com/kanjitalk755/macemu) |
| **Infinite Mac** | Emulation (Web) | Instant browser-based Classic Mac OS and NeXTSTEP environments. | [infinitemac.org](https://infinitemac.org/) |

---

## 🤖 Android Apps on Other OSes

### Android on Linux

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **Waydroid** | Container | Runs a full LineageOS-based Android system inside Linux namespaces with direct GPU acceleration and Wayland window integration. | [GitHub](https://github.com/waydroid/waydroid) |
| **Android Translation Layer (ATL)** | Translation Layer | Runs Android APKs directly as native Linux desktop apps without booting a full Android container. | [GitLab](https://gitlab.com/android_translation_layer/android_translation_layer) |
| **Android Studio AVD / Genymotion** | Container / VM | Official and developer-focused QEMU-based Android virtual devices. | [Android Developers](https://developer.android.com/studio) · [Genymotion](https://www.genymotion.com/) |

---

### Android on Windows

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **WSABuilds** | Container / VM | Community-maintained Windows Subsystem for Android (WSA) builds for Windows 10/11 with Google Play Store, Magisk/KernelSU, and ARM translation (`libhoudini`). | [GitHub](https://github.com/MustardChef/WSABuilds) |
| **Google Play Games on PC** | Container / VM | Official Google runtime for running Android games natively on Windows. | [play.google.com](https://play.google.com/googleplaygames) |
| **BlueStacks / LDPlayer / MuMu** | Container / VM | Gaming-oriented Android emulators with keyboard/controller mapping. | [bluestacks.com](https://www.bluestacks.com/) |

---

### Android on macOS

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **BlueStacks Air** | Container / VM | Free, native Apple Silicon ARM64 Android player with Vulkan acceleration and Google Play support. | [bluestacks.com](https://www.bluestacks.com/mac) |
| **MuMuPlayer for Mac** | Container / VM | Native Apple Silicon Android emulator with multi-instance support and APK sideloading (free trial, paid). | [mumuplayer.com](https://www.mumuplayer.com/mac/) |
| **Android Studio Emulator** | Container / VM | Official free Android emulator supporting both Apple Silicon and Intel Macs. | [Android Developers](https://developer.android.com/studio) |
| **Genymotion Desktop** | Container / VM | QEMU-based Android emulator supporting Apple Silicon and Intel Macs (free for personal use). | [genymotion.com](https://www.genymotion.com/) |

---

### Android on iOS

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **Husk** | Translation Layer + Emulation | Runs 64-bit Android APKs directly on iOS via a native compatibility layer (C library, ART, GL/Vulkan, audio) with a LineageOS QEMU fallback — plus experimental PS4 support. | [GitHub](https://github.com/Leviidev/Husk) |
| **Andarium** | Container / VM | Runs a standalone LineageOS Android environment directly on modern iPhones and iPads with Metal/Vulkan GPU support and APK sideloading (no jailbreak required). | [andarium.net](https://andarium.net/) |

---

## 📱 iOS Apps on Other OSes

### iOS on Android

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **iDroid** | Translation Layer | Runs unmodified ARM64 iOS natively inside an Android app without root or CPU emulation — `ikernel` translates XNU/Mach syscalls and maps Metal to Vulkan. | [GitHub](https://github.com/tiann/iDroid) |
| **touchHLE** | Emulation (HLE) | High-level emulator written in Rust for running early 32-bit iOS (iPhone OS 2.x–4.x) games natively on ARM64 Android. | [GitHub](https://github.com/touchHLE/touchHLE) |

---

### iOS on macOS

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **Native Apple Silicon** | Native | M-series Macs run supported App Store iOS/iPadOS apps directly out of the box. | Built into macOS |
| **PlayCover** | Translation / Wrapper | Sideloads decrypted `.ipa` iOS apps and games onto Apple Silicon Macs with full keyboard, mouse, and controller keymapping. | [GitHub](https://github.com/PlayCover/PlayCover) |
| **touchHLE** | Emulation (HLE) | Runs classic 32-bit iPhone OS 2.x–4.x `.ipa` games on modern macOS. | [GitHub](https://github.com/touchHLE/touchHLE) |

---

### iOS on Windows & Linux

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **touchHLE** | Emulation (HLE) | High-level emulator for early 32-bit iOS games (official x64 Windows binaries; build from source on x64/ARM64 Linux). | [GitHub](https://github.com/touchHLE/touchHLE) |

> ⚠️ Modern 64-bit iOS apps on x86 Windows/Linux remain extremely limited due to Apple's proprietary frameworks and FairPlay encryption; most modern cross-OS work targets ARM64 hosts (macOS / Android).

---

## 😈 BSD & Unix Compatibility

| Tool | Target / Host | Type | Description | Link |
|------|---------------|------|-------------|------|
| **FreeBSD Linuxulator** | Linux → FreeBSD | Translation Layer | Kernel-level Linux binary execution on FreeBSD (supports Ubuntu/Rocky userlands, Steam, and Linux GPU drivers). | [FreeBSD Handbook](https://docs.freebsd.org/en/books/handbook/linuxemu/) |
| **NetBSD `compat_*`** | Linux / SunOS / FreeBSD → NetBSD | Translation Layer | NetBSD's multi-OS binary emulation framework for foreign Unix/Linux ELF binaries. | [NetBSD Manual](https://man.netbsd.org/compat_linux.8) |
| **illumos LX Zones** | Linux → illumos / Solaris | Translation Layer | Runs unmodified Linux binaries inside isolated Solaris-lineage zones. | [SmartOS Docs](https://docs.smartos.org/) |
| **OpenBSD `vmd` / `vmm`** | Linux / BSD → OpenBSD | Container / VM | OpenBSD's minimal, security-hardened native hypervisor. | [OpenBSD FAQ](https://www.openbsd.org/faq/faq16.html) |
| **plan9port** | Plan 9 → Linux / BSD / macOS | Native Port | Runs Plan 9 from Bell Labs userland tools (`rc`, `acme`, `plumber`, `9p`) natively on Unix-like OSes. | [9fans.github.io](https://9fans.github.io/plan9port/) |
| **HyClone** | Haiku (BeOS) → Linux | Translation Layer | Wine-style compatibility layer for running Haiku x86_64 binaries directly on Linux. | [GitHub](https://github.com/trungnt2910/hyclone) |

---

## 🎮 PlayStation (PS1 · PS2 · PS3 · PS4 · PS5 · PSP · Vita)

### PS1 · PS2 · PS3 · PS4 · PSP · PS Vita

| System | Tool | Type | Platforms | Description | Link |
|--------|------|------|-----------|-------------|------|
| **PS1 (PSX)** | **DuckStation** | Emulation | Win · Linux · macOS · Android | Fast, highly accurate PS1 emulator with PGXP, upscaling, and Vulkan/Metal renderers. | [GitHub](https://github.com/stenzek/duckstation) |
| **PS2** | **PCSX2** | Emulation | Win · Linux · macOS | Mature PS2 emulator with near-complete library compatibility and hardware upscaling. | [GitHub](https://github.com/PCSX2/pcsx2) |
| **PS2** | **PS2Recomp** | Recompilation | Win · Linux | Experimental static recompiler that converts PS2 MIPS R5900 ELF binaries into native C++ PC ports. | [GitHub](https://github.com/ran-j/PS2Recomp) |
| **PS3** | **RPCS3** | Emulation | Win · Linux · macOS · FreeBSD | Open-source PS3 emulator and debugger running the majority of the PS3 catalog. | [GitHub](https://github.com/RPCS3/rpcs3) |
| **PS4** | **shadPS4** | Emulation / HLE | Win · Linux · macOS · FreeBSD | Fast-moving C++ PS4 emulator/HLE capable of running major 3D titles including *Bloodborne*. | [GitHub](https://github.com/shadps4-emu/shadPS4) |
| **PSP** | **PPSSPP** | Emulation | Win · Linux · macOS · Android · iOS | Gold-standard PSP emulator with high-resolution rendering and cross-platform support. | [GitHub](https://github.com/hrydgard/ppsspp) |
| **PS Vita** | **Vita3K** | Emulation (HLE) | Win · Linux · macOS · Android | Experimental PlayStation Vita emulator supporting commercial games and homebrew. | [GitHub](https://github.com/Vita3K/Vita3K) |

### PlayStation 5 (Prospero) — Translation Layers, Relinkers & Emulators

Because the PS5 runs standard x86-64 (AMD Zen 2) code with an RDNA 2 GPU, modern PS5-to-PC tools avoid CPU emulation altogether — statically relinking or loading decrypted ELF/SELF modules natively while reimplementing `libkernel`/PRX libraries and recompiling shaders to Vulkan SPIR-V.

| Tool | Type | Platforms | Description | Link |
|------|------|-----------|-------------|------|
| **AnyPS5** | Recompilation + Translation Layer | Win · Linux *(relinker also builds on macOS)* | Automatic PS5 executable relinker and host PRX shim library — converts decrypted PS5 dumps into native Windows/Linux executables with RDNA 2 → SPIR-V shader recompilation and DualSense support. | [GitHub](https://github.com/boykopovar/AnyPS5) · [anyps5.gg](https://anyps5.gg/) |
| **KytyPS5** | Translation Layer / Emulation | Win · Linux · macOS *(Rosetta 2 + MoltenVK)* | Actively developed C++ PlayStation 5 translation layer built on a heavily modified Kyty with a Vulkan 1.3 backend and Qt 6 launcher. | [GitHub](https://github.com/KytyPS5/KytyPS5) |
| **prosper** | Translation Layer | Linux · Windows | Clean-room user-space PS5 (Prospero) → PC compatibility layer — native x86-64 execution, SELF/ELF NID linker, HLE system libraries, and AGC/PM4 → Vulkan 1.4 shader recompilation. | [GitHub](https://github.com/mattias800/prosper) |
| **shadPS5 / shadLauncher5** | Emulation / Launcher | Win · Linux | Early-stage experimental PS5 emulator and Qt proof-of-concept launcher from the shadPS4 ecosystem. | [GitHub](https://github.com/shadps5-emu) |

---

## 🟢 Xbox (Original · 360 · One · Series X|S)

### Original Xbox · Xbox 360 · Xbox One

| System | Tool | Type | Platforms | Description | Link |
|--------|------|------|-----------|-------------|------|
| **Original Xbox** | **xemu** | Emulation | Win · Linux · macOS | Low-level Original Xbox emulator built on QEMU with system link and high-res rendering. | [GitHub](https://github.com/xemu-project/xemu) |
| **Xbox 360** | **Xenia Canary** | Emulation | Win · Linux | Experimental branch of the Xenia Xbox 360 emulator with broad game fixes and patches. | [GitHub](https://github.com/xenia-canary/xenia-canary) |
| **Xbox 360** | **XenonRecomp** | Recompilation | Win · Linux · macOS | Statically recompiles PowerPC Xbox 360 executables (`.xex`) into native C++ builds (powers *Unleashed Recompiled* and other native ports). | [GitHub](https://github.com/hedge-dev/XenonRecomp) |
| **Xbox One** | **XWine1** | Translation Layer | Win *(+ Linux/macOS/Android via Wine)* | Translates Xbox One (ERA OS / D3D11.X) calls natively to Windows PCs rather than emulating the x86-64 CPU. | [GitHub](https://github.com/XWine1) |
| **Xbox One** | **WinDurango** | Translation Layer | Windows | Open-source Xbox One ERA translation layer implementing Xbox WinRT, KernelX, and D3D11.X via UWP. | [GitHub](https://github.com/WinDurango/WinDurango) |

### Xbox Series X|S (GDK) — General Translation Layers & Launchers

Because Xbox Series X|S runs x86-64 code on a trimmed Windows GDK stack, these projects execute console binaries natively while translating `D3D12.X` / `XGameRuntime` APIs and recompiling RDNA 2 shaders.

| Tool | Type | Platforms | Description | Link |
|------|------|-----------|-------------|------|
| **XboxCompatLayer (XCL)** | Translation Layer | Windows | General-purpose Xbox Series compatibility layer — runs console x86-64 code natively, reimplements GDK system libraries, and recompiles RDNA 2 shaders to DXIL. | [GitHub](https://github.com/Sicaduj/XboxCompatLayer) |
| **XValkyrie** | Translation Layer | Win · Linux | C++20 Xbox One (Durango) & Series X|S (Scarlett) translation layer and shader translator (`d3d12_xs`, `xgameruntime`, `kernelx`). | [GitHub](https://github.com/sammwyy/xvalkyrie) |
| **OpenEra** | Translation Layer | Windows | Open-source compatibility layer and runtime environment for running Xbox One / Series X|S (Era / GameCore) titles natively on Windows. | [GitHub](https://github.com/PlutonusDev/OpenEra) |
| **AnyBox** | Translation Layer | Windows | Companion to AnyPS5 — C++20 Xbox Series X|S compatibility layer sharing AnyPS5's RDNA shader recompiler *(archived read-only Nov 2026; early research stage)*. | [GitHub](https://github.com/boykopovar/AnyBox) |
| **XSEmu** | Launcher | Windows | Unified Windows launcher for Xbox Series X|S (GDK) titles and external runners with Series X/S profiles, shader precompilation, and save management *(built-in XCL core discontinued Dec 2026)*. | [GitHub](https://github.com/zortos293/XSEmu) |
| **Americas Launcher** | Launcher | Windows | Multi-runner manager for installing, updating, and configuring GDK runners (Coroq, VODKA, VODKA-RDNA, etc.) from one interface. | [GitHub](https://github.com/isaac-btw/AmericasLauncher) |

### Xbox Series X|S — Windows & Linux Runners (PortWatch Ecosystem)

> ⚠️ Many title-driven GDK runners face frequent GitHub DMCA takedowns and distribute via **Radicle** (P2P Git), self-hosted mirrors, or launcher managers. Always check **PortWatch VI** for active repositories and avoid unofficial repack sites.

| Tool | Type | Platforms | Description | Link |
|------|------|-----------|-------------|------|
| **PengVIn** | Translation Layer | Linux (AMD RDNA 2–4) | Native Linux Xbox Series X|S runner — executes x86-64 binaries directly on Linux with custom `pengvin-hle` + Linux Win32 layers, rendering via Vulkan on patched Mesa/AMDGPU. | [Radicle](https://radicle.network/nodes/iris.radicle.network/rad:z2K8fticzSEZb5PF9YDFk2GHY3V3b) · [AUR](https://aur.archlinux.org/packages/pengvin-git) |
| **Coroq** | Translation Layer | Windows | Active Rust / Direct3D 12 fork of Kelvaroq with its own launcher, display/graphics settings, and script-hook support (installable via Americas Launcher). | [Americas Launcher](https://github.com/isaac-btw/AmericasLauncher) · [PortWatch VI](https://github.com/4lwayz/portwatch-vi) |
| **Kelvaroq** | Translation Layer | Windows | Open-source (GPL-3.0) Rust + D3D12 Xbox Series compatibility engine and launcher for NVIDIA RTX, AMD RX 6000+, and Intel Arc *(archived final release; succeeded by forks like Coroq)*. | [GitHub](https://github.com/fablinoo/kelvaroq) |
| **VODKA / VODKA-RDNA** | Translation Layer | Windows | High-performance D3D12 GDK runners forked from `larp` (`VODKA` targets NVIDIA RTX; `VODKA-RDNA` targets AMD RX 6000–9000 with FSR). Hosted off GitHub / managed via Americas Launcher. | [PortWatch VI](https://github.com/4lwayz/portwatch-vi) · [Americas Launcher](https://github.com/isaac-btw/AmericasLauncher) |
| **LarpCity (`larp`)** | Translation Layer | Win · Linux (Proton) | GPL-3.0 Xbox Series-to-Windows D3D12 compatibility layer featuring hot drawn-pipeline residency to cut stutters on 16–32 GB systems. Distributed via Radicle P2P (`rad:z2nvNqdyYH5xcH1zYiBKDdUS7C2cn`). | [PortWatch VI](https://github.com/4lwayz/portwatch-vi) |

### Xbox Series X|S — Apple Silicon macOS Runners (MetalWatch Ecosystem)

These projects combine **Rosetta 2** (x86-64 → ARM64) with RDNA 2-to-Metal shader translation, wave64-to-SIMD32 lowering, and unified memory on M1–M5 Macs.

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **MacBox GDK** | Translation Layer | General-purpose Xbox Series X|S (GDK) compatibility layer for Apple Silicon with a native Metal backend, MetalFX temporal upscaling, and wave64-to-SIMD32 compute translation. | [GitHub](https://github.com/0xjohnnydev/macbox-gdk) |
| **Palmera** | Translation Layer | Apple Silicon GDK runtime built on MacBox GDK adding 4K MetalFX scaling, ray tracing, and optimized RDNA 2 shader lowering. | [GitHub](https://github.com/maxritter/palmera) |
| **WinMac** | Translation Layer | User-friendly macOS runner (`WinMac.app`) translating Xbox Series GDK titles via Rosetta 2, Wine, and native Metal / D3DMetal with runtime ray-tracing translation. | [GitHub](https://github.com/sahib453/WinMac) |
| **VODKA for macOS** | Translation Layer | Runs unpacked Xbox Series GDK titles on Apple Silicon via Wine, Apple D3DMetal, and CrossArch + ARM64EC with hardware ray tracing. | [GitHub](https://github.com/mathiash98/vodka-macos) |
| **MetalVI** | Translation Layer | Experimental Rust research runtime translating `D3D12.X` straight into its own Metal renderer with zero-copy unified memory (no D3DMetal). | [GitHub](https://github.com/Aoody743/MetalVI) |

### Xbox Series X|S Trackers & Compatibility Databases

| Resource | Platform Focus | Description | Link |
|----------|----------------|-------------|------|
| **PortWatch VI** | Windows & Linux | Live community scoreboard tracking and benchmarking Xbox Series GDK compatibility layers and recompilation builds (PengVIn, VODKA, Coroq, Kelvaroq, LarpCity, etc.). | [GitHub](https://github.com/4lwayz/portwatch-vi) |
| **MetalWatch VI** | Apple Silicon macOS | M1–M6 FPS benchmark database, setup playbook, and log analyzer for running Xbox Series GDK titles on Macs. | [metalwatch-vi.github.io](https://metalwatch-vi.github.io/) |

---

## 🍄 Nintendo (NES → Switch 2 · GB → 3DS)

### Classic Consoles, Handhelds & Switch 1

| System | Tool | Type | Platforms | Description | Link |
|--------|------|------|-----------|-------------|------|
| **NES / SNES / GB / GBA / PCE** | **Mesen** | Emulation | Win · Linux · macOS | High-accuracy multi-system emulator for classic 8-bit and 16-bit Nintendo consoles. | [GitHub](https://github.com/SourMesen/Mesen2) |
| **N64** | **N64Recomp** | Recompilation | Win · Linux · macOS | Statically recompiles N64 MIPS ROMs into native modern C executables with widescreen and high-FPS support (e.g., *Zelda 64: Recompiled*). | [GitHub](https://github.com/N64Recomp/N64Recomp) |
| **N64 / Multi-Retro** | **ares** | Emulation | Win · Linux · macOS | Accuracy-focused multi-system emulator covering NES, SNES, N64, GB/GBA, and Sega/Sony classics. | [GitHub](https://github.com/ares-emulator/ares) |
| **GameCube & Wii** | **Dolphin** | Emulation | Win · Linux · macOS · Android | Industry-standard GameCube and Wii emulator with netplay, HD textures, and Vulkan/Metal support. | [GitHub](https://github.com/dolphin-emu/dolphin) |
| **Wii U** | **Cemu** | Emulation | Win · Linux · macOS | High-performance Wii U emulator with extensive graphic pack support. | [GitHub](https://github.com/cemu-project/Cemu) |
| **Switch 1** | **Ryubing** | Emulation | Win · Linux · macOS | Active community continuation of the Ryujinx Nintendo Switch emulator. | [GitHub](https://github.com/Ryubing) · [ryujinx.app](https://ryujinx.app/) |
| **Switch 1** | **Eden** | Emulation | Win · Linux · macOS · Android · FreeBSD | Actively maintained Switch emulator derived from the Yuzu/Sudachi lineage (self-hosted — always download only from the official domain). | [eden-emu.dev](https://eden-emu.dev/) |
| **GB / GBC / GBA** | **mGBA** | Emulation | Win · Linux · macOS · Switch · Vita | Fast, cycle-accurate Game Boy Advance emulator. | [GitHub](https://github.com/mgba-emu/mgba) |
| **Nintendo DS** | **melonDS** | Emulation | Win · Linux · macOS · Android | Accurate DS/DSi emulator with local Wi-Fi and DSiWare support. | [GitHub](https://github.com/melonDS-emu/melonDS) |
| **Nintendo 3DS** | **Azahar** | Emulation | Win · Linux · macOS · Android | Open-source 3DS emulator succeeding Citra/Lime3DS. | [GitHub](https://github.com/azahar-emu/azahar) |
| **iOS Multi-Nintendo** | **Delta** | Emulation | iOS | Polished App Store emulator for NES, SNES, N64, GBC, GBA, and DS on iPhone/iPad. | [faq.deltaemulator.com](https://faq.deltaemulator.com/) |

### Nintendo Switch 2 — Emulators & Native ARM64 Compatibility Layers

> ⚠️ Switch 2 emulation is very fast-moving and experimental. Always download directly from official GitHub Releases (beware lookalike domains such as fake `.org` mirrors).

| Tool | Type | Platforms | Description | Link |
|------|------|-----------|-------------|------|
| **Eglantine** | Emulation | Win · Linux · macOS · Android | Primary open-source Nintendo Switch 2 emulator derived from Eden, yuzu, and Sudachi — runs major titles like *Mario Kart World* and *Splatoon Raiders* on desktop GPUs. | [GitHub](https://github.com/Eglantine-Community/Eglantine) |
| **Lichii** | Emulation | Win · Linux · macOS | Experimental Switch 1/2 fork of Eglantine/Eden merging community renderer fixes and game-specific patches *(download from GitHub Releases only)*. | [GitHub](https://github.com/zortos293/Lichii) |
| **Orchid** | Emulation | Win · Linux | Independent Switch 2 emulator fork focused specifically on AMD RDNA 2+ GPU and shader fixes. | [GitHub](https://github.com/MythosOfs/Orchid) |
| **oboromi** | Emulation | Win · Linux · macOS | Clean-room proof-of-concept Switch 2 emulator written in Rust with a Qt 6 frontend (AArch64 homebrew, NUP loader, and Horizon OS foundation). | [GitHub](https://github.com/0xNikilite/oboromi) |
| **nxnative** | Translation Layer + Rewriter | macOS (Apple Silicon) · iOS · iPadOS | Runs Switch 1 & Switch 2 ARM64 code natively on Apple chips (no CPU emulation) — rewrites NSO binaries into native `.app`/`.ipa` bundles with Horizon HLE and NVN → Metal. | [GitHub](https://github.com/seedds/nxnative) |
| **Banana Native / Swap2-Native** | Translation Layer + Rewriter | Android (Snapdragon ARM64, 12–16 GB RAM) | Android ports of `nxnative` — execute Switch 2 ARM64 code directly on Android CPUs and rebuild NVN (including task/mesh shaders) on Vulkan. | [Banana Native](https://github.com/Zhangbu/BananaNative) · [Swap2-Native](https://github.com/mamcjr/Swap2-Native) |
| **wichforks** | Guide / Tracker | All | Community use-case guide comparing Switch 2 emulator forks and native ports by GPU, OS, and specific game. | [GitHub](https://github.com/riyadhHDA/wichforks) |

---

## 🦔 Sega (Master System · Genesis · Saturn · Dreamcast)

| System | Tool | Type | Platforms | Description | Link |
|--------|------|------|-----------|-------------|------|
| **Master System / Genesis / CD / 32X** | **ares** | Emulation | Win · Linux · macOS | High-accuracy emulation across Sega's 8-bit and 16-bit hardware (including Sega CD and 32X). | [GitHub](https://github.com/ares-emulator/ares) |
| **Genesis / Mega Drive** | **BlastEm** | Emulation | Win · Linux · macOS | Cycle-accurate, ultra-low-latency Sega Genesis/Mega Drive emulator. | [retrodev.com](https://www.retrodev.com/blastem/) |
| **Sega Saturn** | **Ymir** | Emulation | Win · Linux · macOS · FreeBSD | Modern, actively developed Sega Saturn emulator with VRR, rewind, and low-level CD block support. | [GitHub](https://github.com/ymir-emu/Ymir) |
| **Sega Saturn** | **Mednafen** | Emulation | Win · Linux · BSD | Renowned for high-accuracy Saturn emulation (also available as the Beetle Saturn RetroArch core). | [mednafen.github.io](https://mednafen.github.io/) |
| **Dreamcast / Naomi / Atomiswave** | **Flycast** | Emulation | Win · Linux · macOS · Android · iOS | Multi-platform Dreamcast and Sega arcade emulator (handles standard Katana and Windows CE Dreamcast titles). | [GitHub](https://github.com/flyinghead/flycast) |

---

## 🔄 Cross-Architecture Translators & Universal Frontends

These building blocks make cross-CPU execution possible when host and guest architectures don't match (e.g., x86_64 binaries on ARM64 Linux/Android/macOS):

| Tool | Type | Description | Link |
|------|------|-------------|------|
| **Box64 / Box86** | Emulation / DynaRec | Runs x86_64/x86 Linux binaries (and Wine) on ARM64/RISC-V Linux and Android by wrapping native host libraries. | [GitHub](https://github.com/ptitSeb/box64) |
| **FEX-Emu** | Emulation / DynaRec | High-speed x86/x86-64 userspace emulator for ARM64 Linux and Android gaming handhelds (backed by Valve). | [GitHub](https://github.com/FEX-Emu/FEX) |
| **QEMU** | Emulation / VM | Universal full-system and user-mode emulator covering x86, ARM, RISC-V, PowerPC, MIPS, SPARC, and more. | [qemu.org](https://www.qemu.org/) |
| **RetroArch** | Frontend | Cross-platform libretro frontend unifying dozens of console cores across Windows, Linux, macOS, BSD, Android, and iOS. | [retroarch.com](https://www.retroarch.com/) |

---

## ⚡ Quick Recommendations

| Your situation | Start with |
|----------------|------------|
| Run a single Windows `.exe` on Linux | **Bottles** (or **Lutris** / **Steam + Proton** for games) |
| Microsoft Office / Adobe on Linux | **WinApps**, **WinBoat**, or a **KVM Windows VM** |
| Windows apps/games on Apple Silicon Mac | **Sikarugir** (free) or **CrossOver** / **Parallels** (paid) |
| Windows games on Android | **Winlator** or **MiceWine** |
| Linux tooling on Windows | **WSL 2** (or **MSYS2** for native builds) |
| Linux desktop/CLI on Android | **Termux + `proot-distro` + Termux-X11** |
| Linux shell on iOS | **iSH** or **a-Shell** |
| Android apps on Linux / Windows / Mac | **Waydroid** (Linux) · **WSABuilds** (Windows) · **BlueStacks Air** (Apple Silicon Mac) |
| Android apps on iOS | **Husk** (fast translation layer) or **Andarium** (full LineageOS) |
| iOS apps on Android / Mac | **iDroid** (Android) · **PlayCover** (Apple Silicon Mac) · **touchHLE** (32-bit retro iOS) |
| Linux binaries on FreeBSD | **FreeBSD Linuxulator** |
| PlayStation 5 games on PC | **AnyPS5** (native relinker), **KytyPS5**, or **prosper** |
| Xbox Series X|S (GDK) games on Windows | **XCL** / **XValkyrie** / **OpenEra** (general) or **Americas Launcher** + **Coroq** / **VODKA** (check **PortWatch VI**) |
| Xbox Series X|S (GDK) games on Linux | **PengVIn** (AMD RDNA 2–4 native Vulkan) or **XValkyrie** |
| Xbox Series X|S (GDK) games on Apple Silicon Mac | **MacBox GDK**, **Palmera**, or **WinMac** (check **MetalWatch VI** for your M-chip) |
| Nintendo Switch 2 games on PC / Mac / Android | **Eglantine** / **Lichii** / **Orchid** (PC) · **nxnative** (Mac/iOS) · **Banana Native / Swap2-Native** (Android) |
| Native-speed retro console ports | **N64Recomp** (N64) · **XenonRecomp** (Xbox 360) · **PS2Recomp** (PS2) |
| Maximum compatibility, no compromises | **Dual boot** or **KVM with GPU passthrough** |

---

## ⚖️ Legal & Ethical Note

- **CrossOver**, **Parallels Desktop**, and **MuMuPlayer for Mac** are commercial products. Please support their developers with a license or official trial.
- Operating system images (Windows, macOS, console BIOS/firmware, iOS IPSWs) are subject to their respective EULAs.
- Only use games, ROMs, BIOS dumps, and decrypted apps you legally own. Piracy is not endorsed by this list.

---

## 🤝 Contributing

Found a translation layer, emulator, or static recompiler that's missing? Contributions are welcome!

1. Fork the repo.
2. Add your tool under the matching section (and update the **Master Matrix** if it unlocks a new Host × Guest pair).
3. Include the **method type**, a **short description**, and an **official link** (verify self-hosted, Radicle, and GitHub Releases links carefully to avoid fake mirror sites).
4. Open a pull request.

Please only submit tools that are actively maintained, groundbreaking, or historically significant.

---

## 🔗 Related Awesome Lists

- [Awesome Linux Software](https://github.com/luong-komorebi/Awesome-Linux-Software)
- [Awesome Wine](https://github.com/Kreyren/awesome-wine)
- [Awesome macOS](https://github.com/jaywcjlove/awesome-mac)
- [Awesome Windows](https://github.com/0PandaDEV/awesome-windows)
- [Awesome Emulators](https://github.com/DerekTurtleRoe/awesome-emulators)
- [Awesome GTA 6 Reverse Engineering & GDK Runners](https://github.com/Ahmet-Dedeler/awesome-gta6-reverse-engineering)

---

<div align="center">

**⭐ If this list helped you run your favorite software anywhere, consider giving it a star!**

</div>