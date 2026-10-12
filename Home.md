# Welcome to the Shizuku+ Wiki

**Shizuku+** is a powerful enhancement of the foundational Shizuku project. While maintaining 100% compatibility with existing Shizuku-enabled apps, it introduces a modern, modular architecture designed for the next generation of Android power-user tools.

This wiki serves as the central documentation hub for users and developers looking to understand and utilize the unique features of Shizuku+.

## 📚 Core Documentation

*   [**Shizuku vs. Shizuku+**](Shizuku-vs-Shizuku+) — A detailed architectural comparison between the original Shizuku and this enhanced version.
*   [**Service Connection & Start Flow**](Service-Connection) — How ADB/root connection works, error handling, background auto-start, Watchdog, and last-port memory.
*   [**Dhizuku Mode (Device Owner)**](Dhizuku-Mode) — How to configure Shizuku+ as a Device Owner to share privileges securely without root or ADB.
*   [**AICore+ Automation Bridge**](AICore-Plus-Bridge) — A deep dive into the privileged `AccessibilityService` proxy for AI-driven automation.
*   [**Root Compatibility Hub**](Root-Compatibility-Hub) — Learn how Shizuku+ acts as a translation layer for legacy root apps (SU Bridge, command translation, module mocking/ghosting).
*   [**Device Control**](Device-Control) — Rootless control of connectivity, display, audio, appearance, and power via the privileged service.
*   [**App Backup & Restore**](App-Backup) — Back up and restore APKs, app data, external/OBB data, permissions, and freeze state without root.
*   [**Permission Manager**](Permission-Manager) — Grant and revoke permissions — including privileged signature permissions Settings won't expose.
*   [**Permissions**](Permissions) — Every permission Shizuku+ requests, mapped to the feature it powers and why that feature needs it.
*   [**Automation**](Automation) — The event-driven rule engine: network firewall, app auto-hide, and per-app Binder Firewall profiles.
*   [**Scripting**](Scripting) — Save named shell snippets and run them on demand or automatically each time the service starts.
*   [**System Hub**](System-Hub) — Live server diagnostics: uptime, connection count, memory, and an inline activity log.
*   [**Plus API Reference**](Plus-API-Reference) — Developer catalog of every `ShizukuPlusAPI` bridge (Device Control, Backup, Storage, Inspection, AI, and more).
*   [**Knowledgebase & Troubleshooting**](ShizukuPlus-Knowledgebase) — Answers to common questions and step-by-step fixes for known issues.

## 🎨 Home Screen & Interface Customization

Shizuku+ features a fully customizable Material 3 expressive home screen:

*   **Drag-to-Reorder & Edit Mode:** Long-press any card to enter Edit Mode. Cards can be freely rearranged with natural spring physics, live sibling reflow animations, dynamic corner-radius morphing on pickup, and tactile haptic feedback.
*   **Per-Card Corner Styles:** Configure card corner rounding in **Settings → Personalization → Home Card Corner Style** with choices ranging from Global theme default, Sharp (0dp), Rounded (12dp), Large (24dp), Squircle (28dp), to Extra Large (36dp), or override corner rounding manually.
*   **Card Visibility:** Toggle optional cards (Terminal, Root, Wireless ADB, Automation, Backup, Device Control, Learn More) using the eye icon in Edit Mode. Hiding optional cards preserves the essential Server Status and Authorized Apps cards.
*   **Full Screen Reader & Switch Accessibility:** Full TalkBack and keyboard navigation support. Users can focus any card or its drag handle directly and trigger custom accessibility actions (*"Move card up"* / *"Move card down"*) with live spoken position announcements.
*   **Responsive Multi-Window & Tablet Layout:** Automatically shifts into an adaptive two-column grid on tablets, foldables, and large screens (width ≥ 600dp), while keeping the Server Status and Authorized Apps banner full-width for visual balance.
*   **Service Doctor Diagnostic Dashboard:** Tap Service Doctor to open the containerized Material 3 diagnostic hub. It features an instant health summary card ("All Systems Healthy" vs detected issue count), tactile 1-tap "Re-run Diagnostics", and containerized check cards with tonal quick-fix buttons for battery optimization, Samsung Auto Blocker, and required permissions.
*   **Floating Navigation Bar (Experimental):** An optional floating bottom pill bar lets you jump effortlessly between Home, Authorized Apps, Feature Hub, and Settings. Can be toggled on/off in **Settings → Personalization**.

For developer integration, check out the [Plus APIs documentation](https://github.com/thejaustin/ShizukuPlus-API).