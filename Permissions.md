# Permissions Shizuku+ Requests, and Why

Shizuku+ requests more permissions than stock Shizuku because it does more than stock Shizuku — every entry below maps to a real feature, and every feature can be turned off in **Settings → Plus Features** if you'd rather not use it (and thus don't need the permission it depends on).

This page exists because we think "grant this permission" shouldn't ever be a leap of faith. If you find a permission here that seems undocumented, [open an issue](https://github.com/thejaustin/ShizukuPlus/issues/new) — that's a bug in this page, not something to just accept.

---

## Runtime permissions (you're asked to grant these)

### Notifications (`POST_NOTIFICATIONS`)
Powers the persistent "Shizuku+ is running" status notification, Watchdog crash alerts, and update-progress notifications. Declining this doesn't stop the service — you just won't see status/crash notifications. See [Service Connection & Start Flow](Service-Connection).

### Nearby Wi-Fi Devices (`NEARBY_WIFI_DEVICES`)
Required by Android for the mDNS scan that discovers the Wireless Debugging port automatically, so you don't have to manually type an IP/port. Declared `neverForLocation` — Shizuku+ never reads your physical location through this permission, only local network service discovery.

### Location for other apps (Plus API)
Shizuku+ itself doesn't request a location permission. The Plus API does have a `getLastKnownLocation` method for *other apps* you have allowed. It stays off until you turn on **Developer options → Personal data & device control**, and each app also needs that scope.

### Local Network Protection (`ACCESS_LOCAL_NETWORK`, `USE_LOOPBACK_INTERFACE`)
Android 16+ gates all loopback (`127.0.0.1`) traffic and local mDNS discovery behind these. Without them, wireless-debugging discovery and the ADB pairing/connect handshake can't reach the device at all — this isn't optional plumbing on newer Android, the connection simply doesn't work without it.

### Ignore Battery Optimizations (`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`)
Only *requests* the system dialog that lets you exempt Shizuku+ from Doze/App Standby killing the background service. You choose whether to grant it; declining just means the service is more likely to get killed in the background (mitigated by [Watchdog](Service-Connection#watchdog)).

### Install Unknown Apps (`REQUEST_INSTALL_PACKAGES`)
Needed for the in-app updater to install a downloaded APK directly, and for the [Compat Hub](Root-Compatibility-Hub) companion-app installer, without bouncing you out to a separate installer flow each time.

### Exact Alarms (`SCHEDULE_EXACT_ALARM`)
**New.** Powers the external Watchdog re-arm described in [Service Connection & Start Flow § Watchdog](Service-Connection#watchdog) — a scheduled alarm that can restart the service even if Samsung's "Sleeping apps" freezer (or a similar OEM battery killer) has frozen the *entire* app process, since the alarm is dispatched by the system, not by anything running inside our own process. This is best-effort: it's a runtime-revocable permission, and if you decline it (or your OEM restricts it), Shizuku+ automatically falls back to an inexact wake instead of failing outright.

---

## Install-time permissions (granted automatically, no prompt)

These don't show a permission dialog — Android grants them at install time because they're "normal" protection-level, but we still think you should know they exist and why.

| Permission | Why |
|---|---|
| `RECEIVE_BOOT_COMPLETED` | Restarts the service and Watchdog after a reboot, if you enabled **Start on boot**. |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`, `FOREGROUND_SERVICE_CONNECTED_DEVICE`, `FOREGROUND_SERVICE_DATA_SYNC` | Android 14+ requires every foreground service to declare *which kind* of foreground work it's doing. These cover the Watchdog service, the ADB pairing service, and background sync work respectively. |
| `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`, `CHANGE_WIFI_MULTICAST_STATE` | Update checking (GitHub Releases), and the mDNS/multicast socket work behind Wireless Debugging discovery. Shizuku+ does not send your data anywhere beyond GitHub's release API and your own device's local network — see [Shizuku vs. Shizuku+](Shizuku-vs-Shizuku+) for the full architecture. |
| `QUERY_ALL_PACKAGES` | Needed to list installed apps for the Activity Log, App Management, and permission-granting screens — without it we could only see apps that explicitly declare an intent-filter matching ours. |
| `DOWNLOAD_WITHOUT_NOTIFICATION` | Lets the in-app updater manage its own progress notification instead of `DownloadManager`'s default one. |

---

## Privileged/protected permissions (require ADB, root, or Device Owner)

These are not requested from *you* — they're requested by Shizuku+ from *itself*, through the privileged process it starts via ADB, root, or [Dhizuku Mode](Dhizuku-Mode). This is the actual point of Shizuku: giving normal apps access to APIs that would otherwise require root.

### `WRITE_SECURE_SETTINGS`
The core privileged permission the whole project exists to provide. Once the privileged process is running, apps you authorize (via the consent prompt — see [Service Connection](Service-Connection)) can use it through Shizuku+'s API for things like changing system settings, managing app permissions, and more — always mediated by your per-app authorization, never silently.

### `PACKAGE_USAGE_STATS`
Backs the [Root Compatibility Hub](Root-Compatibility-Hub)'s app-usage-aware features (like flagging apps that haven't been granted root/Shizuku access recently) and some Deep Process Control features. Declared `tools:ignore="ProtectedPermissions"` because it's a protected permission the manifest can't self-grant — it only becomes usable once Shizuku+'s privileged process grants it via `appops`/`pm grant`, the same way it would for any Shizuku-aware app.

### `af.shizuku.plus.permission.MANAGER` (signature-level, self-declared)
The private channel between the Shizuku+ manager app and its own privileged server process. Signature-level means only an app signed with the same key (i.e., Shizuku+ itself) can use it — no other app can pretend to be the manager. Scoped per-`applicationId` (Plus vs. Drop-In builds) so both flavors can be installed side by side without permission-group collisions (#316).

### `moe.shizuku.manager.permission.API_V23`
Compatibility permission so apps built against the original Shizuku API (which predates the `af.shizuku.plus` namespace) can talk to Shizuku+ transparently. This is what makes "100% compatible with existing Shizuku-enabled apps" (see the [Home](Home) page) actually true rather than aspirational.

---

## 🔒 Permission Persistence Guarantee

In earlier versions of Shizuku, permission changes were batched in memory and written to disk only after a 10-second delay. If the server stopped, crashed, or was killed for a restart within that window, recent permission grants or revokes were lost.

Shizuku+ implements a hardened persistence model:
* **Immediate Disk Writes:** Grants, revokes, and removals are serialized and dispatched to disk immediately.
* **Bounded Exit Flush:** On service shutdown or unexpected crashes, the server flushes pending writes on a dedicated thread with a strict 2-second bound before exiting.
* **Integrity Checks & Exponential Backoff:** Config writes verify atomic file descriptors and byte lengths, retrying failed writes automatically with exponential backoff (1s, 2s, 4s, 8s, 10s) to prevent permission state loss.

---

## What Shizuku+ deliberately does *not* request

If you're comparing manifests: no `ACCESS_FINE_LOCATION`/`ACCESS_COARSE_LOCATION` (the Wi-Fi/nearby-devices permissions above are explicitly `neverForLocation`), no `READ_CONTACTS`/`READ_SMS`/`READ_CALL_LOG` or other personal-data permissions, no advertising ID, no analytics SDK beyond crash reporting (Sentry — see [Knowledgebase](ShizukuPlus-Knowledgebase) for what that does and doesn't send). If a future feature needs something in that territory, it'll be documented here before it ships, not after.
