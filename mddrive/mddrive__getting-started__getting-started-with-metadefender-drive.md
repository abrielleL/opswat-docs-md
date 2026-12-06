<!-- source: https://www.opswat.com/docs/mddrive/getting-started/getting-started-with-metadefender-drive -->

# Getting Started with MetaDefender Drive Bare Metal

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

MetaDefender Drive Bare Metal boots the target device from the Drive and scans it while the device's own operating system is not running. The basic steps are below; each links to the full details.

Prerequisite

See [System Requirements and Compatibility](/docs/mddrive/getting-started/system-requirements-and-compatibility). On hardware below the recommendation, see [Running from hardware below the recommendation](/docs/mddrive/advanced-usages/low-spec-hardware).

## [1. Boot From the Drive](/docs/mddrive/getting-started/getting-started-with-metadefender-drive#1-boot-from-the-drive)

1. With the device turned off, insert the MetaDefender Drive into a USB Type-A port.
2. Turn the device on and open its boot menu:

   - **Windows and Linux computers:** press the boot key repeatedly while the device starts. It is usually F12, F9, F10 or ESC; see the manufacturer's manual. To boot from the Drive every time, move it to the top of the boot order in the BIOS setup and press `F10` to save.
   - **MacBook (2018 and before):** hold the Option `⌥` key while the MacBook starts.
3. Select **OPSWAT MetaDefender Drive**.

MetaDefender Drive starting

Use a USB 3.0 port and cable: on USB 2.0 the Drive shows a message that scans will be slower.

## [2. Connect to the Network (Optional)](/docs/mddrive/getting-started/getting-started-with-metadefender-drive#2-connect-to-the-network-optional)

If the Drive finds no internet connection, click **Fix Internet** to set up Wi-Fi, or **Skip Connection** to work offline. Behind a firewall or proxy, see [Configure Firewall and Network Proxy](/docs/mddrive/advanced-usages/configure-firewall-and-network-proxy).

Connect to the Internet, or skip the connection

## [3. Update the Drive Software](/docs/mddrive/getting-started/getting-started-with-metadefender-drive#3-update-the-drive-software)

When it is online, the Drive checks whether its software is up to date. Upgrade it when prompted, or click **Skip Update** offline. Offline Drives are updated with the Toolkit: [Maintain and Update MetaDefender Drive by MetaDefender Drive Toolkit](/docs/mddrive/maintenance/drive-toolkit).

## [4. License and End-User License Agreement](/docs/mddrive/getting-started/getting-started-with-metadefender-drive#4-license-and-end-user-license-agreement)

The Drive finds and verifies its license on its own. If it cannot, click **Manual Input** and enter your Activation Key, or click **Check for License** after checking the internet connection. On first use, accept the OPSWAT EULA. More: [License Activations](/docs/mddrive/getting-started/activations), [Offline Activation](/docs/mddrive/advanced-usages/offline-activation), [Settings → License](/docs/mddrive/configuration/preferences---license-renewal).

License remediation prompt

## [5. Wait for the Engines](/docs/mddrive/getting-started/getting-started-with-metadefender-drive#5-wait-for-the-engines)

Online, the Drive updates its engines unless the Toolkit already copied them. Wait until **Required engines are initializing** is gone before you scan. Engine definitions are never downgraded. Engine statuses: [Engines and Technologies Statuses](/docs/mddrive/getting-started/engines-technologies-statuses). Updating engines with the Toolkit: [Update Engines](/docs/mddrive/getting-started/update-engines).

## [6. Check the Disks](/docs/mddrive/getting-started/getting-started-with-metadefender-drive#6-check-the-disks)

The Drive finds the device's partitions and mounts them. An encrypted disk asks for its password or recovery key: see [Unlock BitLocker](/docs/mddrive/advanced-usages/unlock-bitlocker) and [Unlock FileVault and LUKS](/docs/mddrive/advanced-usages/unlock-filevault-and-luks). A partition can show **Unmounted** when it is encrypted, unformatted, or uses an unsupported file system. Click **Continue**.

The **Disks** step on the target device

## [7. Scan and View the Report](/docs/mddrive/getting-started/getting-started-with-metadefender-drive#7-scan-and-view-the-report)

Pick **Smart Scan**, **Full Scan**, **Custom Scan** or **Forensic Collection**, follow the progress, then click **View Report**.

- Scan types and progress: [Perform Bare Metal (Boot) Scans](/docs/mddrive/process/processing-your-device-with-metadefender-drive-bare-metal)
- Reading the report: [Scan Reports](/docs/mddrive/process/scan---results)
- Threats found: [Remove Potential Threats](/docs/mddrive/process/remove-threat)

To keep MetaDefender Drive up to date and managed:

- [MetaDefender Drive Toolkit](/docs/mddrive/getting-started/drive-toolkit)
- [Manage MetaDefender Drives with OPSWAT Management](/docs/mddrive/configuration/managing-drives-with-central-management)
