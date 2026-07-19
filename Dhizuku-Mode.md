# Dhizuku Mode (Device Owner Integration)

One of the most significant architectural additions to Shizuku+ is **Dhizuku Mode**.

In the original Shizuku, system privileges are anchored entirely to the `shizuku_server` process, which must be started via Root or Wireless ADB. While effective, Wireless ADB can be disabled by the system (e.g., when disconnecting from Wi-Fi), requiring manual intervention to restart.

Shizuku+ integrates the core concepts of [Dhizuku](https://github.com/iamr0s/Dhizuku) directly into its architecture, allowing the Shizuku+ Manager app to be designated as a **Device Owner (DO)**.

## How It Works

When Shizuku+ is set as the Device Owner, it gains access to the powerful `DevicePolicyManager` (DPM) system service. Shizuku+ then acts as a broker, securely sharing this DPM binder with any third-party app that has been granted Shizuku permissions.

This provides a permanent, robust anchor for system privileges that survives device reboots natively, without requiring root or the continuous availability of Wireless ADB.

## Enabling Dhizuku Mode

To enable Dhizuku Mode, you must first set Shizuku+ as the Device Owner using ADB. **This step only needs to be performed once.**

1. Connect your device to a computer with ADB installed (or use a local terminal emulator if you already have root).
2. Ensure you have removed all accounts (Google, Samsung, etc.) from the device temporarily. Android requires the device to have no accounts before a Device Owner can be set.
3. Run the ADB command that matches the build you installed (the receiver class is `af.shizuku.manager.admin.DhizukuAdminReceiver` for both builds; only the package differs):
   ```bash
   # Shizuku+ (standard build)
   adb shell dpm set-device-owner af.shizuku.plus.api/af.shizuku.manager.admin.DhizukuAdminReceiver

   # Shizuku+ Drop-In (installs under the stock Shizuku package name)
   adb shell dpm set-device-owner moe.shizuku.privileged.api/af.shizuku.manager.admin.DhizukuAdminReceiver
   ```
   > **Note:** do **not** shorten the receiver to `.../.admin.DhizukuAdminReceiver` — the class lives in the `af.shizuku.manager` namespace, not the app's package, so the shorthand resolves to a non-existent component. Use the full class name shown above.
   >
   > If this fails with `IllegalStateException` / "Not allowed to set the device owner because there are already some accounts on the device", you missed step 2 — Android refuses to provision a Device Owner while any account is present. Remove **all** accounts, then re-run.
4. Once successful, you can re-add your accounts. Dhizuku Mode will now be active in Shizuku+.

## Security & Delegation

Shizuku+ manages DPM delegation securely. Apps requesting the DPM binder must go through the standard Shizuku permission flow. Once authorized, Shizuku+ proxies the transactions, ensuring that apps cannot abuse the Device Owner privileges beyond their intended scope.