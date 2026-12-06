<!-- source: https://www.opswat.com/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session -->

# Perform In-Session Scans

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

To start In-Session — plug in the Drive, open **MetaDefender Drive In-Session Scan.exe**, and land on **Overview** — see [Getting Started with MetaDefender Drive In-Session](/docs/mddrive/getting-started/scan-from-metadefender-drive-in-session). This page covers what each check and scan does and shows.

## [Posture Check](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#posture-check)

**Posture Check** runs **Deep Compliance** first, then **Malware Scan**.

1. **Deep Compliance** checks **Anti-Malware**, **Encryption** and **Operating System Update**.

   **Deep Compliance** checks
2. Any compliance issue is reported in the **Deep Compliance** tab. Expand it for details.

   A compliance issue expanded in the **Deep Compliance** tab
3. The issue is also shown in the **Device Information** tab, with the other details of the checked device.

   The **Device Information** tab
4. When **Compliance Check** is done, click **Proceed with Malware Scan**.

   **Proceed with Malware Scan** after the Compliance Check

## [Malware Scan](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#malware-scan)

Click the **Malware Scan** tab to see every scan mode. Wait until all engines show **Ready**; click the **(i)** icon to see the engines and their versions. How engines get onto the Drive: [Engines for MetaDefender Drive In-Session](/docs/mddrive/getting-started/scan-from-metadefender-drive-in-session#engines-for-metadefender-drive-in-session).

The **Malware Scan** tab with the In-Session engines

## [Memory Scan](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#memory-scan)

To scan all the libraries loaded into the memory:

1. Click the **Memory Scan** tab, then click **Start**
2. Once the scan is completed, the results of scanning all the libraries loaded into the memory will be displayed.

## [**Full Scan**](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#full-scan)

To run a full system scan:

1. Click the **Full Scan** tab, then click **Start**
2. After scan completes, the full scan report will show:

## [Custom Scan](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#custom-scan)

To select specific partitions, folders, or files to scan:

1. Click the **Custom Scan** tab, select the paths you want to include in the custom scan, then click **Start**.
2. When a Scan is in progress, you can click View Scan Path.

   It will open a popup to view what directories are under scan session
3. Once the scan is completed, the detailed results of the selected paths will be displayed, as in the following screenshot displaying scan results of C: and D: partitions on Windows 10
4. Clicking on a finding will provide more details about the assessment

## [Smart Scan](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#smart-scan)

Smart Scan is a preset scan that runs with one click. The engines and directories are set in advance, so every operator runs the same scan.

### [Configure Smart Scan](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#configure-smart-scan)

1. Open **Settings → Malware Scan → Scan Types**.
2. Check **Smart Scan**, then click **Edit Settings** next to it.
3. Set the following:

   - **Name** and **Description:** shown on the Smart Scan tab.
   - **Require One Time Password to unlock:** allows operators to run Smart Scan while the device is locked by a Centralized Scanning Profile. Available only when the device is enrolled in a Centralized Scanning Profile.
   - **Engines:** the anti-malware engines to use.
   - **Directories:** the drives and folders to scan, such as system folders on the OS drive, other fixed drives, removable drives, and network drives.
4. Save your changes.

> **Smart Scan managed by Central Management**
>
> When MetaDefender Drive is enrolled in a Centralized Scanning Profile, Smart Scan is configured from **Central Management → Inventory → Devices →** select the device **→ Settings → Smart Scan Settings**. Operators can run Smart Scan but cannot change its settings.

### [Run Smart Scan](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#run-smart-scan)

1. After Smart Scan is set up properly, the new Smart Scan will appear in Malware Scan screen with options configured for it.
2. Click the **Smart Scan** tab, then click **Start**.
3. Once the scan is completed, the results of the configured directories will be displayed.

> **Smart Scan in Posture Check**
>
> To run Smart Scan as part of Posture Check, open **Settings → Posture Check**, check **Run Malware Scan with**, and select **Smart Scan**. Smart Scan must also be enabled under **Malware Scan → Scan Types**.

## [**Device Final Verdict**](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#device-final-verdict)

The device will be marked Unsafe when Deep Compliance or Malware check report any issue.

## [Settings for MetaDefender Drive In-Session](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#settings-for-metadefender-drive-in-session)

- Settings saved in In-Session apply on the next run.
- Settings from Central Management apply while In-Session runs; see [Manage In-Session settings with Central Management](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#manage-in-session-settings-with-central-management).

### [Auto Run](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#auto-run)

**Auto Run** starts a scan after a countdown when In-Session opens.

- Turn **Auto Run** on or off
- Select the scan type: **Smart Scan** or **Full Scan**
- Set the countdown, in minutes
- Click **Save** to apply, or **Discard** to cancel the changes

Auto Run settings: scan type and countdown

### [Posture Check Operations Options](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#posture-check-operations-options)

- Enable/Disable **Deep Compliance**
- The **Malware Scan** that follows up after **Compliance Check**

### [Options for Deep Compliance](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#options-for-deep-compliance)

- **AntiMalware** local existence and compliance
- **Disk encryption** is enabled or not
- **Operating System** is up-to-date or outdated

### [Options to display Malware Scan type](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#options-to-display-malware-scan-type)

- Show/Hide Memory Scan
- Show/Hide Full Scan
- Show/Hide Custom Scan

## [Manage In-Session settings with Central Management](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#manage-in-session-settings-with-central-management)

On a Drive enrolled with OPSWAT Central Management (10.7.26091 or later), all In-Session settings, Auto Run included, are set remotely.

- **Enrolled**: the In-Session **Settings** page is view-only.
- **Not enrolled, with a One Time Passcode lock**: unlock with the passcode before editing.
- A running In-Session checks Central Management about every 15 seconds and applies changes, without the Toolkit. After a lost connection it catches up on reconnect.
- A Drive booted later without a connection keeps the settings In-Session synced.
- From Smart Touch v2.4.0, Smart Touch re-applies them after each session, so In-Session edits don't carry over.

Settings managed by Central Management are view-only

Caution

Settings from Central Management overwrite local edits made in In-Session.

Make setting changes in Central Management to keep them.

## [View collected information of the scanned devices from Central Management](/docs/mddrive/process/processing-your-device-with-metadefender-drive-in-session#view-collected-information-of-the-scanned-devices-from-central-management)

After reports sync, in **Central Management** go to **Solution → Portable Malware Scanning → Dashboard → Scanned Host** and click a host. Its data is under **System Information.**
