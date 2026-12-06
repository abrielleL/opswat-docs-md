<!-- source: https://www.opswat.com/docs/mddrive/configuration/centralized-scanning-profile-in-session -->

# Centralized Scanning Profile - Unlock in MetaDefender Drive In-Session

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

After being managed by Centralized Scanning Profile, when starting Memory Scan or Custom Sca from In-Session, an Operator will be asked to "**Unlock to Scan**".

Unlock to run Custom Scan

Unlock to run Memory Scan

To **Unlock**, click **Unlock To Scan** then enter a 6-digit OTP provided by an Approver. Once the correct OTP is entered, the scan modes unlock immediately.

And like the Settings for **Bare-Metal**, when enrolled to **Centralized Scan Profile**, the **Settings for In-Session** is also locked down for authorized user only

Enter **One-Time-Passcode** to unlock the **Settings**

After unlocking, the settings options are unlocked with **Centralized Scanning Profile flag is Enrolled**

When the Drive is enrolled with Central Management, the In-Session **Settings** page is view-only. These settings, including **Auto Run**, are set from Central Management. When the Drive is not enrolled and has an OTP lock, the operator unlocks the **Settings** with an OTP before editing. See [Manage In-Session settings with Central Management](https://www.opswat.com/docs/mddrive/getting-started/scan-from-metadefender-drive-in-session#manage-in-session-settings-with-central-management).

Caution

In-Session shows **Enrolled** only after MetaDefender Drive Toolkit reports that the lock was set up (**Lock Set Up Successfully**).

If setup fails and the Toolkit cannot save the lock, it shows an error. The drive stays as it was: it keeps its previous lock and approvers, and In-Session still shows **Unenrolled**.

Fix the cause, then set up the lock again. You do not need to replug the drive or restart the Toolkit. See [Centralized Scanning Profile - Provisioning from Drive Toolkit](https://www.opswat.com/docs/mddrive/configuration/centralized-scanning-profile-provision-from-toolkit).
