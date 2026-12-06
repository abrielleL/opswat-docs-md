<!-- source: https://www.opswat.com/docs/mddrive/configuration/managing-drives-with-central-management -->

# Manage MetaDefender Drives with OPSWAT Management

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

Boot the Drive, go to **Settings → My OPSWAT Central Management** and check the connection status.

Enroll the Drive with OPSWAT Central Management from:

- [Enroll MetaDefender Drive to Central Management Server from MetaDefender Drive User Interface](https://www.opswat.com/docs/mddrive/configuration/enroll-cm-from-drive)
- [Enroll MetaDefender Drive to Central Management Server from MetaDefender Drive Toolkit](https://www.opswat.com/docs/mddrive/configuration/enroll-cm-from-toolkit)
- [Enroll MetaDefender Drive to Central Management Server from MetaDefender Drive with Smart Touch](https://www.opswat.com/docs/mddrive/configuration/enroll-cm-from-smart-touch)
- [Enroll MetaDefender Drive to Central Management Server from KIOSK](https://www.opswat.com/docs/mddrive/configuration/enroll-cm-from-kiosk)

### [Update MetaDefender Drive remotely via Central Management](/docs/mddrive/configuration/managing-drives-with-central-management#update-metadefender-drive-remotely-via-central-management)

With OPSWAT Central Management Server 7.8 or later (SaaS and on-prem):

- **Update definitions from this OCM**: fetch engine definition updates from this server.
- **Update version from this OCM**: download and install the Drive version hosted on this server.

**Engine updates**: view and schedule them in **Updates → Software → Modules → All Modules**. Once a licensed Drive is enrolled, Central Management downloads engine and technology updates, by hand or on a schedule.

Updates → Software → Modules → All Modules

**Drive version updates**: view and schedule them in **Updates → Software**, **Drive** tab (**Packages** and **Source** sub-tabs).

Updates → Software → Drive

### [Centrally Manage and control advanced settings of MetaDefender Drives](/docs/mddrive/configuration/managing-drives-with-central-management#centrally-manage-and-control-advanced-settings-of-metadefender-drives)

Managed centrally from OPSWAT Central Management:

- From v4.4.10: **In-Session Scan Settings**, applied while In-Session runs. See [Manage In-Session settings with Central Management](/docs/mddrive/getting-started/scan-from-metadefender-drive-in-session#manage-in-session-settings-with-central-management).
- In-Session **Auto Run**: on/off, scan type (Smart Scan or Full Scan), countdown in minutes. While enrolled, the In-Session Settings page is view-only. See [Getting Started with MetaDefender Drive In-Session](https://www.opswat.com/docs/mddrive/getting-started/scan-from-metadefender-drive-in-session).
- From v4.4.10: **Smart Touch certificates** (one Kiosk certificate for Secure File Storage, up to three Wi-Fi CA certificates for enterprise Wi-Fi).

  - Open **Smart Touch Console** in Central Management.
  - Upload the certificates there.
  - A file that contains a private key is refused: **This file contains a private key. Import the certificate only.**
  - From Smart Touch v2.4.0, a Wi-Fi CA certificate from Central Management can be chosen on Smart Touch when joining a network. See [Configure MetaDefender Drive with Smart Touch](https://www.opswat.com/docs/mddrive/configuration/smart-touch-configurations).
- From Smart Touch v2.4.0: **Smart Touch Passcode**, to set a new passcode (e.g. the operator forgot it). Per device only, not per group. See [Configure MetaDefender Drive with Smart Touch](https://www.opswat.com/docs/mddrive/configuration/smart-touch-configurations).
- From Smart Touch v2.4.0: **Remote Control**, to wipe Secure File Storage or lock a lost Drive. See [Wipe Data and Lock a Lost Drive with Smart Touch from Central Management](https://www.opswat.com/docs/mddrive/configuration/wipe-and-lock-smart-touch-remotely-from-cm).
- From v4.4.12: **Archive password**, the passwords each scan tries on encrypted archives and documents. Manage them in the device's **Settings** > **Archive password** > **Manage**; they can't be changed on the enrolled Drive. See [Preferences → FileType Analysis and Archive Handling](https://www.opswat.com/docs/mddrive/configuration/preferences-----archive-and-filetype-handling).
- From v4.4.12 (Central Management 10.7.26092 or later): **Forensic Signing Key**, which signs forensic collections. Import and remove it per device: [Set Up the Forensic Signing Key](/docs/mddrive/process/collect-forensic-data-from-a-windows-computer).

### [Report Auto-Sync Policy](/docs/mddrive/configuration/managing-drives-with-central-management#report-auto-sync-policy)

**Auto sync after scan** (group policy, **Preferences** tab) decides whether reports upload to Central Management. Once applied, it replaces the Toolkit's **Automatically sync report after scan**.

While it is off:

- the Drive uploads no report after a scan;
- the Toolkit uploads none of the Drive's reports, not even by hand;
- the reports don't appear in Central Management, and **Last Report** shows **N/A** for the Drive.

To upload reports anyway, open **Reports** on the Drive, select them and choose **Sync reports**.

My OPSWAT Central Management device list: **Last Report** shows **N/A** for a Drive whose reports are not synced

To upload the pending reports:

1. In My OPSWAT Central Management, open the Drive's policy, for example **Default Drive**.
2. Go to **Preferences**.
3. Turn on **Auto sync after scan**.
4. Apply the policy.
5. Plug the Drive into MetaDefender Drive Toolkit on a PC with internet access.

The pending reports then upload to Central Management.

### [Rename a Drive and Assign It to a Group](/docs/mddrive/configuration/managing-drives-with-central-management#rename-a-drive-and-assign-it-to-a-group)

From v4.4.12, a Drive keeps the name set in **Inventory → Devices** and the group set with **Select Action → Assign To Group**. (Before, it could revert to its serial number and to **Default Drive**.)

1. In My OPSWAT Central Management, go to **Inventory → Devices**.
2. Click the pencil icon next to the device name, enter a new name, and save it.
3. Select the device, then select **Select Action → Assign To Group**, choose a group, and click **Assign**.

My OPSWAT Central Management device list with the **Auto Sync Policy** column showing **Enabled**

### [View Device and Admin Events](/docs/mddrive/configuration/managing-drives-with-central-management#view-device-and-admin-events)

**Management Logs**:

1. **Admin Events**, including Engines update
2. **Device Events**
