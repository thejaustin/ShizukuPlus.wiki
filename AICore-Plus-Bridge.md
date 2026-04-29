# AICore+ Automation Bridge

The **AICore+ Automation Bridge** is a Shizuku+ exclusive feature designed to facilitate advanced, rootless UI automation and intelligent screen context extraction. It achieves this by providing a privileged, proxied `AccessibilityService`.

## The Problem

Modern AI-driven automation tools (like Tasker integrating with LLMs, or local AI assistants) need to understand what is on the screen and interact with it. Traditionally, this required:
1.  **Accessibility Services:** Which users are hesitant to grant to every new app, and which can cause significant system lag if poorly written.
2.  **Root Access:** To simulate physical taps/swipes at the hardware level.

## The Shizuku+ Solution

Shizuku+ introduces `AICorePlusService`, a single, highly optimized Accessibility Service. Once enabled by the user, authorized Shizuku apps can request the bridge to perform actions on their behalf, eliminating the need for multiple apps to request their own accessibility permissions.

### Capabilities

The bridge exposes powerful, low-latency methods to authorized clients:

*   `dumpHierarchy()`: Dumps the active window's UI hierarchy into a structured XML format. This is significantly faster than using the traditional `uiautomator` dump command and provides immediate context for AI agents to parse.
*   `performTap(x, y)`: Simulates a physical screen tap at specific coordinates.
*   `performSwipe(startX, startY, endX, endY, durationMs)`: Simulates a physical swipe gesture, mimicking human interaction.

## Privacy & Security

The AICore+ Bridge is designed with security in mind:
*   **No Passive Observation:** Unlike many accessibility services that constantly monitor the screen for changes, the AICore+ Bridge acts primarily as a *responder*. It only dumps the hierarchy or performs an action when explicitly requested by an authorized app.
*   **Strict Authorization:** Only apps that the user has explicitly granted Shizuku permissions can utilize the bridge.
*   **Data Protection:** It respects standard Android security flags (like `FLAG_SECURE`) and does not observe passwords or personal data within secure fields.