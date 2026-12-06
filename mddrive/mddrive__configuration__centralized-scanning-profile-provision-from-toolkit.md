<!-- source: https://www.opswat.com/docs/mddrive/configuration/centralized-scanning-profile-provision-from-toolkit -->

# Centralized Scanning Profile - Provisioning from Drive Toolkit

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool
#### [Enrollment and Lock MetaDefender Drive](/docs/mddrive/configuration/centralized-scanning-profile-provision-from-toolkit#enrollment-and-lock-metadefender-drive)

To enroll a MetaDefender Drive withe Centralized Scanning Profile, the administrators open MetaDefender Drive Toolkit.

1. Go to **Settings tab**
2. Select **Lock MD Drive Software**
3. Click **Set up Lock**. A drive managed by My OPSWAT Central Management has no **Set up Lock**; see Drives Managed by Central Management below.

Install **Google Authenticator, Microsoft Authenticator** or **Okta Verify** 2-factor authentication applications (to generate a 6-digit OTP (one-time password) in the next steps)

#### [Assign an Approver](/docs/mddrive/configuration/centralized-scanning-profile-provision-from-toolkit#assign-an-approver)

Enter a name to identify the **Approver**, then click **Add**

Enter the MetaDefender Drive credentials (Account Name and Your Key) into the 2-factor authentication application that you chose for secure OTP generation.

A pop-up will confirm successfully locking MetaDefender Drive.

#### [Unenrollment for MetaDefender Drive](/docs/mddrive/configuration/centralized-scanning-profile-provision-from-toolkit#unenrollment-for-metadefender-drive)

After booting the MetaDefender Drive the administrators wish to unenroll:

1. Go to **Settings tab**
2. Select **Lock MD Drive Software**
3. Click on **icon**

Administrators can directly unenroll on Drive Toolkit by clicking **Unenroll Device**. A drive managed by My OPSWAT Central Management has no **Unenroll Device**; unenroll it from the **My OPSWAT Integration** page of MetaDefender Drive Toolkit instead.

Click **Yes**

A prompt will appear upon completion.

#### [If setting up or removing the lock fails](/docs/mddrive/configuration/centralized-scanning-profile-provision-from-toolkit#if-setting-up-or-removing-the-lock-fails)

If setting up or removing the lock fails, MetaDefender Drive Toolkit shows one of the messages below. The message says "saved" when setting up the lock fails, and "removed" when removing it fails.

| Message | What it means | What to do |
| --- | --- | --- |
| **MetaDefender Drive was unplugged before the lock was saved / removed. Plug the drive back in and try again.** | The drive was unplugged before the lock was saved or removed. | Plug the drive back in and try again. |
| **Another program is using files on MetaDefender Drive. Close any program that is using the drive and try again.** | Another program is using files on the drive. | Close any program that is using the drive and try again. |
| **The lock could not be saved on / removed from MetaDefender Drive. Please try again.** | The lock could not be saved on or removed from the drive. | Try again. |

A failed setup keeps the drive's previous lock and approvers. A failed removal leaves the lock and approvers in place.

Once the cause is fixed, try again. You do not need to replug the drive or restart MetaDefender Drive Toolkit, unless the drive was unplugged.

#### [Drives Managed by Central Management](/docs/mddrive/configuration/centralized-scanning-profile-provision-from-toolkit#drives-managed-by-central-management)

In MetaDefender Drive Toolkit, a drive managed by My OPSWAT Central Management has no lock actions. Where **Set up Lock** would be, its row shows a **Managed by Central Management** box with a lock icon. The page shows this note above the list:

**My OPSWAT Central Management sets the OTP lock of the MetaDefender Drives it manages. Unenroll to change it.**

Click the **Managed by Central Management** box of an enrolled drive to open its OTP information. This information is read-only and shows the approver's name. It has no Security Key, QR code, **Download QR**, **Edit approver** or **Unenroll Device**. The QR code is in My OPSWAT Central Management, under **Show QR Code**.

To change the lock, unenroll the drive on the **My OPSWAT Integration** page of MetaDefender Drive Toolkit. A drive with an OTP lock needs its Security Code to unenroll. For more information, see [My OPSWAT Central Management Integration](https://www.opswat.com/docs/mddrive/getting-started/central-management-integration).

### [Approver provides OTP when asked by Operators](/docs/mddrive/configuration/centralized-scanning-profile-provision-from-toolkit#approver-provides-otp-when-asked-by-operators)

Assigned by the Administrator to authorize Operators to unlock MetaDefender Drive. Administrators can also perform the Approver role.

Info

Approvers need to install Google Authenticator application on their device to generate 6-digit OTP for remote authorization.

An approver receives a one-time password via Google Authenticator to authorize scan configuration changes. The approved request is then sent to the operator to apply the ad-hoc modifications.

The input screen for one-time passcode approval now clearly shows the last 6 digits of the MetaDefender Drive ID long with the Approver's name, for faster local scan change approval.
