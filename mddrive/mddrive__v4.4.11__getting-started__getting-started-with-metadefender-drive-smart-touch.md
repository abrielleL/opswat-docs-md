<!-- source: https://www.opswat.com/docs/mddrive/v4.4.11/getting-started/getting-started-with-metadefender-drive-smart-touch -->

# Getting Started with MetaDefender Drive Smart Touch

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

**MetaDefender Drive with Smart Touch** features a mobile form factor to add more flexibility and connectivity to transient device scanning. Similar to other form factors, it ships as an out-of-the-box solution with the latest software and scanning engine versions installed.

Prerequisite

If your system's hardware is below the [recommended specifications](https://www.opswat.com/docs/mddrive/getting-started/system-requirements-and-compatibility), please expect slow processing and performance reduction

WPA3 Wi-Fi

This device connects using WPA2 security. If your access point runs in WPA2/WPA3 transition mode, the device automatically falls back to WPA2 to connect — this is expected and no action is needed. If your network is configured for **WPA3-only** (transition mode disabled), the device will not be able to connect; set the access point to WPA2/WPA3 transition mode or WPA2 to allow the device to join.

WPA2 Enterprise

To connect the device with Enterprise Wi-Fi, please follow the document at [Network Configuration for Smart Touch.](https://www.opswat.com/docs/mddrive/configuration/smart-touch-configurations#network-configuration-for-smart-touch)

Caution

If you insert MetaDefender Drive into the target device while this device is already booted, please DON'T format the Drive's partition if prompted by the operating system. Such formatting will erase MetaDefender Drive's software and prevent it from functioning.

Caution

The user should only use the provided cable or similar, and avoid using any converter to have the best compatibility and performance

## [Product Package & Dimensions](/docs/mddrive/v4.4.11/getting-started/getting-started-with-metadefender-drive-smart-touch#product-package--dimensions)

MetaDefender Drive with Smart Touch is shipped ready for deployment, with all essential components included.

### [What’s in the Box](/docs/mddrive/v4.4.11/getting-started/getting-started-with-metadefender-drive-smart-touch#whats-in-the-box)

- 1× MetaDefender Drive with Smart Touch
- 1× USB-C to USB-C cable

### [Package Physical Specifications](/docs/mddrive/v4.4.11/getting-started/getting-started-with-metadefender-drive-smart-touch#package-physical-specifications)

- **Dimensions:** 9 × 9 × 9 inches
- **Weight:** Approximately 1 lb

## [Getting Started](/docs/mddrive/v4.4.11/getting-started/getting-started-with-metadefender-drive-smart-touch#getting-started)

For first-time use, please follow these steps:

1. Power on MetaDefender Drive with Smart Touch
2. Unlock it using the default password: **123456 (**or **386135** for Smart Touch v1.6.0 and before**]**
3. The device will be ready when it shows the **Ready to Scan** message

4. You can expand the navigation bar by tapping the top left icon to show full icon names

## [Connect, Boot, and Run your First Scan with Smart Touch](/docs/mddrive/v4.4.11/getting-started/getting-started-with-metadefender-drive-smart-touch#connect-boot-and-run-your-first-scan-with-smart-touch)

Recommendation

It is recommended to connect the target device to a power source throughout the setup and scanning processes to avoid disruptions

To run your first scan, you will go through the same experience as the USB form factor of MetaDefender Drive. For more details, please follow the instructions on these pages:

- [Perform a Pre-Boot Scan](/docs/mddrive/v4.4.11/getting-started/getting-started-with-metadefender-drive)
- [Perform an In-Session Scan](/docs/mddrive/v4.4.11/getting-started/scan-from-metadefender-drive-in-session)

## [Activate and Update Drive with Smart Touch using Drive Toolkit](/docs/mddrive/v4.4.11/getting-started/getting-started-with-metadefender-drive-smart-touch#activate-and-update-drive-with-smart-touch-using-drive-toolkit)

To Activate, Update or Enroll Drive with Smart Touch to Central Management or Central Scanning Profile, follow the instructions:

- Change Smart Touch to "Device Scanning"
- Plug Smart Touch to a PC with Drive Toolkit is running
- Make sure on Smart Touch, the screen with message "Drive Toolkit Detected" is showing
- Follow next steps in [Activate License](/docs/mddrive/v4.4.11/getting-started/activations) and [Download Engine Updates](/docs/mddrive/v4.4.11/getting-started/update-engines) to provision your Drive with Smart Touch

## Generate [S](https://www.opswat.com/docs/mddrive/process/results--management#sync-reports-for-central-management)upport Packages

To generate a support package for MetaDefender Drive with Smart Touch, ensure your drive is not connected to a target device or performing any operations.

1. Tab **Setting** icon on the **Navigation bar,** then tap **Support Package**.

2. Read the notification careful, the tab **Proceed To Generation**

3. Prepare an external USB (formatted in NTFS/FAT/exFAT) with USB-A-to-C adaptor. Insert it into the type C port of MetaDefender Drive with Smart Touch then tab **Generate Support Package**

4. Wait for the package creation process to complete

5. Once completed, press **Done** and remove the USB storage from Smart Touch.

6. The Support Package will be created and located in the root of your MetaDefender Drive with Smart Touch storage under the ***smclog*** folder.

About the Process

This process is to generate support packages for MetaDefender Drive with **Smart Touch**. To generate a support package for MetaDefender Drive, please follow the instruction on [this page](https://www.opswat.com/docs/mddrive/troubleshooting/generate-support-packages).

To **keep MetaDefender Drive with Smart Touch up-to-date and manged**, follow these instructions

- [MetaDefender Drive Toolkit](/docs/mddrive/v4.4.11/getting-started/drive-toolkit)
- [Manage MetaDefender Drives with OPSWAT Management](/docs/mddrive/v4.4.11/configuration/managing-drives-with-central-management)
