# Root Compatibility Hub (SU Bridge)

Some apps only know how to ask for privileges the old way — by executing a `su` binary — and have no idea what Shizuku is. The **Root Compatibility Hub** (a.k.a. the **SU Bridge**) bridges that gap: Shizuku+ writes out a small `su` wrapper script that routes those legacy `su` calls through Shizuku's elevated service. You point the app's *custom su path* at that script, and the app gets root-style access without your device being rooted.

> Open it in the app under **Root Compatibility** / **SU Bridge**.

## What it is (and isn't)

- ✅ It lets apps that support a **custom su / binary path** (ZArchiver, FV File Explorer, MiXplorer, Solid Explorer, many backup tools, etc.) run privileged commands through Shizuku+.
- ❌ It is **not** the same as the **Storage Bridge**. The Storage Bridge grants privileged *file access* (e.g. reading `/Android/data` on Android 16+/One UI 8, which the OS otherwise locks down). It does **not** satisfy an app's "is root available?" check — an app like Neo Backup that probes for `su` will still say "no root" with only the Storage Bridge enabled. Use the SU Bridge (below) for those apps.
- ❌ Apps with **no** custom-su-path setting and that require *real* root generally can't be served by the bridge (see Limitations).

## Prerequisites

1. **Export Shizuku files first.** On the **Home** screen, use the export action to pick a folder. This is what writes the `su` wrapper to disk and defines the path you'll use. Until you do this, the SU Bridge screen shows *"No SU path set. Export Shizuku files first from the Home screen."*
2. A working Shizuku+ service in any mode (Root, ADB/Wireless, or Dhizuku) — see the note on modes below.

## Setup (manual — works in any mode)

1. **Export Shizuku files** from the Home screen (once).
2. Open **Root Compatibility Hub** and tap **Copy path** — this copies the full path to the exported `su` script (e.g. `/storage/emulated/0/<your-export-folder>/su`). The exact path depends on the folder you picked, so always copy it from here rather than guessing.
3. In your target app, find its **"SU Path"**, **"Binary Path"**, or **"Custom su"** setting and paste the copied path.
4. Have the app re-check root. It should now succeed.

> ⚠️ **The app must be authorized in Shizuku+ first.** The bridge authenticates as the *calling* app, so that app has to already hold Shizuku+ permission (open Shizuku+, and grant it under the authorized-apps list). If it isn't authorized, the bridge is rejected. **Requires r2149+** — earlier builds hardcoded the wrong identity and the bridge only ever worked for Shizuku+ itself, never third-party apps like Swift Backup.
>
> If root still isn't detected, the app may be trying to *execute* the `su` file directly from shared storage, which is often mounted `noexec`. Point the app at a copy in an executable location if it offers one, or use an app that invokes the path via `sh`.

## Setup (automatic — root mode only)

If Shizuku+ is running in **Root mode**, the hub shows suggested/detected apps with a **Magic Setup** / **Setup All** button that writes the path into each supported app's config for you. This automation is root-only — *"Magic Setup requires Shizuku in Root mode."* In **ADB/Wireless** or **Dhizuku** mode, use the manual steps above (the hub will say *"Manual setup required in ADB mode"*).

## Per-app notes

The setting's label and location vary by app — look under the app's settings for one of: **SU Path**, **Binary Path**, **Custom su binary**, **Root** ▸ *(advanced)*. A few examples:

- **ZArchiver** — Settings ▸ *use custom su path* → paste the exported `su` path.
- **FV File Explorer** — Settings ▸ Root ▸ custom su → paste the path.
- After setting the path, toggle the app's root option off/on (or restart the app) so it re-probes.

## Limitations

- Apps that hard-code `/system/bin/su` (or similar) with **no** override setting can't be pointed at the bridge — they need real root, or native Shizuku support.
- The bridge relays commands with Shizuku's privilege level, which is **shell/ADB**, not full root. Commands that genuinely need uid 0 (not just shell) may still fail; that's a limitation of the underlying privilege, not the bridge.
- For apps that support Shizuku *directly* (many modern ones do), prefer that over the SU Bridge — it's more robust than shelling out through a wrapper.

## Related

- **[Dhizuku Mode](Dhizuku-Mode)** — run the privileged service via Device Owner (no ADB/root).
- **[Knowledgebase & Troubleshooting](ShizukuPlus-Knowledgebase)**.
