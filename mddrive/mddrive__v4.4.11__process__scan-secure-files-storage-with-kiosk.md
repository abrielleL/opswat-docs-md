<!-- source: https://www.opswat.com/docs/mddrive/v4.4.11/process/scan-secure-files-storage-with-kiosk -->

# Scan Files in Secure File Storage with KIOSK

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

Files copied to Secure File Storage stay **Unscanned** until MetaDefender Kiosk scans them. The Kiosk sees Secure File Storage as a regular USB drive, so it is scanned with a regular Kiosk workflow, not the MetaDefender Drive integration workflow.

## [Before You Start](/docs/mddrive/v4.4.11/process/scan-secure-files-storage-with-kiosk#before-you-start)

- **MetaDefender Kiosk** has MetaDefender Drive Toolkit 3.8.2 or later installed. With an older Toolkit, **Browse** shows only one partition. The certificate settings below do not change this.
- **A regular Kiosk workflow** (Employee or Guest) that allows USB media on its **Media Types** tab.
- **The Kiosk certificate is set up** (one time, see below). Without it, the scan runs, but files stay **Unscanned** on Smart Touch.

### [Set Up the Kiosk Certificate](/docs/mddrive/v4.4.11/process/scan-secure-files-storage-with-kiosk#set-up-the-kiosk-certificate)

After the scan, the Kiosk writes a signed manifest to Secure File Storage. Smart Touch checks this signature with the Kiosk public key before it marks files **Clean** or **Unsafe**. Do all three steps, with the same certificate:

1. **Add a signing certificate on the Kiosk.** In the Kiosk Management Console, go to **Configuration → Advanced → Certificate Handling** and add the certificate with its private key.

   To let MetaDefender Core sign instead, turn on **Generate Batch Signature With Certificate** in the Core workflow that the Kiosk uses, and keep **Skip hash calculation** cleared.
2. **Turn on the manifest in the Kiosk workflow.** In **Workflows**, edit the Employee or Guest workflow you use. On the **Processing** tab, select **Include Media Manifest**, then choose **From MetaDefender Kiosk** (or **From MetaDefender Core** if Core signs). Save.
3. **Add the public key on Smart Touch.** Export only the public key of the same certificate (for example, a .crt or .pem file). On Smart Touch, open **Settings → Kiosk Scan Validation**, tap **Add Certification**, and copy the key to the device. See [Configure Secure Storage with KIOSK's Valid Certificate](https://www.opswat.com/docs/mddrive/process/configure-secure-file-storage-with-kiosk-certificate). The key can also be pushed from Central Management.

   When the key is added, it appears under **Current Key**.

## [Scan Files](/docs/mddrive/v4.4.11/process/scan-secure-files-storage-with-kiosk#scan-files)

1. On Smart Touch, open **Secure File Storage**. After the files are counted, the screen opens on the **Share Files** tab.
2. Tap **Scan Files**, then tap **Scan with MetaDefender Kiosk** to confirm.

   Smart Touch shows **Connect to a MetaDefender Kiosk to scan files**.
3. On the Kiosk, start a session. On **Select User Type**, select **Employee** or **Guest**, not **Integration**. Then select your workflow.

   Do not use the Integration for Secure File Storage

   When Smart Touch is in Secure File Storage mode, from KIOSK we should chose ether Guest or Employee workflow instead of Integration.

   This Integration user type only accepts MetaDefender Drive in Drive mode (visit [Use MetaDefender Drive with MetaDefender Kiosk](https://www.opswat.com/docs/mddrive/configuration/use-metadefender-drive-with-kiosk) for details).

   Secure File Storage inserted there shows **Media type not supported**.

   > **Info**
   >
   > The workflows offered depend on the Kiosk configuration. If your workflow is not listed, check in the Kiosk console that it is enabled and assigned to your user.
4. When the Kiosk asks for media, connect the Smart Touch USB cable to the Kiosk. Smart Touch switches to Kiosk scanning mode.
5. On **Process media options**, select **Process All** to scan every file, or **Browse** to choose files.

   With **Browse**, the device shows two partitions. Select both, or the files you want, then select **Continue**. If only one partition appears, see [Troubleshooting](/docs/mddrive/v4.4.11/process/scan-secure-files-storage-with-kiosk#troubleshooting).
6. Wait for the scan to finish.
7. When the result is shown, tap **Print**, **Skip Print**, or the **Eject** icon.

   > **Warning**
   >
   > Always tap **Print**, **Skip Print**, or **Eject** before you unplug the cable. This is when the Kiosk writes its results to Secure File Storage. If you unplug before, files stay Unscanned.
8. Unplug the USB cable. Smart Touch updates the files, and the **Clean**, **Unsafe**, and **Unscanned** counts change.

| Kiosk result | Secure File Storage |
| --- | --- |
| Allowed | Clean Files |
| Blocked | Unsafe Files |
| Skipped | Unscanned Files |

To manage the files afterward, see [Manage Files in Secure File Storage](https://www.opswat.com/docs/mddrive/process/manage-files-in-secure-file-storage).

## [Troubleshooting](/docs/mddrive/v4.4.11/process/scan-secure-files-storage-with-kiosk#troubleshooting)

| Issue | Cause | Solution |
| --- | --- | --- |
| The Kiosk shows **Media type not supported**. | The **Integration** user type was used, or the workflow does not allow USB media. | Start a new session with **Employee** or **Guest**, and use a workflow that allows USB media. |
| The Kiosk treats the device as MetaDefender Drive and starts syncing. | Smart Touch is in Drive mode, or the Kiosk has a Toolkit older than 3.8.2. | On Smart Touch, open **Secure File Storage** and tap **Scan Files** before connecting. Update the Toolkit on the Kiosk. |
| Only one partition appears on the Kiosk. | The Kiosk has a Toolkit older than 3.8.2, or a drive letter was removed in Windows Disk Management. This is not a certificate setting. | Update the Toolkit on the Kiosk to 3.8.2 or later. In Windows Disk Management on the Kiosk, check that both partitions have a drive letter. |
| Files stay **Unscanned** after the scan. | **Include Media Manifest** is off in the Kiosk workflow, the public key on Smart Touch is not from the signing certificate, or the cable was unplugged before **Print**, **Skip Print**, or **Eject**. | Check all three steps in [Set Up the Kiosk Certificate](/docs/mddrive/v4.4.11/process/scan-secure-files-storage-with-kiosk#set-up-the-kiosk-certificate), then scan again and tap **Print**, **Skip Print**, or **Eject** before unplugging. |
