<!-- source: https://www.opswat.com/docs/mddrive/getting-started/getting-started-with-metadefender-drive-smart-touch -->

# Getting Started with MetaDefender Drive Smart Touch

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

**MetaDefender Drive with Smart Touch** is the mobile form factor of MetaDefender Drive, with its own touch screen. It ships ready to use, with the latest software and engines installed. The basic steps are below; each links to the full details.

Prerequisite

On hardware below the [recommended specifications](/docs/mddrive/getting-started/system-requirements-and-compatibility), expect slower scans.

Caution

- If the target device is already running when you plug in the Drive, do **not** format the Drive's partition if the operating system asks. Formatting erases the MetaDefender Drive software.
- Use the provided cable (or a similar one) without converters, for the best compatibility and performance.

**In the box:** 1× MetaDefender Drive with Smart Touch and 1× USB-C to USB-C cable. Package: 9 × 9 × 9 inches, about 1 lb.

## [1. Power On and Unlock](/docs/mddrive/getting-started/getting-started-with-metadefender-drive-smart-touch#1-power-on-and-unlock)

1. Power on MetaDefender Drive with Smart Touch.
2. Unlock it with the default passcode **123456** (**386135** for Smart Touch v1.6.0 and earlier). To change it, see [Change Pass Code](/docs/mddrive/configuration/smart-touch-configurations#change-pass-code).
3. The device is ready when it shows **Ready to Scan**. Tap the top-left icon to expand the navigation bar with full icon names.

Smart Touch showing **Ready to Scan**

## [2. Connect to the Network](/docs/mddrive/getting-started/getting-started-with-metadefender-drive-smart-touch#2-connect-to-the-network)

1. Tap **Settings** (the gear icon) → **Network Settings**.
2. Tap **Refresh**, then tap the Wi-Fi network to join.
3. Enter its **Password**, or a **Username** and **Password** for a WPA/WPA2-Enterprise network, and tap **Connect**.

Enterprise networks that need a CA certificate, and other details: [Network configuration for Smart Touch](/docs/mddrive/configuration/smart-touch-configurations#network-configuration-for-smart-touch).

WPA3 Wi-Fi

The device connects with WPA2. An access point in WPA2/WPA3 transition mode works; a **WPA3-only** network does not. Set the access point to WPA2/WPA3 transition mode or WPA2.

## [3. Update and Activate Smart Touch](/docs/mddrive/getting-started/getting-started-with-metadefender-drive-smart-touch#3-update-and-activate-smart-touch)

Check for updates before first use. Smart Touch is updated on its own screen, or through MetaDefender Drive Toolkit.

### [On Smart Touch](/docs/mddrive/getting-started/getting-started-with-metadefender-drive-smart-touch#on-smart-touch)

**Activate:** tap **Settings** (the gear icon) → **License Activation**, enter the license, tap **Activate**, then **Proceed to Activate**. Scanning is available only after activation. Details: [Activation](/docs/mddrive/configuration/smart-touch-configurations#activation).

**Update:** tap **Settings** → **System Updates**: a red dot marks the **System**, **MetaDefender Drive Image** and **Engines** updates that are available; tap **Download** or **Install**.

| Update | Online | Without internet access |
| --- | --- | --- |
| **System** (Smart Touch itself) | [Update MetaDefender Drive with Smart Touch](/docs/mddrive/maintenance/update-smart-touch) | [Update MetaDefender Drive with Smart Touch Offline](/docs/mddrive/maintenance/offline-update-smart-touch) |
| **MetaDefender Drive Image** | [Update MetaDefender Drive with Smart Touch](/docs/mddrive/maintenance/update-smart-touch) | [Update MetaDefender Drive Offline In AirGapped Environment](/docs/mddrive/maintenance/update-engines-in-airgap) |
| **Engines** | [Update MetaDefender Drive with Smart Touch](/docs/mddrive/maintenance/update-smart-touch) | [Update MetaDefender Drive Offline In AirGapped Environment](/docs/mddrive/maintenance/update-engines-in-airgap) |

### [Through MetaDefender Drive Toolkit](/docs/mddrive/getting-started/getting-started-with-metadefender-drive-smart-touch#through-metadefender-drive-toolkit)

The Toolkit updates the Drive image and engines, activates the license, and enrolls Smart Touch in Central Management or a Centralized Scanning Profile. The Smart Touch system itself is updated on Smart Touch only.

1. Switch Smart Touch to **Device Scanning** and plug it into a PC where MetaDefender Drive Toolkit is running.
2. Wait for **Drive Toolkit Detected** on the Smart Touch screen.

   Smart Touch showing **Drive Toolkit Detected**
3. In the Toolkit:

   - Update the Drive image: [Updates](/docs/mddrive/getting-started/update-drive-and-toolkit), then [Create MetaDefender Drives](/docs/mddrive/getting-started/create-drive)
   - Update the engines: [Update Engines](/docs/mddrive/getting-started/update-engines)
   - Activate the license: [License Activations](/docs/mddrive/getting-started/activations)
   - Enroll in Central Management: [Enroll MetaDefender Drive to Central Management Server from MetaDefender Drive Toolkit](/docs/mddrive/configuration/enroll-cm-from-toolkit), or in a profile: [Centralized Scanning Profile - Provisioning from Drive Toolkit](/docs/mddrive/configuration/centralized-scanning-profile-provision-from-toolkit)
4. When finished, unplug the USB cable from the PC to go back to using Smart Touch.

## [4. Boot and Scan](/docs/mddrive/getting-started/getting-started-with-metadefender-drive-smart-touch#4-boot-and-scan)

Keep the target device on a power source while you set up and scan. Then scan it as with the USB MetaDefender Drive:

- Boot the target device from the Drive: [Getting Started with MetaDefender Drive Bare Metal](/docs/mddrive/getting-started/getting-started-with-metadefender-drive)
- Or scan it while Windows runs: [Getting Started with MetaDefender Drive In-Session](/docs/mddrive/getting-started/scan-from-metadefender-drive-in-session)

## [5. View the Reports](/docs/mddrive/getting-started/getting-started-with-metadefender-drive-smart-touch#5-view-the-reports)

View, manage and sync the scan reports on the Smart Touch screen: [MetaDefender Drive with Smart Touch Operations - Device Scanning](/docs/mddrive/process/smart-touch-device-scanning).

## [More](/docs/mddrive/getting-started/getting-started-with-metadefender-drive-smart-touch#more)

- Smart Touch settings: [Configure MetaDefender Drive with Smart Touch](/docs/mddrive/configuration/smart-touch-configurations)
- Managing Drives centrally: [Manage MetaDefender Drives with OPSWAT Management](/docs/mddrive/configuration/managing-drives-with-central-management)
- Support package: [Generate Support Packages for MetaDefender Drive with Smart Touch](/docs/mddrive/troubleshooting/generate-support-packages-for-smart-touch)
