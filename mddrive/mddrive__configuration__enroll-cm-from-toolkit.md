<!-- source: https://www.opswat.com/docs/mddrive/configuration/enroll-cm-from-toolkit -->

# Enroll MetaDefender Drive to Central Management Server from MetaDefender Drive Toolkit

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

Enroll MetaDefender Drives with My OPSWAT Central Management from MetaDefender Drive Toolkit 3.8.12 or later.

1. Plug in the drives, then open **My OPSWAT Integration**. It lists:

   - **MetaDefender Drive(s) to enroll**; a locked drive shows **OTP lock**;
   - **Enrolled MetaDefender Drive(s)** with their **Server**: scheme, host and port (e.g. `https://my.us.opswat.com`); a URL entered without `https://` or `http://` shows as entered.

My OPSWAT Integration: drives to enroll and enrolled drives

2. Select the drives, then click **Set Up Enrollment**.
3. **Security Code** (only if a selected drive has an OTP lock):

   1. For each locked drive, enter the current 6-digit code from the approver's authenticator app (the field names the approver) and click **Verify**. **Remove** leaves a drive out.
   2. Drives with no OTP lock show **No Security Code needed**.
   3. Click **Next** when every code shows **Security Code verified**.

Step 1 – Security Code verified for the OTP-locked drive

4. **Settings**: enter the **Server URL** and **Registration Code** from your My OPSWAT Central Management account.

   - **Automatically sync report after scan** (optional). Once the Central Management policy applies, its **Auto sync after scan** replaces this. See [Manage MetaDefender Drives with OPSWAT Management](https://www.opswat.com/docs/mddrive/configuration/managing-drives-with-central-management).
   - **Update from this Central Management server**, if it hosts Drive updates: pick **MetaDefender Drive Image** and/or **Engines and Technologies**.
   - Click **Next**.

Step 2 – Settings: Server URL, Registration Code, sync and update options

5. **Confirm**: check the settings and the drives (go back to the list to change them), then click **Confirm and Proceed**.

Step 3 – Confirm, then Confirm and Proceed

OTP lock after enrollment

Once enrolled, the drive's OTP lock is set from My OPSWAT Central Management. To change it in Drive Toolkit, unenroll the drive.

6. Wait for **✓ Successful** on each drive, then click **Finish**.

Enrolling the drives

7. **Safely** remove the drives before unplugging them.

Enroll Smart Touch to OPSWAT Central Management using Drive Toolkit

- Works with every inserted Drive, including MetaDefender Drive with Smart Touch in **Device Scanning** mode.
- In **Device Scanning** mode, the Smart Touch screen shows **Drive Toolkit Detected**.

Smart Touch shows Drive Toolkit Detected
