<!-- source: https://www.opswat.com/docs/mddrive/getting-started/central-management-integration -->

# My OPSWAT Central Management Integration

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

When your MetaDefender Drives are managed by My OPSWAT Central Management, the Toolkit can connect to the same Central Management server. On **My OPSWAT Integration**, the Toolkit then sends scan reports to Central Management and can download updates from it instead of the OPSWAT update server. To update engines, see [Update Engines](/docs/mddrive/getting-started/update-engines).

MetaDefender Drive Toolkit **My OPSWAT Central Management Integration** page with the Server URL and Registration Code

## [Connect the Toolkit to Central Management](/docs/mddrive/getting-started/central-management-integration#connect-the-toolkit-to-central-management)

- **Server URL**: the Central Management integration address for MetaDefender Drive.
- **Registration Code**: identifies this device to Central Management.

Managed Drives

When a managed drive is plugged in, the Toolkit fills in these values from it.

## [Choose What to Synchronize](/docs/mddrive/getting-started/central-management-integration#choose-what-to-synchronize)

- **Automatically sync report after scan**: send each scan report to Central Management.
- **Update from this Central Management server**: get updates from Central Management instead of the OPSWAT update server:

  - **MetaDefender Drive Image**: the Drive image;
  - **Engines and Technologies**: engine and technology updates.

## [Update the MetaDefender Drive Image From Central Management](/docs/mddrive/getting-started/central-management-integration#update-the-metadefender-drive-image-from-central-management)

With **MetaDefender Drive Image** on, the Toolkit checks Central Management for a newer image.

Prerequisite

- My OPSWAT Central Management is reachable and is 10.7.26080 or later.
- Every drive plugged into the Toolkit uses the same Central Management with image update on.

- **Central Management has a newer image**: a banner shows on the **Dashboard**; download it from **Advanced Options** → **Updates**.

  New image from Central Management offered on the Dashboard
- **Central Management has no image yet**: not an error. The Toolkit says no new image is available and asks Central Management to prepare one.
- **Prerequisites not met**: the Toolkit updates from the OPSWAT update server as before.

If a Check Fails

If the Toolkit can't reach or read Central Management, the Dashboard shows one short message: what went wrong and what to do (for example, check the connection, or update Central Management to the required version).

## [Enroll Drives in My OPSWAT Central Management](/docs/mddrive/getting-started/central-management-integration#enroll-drives-in-my-opswat-central-management)

The **My OPSWAT Integration** tab in MetaDefender Drive Toolkit lists the connected MetaDefender Drives. You can enroll several drives at once.

Each drive in the list has a checkbox. To select every drive, use the checkbox next to **MetaDefender Drive(s) to enroll**. The list shows how many drives are selected, for example "2 of 3 selected". **Set Up Enrollment** stays disabled until at least one drive is selected.

MetaDefender Drive Toolkit does not offer a drive that My OPSWAT Central Management already manages for enrollment. That drive is listed under **Enrolled MetaDefender Drive(s)** with its Central Management server and an **Unenroll** button.

If a drive has an OTP lock, you need its **Security Code** to enroll it. Steps: [Enroll MetaDefender Drive to Central Management Server from MetaDefender Drive Toolkit](/docs/mddrive/configuration/enroll-cm-from-toolkit).

## [Unenroll a Drive](/docs/mddrive/getting-started/central-management-integration#unenroll-a-drive)

1. Open the **My OPSWAT Integration** tab.
2. Click **Unenroll** on the drive's row. The **Unenroll from My OPSWAT Central Management** dialog opens. It shows the drive and the Central Management server it is enrolled with.
3. If the drive has an OTP lock, enter the current 6-digit **Security Code** from the approver's authenticator app. The dialog names the approver. The code is checked before anything changes.

The **Unenroll from My OPSWAT Central Management** dialog for a drive without an OTP lock

The **Unenroll from My OPSWAT Central Management** dialog for a drive with an OTP lock, asking for the Security Code

4. Click **Unenroll**. If the server address changed from HTTPS to HTTP, the button reads **Unenroll over HTTP**.

After unenrolling:

- Scan reports stop syncing to My OPSWAT Central Management.
- The MetaDefender Drive no longer gets image or engine updates from this server.
- The OTP lock and Skip by Hash can be changed in Drive Toolkit again.

Limitation

When My OPSWAT Central Management cannot be reached, the **Unenroll** button is disabled. The **Server** column shows **Cannot be reached**.
