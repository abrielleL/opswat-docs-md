<!-- source: https://www.opswat.com/docs/mddrive/getting-started/lock-otp-with-dtk -->

# Lock MetaDefender Drive Software

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

This Advanced option allows user to setup Centralized Scanning Profile

Refer to [Centralized Scanning Profile - Provisioning from Drive Toolkit](/docs/mddrive/configuration/centralized-scanning-profile-provision-from-toolkit) for step-by-step setup.

## [If setting up or removing the lock fails](/docs/mddrive/getting-started/lock-otp-with-dtk#if-setting-up-or-removing-the-lock-fails)

If MetaDefender Drive Toolkit cannot set up or remove the lock, a **Lock Set Up Failed** or **Failed to Unenroll** notification shows one of these messages:

| Message | What it means | What to do |
| --- | --- | --- |
| **MetaDefender Drive was unplugged before the lock was saved / removed. Plug the drive back in and try again.** | The drive was unplugged before the Toolkit finished. | Plug the drive back in and try again. |
| **Another program is using files on MetaDefender Drive. Close any program that is using the drive and try again.** | Another program is using files on the drive. | Close any program that is using the drive and try again. |
| **Windows denied access to MetaDefender Drive files, so the lock was not saved / removed. Check this PC's removable storage policy or security software, then try again.** | A Windows policy or security software on this PC blocks writing to the drive. | Allow the Toolkit to write to removable drives on this PC, then try again. |
| **The lock could not be saved on / removed from MetaDefender Drive. Please try again.** | The Toolkit could not save or remove the lock. | Try again. |

A failed setup keeps the drive's previous lock and approvers. A failed removal leaves the lock and approvers in place.

Once the cause is fixed, try again. You do not need to replug the drive or restart MetaDefender Drive Toolkit, unless the drive was unplugged.

The **Lock Set Up Failed** message when another program is using files on the drive

## [Drives Managed by Central Management](/docs/mddrive/getting-started/lock-otp-with-dtk#drives-managed-by-central-management)

A MetaDefender Drive managed by My OPSWAT Central Management shows a **Managed by Central Management** box with a lock icon where **Set Up Lock** would be. The page shows this note: "My OPSWAT Central Management sets the OTP lock of the MetaDefender Drives it manages. Unenroll to change it." To unenroll a drive, see [My OPSWAT Central Management Integration](https://www.opswat.com/docs/mddrive/getting-started/central-management-integration).

The **Lock MetaDefender Drive Software** page with a drive managed by My OPSWAT Central Management

The **Enrolled MetaDefender Drive(s) mounted** list has an **Approver** column with each drive's approver. A drive with a lock set up in the Toolkit shows a QR icon instead of the **Managed by Central Management** box; click it to see the drive's OTP information.

Enrolled drives: drives managed by My OPSWAT Central Management show **Managed by Central Management**

Click the box on an enrolled drive to open read-only OTP information with the approver's name. It has no **Security Key**, QR code, **Download QR**, **Edit approver** or **Unenroll Device**. The QR code is in Central Management, under **Show QR Code**.

Read-only OTP information of a drive managed by My OPSWAT Central Management
