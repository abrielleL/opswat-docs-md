<!-- source: https://www.opswat.com/docs/mddrive/getting-started/create-drive -->

# Create MetaDefender Drives

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

From the **Create Drives** page, you can upgrade or reinstall the MetaDefender Drive software on any of your drives by flashing the downloaded software image. The list shows the storage capacity and the current version installed on each drive. The **MetaDefender Drive** column will show the status of each drive, which will be **Not installed**, **Flashed** or **Flashed and activated**.

1. Check the boxes next to the drives you want to flash or reflash the latest software image, then click **Confirm and Proceed**

The **Create Multiple Drives** page with the drives to flash and the **Confirm and Process** button

2. On the same page, track the progress of MetaDefender Drive Toolkit is flashing the latest software image on your drives. First, each drive's existing settings, configurations and reports will be backed up before a new image is flashed. Then , the backups will be restored

Drives being flashed: each row shows its own progress, such as Backup and Restoring backup

3. Once the flashing progress is complete and the **Flashed Successfully** status is displayed, your drive will be ready to boot using the newly flashed software

Every drive **Flashed successfully**

Troubleshooting

If you run into errors during the flashing process, please refer to the following troubleshooting page: [Toolkit Fails to detect or interact with Drives - MetaDefender Drive](https://www.opswat.com/docs/mddrive/troubleshooting/failed-to-detect-or-interact-with-drives).

Info

After flashing and activating a drive, unallocated storage space might show on disk managers, which is normal. The full storage space of MetaDefender Drive will be used after the first boot.

Unallocated space showing on a disk manager

## [Wired network settings after a re-flash](/docs/mddrive/getting-started/create-drive#wired-network-settings-after-a-re-flash)

When you re-flash a drive, it keeps its own wired (Ethernet) network settings, whether they use a static IP address or DHCP. This includes settings made with the drive's network icon. Wi-Fi and VPN connections are not kept. The settings stay with the drive they came from and are never copied to another drive.

If the Toolkit cannot back up a saved wired connection while it prepares the drive, the **Backup incomplete** dialog opens. It says how many files could not be backed up on the drive (by serial number) and lists them; the wired network settings are listed as `rw/etc/NetworkManager/system-connections`. Click **Continue** to flash without them, or **Cancel** to stop the flash.

Capture a new image here

Shows: The backup-incomplete warning before a flash, with the "wired network settings, backup failed" line visible

No picture of this yet. Take the screenshot, insert it here, then delete this box.

- Click **Cancel** to stop the flash.
- Click **Continue** to flash the drive without that wired connection.

The drive applies the kept wired settings on its first boot after the flash. While it does this, the boot screen shows **Restoring network settings**.

Capture a new image here

Shows: The drive's boot screen showing "Restoring network settings" on the first boot after a re-flash

No picture of this yet. Take the screenshot, insert it here, then delete this box.

## [If a Windows service the Toolkit needs is disabled](/docs/mddrive/getting-started/create-drive#if-a-windows-service-the-toolkit-needs-is-disabled)

From Drive Toolkit 3.8.12, the **Create Drives** page checks two Windows services on this PC. If one is disabled (or not installed), a warning above the drive list names it and says what to set it to:

| Message | What it means |
| --- | --- |
| **The Windows Management Instrumentation service (winmgmt) is disabled on this PC, so the Toolkit cannot find MetaDefender Drives. Set its startup type to Automatic, then restart the Toolkit.** | No drive is listed until the service runs. |
| **The Virtual Disk service (vds) is disabled on this PC, so a MetaDefender Drive cannot be created. Set its startup type to Manual, then create the drive again.** | A flash stops before the drive is backed up or written, and the **Failed to Flash** window gives the same reason. |

To change a service, open **Services** (`services.msc`) as an administrator, double-click the service, set **Startup type** as the message says, and click **OK**. The warning goes away once the service can run.

Capture a new image here

Shows: the Create Drives page with the warning that the Windows Management Instrumentation (winmgmt) or Virtual Disk (vds) service is disabled. Not in the recorded videos: disable the service on a test PC to capture it.
