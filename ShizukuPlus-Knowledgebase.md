# Shizuku+ Knowledgebase

Common questions, troubleshooting steps, and explanations for behaviour you might encounter.

---

## Connection & Starting the Service

### Shizuku+ shows a "Service did not start in time" error

The service launched successfully over ADB but the privileged binder did not register within 30 seconds (two 15-second attempts). Common causes:

- Wireless Debugging was disabled mid-connection (e.g. the screen locked and the system turned it off).
- Another process is competing for the ADB port immediately after startup.

**Steps to resolve:**
1. Tap **Retry** in the error dialog — a second attempt succeeds in most cases.
2. If retries consistently fail, open **Developer Options → Wireless Debugging** and confirm it is still enabled.
3. Check that no firewall, VPN, or ad-blocker app is restricting local loopback traffic.

---

### I see "Can't connect to wireless debugging service"

Shizuku+ cannot reach the ADB port on `127.0.0.1`. The most common cause is a network-filtering app blocking local loopback traffic.

**Steps to resolve:**
1. Open your firewall, VPN, or ad-blocker settings.
2. Add Shizuku+ (package: `af.shizuku.plus.api`) to the allowlist.
3. Tap **Start** again.

---

### I saw a raw Java exception / strange code in the connection screen

Older builds displayed the raw exception stack trace in the terminal when connection failed. This looked like `java.util.concurrent.TimeoutException: ...` and was sometimes mistaken for JavaScript code.

This has been fixed. Connection failures now show plain-language error dialogs with a **Retry** button, and the terminal no longer displays stack traces for expected errors.

---

### The connection terminal opened and nothing happened

The terminal waits for window focus before starting the connection. If you see the terminal but no log output after a moment:

- Check that the activity is fully in the foreground (not in split-screen or a pop-up window that lost focus).
- If the port shown is `0`, the port could not be resolved — return to the home screen and tap Start again after verifying Wireless Debugging is active.

---

### Connection succeeds but Shizuku+ closes the terminal before I can read it

This is intentional. The terminal closes immediately when the service is confirmed running to get you back to the main interface as fast as possible. The elapsed connection time (`Connected in X.Xs`) is shown just before close. If you need to review what happened, check **Activity Log** in Settings — every successful start is recorded there.

---

### SSL handshake failed / ADB keys are corrupted

This typically happens after an app update that regenerated ADB keys, or after a factory-reset-style operation. The error dialog offers a **Go to Developer Options** button that navigates directly to the ADB key reset screen.

Steps:
1. Tap **Go to Developer Options** in the SSL error dialog.
2. In Developer Options, tap **Revoke USB debugging authorizations** (this resets ADB keys).
3. Return to Shizuku+ and tap **Pair** to re-pair, then **Start**.

---

### Service disconnects immediately when unplugging USB / OTG cable

If you activated Shizuku+ over USB (e.g. from a PC or a secondary device running aShell You via USB-OTG) and the server stops the moment the cable is disconnected:

**Why this happens:**
1. **adbd lifecycle tied to USB**: By default, Android attaches `adbd` to the USB gadget interface. When the USB cable is removed, Android's `UsbDeviceManager` resets the USB configuration, stopping `adbd`. Any child processes running within `adbd`'s cgroup (like the Shizuku server) receive `SIGHUP` and are terminated by Android `init`.
2. **Missing TCP mode**: Without a persistent TCP port, `adbd` does not listen on loopback (`127.0.0.1:5555`), making on-device local restarts impossible after unplugging.

**How Shizuku+ fixes this:**
- The updated starter binary isolates `shizuku_plus_server` into an independent cgroup (`setsid()`, `switch_cgroup()`, and ignores `SIGHUP`), preventing process termination when the USB session closes.
- The starter command and server startup automatically configure `persist.adb.tcp.port 5555` and disable ADB authorization timeout (`adb_allowed_connection_time 0`), keeping `adbd` listening over local loopback (`127.0.0.1:5555`) so Shizuku+ can reconnect and restart without a cable.

**Recommended Device Settings:**
1. **Use `adb tcpip 5555`**: When launching from a host PC or second device, use `adb tcpip 5555 && adb shell <command>` (the default copied command in Shizuku+).
2. **Default USB Configuration**: In **Developer Options → Default USB configuration**, select **No data transfer** (or *Charging only*). On Samsung One UI and other custom ROMs, defaulting to MTP/File Transfer causes Android to aggressively tear down the ADB gadget on disconnect.
3. **Disable ADB Authorization Timeout**: In **Developer Options**, enable **Disable adb authorization timeout**.

---

### Shizuku+ isn't starting on boot for me

Auto-start requires the `WRITE_SECURE_SETTINGS` permission, which must be granted via ADB. If this permission is missing, a persistent notification will explain the issue with a link to the setup guide.

Grant the permission once with ADB, using the package name that matches the build you installed:
```bash
# Shizuku+ (standard build)
adb shell pm grant af.shizuku.plus.api android.permission.WRITE_SECURE_SETTINGS

# Shizuku+ Drop-In (installs under the stock Shizuku package name)
adb shell pm grant moe.shizuku.privileged.api android.permission.WRITE_SECURE_SETTINGS
```
If you see `Failure [package not found]`, you're on the other build — run the other command. Not sure which you have? `adb shell pm list packages | grep shizuku` lists the installed package.

Also ensure battery optimization is disabled for Shizuku+ — Samsung OneUI and MIUI are particularly aggressive at killing background processes.

---

### The boot auto-start takes a long time to connect

On first boot after a fresh install, the auto-start worker performs mDNS discovery to find the ADB port (up to 15 seconds). After the first successful connection, the port is remembered. Subsequent boots use the saved port directly — skipping discovery — and connect much faster.

---

## Watchdog

### Shizuku keeps stopping randomly

The **Watchdog** feature is designed for this. Enable it in **Settings → Start on Boot & Watchdog**.

When active, Watchdog monitors the service state in real-time. If the service crashes, it restarts it automatically using exponential back-off (5 s, 10 s, 20 s … up to 5 minutes between attempts) to avoid hammering the system if there is a persistent issue.

Every crash and restart is logged to the **Activity Log** with a crash counter, so you can see how often and when restarts are happening.

---

### I'm getting repeated Watchdog crash notifications

If the Watchdog notification fires frequently, the service is being killed by the system rather than crashing on its own. This is common on:

- **Samsung OneUI** with Auto Blocker or Memory Optimization enabled.
- **MIUI/HyperOS** with Background Process Cleaner.
- **OPPO/ColorOS** with Battery Guard.

**Steps to resolve:**
1. Disable battery optimization for Shizuku+ in system settings.
2. Add Shizuku+ to any "protected apps" or "never sleep" lists your ROM provides.
3. Disable Auto Blocker (Samsung) or equivalent on your device.
4. Run **Service Doctor** from the home screen to check and resolve vendor-specific restrictions automatically.

The Watchdog notification includes a **Learn More** link and a **Turn Off Alerts** action. Crash notifications are strictly throttled (60-second cooldown), post silently on low-importance channels, and can also be muted at any time via **Settings → Startup & Behavior → Watchdog Crash Alerts**.

---

## App Management

### An app has a "Requires Shizuku+" badge and is greyed out

The app uses Plus APIs that are exclusive to Shizuku+. The badge appears when the Plus API layer is disabled. Enable it in **Settings → Shizuku+ Features**.

---

### Long-pressing an app does nothing / shows limited options

Long-press actions are configurable per-action in **Settings → App Management**. If all long-press actions are disabled, the long-press is silently consumed. Enable the actions you want (Open App, App Info, Toggle Permission, Hide from List, Freeze/Unfreeze).

---

### Which File Managers and Shizuku Apps are supported?

Shizuku+ maintains a built-in verified knowledgebase of Shizuku-compatible apps and file managers (synced directly from master and curated alongside the `awesome-shizuku` catalog):

- **File Managers**:
  - **Material Files** (`me.zhanghai.android.files`): Open-source Material Design file manager with full rootless access to `Android/data` and `Android/obb` via Shizuku.
  - **Cx File Explorer** (`com.ace.ex.file.manager`): Clean local, cloud, and network file manager with Shizuku support for restricted paths.
  - **FV File Explorer / FolderV** (`com.folderv.file`): Full `Android/data` and `Android/obb` access on modern Android versions without root.
  - **MiXplorer / MiXplorer Silver** (`com.mixplorer`): Fast archive operations, batch APK installer, and storage proxy access.
  - **Solid Explorer** (`pl.solidexplorer2`): Dual-pane browsing with elevated storage access.
  - **ZArchiver** (`ru.zdevs.zarchiver`): Advanced archive creation and extraction in restricted directories.
  - **Butler** (`eu.darken.butler`), **Total Commander** (`com.ghisler.android.TotalCommander`), **X-Plore** (`com.lonelycatgames.Xplore`), and **MT Manager** (`bin.mt.plus`).
- **Package Management & System Debloat**:
  - **App Manager** (`io.github.muntashirakon.AppManager`): Full-featured package manager, permission controller, and AppOps manager.
  - **Canta** (`io.github.samolego.canta`): Safe system debloater powered by the Universal Android Debloater rules.
  - **Install with Options** (`dev.zwander.installwithoptions`): Advanced APK installer allowing downgrade, SDK target bypass, and multi-split installs.
  - **Inure** (`app.simple.inure`): Comprehensive application analysis, tracker disabling, and uninstaller.
  - **ShizuStore** (`me.timschneeberger.shizustore`): Dedicated app store for discovering and silently installing Shizuku-powered apps.
- **System Theming & Utilities**:
  - **ColorBlendr** (`com.drdisagree.colorblendr`): Material You color palette and dynamic theme customizer.
  - **Hex Installer** (`project.vivid.hex.module.installer`): Deep theming engine for Samsung One UI via overlay bridge.
  - **SystemUI Tuner** (`com.zacharee1.systemuituner`): Lockscreen, status bar, and ambient display tuner.
  - **LinkSheet** (`fe.linksheet`): System URL resolver and browser redirector.
  - **Key Mapper** (`io.github.sds100.keymapper`): Hardware button and gesture remap engine with privileged key injection.
- **Terminals & Shells**:
  - **aShell** (`in.hridayan.ashell`): Local ADB shell interface with batch scripts.
  - **Termux** (`com.termux`): Privileged shell access via `rish` without network sockets.

---

## Activity Log

### Where is the Activity Log?

Settings → Activity Log. It records permission grants/revokes, long-press actions, freeze/unfreeze operations, and service start/stop events. Entries are retained for a configurable period (default: 30 days).

### The Activity Log is empty

Activity logging must be enabled in Settings. If it was recently enabled, only events after the toggle will be recorded.

---

## Updates & Release Notes

### The "What's New" dialog showed releases I already knew about

The dialog intentionally shows every release since your previous install — not just the one you just updated to. Development moves fast; if you updated from, say, `r2640` to `r2680`, there may have been five or six separate builds in between with distinct features and fixes. The dialog surfaces all of them so you don't miss anything.

The **newest release** gets a full scrollable notes view at the top. **Older missed releases** appear as horizontal chips below it; tap any chip to open that release's GitHub page with its full notes.

---

### I don't see a "What's New" dialog after updating

The dialog fires once per version bump and is suppressed if the app is offline at the time (it fetches release notes from GitHub). It won't re-appear the next launch — the intent is not to nag. To see what changed, visit the [Releases page](https://github.com/thejaustin/ShizukuPlus/releases) on GitHub.

---

### What does the version number like "r2700" mean?

`r{N}` is the total number of commits in the repository's history. Each push to master increments it, so the gap between two version numbers tells you exactly how many commits are between them. There is no separate major/minor version — the commit count is the only number that matters for comparing builds.

---

### Is Shizuku+ available in Chinese?

Yes. **Simplified Chinese (zh-Hans)** is fully translated as of September 2026. If your device is set to Simplified Chinese, the app will display in Chinese automatically. **Traditional Chinese (zh-Hant)** is not yet available — contributions welcome via Crowdin.

---

## Device Compatibility

### Does Shizuku+ work on Android 14+ / OneUI 8+?

Yes. Shizuku+ specifically targets Samsung OneUI and Android 14+ restrictions. The Overlay Manager Plus feature bypasses the stricter `OverlayManager` restrictions introduced in those versions.

### Does it work with Secure Folder?

Yes — Shizuku+ has robust cross-user binder sharing that allows it to serve apps running in the Secure Folder (user profile > 0).

---

## Service Doctor checks

Each row in **Service Doctor** opens the section below that matches it. The **Fix** button does what is described here for you; the steps are listed in case you'd rather do them by hand.

### Battery optimization

Android may kill Shizuku+ in the background while battery optimization is on for it. Turn it off for Shizuku+ (App info → Battery → Unrestricted, or the system's "ignore battery optimizations" prompt). Start on Boot and the Watchdog both depend on this. If the service still stops on its own, see [Shizuku keeps stopping randomly](#shizuku-keeps-stopping-randomly).

### Background limits

Android has put Shizuku+ in background-restricted mode. Go to App info → Battery and set it to **Unrestricted**. Without this the Watchdog can't be relied on to bring the service back.

### Phantom Process Killer

Android 12–15+ can kill Shizuku+ when too many child processes run. The **Fix** button attempts to disable that limit. On Samsung phones, also turn off **Auto Restart** in Device Care, which can kill background services overnight, and add Shizuku+ to **Never sleeping apps**.

### Samsung Auto Blocker

Auto Blocker silently blocks ADB commands on One UI 7/8+. Turn it **off**. If Wireless Pairing still fails on One UI 7/8, try Split Screen mode with Shizuku+ and Developer Options open at the same time.

### Samsung Maximum Restrictions

On One UI 8+, **Maximum Restrictions** inside Auto Blocker disables ADB. It must be off for Shizuku+ to start.

### Xiaomi and HyperOS

- Enable **USB debugging (Security settings)** in Developer Options.
- Open Battery settings and set Shizuku+ to **No restrictions**; HyperOS kills background processes at its Doze interval (about 30 minutes) unless this is set.
- Grant **Autostart**.

### ColorOS and OxygenOS

For Oppo, Realme and OnePlus: turn off **Permission Monitoring** in Developer Options, enable **Auto-Launch**, and set Shizuku+ to **No restrictions**, or ColorOS will kill the background service.

### TCL auto-start

Add Shizuku+ to the **Auto-start** and **High background power consumption** allowlists in Settings.

### Wireless debugging is off

In ADB mode, Wireless debugging must be on for Shizuku+ to start after a reboot. If Shizuku+ can't find it, see [I see "Can't connect to wireless debugging service"](#i-see-cant-connect-to-wireless-debugging-service).

### Local Network Access

Android 16/17 requires this permission to discover and connect to the wireless-debugging service. Without it Shizuku+ silently fails to start in ADB mode. The **Fix** button grants it.

### Port discovery keeps timing out

Finding the Wireless debugging port is timing out repeatedly on this network. The fix turns on **TCP mode** (port 5555) so Shizuku+ can start without searching for the port.

### ADB key problems

Either the ADB key couldn't be read from the keystore, or the "Allow USB debugging" prompt keeps going unanswered. The fix makes a new ADB key; then tap **Start** and allow the prompt once. See also [SSL handshake failed / ADB keys are corrupted](#ssl-handshake-failed--adb-keys-are-corrupted).

### Secure Settings permission

Auto-start needs `WRITE_SECURE_SETTINGS`, granted once over ADB. See [Shizuku+ isn't starting on boot for me](#shizuku-isnt-starting-on-boot-for-me) for the exact commands for each build.

### Secure Folder and secondary users

Shizuku+ works best in the Main User (Owner). Inside Secure Folder or a Work Profile you may need to start the server from the Main User first.

### SU Bridge on Android 16

Android 16+ restricts writes to `/data/local/tmp` from the ADB shell. Open the **Root Compatibility Hub** and tap **Export** to set a SU Bridge path that works on your device. See [Root Compatibility Hub](Root-Compatibility-Hub).

### Google Wallet and Messages

Google Wallet, Google Messages (RCS) and banking apps refuse to work when they see root traces: leftover `su` files, SU Bridge, Magisk/BusyBox mocking, device spoofing or extended root features. Run the **Wallet & Messages repair** in Service Doctor to pick which to turn off.

### Device hardening and Doze exemption

Exempts Shizuku and terminal clients from Doze, auto-grants `WRITE_SECURE_SETTINGS`, and, while the Watchdog is on, lifts background restrictions back off. Toggle it under **Settings → Device hardening & keepalive**.

### ADB pairing accessibility service

Shizuku+ can use an accessibility service to fill in the pairing code and tap through Wireless debugging's pairing screens for you. If it isn't enabled, pairing still works, but you type the code yourself. Turn it on from Service Doctor's **Fix**, or in system Accessibility settings. Auto-healing it is off by default and is a Service Doctor setting.

### Root access

This row only matters if you use a root launch. Shizuku+ in ADB mode works without root, so "Not rooted" is fine. If your phone is rooted and Shizuku+ says it isn't granted, grant it in your root manager. The **SU Bridge** that lets root-only apps run without root is a separate feature: see [Root Compatibility Hub](Root-Compatibility-Hub).

### The server is stopped

Shizuku+'s server isn't running. Start it from Home, or turn on **Start on Boot** and the **Watchdog** so it comes back by itself. If it keeps stopping on its own, see [Shizuku keeps stopping randomly](#shizuku-keeps-stopping-randomly).
