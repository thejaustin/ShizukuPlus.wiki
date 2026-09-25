# Shizuku vs. Shizuku+ Architectural Comparison

Shizuku+ is a comprehensive enhancement of the foundational Shizuku project. While maintaining 100% compatibility with existing Shizuku-enabled apps, it introduces a modern, modular architecture designed for the next generation of Android power-user tools.

## 1. Core Privilege Architecture

| Feature | Original Shizuku | Shizuku+ |
|---------|------------------|----------|
| **Primary Backend** | Root / ADB Shell | Root / ADB Shell / **Dhizuku (Device Owner)** |
| **Service Process** | `shizuku_server` | `shizuku_plus_server` (Optimized native bridge) |
| **Binder Interface** | Standard IShizuku | Extended IShizukuPlus with granular capability flags |
| **Multi-User** | Basic support | Robust cross-user binder sharing (e.g. Secure Folder) |

### Unified Backend
Unlike the original which relies primarily on `shizuku_server` started via ADB, Shizuku+ integrates **Dhizuku Mode**. This allows the Shizuku+ manager itself to be set as a **Device Owner**, providing a permanent, rootless anchor for system privileges that survives reboots (on supported configurations).

## 2. The Plus API Ecosystem

Shizuku+ goes beyond simple shell execution by exposing stable, version-agnostic bridges to internal Android system services.

### Overlay Manager Plus (OMP)
*   **The Issue:** Android 14+ and OneUI 8+ introduced strict restrictions on the standard `OverlayManager` system service, breaking rootless theming.
*   **The Solution:** Shizuku+ uses a proprietary `OverlayManagerTransaction` bridge that allows themes (Substratum, Hex Installer) to apply overlays safely and persistently without full system root.

### AICore+ Automation Bridge
*   **Capability:** Provides a privileged `AccessibilityService` proxy.
*   **Functions:** 
    *   `dumpHierarchy()`: Exports the full UI tree as XML (faster than `uiautomator`).
    *   `performTap/Swipe()`: Simulates physical input at the kernel/hardware abstraction level.
*   **Use Case:** Enables advanced AI-driven automation (like Tasker + GPT) to interact with any app without root.

### Root Compatibility Hub (SU Bridge)
Shizuku+ acts as a translation layer for legacy root apps — **but it is not a real `su` binary and grants no actual root.** Because the privileged server runs at the shell UID (2000, ADB-level), it can't install anything into `/system/bin`.
*   **Command interception, not a drop-in binary:** the server hooks its own process-spawn path (`newProcess()` / `Runtime.exec()`). When an app shells out to `su -c <cmd>`, bare `su`, or an interactive `su`, the bridge reroutes the command through the existing shell-UID process instead of a `/system/bin/su` executable.
*   **Real vs. mocked translation:** operations the shell UID can actually perform run for real (e.g. `iptables --uid-owner` → `INetworkPolicyManager`, `resetprop` → `SystemProperties`, `chmod`/`chown` on writable targets). Genuinely root-only operations return a mocked success so legacy apps don't error out. Writable "shadow" copies of protected files (e.g. `build.prop`) are staged under an app-writable proxy path (`/data/local/tmp/shizuku_proxy`) and the command is rewritten to point there.
*   **Module Mocking:** can fool apps into thinking Magisk or BusyBox is installed to unlock advanced features in legacy tools.

See the [Root Compatibility Hub](Root-Compatibility-Hub) page for the full command-translation table.

## 3. Performance & Stability Improvements

### Transparent Shell Interceptor
Original Shizuku apps often run shell commands (e.g., `pm install`). These are slow because they fork a new process.
*   **Shizuku+ Optimization:** Intercepts these calls and routes them through direct Java/Native APIs (like `IPackageManager`) inside the existing privileged process.
*   **Result:** Up to 10x faster execution for shell-heavy apps like MacroDroid or terminal emulators.

### Service Doctor
A real-time diagnostic engine that monitors for vendor-specific "app killers" (like Samsung's Auto Blocker or Oppo's Battery Guard) and provides one-tap fixes to keep the Shizuku service alive.

## 4. UI/UX Refinement
*   **Material 3 Expressive:** Uses the latest M3 design language with spring animations and adaptive shapes.
*   **In-App Changelogs:** After each update, a Material Expressive bottom sheet appears showing every release you missed since your previous install — not just the version you just installed. Older releases are surfaced as tappable chips that open the corresponding GitHub release page so you can dig into details without leaving the app.
*   **Simplified release versioning:** Builds are identified as `r{N}` (e.g. `r2700`) where N is the total commit count, making it easy to see at a glance how far apart two builds are.
*   **Bulk Management:** Industrial-grade permission management for power users with hundreds of apps.

---
*For documentation on integrating the Plus APIs into your own app, see the [Shizuku+-API](https://github.com/thejaustin/ShizukuPlus-API) repository.*