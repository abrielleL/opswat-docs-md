<!-- source: https://www.opswat.com/docs/mddrive/process/collect-forensic-data-from-a-windows-computer -->

# Collect Forensic Windows Artifacts with MetaDefender Drive

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool
## Overview

**Forensic Collection** copies digital evidence from a target Windows machine for offline investigation:

1. Collects a set of Windows artifacts (NTFS Master File Table, event logs, registry hives, prefetch, browser history…).
2. Scans them for threats.
3. Packages them in one archive with the threat report.
4. Signs it with your organization's key.
5. Writes it to the USB storage device you choose.

The internal disks are accessed **read-only**, so the evidence is preserved. The signature proves later that the package has not changed.

## Prerequisites

- **MetaDefender Drive v4.4.6 or later.** Signed packages need **MetaDefender Drive v4.4.12 or later**.
- A **USB storage device** with enough free space (a full collection can be several GB or more).
- The target machine booted into MetaDefender Drive, with its internal Windows disk(s) detected.
- **Forensic Collection Settings** configured (on the Drive or from Central Management).

  Forensic Collection Settings
- To sign packages: the Drive is enrolled in Central Management and your signing key is imported for it. See [Set Up the Forensic Signing Key](#set-up-the-forensic-signing-key).

## Artifacts Collected

Collected automatically; each category is reported separately:

| Artifact category | What it contains | Typical source location |
| --- | --- | --- |
| **NTFS filesystem** | NTFS metadata files, including the Master File Table and transaction log (`$MFT`, `$LogFile`, `$MFTMirr`, `$Boot`, `$Bitmap`, and related system files) | Volume root (per NTFS volume) |
| **Event logs** | Windows Event Viewer logs (System, Security, Application, and others) | `\Windows\System32\winevt\Logs\` |
| **Registry Files** | System and per-user registry hives (SAM, SECURITY, SOFTWARE, SYSTEM, `ntuser.dat`, `UsrClass.dat`) | `\Windows\System32\config\`, `\Users\<user>\` |
| **Prefetch Files** | Application prefetch data used to establish program execution history | `\Windows\Prefetch\` |
| **Jump Lists and Links** | Recent-item link (`.lnk`) and jump-list files | `\Users\<user>\AppData\Roaming\Microsoft\Windows\Recent\` |
| **Recycle Bin** | Deleted-item records per user | `\$Recycle.Bin\` |
| **Browser History** | History databases for Microsoft Edge, Google Chrome, and Mozilla Firefox | `\Users\<user>\AppData\...` |
| **Target Directories** | Additional directories included in the collection. This is usually the largest category by file count and size. | Detected on the target volume |

## Set Up the Forensic Signing Key

- The Drive makes no key of its own: an administrator imports your organization's key for the device in Central Management.
- The Drive keeps the key file as imported, still password-protected.
- The password is never stored: the Operator types it at each collection.
- Needs Central Management 10.7.26092 or later.

### Import a key

1. In Central Management, go to **Inventory** > **Devices** and open the device.
2. Open the **Settings** tab. Under **Forensic Collection**, find **Forensic Signing Key** and click **Edit Settings**.
3. In the **Forensic Signing Key** window, click **Import Key**.
4. In **Import Signing Key**, click **Choose File**. Accepted, up to 256 KB:

   - `.p12` / `.pfx` (private key with its certificate);
   - `.pem` / `.key` (PKCS#8 private key, with or without a certificate). A password-protected file shows: **"This file is password-protected. The password is required whenever forensic data is collected."**
5. Click **Import**. Expired or not-yet-valid certificates are refused.

Import Signing Key

**Forensic Signing Key** then shows **Key File**, **Size**, **Imported**, **File Format** (e.g. **PKCS#12 (key with certificate)**) and **Password**.

Forensic Signing Key: the imported key

### Remove a key

1. Open the **Forensic Signing Key** window as above and click **Remove Key**.
2. Confirm with **OK**: *"The device will write forensic packages unsigned from now on. Are you sure?"*

Remove Key: confirm with OK

At the next sync the Drive drops the key and writes unsigned packages. The key is also removed when the Drive leaves Central Management.

With no key, the window shows **No signing key imported.** — *"Forensic packages are written unsigned. The Operator is told so before each collection starts."*

No signing key imported

Note

Earlier packages still verify after the key is removed or replaced: each carries its own public key and certificate.

## How to Run a Forensic Collection

### 1. Open Forensic Collection

Boot the target into MetaDefender Drive. On the **Dashboard**, select the **Forensic Collection** card and click **START**.

New dashboard with Forensic Collection card

### 2. Connect and select a USB storage device

The collection goes to an external USB device. With none connected, the left panel shows **"No storage device found — Connect a USB drive to store the collection."**

Connect one and click **Refresh**; it shows with its capacity and **Mounted**.

Select a storage device - no device connected

USB device detected after Refresh

### 3. Choose a destination folder

1. Click the device (a checkmark shows).
2. In **Select a destination**, expand it and pick the folder.

Storage device selected and destination folder tree shown

3. Click **Start**.

### 4. Unlock the signing key

Next depends on the signing key in Central Management:

**Password-protected key:** enter it in **Signing Key Password**, then click **Next**. Used for this collection only, never stored.

Signing Key Password

A wrong password shows **"Wrong password for the signing key."** and nothing starts. Retry or click **Cancel**.

**No key imported:** **No Signing Key** says the package will be scanned but not signed. Click **Proceed Without Signing**, or **Cancel** to import a key first.

No Signing Key: Proceed Without Signing or Cancel

**Certificate not valid** (e.g. expired): **Signing Certificate Not Valid** shows. Click **Proceed Without Signing**, or **Cancel**.

Caution

An unsigned package can't prove it is unchanged. If it must be signed, click **Cancel** and ask your administrator to import a valid key.

### 5. Choose the scan engines

In **Scan Engines**, tick at least one engine (or **Select All**), then click **Start**.

Scan Engines: pick the engines, then Start

If engines are still starting, **Initializing Engines** shows first; the collection starts when they are ready.

### 6. Monitor progress

- Top: **Total Files**, **Total Size**, **Time Elapsed**.
- Below: **File Count**, **File Size** and **Progress** per artifact.
- **Target Directories** usually holds most of the data and shows a percentage.

Collection in progress with per-artifact breakdown

Collection continuing - totals increasing

Then the status bar shows each stage:

1. **Scanning the collection with the selected engines… Do not unplug**
2. **Packaging… Do not unplug**
3. **Signing… Do not unplug** (signed packages only)
4. **Finishing… Do not unplug**
5. **Saving to USB… Do not unplug**

A threat does not stop the collection: the package is still built and signed, with the threat in its report.

Saving to USB - do not unplug

Caution

Don't remove the USB device during a "Do not unplug" stage; it can corrupt the collection.

### 7. Check the result and finish

When done, the status bar shows **"Data saved at"** and the path (e.g. `/media/Disk7`). Three boxes show the outcome:

| Box | What it shows | Examples |
| --- | --- | --- |
| **Scan Result** | The device verdict, what the engines found and how many engines scanned | **No Threats Found · No Threats Found · 8 Engines** · **Unsafe Device · 1 Threat Found · 8 Engines** (red) |
| **Package** | The archive's file name and size | `<name>_Forensics_<date>_<time>.zip · 843.25 KB` |
| **Signature** | Who signed the package, or why it is not signed | **Signed · QA Forensics Lab** · **Not signed · no key imported from Central Management** (orange) |

**Signed** is followed by the certificate's name. Click **Done**.

Signed package, no threats found

Signed package, Unsafe Device: 1 threat found

Not signed: no key imported from Central Management

Remove the USB device and move the artifacts to your analysis environment.

Forensic Collection reports are also saved on the Drive in **../reports/forensics/**.

Forensic Collection reports in ../reports/forensics/

## What Is Written to the USB

Each collection gets its own folder (target machine name + time). It holds only:

| File | What it is |
| --- | --- |
| `<name>.zip` | The archive with every collected file, the scan report and `manifest.json`, which lists the SHA-256 hash of every file in the archive |
| `<name>.zip.sig` | The signature over the archive (signed packages only) |
| `collector.pub` | The public key that verifies the signature (signed packages only) |
| `collector.crt` | The signing certificate, when the imported key has one |
| `VERIFY.txt` | The package's SHA-256, where and when it was collected, the malware scan result, who signed it and how to verify it. For an unsigned package it says **NOT SIGNED** and why. |

## Verify a Signed Package

On any computer with OpenSSL, in the package folder, run the command from `VERIFY.txt`:

openssl dgst -sha256 -verify collector.pub -signature "<name>.zip.sig" "<name>.zip"

Expect `Verified OK`. Anything else means the archive changed.

Or verify with the certificate's public key:

openssl x509 -in collector.crt -pubkey -noout > drive.pub
openssl dgst -sha256 -verify drive.pub -signature "<name>.zip.sig" "<name>.zip"Tip

Compare **Signed by** in `VERIFY.txt` with your organization's key record.

## Notes

- **Read-only source disks**: the target's disks are never modified.
- **USB destination required**, with enough free space.
- **Don't unplug** before **Data saved at …**.
- **The key password is never stored**: asked per collection, used only to sign it.
- **Zero counts are normal** when the target has no such data (e.g. Event logs, Prefetch).
